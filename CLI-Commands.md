# CLI Commands

```
themetro [--redacted] <command>
```

| Command | Needs the vault password? |
|---|---|
| [`tree`](#themetro-tree) | never — always runs redacted |
| [`validate`](#themetro-validate) | no |
| [`manifest`](#themetro-manifest) | no |
| [`deploy`](#themetro-deploy) | **yes** — refuses without it |
| [`status`](#themetro-status) | no |
| [`logs`](#themetro-logs) | no |
| [`ctl`](#themetro-ctl) | yes (except `shell`'s own I/O, which needs a TTY) |
| [`vault init \| edit \| set \| unset`](#themetro-vault) | yes |
| [`vault view`](#vault-view) | only with `--reveal` |
| [`vault types`](#vault-types) | no |

Two more entry points ride the same `themetro` binary but aren't config
commands: `themetro mcp [--http] [--port <n>] [--host <addr>]` (the MCP
server — see [MCP Server](MCP-Server)) and `themetro debug <command>` /
`--debug` appended to anything (re-spawns with the V8 inspector attached;
refused on the `mcp` path, since that would let a debugger read the decrypted
vault out of process memory).

## Global flag

### `--redacted`

Forces redacted vault mode even where a password is available. Every secret
becomes a `<secret:path>` placeholder. Useful for reproducing what CI or an
agent sees.

Redacted mode is chosen **automatically** when there is no terminal to prompt at
and no `METRO_VAULT_PASSWORD` — see
[Secrets and the Vault](Secrets-and-the-Vault#how-the-mode-is-chosen).

---

## `themetro tree`

```
themetro tree [dir] [--tag <tag>] [--tags] [--json]
```

Lists the deployment config files, their tags, hosts and containers. `dir`
defaults to `configs`.

This is the discovery command: **there is otherwise no way to find out what tags
exist**, since `deploy` selects by a string you have to already know.

```
configs/
├─ gitea-elrond.deployment.tsx   prod, gitea
│    elrond · debian 12 · amd64 · sfeonix
│    └─ gitea   docker.io/gitea/gitea:1.26.1   14022:14022   net lumi_net   persist
├─ legolas.tsx
│    not deployable - exports a <Host>, not a <Deployment>
│    legolas · alpine 3.23 · arm64
└─ samba-gimli.deployment.tsx
     ! needs the vault password
       useVault(): "apps.samba.users" is a list, and the vault schema records
       only that it is one - not its length or contents. …

tags   gitea x1   prod x1

note   hosts/ hold config files that are NOT scanned - `validate` and `deploy`
       do not descend into subdirectories either.
```

| Flag | Effect |
|---|---|
| `--tag <tag>` | Show only deployments carrying the tag — a preview of exactly what `deploy --tag <tag>` would select. |
| `--tags` | Print only the tag index. |
| `--json` | The [`TreeModel`](API-Reference#treemodel) as JSON. |

**Exit codes.** `1` if a config genuinely failed to load; `0` if the only
failures were "needs the vault password". They are a defect and a fact of life
respectively, and a script should be able to tell them apart.

**A `--tag` preview keeps files it could not render**, marked *"its tags are
unknown, so it may also match"*. Their tags are unreadable without the password,
so they might match — and silently dropping a deployment that `deploy` would act
on is worse than no preview. A file that failed to *parse* is dropped, since
that is a defect rather than a possible match.

**The tag index is never filtered** — `--tag web` still prints every tag and
count, because the index is how you find the tag you wanted next.

---

## `themetro validate`

```
themetro validate <dir>
```

Loads every config file and reports which compile and render.

```
OK    configs/web.deployment.tsx
FAIL  configs/broken.tsx
Unexpected token

1/2 config files valid.
```

Exit `1` if any file failed. A broken file does not stop the others being
checked.

---

## `themetro manifest`

```
themetro manifest <dir>
```

Prints the fully resolved default export of each config as JSON — the tree after
components have run, `Dynamic` boxes are still unresolved (they fill in at
connect time), and secrets are `SecretRef`s.

In redacted mode every secret serialises as `{"$secret": "<vault path>"}`:

```json
"env": {
  "GITEA__database__USER":   { "$secret": "apps.gitea.db.user" },
  "GITEA__database__PASSWD": { "$secret": "apps.gitea.db.password" }
}
```

A file that fails to load is reported as an entry with an `error`, and the rest
still print. Exit `1` if any failed.

---

## `themetro deploy`

```
themetro deploy [selector] [--dir <dir>] [--tag <tag>]
```

Deploys every config whose `tags` include the tag. `--dir` defaults to `configs`.

```sh
themetro deploy --tag prod          # preferred
themetro deploy '#prod'             # equivalent - note the quotes
```

> `#` starts a comment in every shell. `themetro deploy #prod` passes no
> argument at all. Quote it, or use `--tag`.

**It refuses without a vault password**, before doing any work:

```
deploy needs the vault password, and none is available: there is no terminal
to prompt at and METRO_VAULT_PASSWORD is not set.
Run this from a terminal, or set METRO_VAULT_PASSWORD.
`validate`, `manifest` and `tree` all work without it.
```

Checked up front rather than after loading configs, because a redacted deploy
would push `<secret:…>` placeholders into real containers.

**Output is redacted.** Every command echo and every byte of container output
passes through a redactor seeded from the resolved vault. `METRO_NO_REDACT=1`
disables it **only on a TTY** — off a terminal, where output gets captured into
files and CI logs, the variable is ignored.

---

## `themetro status`

```
themetro status --tag <tag> [--dir <dir>] [--json]
```

Reports each matched deployment's container running state, restart count,
runtime healthcheck, and every declared
[`<Management>`](Components#management) check (`<HttpCheck>`/`<TcpCheck>`).
Connects to the target host(s) to read this, but changes nothing — needs no
vault password.

```
--- configs/web.deployment.tsx ---
  web: running (restarts: 0, health: healthy)
  http /api/healthz: ok (42ms) - 200
```

Exit `1` if any container isn't running or any check isn't `ok`.

---

## `themetro logs`

```
themetro logs --tag <tag> (--container <name> | --unit <name>)
              [--dir <dir>] [--tail <n>] [--since <t>] [--grep <pattern>]
```

Reads recent log lines from one container (the runtime's own `logs` command)
or one host service unit (`journalctl` on systemd, the service's own log
file on OpenRC) — exactly one of `--container`/`--unit`, declared as a
[`<Logs>`](Components#logs) child of `<Management>`. `--grep` is an
extended-regex filter applied **on the host**, so only matching lines cross
the wire. No vault password needed.

---

## `themetro ctl`

```
themetro ctl <container> <restart|stop|start|shell> --tag <tag> [--dir <dir>]
```

Restarts, stops, starts, or opens an interactive shell in a container —
refused unless the deployment's [`<Management allow>`](Components#management)
lists that operation. This is the whole permission surface for post-deploy
mutation; anything not listed there is refused by both `ctl` and the MCP
`manage` tool.

```sh
themetro ctl web restart --tag prod
themetro ctl web shell --tag prod      # runs <Management shell>, default /bin/sh
```

**`shell` needs the vault password and a real TTY**, and refuses a tag that
matches more than one deployment (nowhere sensible to attach a second
session). Its own exit code becomes `themetro`'s — unlike every other
failure here, which is squashed to `1` — so `echo $?` after a shell session
reports what actually happened inside the container.

Every other op needs the vault password too (mutating a live deployment
without one would be pushing placeholder values around) and prints ` ok` or
`FAIL <error>` per matched deployment; exit `1` if any failed or was refused.

---

## `themetro vault`

The vault is a single scrypt + AES-256-GCM file, default `.metro/vault.yaml`,
unlocked by one passphrase. All subcommands take `--path <path>`.

Alongside it sits **`.metro/vault.schema.yaml`** — key names and leaf *types*,
never values. It is generated on every write and is meant to be committed; it is
what makes [redacted mode](Secrets-and-the-Vault#redacted-mode) possible.

### `vault init`

```sh
themetro vault init [--path <path>]
```

Creates an empty vault. Prompts twice for the new password, or takes
`METRO_VAULT_PASSWORD` (no confirmation prompt in that case — there is nothing
to mistype).

### `vault edit`

```sh
themetro vault edit [--path <path>]
```

Decrypts into `$EDITOR`, re-encrypts on save, regenerates the schema sidecar.
The temp file is mode `0600` and is overwritten before deletion. If the editor
exits non-zero, or the edited YAML does not parse, the vault is left unchanged
and the temp file's path is printed rather than destroyed.

### `vault set`

```sh
printf %s 'hunter2' | themetro vault set apps.gitea.db.password
```

**The value comes from STDIN, never from an argument.** A command line is
visible in `ps` to every user on the machine and is written to shell history —
`vault set a.b hunter2` would leak the secret twice before it was ever
encrypted.

One trailing newline is stripped, so `echo secret |` and `printf %s 'secret' |`
both store `secret`.

Refuses to replace a value with a group: if `a.b` holds a string and you ask for
`a.b.c`, overwriting would destroy a secret.

### `vault unset`

```sh
themetro vault unset apps.gitea.db.password
```

Reports a path that was not there rather than failing. Emptied parent groups are
left in place — pruning them would silently delete keys you did not name.

### `vault view`

```sh
themetro vault view                      # the whole key structure
themetro vault view apps.gitea.db        # one subtree
themetro vault view --reveal             # real values - needs a terminal
```

Without `--reveal` it reads the **schema sidecar**, so it needs no password and
by construction shows no values.

`--reveal` requires a TTY. Not a security boundary — anything that can run this
can run it on a terminal — but a guard against piping plaintext into a file, a
pager's scrollback or a CI log by accident.

### `vault types`

```sh
themetro vault types [--out .metro/vault.d.ts] [--stdout]
```

Generates the ambient declarations that make `val('a.b.c')` typed. Commit the
output, add it to your tsconfig `include`, and regenerate after every vault
change. See [typed `val`](Secrets-and-the-Vault#typed-val).
