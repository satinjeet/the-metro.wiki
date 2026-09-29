# API Reference

Everything `@the-metro/cli` exports, transcribed from the v0.1.0 type
declarations. For `@the-metro/mcp`, see [MCP Server](MCP-Server#programmatic-use).

- [Components](#components) · [Connections](#connections) · [Runtimes](#runtimes)
- [Package managers](#package-managers) · [Services](#services) · [Hooks](#hooks)
- [Dynamic values](#dynamic-values) · [Vault](#vault) · [Secrets](#secrets)
- [Logging](#logging) · [Assets](#assets) · [Host helpers](#host-helpers)
- [Commands layer](#commands-layer) · [Types](#types)

---

## Components

See [Components](Components) for prose. Signatures:

| Export | Signature |
|---|---|
| `Deployment` | `<R extends Runtime>(props: { host, connectVia, tags: string, runtime: R, children }) => { runtime, host, connectVia, tags: string[], resources }` |
| `Host` | `(props: { address: string; name?: string; description?: string; children? }) => { address, name, description, machine, os }` |
| `Machine` | `(props: { arch: 'amd64' \| 'arm64' })` |
| `OS` | `(props: { name: 'alpine' \| 'debian'; version: string; packageManager: PackageManager })` |
| `Container` | `(props: ContainerProps) => ContainerSpec` |
| `Pod` | `(props: { name: string; children? })` |
| `Port` | `(props: { from: number; to: number; hostIp?: MaybeDynamic<string> }) => PortElement` |
| `PortRedirect` | `(props: { from: number; to: number; containerPort?: number; hostIp?: MaybeDynamic<string> }) => PortRedirectElement` |
| `EnvVar` | `(props: EnvVarProps) => EnvVarElement` |
| `Network` | `(props: NetworkProps) => NetworkElement` |
| `Volume` | `(props: { path: string; size?: string }) => VolumeElement` |
| `VolumeMount` | `(props: { volume: VolumeElement; mountPath: string }) => VolumeMountElement` |

Types: `ContainerProps`, `RestartPolicy`, `PortElement`, `PortRedirectElement`,
`EnvVarElement`, `EnvVarProps`, `NetworkElement`, `NetworkProps`,
`VolumeElement`, `VolumeMountElement`.

---

## Connections

### `abstract class Connection`

The transport. Subclass it only if neither `SshConnection` nor
`LocalConnection` fits.

**Must implement:**

```ts
abstract connect(host: string): Promise<void>;
abstract exec(cmd: string): Promise<ExecResult>;
abstract asRoot(cmd: string): Promise<ExecResult>;
abstract execWithStdin(cmd: string, stdin: string): Promise<ExecResult>;
abstract disconnect(): Promise<void>;
```

**Provided:**

| Method | Notes |
|---|---|
| `run(cmd, opts?)` | Throws [`ExecError`](#class-execerror-extends-error) unless exit `0` (or in `opts.allowExitCodes`). **This is the default way to run a command** — a bare `exec` followed by a hand-written `if (r.exitCode !== 0) throw` is exactly what it replaces. |
| `runAsRoot(cmd, opts?)` | Same, escalated. |
| `ensure(spec)` | Runs `spec.apply` only when `spec.check` exits non-zero. Returns **whether it applied**. A non-zero `check` is its answer, not a failure, so it never throws. |
| `writeFile(path, contents, opts?)` | Base64 over the wire, decoded remotely — no heredoc, no quoting rules. `contents` may be a string or an [`Asset`](#assets). Creates the parent directory. `chmod` runs **before** `chown`, since chowning a file away from yourself can leave you unable to chmod it. |
| `writeFileAsRoot(path, contents)` | Predates `WriteFileOptions`; prefer `writeFile(…, { asRoot: true })`. |
| `lineInFile(path, line, opts?)` | Appends unless already present byte for byte. Returns whether it appended. |
| `get user(): string \| undefined` | The login this connection uses. `undefined` on `LocalConnection`. |
| `rootPasswd` | Getter/setter for the cached root password. |

> **`path` is interpolated unquoted, deliberately**, so `$HOME/...` still expands
> remotely. It is not sanitized — do not build it from untrusted input.
> `contents` is the part `writeFile` makes safe.

`RunOptions`: `{ label?: string; allowExitCodes?: number[] }` — `label` replaces
the raw command in the thrown error's message.

`WriteFileOptions`: `{ mode?: string; owner?: string; group?: string; asRoot?: boolean }`.
`mode` is **octal only** (`'0755'`, `'600'`), validated before anything is sent.

`EnsureSpec`: `{ check, apply, checkAsRoot?, applyAsRoot?, label? }` — separate
root flags because real call sites differ (grep a world-readable file as the
deploy user, apply via `usermod` as root).

`LineInFileOptions`: `{ asRoot?: boolean }`.

### `class SshConnection extends Connection`

```ts
new SshConnection({
  user, password?, privateKeyPath?, port?, rootPassword?, stream?, logger?,
})
```

`asRoot` runs `su -c` and pipes the password to stdin. It needs a real TTY on
the machine running `themetro` if `rootPassword` is not supplied, and depends on
the target's PAM accepting a password over a piped stdin — some hardened setups
refuse.

`stream: false` silences output **and** the command echo. `logger` overrides the
process-wide [logger](#logging).

### `class LocalConnection extends Connection`

```ts
new LocalConnection({ rootPassword? })
```

Runs on the machine executing `themetro`. `connect()` is a no-op.

### `class ExecError extends Error`

Carries `command`, `exitCode`, `stdout`, `stderr`, `label?`. Message shape:
`` `${label ?? command} failed: ${stderr || stdout}` ``, or
`` `${what} failed with exit ${code}` `` when there is no output.

---

## Runtimes

### `abstract class Runtime`

| Member | Signature |
|---|---|
| `pull` | `(image, connection) => Promise<void>` |
| `run` | `(spec: ContainerSpec, connection) => Promise<ExecResult>` |
| `stop` | `(id, connection) => Promise<void>` |
| `ensureNetwork` | `(name, connection) => Promise<void>` |
| `startCommand` | `(name) => string` — a **string**, because boot persistence embeds it in a file |
| `stopCommand` | `(name) => string` |
| `loginCommand` | `(registry, username) => string` — must use `--password-stdin` |
| `login` | `(registry, username, password, connection) => Promise<void>` — concrete; sends the password on stdin, never argv |

### `class Podman extends Runtime`

```ts
new Podman({ runtimePath? })     // e.g. '/usr/bin/crun'
```

| Method | Notes |
|---|---|
| `prepareRootless(connection, user?)` | Grants a subuid/subgid range and runs `podman system migrate`. **Guarded** — migrate stops every running container on the host, so it must not re-run per deploy. Returns whether anything changed. `user` defaults to `connection.user`. |
| `allowInsecureRegistry(connection, registry)` | Writes `$HOME/.config/containers/registries.conf.d/<registry>.conf` as the deploy user — rootless podman reads its own config, not `/etc/containers`. |

### `class Docker extends Runtime`

No extra methods.

---

## Package managers

`abstract class PackageManager` — `install`, `search`, `upgradeAll(connection)`,
`installOrUpgrade(pkg[], connection)`. Implementations: `Apk`, `AptGet`.

`install` and `search` throw `not implemented` on both today.

---

## Services

| Export | Signature |
|---|---|
| `abstract class Service` | `new (name, connection)`; `enable(opts?)`, `disable(opts?)`, `start()`, `stop()`, `restart()` |
| `class OpenRcService` | `rc-update` / `rc-service`, all via `runAsRoot` |
| `class SystemdService` | `new (name, connection, { scope?, user? })`; adds `installUnit(unit: Asset \| string)` |
| `serviceFor(osName, name, connection, opts?)` | Builds the right one. **Throws** when a systemd-only `scope`/`user` is passed for an OpenRC host, rather than silently dropping it. |
| `initSystemFor(osName)` | `'alpine' → 'openrc'`, `'debian' → 'systemd'` |

`EnableOptions`: `{ runlevel?: string }` (OpenRC). `SystemdServiceOptions`:
`{ scope?: 'system' | 'user'; user?: string }`.

`SystemdService` owns two workarounds: it prefixes every user-scope command with
`XDG_RUNTIME_DIR=/run/user/$(id -u)` — a non-interactive ssh exec does not
inherit it — and runs `loginctl enable-linger` before a user-scope `enable()`.
User-scope commands never run as root.

Prefer [`ctx.service(name)`](#hookcontext) inside a hook; it dispatches on the
host's `<OS>` so your code never names an init system.

---

## Hooks

```ts
onConnected(async (ctx: HookContext) => { … })
```

Call it **directly in a component body**, during render. Not inside an async
callback, not after the component returns — that is the only time a hook scope
is active. Hooks run after connect and before any container, innermost first.

### `HookContext`

| Member | Signature | Notes |
|---|---|---|
| `connection` | `Connection` | |
| `os` | `HookOsInfo?` | `{ name, version, packageManager }` |
| `pkgManager` | `PackageManager?` | |
| `service` | `(name, opts?) => Service` | Dispatches on the host OS. Throws if the `<Host>` declared no `<OS>`. |
| `install` | `(packages: OsPackages) => Promise<string[]>` | Per-OS package map. Returns what it installed; empty means this OS needed none. |

`Hook = (ctx: HookContext) => Promise<void>`.

Also exported, mainly for tooling: `attachHooks`, `getHooks`, `getHooksDeep`,
`pushHookScope`, `popHookScope`.

---

## Dynamic values

A value that is not known until the deployment connects.

```ts
const ip = useDynamic('');            // a stable, mutable box
ip.current = '100.64.0.8';            // set it inside onConnected
<Port from={8000} to={80} hostIp={ip} />
```

`resolveDynamicDeep` walks the tree once, after hooks and before any command is
built, so `Dynamic` support "just works" for any prop without each component
unwrapping it.

| Export | Signature |
|---|---|
| `useDynamic<T>` | `(initial: T) => Dynamic<T>` |
| `isDynamic` | `(value) => value is Dynamic<unknown>` |
| `resolveDynamic<T>` | `(value: MaybeDynamic<T>) => T` |
| `resolveDynamicDeep` | `(value, seen?) => void` — mutates in place |

Types: `Dynamic<T>` (`{ current: T }`), `MaybeDynamic<T>`.

---

## Host helpers

| Export | Signature | Notes |
|---|---|---|
| `interfaceIp` | `(iface: string) => Dynamic<string>` | Call during **render**. Registers its own hook and returns a box that fills in on connect. |
| `parseInterfaceIp` | `(output: string, iface: string) => string` | The pure parser for `ip -4 -o addr show`. Matches the name exactly on field 1 — a substring match would also hit `tailscale01`. Throws rather than returning `''`. |
| `packagesFor` | `(packages: OsPackages, osName: OsName) => string[]` | |
| `installForOs` | `(packages, osName, packageManager, connection) => Promise<string[]>` | |
| `persistOnBoot` | `(spec: PersistOnBootSpec) => Promise<void>` | What `<Container persist>` calls. |
| `applyPortRedirects` | `(spec: ApplyPortRedirectsSpec) => Promise<PortRedirectElement[]>` | Returns the redirects it actually added. |
| `assertSafeName` | `(context, value, pattern) => string` | For names interpolated **unquoted**. Patterns: `UNIX_USERNAME`, `REGISTRY_HOST`. |
| `shellQuote` | `(value: string) => string` | |

`OsPackages = string[] | Partial<Record<'alpine' | 'debian', string[]>>`. An OS
absent from the map installs nothing — that is the "already in the base image"
case, not an error.

---

## Vault

See [Secrets and the Vault](Secrets-and-the-Vault).

| Export | Signature |
|---|---|
| `useVault` | `(path?) => { val: ValTag }` |
| `vaultMode` | `() => VaultMode \| null` — the mode it resolved in |
| `currentVaultMode` | `() => VaultMode` — the mode the next resolution *would* use |
| `setVaultMode` | `(mode: VaultMode \| null) => void` |
| `resetVault` | `() => void` |
| `vaultSecretValues` | `() => string[]` — every string in the resolved vault; what the redactor is seeded with |
| `resolveVaultMode` | `(opts?: ResolveVaultModeOptions) => VaultMode` |
| `createRedactedResolver` | `(schema) => (path: string) => RefTree` |
| `resolveSchemaPath` | `(schema, path) => unknown` |
| `schemaToRefTree` | `(schema, basePath) => RefTree` |
| `schemaToDts` | `(schema, opts?) => string` |
| `setAtPath` | `(data, path, value) => Record<string, unknown>` — copies, does not mutate |
| `unsetAtPath` | `(data, path) => { data, removed }` |
| `readStdin` | `(stream?) => Promise<string>` |

Types: `Vault`, `ValTag`, `VaultMode`, `ResolveVaultModeOptions`, `RefTree`,
`UnsetResult`, `SchemaToDtsOptions`, `VaultSchemaRegistry`, `VaultPath`,
`VaultPathArg`, `VaultValue`.

`VaultSchemaRegistry` is the empty interface your generated `.metro/vault.d.ts`
augments.

---

## Secrets

| Export | Signature |
|---|---|
| `createSecretRef<T>` | `(path: string) => SecretRef<T>` |
| `isSecretRef` | `(value) => value is SecretRef<unknown>` |
| `SECRET_TAG` | `unique symbol` — `Symbol.for('themetro.secret')` |
| `secretPlaceholder` | `(path) => string` → `<secret:path>` |
| `SECRET_PLACEHOLDER` | `RegExp` |
| `containsSecretPlaceholder` | `(text) => boolean` |
| `secretPlaceholderPaths` | `(text) => string[]` |
| `createRedactor` | `(values: Iterable<string>) => Redactor` |
| `createRedactingStream` | `(values, redactor?) => Transform` |
| `REDACTED` | `'<redacted>'` |
| `MIN_REDACTABLE_LENGTH` | `6` |
| `formatEnvFile` | `(env: Record<string, string>) => string` |
| `envFilePath` | `() => string` |

### `SecretRef`

```ts
const ref = createSecretRef('apps.gitea.db.password');

`${ref}`             // '<secret:apps.gitea.db.password>'
JSON.stringify(ref)  // '{"$secret":"apps.gitea.db.password"}'
ref.path             // 'apps.gitea.db.password'
```

Three methods, each closing one way a value escapes: `toJSON()` makes
`themetro manifest` correct for free; `toString()` turns an accidental
interpolation into a visible placeholder; `[Symbol.toPrimitive]` covers the
coercions `toString` alone misses.

The brand **cannot survive a JSON round trip** — a `{"$secret": …}` object read
back from a manifest is data, not a live ref, and `isSecretRef` says so.

### `Redactor`

`{ redact(text), push(chunk), flush() }`. `push`/`flush` hold back a tail so a
secret split across chunks is still caught.

---

## Logging

| Export | Signature |
|---|---|
| `createLogger` | `(opts?: LoggerOptions) => Logger` |
| `createSilentLogger` | `() => Logger` |
| `createRedactingLogger` | `(base: Logger, values: Iterable<string>) => Logger` |
| `getLogger` / `setLogger` / `resetLogger` | process-wide logger |
| `redactLogger` | `(values, opts?) => void` — wraps the current logger |

`Logger`: `{ command(cmd), stdout(chunk), stderr(chunk), end() }`.
`LoggerOptions`: `{ echoCommands?, echoOutput?, write?, writeErr? }`.

The logger is process-wide because which values are secret is decided once, at
the top of a command, and a connection constructed inside a config file has no
way to receive it.

---

## Assets

A file body as a value, so `writeFile` logs `<asset:name>` rather than the body.

| Export | Signature |
|---|---|
| `createAsset` | `(name, text) => Asset` |
| `isAsset` | `(value) => value is Asset` |
| `assetText` | `(contents: string \| Asset) => string` |
| `describeContents` | `(contents: string \| Asset) => string` |
| `renderTemplate` | `(name, source, vars?) => string` |
| `systemdUnit` | `(name, spec: SystemdUnitSpec) => Asset` |
| `iniFile` | `(name, sections: IniSectionSpec[]) => Asset` |
| `shellScript` | `(name, spec: ShellScriptSpec) => Asset` |

### Template files

```tsx
import backupScript from './assets/backup.sh.tmpl';

await connection.writeFile(dest, backupScript({ srcDb, retain: 7 }), {
  mode: '0755', asRoot: true,
});
```

`{{name}}` substitution only — no expression language, so a template can never
execute. Shell `$(…)` and `$VAR` pass through untouched. A missing value **or**
an unused variable throws.

Resolution happens at **bundle time** via an esbuild plugin, so a missing or
misspelled template fails `validate` rather than mid-deploy. Add
`"@the-metro/cli/tmpl"` to your tsconfig `types` for the module declaration.

### Builders

- `systemdUnit` — fixed section order `Unit`, `Service`, `Install`; booleans
  become `yes`/`no`; an array repeats the key.
- `iniFile` — strings quoted and escaped, numbers and booleans bare; `array:
  true` emits `[[name]]` (TOML array-of-tables, what podman's
  `registries.conf` needs).
- `shellScript` — shebang, optional `set -…`, guaranteed trailing newline.

---

## Commands layer

The same functions the CLI subcommands and the MCP tools both call. Return data;
they do not print.

| Export | Signature |
|---|---|
| `runValidate` | `(dir) => Promise<ValidateResult>` |
| `buildManifest` | `(dir) => Promise<ManifestEntry[]>` |
| `buildTree` | `(dir, opts?: BuildTreeOptions) => Promise<TreeModel>` |
| `renderTree` | `(model, opts?: RenderTreeOptions) => string` |
| `listHosts` | `(dir) => Promise<ListedHost[]>` |
| `readVaultSchema` | `(vaultPath?) => unknown \| null` |
| `displayName` | `(file) => string` |

---

## Types

### `TreeModel`

```ts
interface TreeModel {
  dir: string;
  entries: TreeEntry[];
  tags: Record<string, number>;       // tag -> deployment count
  filteredBy?: string;                // set when --tag was used
  unscannedSubdirectories: string[];  // directories nothing descends into
}

type TreeEntry = TreeDeploymentEntry | TreeOtherEntry | TreeErrorEntry;
```

| Variant | Fields |
|---|---|
| `TreeDeploymentEntry` | `kind: 'deployment'`, `file`, `tags`, `host?`, `containers` |
| `TreeOtherEntry` | `kind: 'other'`, `file`, `reason`, `host?` |
| `TreeErrorEntry` | `kind: 'error'`, `file`, `message`, `needsPassword` |

`needsPassword` separates "this cannot render without the vault password" from
"this config is broken" — a warning and a defect.

`TreeContainer`: `{ image, name?, ports: string[], networks: string[], redirects: string[], persist }`.
`TreeHost`: `{ address, name?, os?, arch?, user? }`.

### Other result types

```ts
interface ValidateResult { dir: string; files: ValidatedFile[]; passed: number; failed: number }
interface ValidatedFile  { file: string; ok: boolean; error?: string }
interface ManifestEntry  { file: string; value?: unknown; error?: string }
interface ListedHost extends TreeHost { files: string[] }
interface ExecResult     { stdout: string; stderr: string; exitCode: number }
```
