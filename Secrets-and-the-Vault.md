# Secrets and the Vault

## The model, in one paragraph

One encrypted file, `.metro/vault.yaml`, scrypt + AES-256-GCM, unlocked by **one
passphrase**. Beside it sits a committed plaintext **schema sidecar**,
`.metro/vault.schema.yaml`, holding key names and leaf *types* and no values.
A human types the password to deploy. Anything that cannot obtain the password
runs in **redacted mode**, where every secret is a placeholder — enough to
validate, plan and inspect, not enough to deploy.

**The password is the boundary.** There is nothing else.

## Reading values

```tsx
import { useVault } from '@the-metro/cli';

const { val } = useVault();

val('apps.gitea.db.password')     // typed, once `vault types` has run
val`apps.gitea.db.password`       // unknown
val`hosts.${name}.password`       // unknown - the only interpolating form
```

Call `useVault()` in a component body. It is synchronous; the CLI resolves the
vault before importing any config.

### Typed `val`

`themetro vault types` writes `.metro/vault.d.ts`, which merges your paths into
the package's `VaultSchemaRegistry` by declaration merging:

```ts
declare module '@the-metro/cli' {
  interface VaultSchemaRegistry {
    'apps.gitea.db': { user: string; password: string };
    'apps.gitea.db.password': string;
    'apps.samba.users': unknown[];
  }
}
```

Then `val('apps.gitea.db.password')` is `string`, `val('apps.gitea.db')` is the
branch object, and an undeclared path is a **compile error**.

Both leaves and branches are emitted. Arrays become `unknown[]` — the schema
records that a list exists, never its element shape.

> **Only the plain-call form can be typed, and that is a TypeScript limitation
> rather than a choice.** A tagged template's strings array is typed
> `TemplateStringsArray`, whose elements are `string` — the literal is gone
> before any signature can see it. Three overload shapes were tried against the
> compiler; one is a hard error and the other two silently return `unknown`.
> A plain argument *is* inferred as a literal, so that form works. The template
> form is unchanged, still returns `unknown`, and remains the only form that can
> interpolate.

With no generated registry, `val('anything')` is allowed and returns `unknown` —
so generating types is an improvement, not a prerequisite.

## How the mode is chosen

**Capability, not identity.** There is no flag saying "I am an agent" and no
credential saying "I am the owner". The only question is whether this process
can obtain the password.

| `METRO_VAULT_PASSWORD` | TTY | Mode |
|---|---|---|
| set | — | `full` |
| unset | yes | `full` (prompts) |
| unset | no | **`redacted`** |

`--redacted` forces it where full would work.

### Redacted mode

`val` resolves against the schema sidecar and returns a
[`SecretRef`](API-Reference#secretref) — or a tree of them for a branch read.
The encrypted vault is **never opened**.

```
$ themetro manifest configs < /dev/null
"env": { "DB_PASSWORD": { "$secret": "apps.gitea.db.password" } }
```

An unknown path still throws, so typos are caught exactly as in full mode.

**Why it exists:** before it, `promptHidden()` threw on a non-TTY stdin and
every config calling `useVault` failed. An agent or a CI job running
`themetro validate` failed on a *prompt error* — it could not check its own work.

**Arrays cannot be represented.** The schema records that a list exists but
neither its length nor its contents, because doing otherwise would leak how many
secrets there are. A config that maps over one therefore throws, naming the path:

```
useVault(): "apps.samba.users" is a list, and the vault schema records only
that it is one - not its length or contents. Rendering it needs the vault
password; run this command on a terminal, or set METRO_VAULT_PASSWORD.
```

Faking it would produce a plausible manifest that silently omitted entries.

**Redacted mode is not a security boundary.** Anything that can run `themetro`
can run it on a terminal. It is a usability answer for a caller with no
password.

## Environment variables

Container environment **never reaches the command line**. No `-e KEY=VALUE` is
emitted for any variable, secret or not.

Instead the whole environment is written to
`${XDG_RUNTIME_DIR:-/tmp}/metro/<16 random bytes>.env` at mode `0600`, passed as
`--env-file`, and removed in a `finally`.

**Why every variable and not just the secret ones:** emitting `-e` for the
public ones and a file for the rest would tell a log reader exactly which keys
are the secrets.

**The format has no escaping at all.** Each line splits on the first `=` and the
rest is literal, newline included — so a value containing one silently becomes a
*different variable*. Values with `\n`, `\r` or `\0` are rejected, naming the
key and never the value.

## Output redaction

Every command echo and every byte of container output during a deploy passes
through a redactor seeded from the resolved vault.

- Redaction runs **per stream** — stdout and stderr interleave, and one shared
  buffer would splice a partial match from one onto the other.
- A secret split across chunks is still caught: the redactor holds back a tail
  of `longestSecret - 1` characters. TCP picks the boundaries, so a password
  *will* eventually straddle one, and a naive per-chunk replace prints both
  halves.
- **Values under 6 characters are never redacted.** They occur by chance
  throughout ordinary output, and the *pattern* of redactions would disclose
  them anyway (`po<redacted>man` tells you it was `d`). A short vault value is a
  vault problem, not a logging problem.
- `METRO_NO_REDACT=1` disables it **only on a TTY**. Off a terminal — CI, a log
  file, an agent's captured output — an environment variable must not be able to
  turn redaction off in exactly the places output gets persisted.

## What this does not protect against

Stated plainly, because a security feature that overstates itself is worse than
none.

- **Anyone who can run `themetro` and supply the password can do anything the
  vault permits.** There is no per-secret authorization, no audit log, no
  second factor.
- **A host-root observer sees everything.** The env file exists on the target
  while the container starts, and `podman inspect` shows a container's
  environment regardless. What redaction closes is `ps`, shell history and the
  command echo — the leaks actually observed.
- **The vault file format is v1.** It uses Node's default scrypt cost
  (`N=16384`) and records no parameters, so raising the cost later is a format
  break. A deliberate, recorded decision — not an oversight.
- **Secure erase is best-effort.** `vault edit`'s temp file is overwritten then
  deleted, which is not a guarantee on copy-on-write, journaling or SSD
  filesystems. `ansible-vault` has the same limitation.
- **MCP is not a boundary either.** See
  [MCP Server](MCP-Server#what-this-is-not).

## If secrets have already leaked

Deploy logs from before `0.1.0` are **secret-bearing**: every command was echoed
unconditionally and every env value sat in the target's `ps` table. Upgrading
stops it recurring; it does not un-print anything.

Rotate the affected credentials, then `themetro vault edit`.
