# Migration

## The standalone `themetro` binary (0.2.x)

### Not breaking, but read this if you write configs

`loadConfigFile` no longer writes a `.themetro-tmp-*` directory next to a
config and `import()`s it — the bundle is now evaluated in-process. One real
constraint follows from that:

- **No top-level `await` in a config file.** The bundle is now CommonJS
  (needed for `node:vm`'s wrapper-function evaluation), and a CJS wrapper
  can't be `async`. Do async work inside `__onConnected`, as before — a
  config's default export has always been a synchronously-rendered value,
  this only forecloses one previously-untested escape hatch.

Also not breaking, but worth knowing: a config's `@the-metro/cli`,
`@the-metro/cli/hooks`, `@the-metro/cli/jsx-runtime` and
`@the-metro/cli/jsx-dev-runtime` imports now always resolve to whichever
`themetro` is actually running the config — the npm-installed one, or the
standalone binary — never to a second copy your own project's
`node_modules` might hold. If those ever drift (the binary's version vs.
what your project has pinned for types), you'll see one warning naming
both versions.

### New: a standalone binary

`themetro` can now be a single downloaded binary instead of an npm install —
see [Getting Started](Getting-Started#install). It carries its own Node and
its own copy of `@the-metro/cli` + `@the-metro/mcp`. `@the-metro/cli` in your
project's `package.json` is still worth keeping for its types; it does not
need to be `npm install -g`'d anymore for the CLI to run.

`themetro-mcp` becomes `themetro mcp` (or a `themetro-mcp` symlink to the
same binary) — the npm package `@the-metro/mcp` still works unchanged.

New: `themetro debug <command>` re-spawns with the V8 inspector attached
(`--inspect-brk`), so a breakpoint in a `.tsx` config resolves under VS
Code's "Attach to Node" / Chrome DevTools. Refused on the `mcp` path — see
[MCP Server](MCP-Server).

### New: `status`, `logs`, `ctl`, and MCP `deploy`/`manage`/HTTP

`themetro status`/`logs`/`ctl` and the matching MCP tools are new since
0.1.0 — see [CLI Commands](CLI-Commands) and [MCP Server](MCP-Server). None
of this is breaking; it's all additive surface gated by a new
[`<Management>`](Components#management) component you opt into per
deployment.

---

## 0.1.1 → 0.1.2

### Breaking: hooks moved to `@the-metro/cli/hooks` and were renamed

Every hook now comes from the `@the-metro/cli/hooks` entry point, and every
hook name starts with `__`. The `use` prefix is gone.

| 0.1.1, from `@the-metro/cli` | 0.1.2, from `@the-metro/cli/hooks` |
|---|---|
| `onConnected` | `__onConnected` |
| `useVault` | `__vault` |
| `useDynamic` | `__dynamic` |
| `interfaceIp` | `__interfaceIp` |
| types `Hook`, `HookContext`, `HookOsInfo`, `Vault` | same names |

`Dynamic` and `MaybeDynamic` are exported from both entry points.
`isDynamic`, `resolveDynamic`, `resolveDynamicDeep` and the vault-mode
functions stay on the package root, because they are not hooks.

The package root no longer exports the old names, and there are no aliases.
An old import fails `tsc`, and fails at load time with `The requested module
'@the-metro/cli' does not provide an export named 'useVault'`. Behaviour is
unchanged: only the names and the import path changed.

```diff
-import { Host, OS, Apk, onConnected, useVault } from '@the-metro/cli';
+import { Host, OS, Apk } from '@the-metro/cli';
+import { __onConnected, __vault } from '@the-metro/cli/hooks';

 function Gimli() {
-  const { val } = useVault();
-  onConnected(async ({ install }) => {
+  const { val } = __vault();
+  __onConnected(async ({ install }) => {
```

Also update anything that matches on error text: messages now name the new
hook, for example `__vault(): path "a.b" not found in vault.`

The subpath needs `"moduleResolution": "node16"`, `"nodenext"` or `"bundler"`
in the consuming project's tsconfig.

**Why:** a `use` prefix reads as a React hook, and suggests React's rules
(call order, re-renders) that do not apply here. The `__` prefix sets a hook
call apart from a component (`<Host>`) and from a plain helper (`shellQuote`),
and one entry point keeps all hooks in one place.

---

## 0.0.x → 0.1.0

This is the real 0.1.0, shipped from `src/lib/`. **The retained-element rewrite
(`src/jsx`, `src/render`, `src/components`) has not cut over** — as of
2026-09-28 that cutover is dropped rather than merely paused; see `CLAUDE.md`
in the repo root if it's ever picked up again. Ignore any older
breaking-changes table for that rewrite; the one below is what actually
changed for the release that shipped.

---

## Breaking

### 1. Environment variables no longer reach the command line

`podman run` / `docker run` no longer receive `-e KEY=VALUE` for **any**
variable. The whole environment goes into an `--env-file` written to
`${XDG_RUNTIME_DIR:-/tmp}/metro/<random>.env` at mode `0600` and removed after
the run.

**Why it is breaking:** container env files have **no escaping at all**. Each
line splits on the first `=` and the rest is literal, newline included — so a
value containing `\n`, `\r` or `\0` would silently become a *different
variable*. Those values are now rejected, naming the key. A config that smuggled
a multi-line value through `-e` stops working, deliberately.

**You should also rotate any credential that has been through a deploy.** Before
this release, every command was echoed to the terminal and every env value sat
in the target host's `ps` table. This stops it recurring; it does not un-print
anything.

### 2. `Runtime` gained three abstract methods

A custom `Runtime` subclass must now implement:

```ts
abstract startCommand(name: string): string;
abstract stopCommand(name: string): string;
abstract loginCommand(registry: string, username: string): string;
```

`startCommand` / `stopCommand` are strings rather than actions because boot
persistence embeds them in a file. `login()` itself is concrete and sends the
password on stdin.

### 3. `SecretRef` moved and changed shape

`src/lib/components/secret-ref.ts` is gone. `SecretRef` is now a branded object
from `src/secrets/`:

| was | now |
|---|---|
| `{ __secretRef: 'a.b' }` | `createSecretRef('a.b')`, branded with `Symbol.for('themetro.secret')` |
| — | `toJSON()` → `{ "$secret": "a.b" }` |
| — | `toString()` → `<secret:a.b>` |

Anything reading `.__secretRef` must read `.path`, and anything testing the
shape must use `isSecretRef()` — a `{"$secret": …}` object decoded from JSON is
deliberately **not** a ref.

### 4. `usesVault()` was removed

The bundled-source text scan is gone. Vault resolution is unconditional, and
free when no password is available (see redacted mode below).

### 5. `deploy` refuses without a vault password

With no TTY and no `METRO_VAULT_PASSWORD`, the vault resolves in **redacted**
mode, where every secret is a placeholder. `deploy` now refuses up front rather
than pushing `<secret:…>` into real containers. `validate`, `manifest` and
`tree` all work in that mode.

### 6. Rendered container specs gained fields

A `<Container>` spec now carries `persist: boolean` and `portRedirects: []`.
Only matters if you assert on a whole spec object with a deep-equality check.

---

## Not breaking, but worth adopting

- **`themetro tree`** — the deployment and tag index. There was previously no
  way to find out what tags exist.
- **`themetro vault set|unset|view|types`** — `set` reads the value from stdin,
  never argv. `types` generates `.metro/vault.d.ts`.
- **Typed `val`** — `val('a.b.c')` is typed once `vault types` has run;
  `` val`a.b.c` `` still works and still returns `unknown` (a tagged template's
  strings array cannot carry a literal type — see
  [Secrets and the Vault](Secrets-and-the-Vault#typed-val)).
- **[`<Container persist>`](Components#persist)** — replaces hand-written OpenRC
  `local.d` scripts and systemd user units.
- **[`<PortRedirect from={445} to={1445} />`](Components#portredirect)** — the
  published port and the host `nat` REDIRECT as one declaration.
- **`interfaceIp('tailscale0')`** — a host fact as a self-filling `Dynamic`.
- **`connection.run` / `runAsRoot` / `ensure` / `writeFile` / `lineInFile`** —
  replaces hand-written exit-code checks and idempotency guards.
- **`HookContext.install(packages)` and `service(name)`** — per-OS package maps
  and init-system dispatch, so a hook never names a distro or an init system.
- **Asset templates and typed builders** — `systemdUnit`, `iniFile`,
  `shellScript`, and `*.tmpl` imports.

## Companion package

[`@the-metro/mcp`](MCP-Server) ships alongside, versioned independently.
Read-only MCP tools over stdio; there is no `deploy` tool.
