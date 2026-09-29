# The Metro

> This is a binary + types mirror. Source is developed in a private repo;
> this wiki, the [releases](https://github.com/satinjeet/the-metro/releases)
> and the npm-published types are what's public. See the repo's own README
> for the sample configs.

Infrastructure as **JSX**. You describe a deployment as a component tree; the CLI
renders it, connects to the host, and runs it.

```tsx
export default (
  <Deployment tags="prod, web" runtime={new Podman()} host={appHost}
    connectVia={new SshConnection({ user: 'deploy', password: val('hosts.app.sshPassword') })}>
    <Container runtime="podman" image="nginx:1.25" name="web" detach restart="always" persist>
      <Port from={8000} to={80} />
    </Container>
  </Deployment>
);
```

```sh
themetro tree configs          # what is here, and what tags exist
themetro validate configs      # does it all compile and render
themetro deploy --tag prod     # do it
```

## Downloads

- **Standalone binary** (no Node/npm needed) — latest release:
  ```sh
  curl -fsSL https://raw.githubusercontent.com/satinjeet/the-metro/main/install.sh | sh
  ```
  Installs `themetro` and a `themetro-mcp` symlink. See `install.sh`'s own
  header comment for `METRO_VERSION`/`METRO_INSTALL_DIR`/`GITHUB_TOKEN`.
- **All releases**: https://github.com/satinjeet/the-metro/releases
  (binaries for `linux-x64`, `linux-arm64`, `linux-musl-x64`,
  `linux-arm64-musl`, `darwin-arm64`, plus `SHA256SUMS`).
- **npm** (types only — this is the CLI's `dist`/types, not a live registry
  install of the mcp package): `npm install -D @satinjeet/the-metro-cli
  --registry=https://npm.pkg.github.com`, see
  [Getting Started](Getting-Started#install).

## Packages, and what's mirrored here

| Package | Version | What | On this mirror? |
|---|---|---|---|
| [`@the-metro/cli`](CLI-Commands) | `0.2.5` | The `themetro` binary and the component library | Yes, as `@satinjeet/the-metro-cli` (types + dist only) |
| [`@the-metro/mcp`](MCP-Server) | `0.2.5` | An MCP server over stdio and HTTP — read-only over HTTP, deploy/manage over stdio | No — read [MCP Server](MCP-Server) for what it does, install it from the private source registry if you need it |

They version **independently** in source but are kept in **lockstep** by
publish policy as of 0.2.0 — `themetro --version` and `themetro mcp --version`
always agree. Both ship together in the one `themetro` binary download above,
regardless of which npm packages you install.

## Start here

- **[Getting Started](Getting-Started)** — install, first config, first deploy.
- **[Worked Example](Example-Deploying-Gitea)** — a real two-host deployment,
  end to end, with secrets.
- **[CLI Commands](CLI-Commands)** — every subcommand and flag.
- **[Components](Components)** — `<Deployment>`, `<Host>`, `<Container>` and the
  resource elements.
- **[Secrets and the Vault](Secrets-and-the-Vault)** — the vault model, redacted
  mode, and what is and is not protected.
- **[MCP Server](MCP-Server)** — tools for agents, stdio vs. HTTP, and why
  `deploy`/`manage` need two calls.
- **[API Reference](API-Reference)** — every export.
- **[Migration](Migration)** — breaking changes, including the standalone binary.

## What it is not

**Not a scheduler or an orchestrator.** There is no reconciliation loop, no
desired-state controller, no agent on the host. `themetro deploy` opens an SSH
connection, runs commands, and disconnects. If something dies afterwards, the
container runtime's own `--restart` policy handles it — or, across a reboot,
[`<Container persist>`](Components#container).

**Not multi-tenant.** One operator, one vault password, one set of hosts.

**Not a security boundary against its own operator.** Anyone who can run
`themetro` and type the vault password can do anything the vault permits. See
[Secrets and the Vault](Secrets-and-the-Vault#what-this-does-not-protect-against).
