# Components

Every config file default-exports a `<Deployment>`. Components are plain
functions — there is no reconciliation, no re-render; each runs exactly once
during load.

## `<Deployment>`

The root. One host, one runtime, N workloads.

```tsx
<Deployment
  tags="prod, gitea"
  runtime={new Podman()}
  host={elrond}
  connectVia={new SshConnection({ user: 'sfeonix', password: '…' })}
>
  {/* containers and pods */}
</Deployment>
```

| Prop | Type | Notes |
|---|---|---|
| `tags` | `string` | **Comma-separated, in one string** — not an array. Split and trimmed into `string[]`. This is what `deploy --tag` and `tree --tag` match against. |
| `host` | `ReturnType<typeof Host>` | A rendered `<Host>`, usually imported from a shared file. |
| `connectVia` | `Connection` | `SshConnection` or `LocalConnection`. |
| `runtime` | `Podman \| Docker` | Applies to every container here. |
| `children` | containers / pods | With `Docker`, `<Pod>` is a compile error. |

> **`runtime` on `<Container>` is inert today.** `<Container runtime="podman">`
> is read at render, but the runtime actually used comes from
> `<Deployment runtime={…}>`. Both are currently required; the container-level
> one is documented as dead weight and goes away at the phase 16 cutover.

## `<Host>`

```tsx
<Host address="gimli" name="gimli" description="the small one">
  <Machine arch="amd64" />
  <OS name="alpine" version="3.23" packageManager={new Apk()} />
</Host>
```

| Prop | Type | Notes |
|---|---|---|
| `address` | `string` | Anything ssh2's `connect(host)` accepts — IP, hostname, FQDN. |
| `name` | `string?` | Display only. |
| `description` | `string?` | Display only. |

Children: `<Machine arch="amd64" | "arm64" />` and
`<OS name="alpine" | "debian" version packageManager />`.

**`<OS>` is what makes the CLI distro-aware.** Without it,
[`persist`](#container), [`<PortRedirect>`](#portredirect),
[`ctx.service()`](API-Reference#hookcontext) and
[`ctx.install()`](API-Reference#hookcontext) all fail with a named error — there
is nothing to dispatch on.

A `<Host>` is usually its own file, imported by several deployments:

```tsx
// configs/hosts/gimli.tsx
export default (
  <Host address="gimli">
    <Machine arch="amd64" />
    <OS name="alpine" version="3.23" packageManager={new Apk()} />
  </Host>
);
```

`themetro tree` lists such a file as *not deployable* and says why.

### `<NfsMount>`

A child of `<Host>`, next to `<Machine>`/`<OS>`. Mounts an NFS export on the
host itself (`/etc/fstab`, `_netdev` always added) — shared by every
container on that host and surviving a reboot.

```tsx
<Host address="10.0.0.10">
  <Machine arch="amd64" />
  <OS name="debian" version="12" packageManager={new AptGet()} />
  <NfsMount server="10.0.0.5" export="/srv/data" at="/mnt/data" />
</Host>
```

| Prop | Type | Notes |
|---|---|---|
| `server` | `string` | The NFS server's address. |
| `export` | `string` | The exported path on that server. |
| `at` | `string` | Where to mount it on this host. |
| `options` | `string?` | Extra `/etc/fstab` options, comma-separated. |

For a mount scoped to one container instead of the whole host, use `<Volume
nfs={{...}}>` (see [`<Volume>`](#volume-and-volumemount)) — a runtime-managed
volume rather than a host `/etc/fstab` entry.

## `<Container>`

```tsx
<Container runtime="podman" image="nginx:1.25" name="web" detach restart="always" persist>
  <Port from={8000} to={80} />
  <EnvVar name="TZ" value="America/Toronto" />
  <Network name="lumi_net" alias="web" />
  <VolumeMount volume={data} mountPath="/var/lib/data" />
</Container>
```

| Prop | Type | Default | Notes |
|---|---|---|---|
| `image` | `string` | — | |
| `runtime` | `'podman' \| 'docker'` | — | Required, currently inert — see above. |
| `name` | `string?` | — | `--name`. Required by `persist`. |
| `detach` | `boolean?` | `false` | `-d`. Without it the SSH exec blocks for the container's whole lifetime. |
| `restart` | `'no' \| 'always' \| 'on-failure'` | `'no'` | Anything but `'no'` also drops `--rm`. |
| `persist` | `boolean?` | `false` | Survive a host **reboot** — see below. |

### `persist`

`--restart=always` does **not** survive a reboot. It only relaunches across
*container* events — a crash, a `podman stop` — while the host stays up. Across
an actual reboot nothing invokes the runtime again until something does.

`persist` fills that gap, choosing the mechanism from the host's `<OS>`:

- **Alpine / OpenRC** — a `/etc/local.d/<name>.start` script at mode `0755`,
  plus `rc-update add local default`.
- **Debian / systemd** — a **user** unit (`Type=oneshot`,
  `RemainAfterExit=yes`), plus `loginctl enable-linger`. A user unit, not a
  system one, because the container is rootless: a system unit would run
  `podman start` as root and miss the deploy user's container entirely.

Requires `name` — there is nothing else to restart by — and is validated at
render, so `themetro validate` catches it rather than a deploy discovering it
after the container is already running.

### Notes on the emitted command

- A named container gets `--replace`, so a redeploy does not fail with "name
  already in use".
- With no ports and no networks the container gets `--network=none`, skipping
  rootless networking entirely — it needs a working `/dev/net/tun` and there is
  nothing here that needs a network.
- **Environment variables never appear as `-e` flags.** The whole environment
  goes into a mode-`0600` `--env-file` on the host, removed after the run. See
  [Secrets and the Vault](Secrets-and-the-Vault#environment-variables).

## `<Pod>`

```tsx
<Pod name="nextcloud">
  <Port from={8080} to={80} />
  <Container runtime="podman" image="nextcloud:29" />
  <Container runtime="podman" image="mariadb:11" />
</Pod>
```

Podman only — with `Docker` as the deployment runtime it is a compile error.
Ports declared on the pod belong to the pod; the containers share its network
namespace.

## Resource elements

These are children, not standalone components.

### `<Port>`

```tsx
<Port from={8000} to={80} />
<Port from={8000} to={80} hostIp={tailnetIp} />
```

`from` is the **host** port, `to` the **container** port. `hostIp` binds the
host side to one interface instead of all of them, and accepts a
[`Dynamic<string>`](API-Reference#dynamic-values) such as
[`interfaceIp('tailscale0')`](API-Reference#host-helpers).

> The `from` / `to` naming is genuinely ambiguous and is slated to become
> `hostPort` / `containerPort`. Until then: `from` is yours, `to` is the
> container's.

### `<PortRedirect>`

```tsx
<PortRedirect from={445} to={1445} />
```

One privileged port, served by a rootless container that cannot bind it.
Rootless podman refuses ports below 1024, so the container publishes high and a
host-side `nat` REDIRECT sends the privileged port there.

| Prop | Meaning |
|---|---|
| `from` | The privileged port external clients hit (445), **and** the container's own port unless overridden. |
| `to` | The unprivileged host port actually published (1445). |
| `containerPort` | The port inside the container. Defaults to `from`. |
| `hostIp` | As `<Port>`. |

This is **one declaration** where it used to be two in separate files — a
`<Port>` in the deployment and an `iptables` call in the host config — which had
already drifted out of agreement on at least one host.

Applying it installs iptables for the host's OS, adds each rule idempotently,
and persists the ruleset **only when a rule was actually added**. On Alpine it
saves `-t nat` only: `iptables` there is the nft compat layer, and a full
`iptables-save` also picks up the nftables rules podman's own network stack
creates, which it cannot always back-translate.

Render-time validation: ports in range, and `from !== to` (a self-redirect is a
no-op and almost certainly a mistake).

### `<EnvVar>`

```tsx
<EnvVar name="TZ" value="America/Toronto" />
<EnvVar name="DB_PASSWORD" value={val('apps.gitea.db.password')} />
<EnvVar name="DB_PASSWORD" secretKey="apps.gitea.db.password" />
```

`value` takes a plain string or a [`SecretRef`](API-Reference#secretref).
`secretKey` is the older spelling that names a vault path directly and produces
the same `SecretRef`.

A value containing `\n`, `\r` or `\0` is **rejected**, naming the key — never
the value. Container env files have no escaping at all, so such a value would
silently become a separate variable.

### `<Network>`

```tsx
<Network name="lumi_net" />
<Network name="lumi_net" alias="database" />
<Network name="lumi_net" alias={['db', 'mysql']} />
```

Aliases are the DNS names peers can dial regardless of the container's own
`--name`. Each distinct network is created once per deploy, before any container
runs.

Podman encodes aliases inline on `--network`; Docker needs separate
`--network-alias` flags and **cannot scope them to a specific network** — so
aliases on more than one network under Docker is a hard error rather than
something silently wrong.

### `<Volume>` and `<VolumeMount>`

```tsx
const data = Volume({ path: '/srv/gitea' });

<VolumeMount volume={data} mountPath="/data" />
```

`Volume` takes `{ path, size? }` and is a value, not a child. `VolumeMount` is
the child that binds it into a container.

## `<Management>`

A child of `<Deployment>`. Declares what may be done to a deployment after
it's deployed — the whole permission surface for [`themetro
ctl`](CLI-Commands#themetro-ctl) and the MCP `manage` tool — plus the status
checks and log sources [`themetro status`](CLI-Commands#themetro-status) /
[`themetro logs`](CLI-Commands#themetro-logs) report.

```tsx
<Deployment tags="prod" host={host} connectVia={ssh} runtime={new Podman()}>
  <Container runtime="podman" image="gitea/gitea:1.22" name="gitea" />
  <Management allow="restart,shell">
    <HttpCheck url="http://localhost:3000/api/healthz" expect={200} />
    <Logs container="gitea" tail={200} />
  </Management>
</Deployment>
```

| Prop | Type | Notes |
|---|---|---|
| `allow` | `string?` | Comma-separated ops: `restart`, `stop`, `start`, `shell`. Empty/omitted means none — anything not listed is refused. |
| `shell` | `string?` | The shell `themetro ctl <container> shell` runs. Default `/bin/sh`. |

Status checks and log sources (children, below) never need an `allow` entry —
only the mutating ops do; reads are always permitted.

Throws during render if `allow` names anything other than the four known ops,
so `themetro validate` catches a typo rather than a deploy.

### `<HttpCheck>`

A child of `<Management>`, reported by `themetro status` alongside the
container's own running state.

```tsx
<HttpCheck url="http://localhost:3000/api/healthz" expect={200} origin="local" />
```

| Prop | Type | Notes |
|---|---|---|
| `url` | `string` | — |
| `expect` | `number?` | Expected status code. Default `200`. |
| `origin` | `"host" \| "local"?` | `"host"` (default) probes over the existing connection — sees a `localhost`-bound service. `"local"` runs from the machine running `themetro` — tests real external reachability. |
| `timeout` | `number?` | Seconds. Default `5`. |

### `<TcpCheck>`

Same idea as `<HttpCheck>`, for a bare TCP connect instead of an HTTP request.

```tsx
<TcpCheck host="git.example.net" port={22} origin="local" />
```

| Prop | Type | Notes |
|---|---|---|
| `host` | `string` | — |
| `port` | `number` | — |
| `origin` | `"host" \| "local"?` | Same meaning as `<HttpCheck>`'s. Default `"host"`. |
| `timeout` | `number?` | Connect timeout, seconds. Default `5`. |

### `<Logs>`

A child of `<Management>`, declaring one log source for `themetro logs` / the
MCP `logs` tool.

```tsx
<Logs container="gitea" tail={200} />
<Logs unit="podman-restart" tail={100} since="1h" grep="ERROR" />
```

| Prop | Type | Notes |
|---|---|---|
| `container` | `string?` | A container name in the same deployment. Exactly one of `container`/`unit`. |
| `unit` | `string?` | A host service unit — `journalctl` on systemd, the service's own log file on OpenRC. |
| `tail` | `number?` | Lines to fetch. Default `100`. |
| `since` | `string?` | Only lines newer than this (e.g. `'1h'`). |
| `grep` | `string?` | Extended-regex filter, applied on the host — only matching lines cross the wire. |

Throws during render if both or neither of `container`/`unit` are given.
