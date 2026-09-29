# Getting Started

> This mirror publishes the CLI's npm package as `@satinjeet/the-metro-cli`
> (GitHub Packages requires the scope to match the repo owner) — **the import
> specifier is different from the private registry's `@the-metro/cli`.**
> Everywhere below and in the JSX/tsconfig examples, read `@the-metro/cli` as
> `@satinjeet/the-metro-cli` if you installed from here.

## Install

**The CLI itself** — a standalone binary, no Node required to run it:

```sh
curl -fsSL https://raw.githubusercontent.com/satinjeet/the-metro/main/install.sh | sh
```

Installs `themetro` (and a `themetro-mcp` symlink) to `/usr/local/bin` (or
`~/.local/bin` if that isn't writable). `METRO_VERSION=0.2.3 sh install.sh`
pins a version instead of latest.

**Types for your config project** — install the package too, even though the
binary above doesn't need it, so `tsc`/your editor understands the JSX:

```sh
npm install -D @satinjeet/the-metro-cli @types/node typescript --registry=https://npm.pkg.github.com
```

`@types/node` is not optional — the tsconfig below lists `"types": ["node"]`,
and without it `tsc` fails with
`TS2688: Cannot find type definition file for 'node'`.

Put the registry in `.npmrc`:

```ini
@satinjeet:registry=https://npm.pkg.github.com
```

> If you'd rather run from Node instead of the binary, `npm install -g
> @satinjeet/the-metro-cli` still works and gives you the same `themetro`
> command — the binary is the newer, dependency-free option, not a
> replacement requirement.

## Project shape

```
your-infra/
├─ .npmrc
├─ package.json
├─ tsconfig.json
├─ .metro/
│  ├─ vault.yaml          # encrypted, committed
│  ├─ vault.schema.yaml   # key names + types, committed, no values
│  └─ vault.d.ts          # generated, committed
└─ configs/
   ├─ hosts/              # NOT scanned - see the note below
   └─ web.deployment.tsx
```

`tsconfig.json` needs the JSX pragma pointed at the package:

```json
{
  "compilerOptions": {
    "jsx": "react-jsx",
    "jsxImportSource": "@the-metro/cli",
    "module": "esnext",
    "moduleResolution": "bundler",
    "target": "es2022",
    "strict": true,
    "types": ["node", "@the-metro/cli/tmpl"]
  },
  "include": ["configs/**/*", ".metro/*.d.ts"]
}
```

`"@the-metro/cli/tmpl"` declares the `*.tmpl` module type, so
[asset imports](API-Reference#assets) typecheck. Drop it if you do not use them.

> **`configs/` is not scanned recursively.** `validate`, `deploy` and `tree` all
> read the directory you name and no deeper. A `configs/hosts/` subdirectory
> holding shared `<Host>` files is fine — you `import` them — but nothing
> discovers files in there. `themetro tree` reports such directories as
> *unscanned* rather than quietly skipping them.

## Your first config

`configs/web.deployment.tsx`:

```tsx
import {
  Deployment, Host, Machine, OS, Container, Port,
  Apk, Podman, SshConnection,
} from '@the-metro/cli';

const appHost = (
  <Host address="app-host">
    <Machine arch="amd64" />
    <OS name="alpine" version="3.23" packageManager={new Apk()} />
  </Host>
);

export default (
  <Deployment
    tags="prod, web"
    runtime={new Podman()}
    host={appHost}
    connectVia={new SshConnection({ user: 'deploy', privateKeyPath: '/home/you/.ssh/id_ed25519' })}
  >
    <Container runtime="podman" image="nginx:1.25" name="web" detach restart="always" persist>
      <Port from={8000} to={80} />
    </Container>
  </Deployment>
);
```

Every config file's **default export** is the thing the CLI acts on. A file
exporting something else — a bare `<Host>`, a helper — is listed as *not
deployable* rather than treated as an error.

## Look before you leap

```sh
themetro tree configs
```

```
configs/
└─ web.deployment.tsx   prod, web
     app-host · alpine 3.23 · amd64 · deploy
     └─ web   nginx:1.25   8000:80   persist

tags   prod x1   web x1
```

`tree` never needs the vault password. Neither does `validate`:

```sh
themetro validate configs
themetro manifest configs      # the fully resolved tree, as JSON
```

## Deploy

```sh
themetro deploy --tag prod
```

`deploy` **does** need the vault password if any config reads the vault — it
prompts, or takes `METRO_VAULT_PASSWORD`. With neither available it refuses up
front rather than deploying placeholder values. See
[Secrets and the Vault](Secrets-and-the-Vault).

> The `'#prod'` selector form also works, but `#` starts a comment in every
> shell, so it must be quoted: `themetro deploy '#prod'`. `--tag prod` avoids
> the trap entirely.

## What a deploy actually does

For each matching config, in order:

1. Connect (`connectVia`).
2. Run every [`onConnected`](API-Reference#hooks) hook, innermost first.
3. Resolve every [`Dynamic`](API-Reference#dynamic-values) in the tree.
4. Ensure each declared network exists, once.
5. For each container: pull, run, apply any
   [`<PortRedirect>`](Components#portredirect), then install boot persistence if
   [`persist`](Components#container) is set.
6. Disconnect.

There is no rollback. A failed container aborts that deployment and moves to the
next file.

## Next

- [Worked Example](Example-Deploying-Gitea) — two hosts, a private registry, and
  secrets.
- [Components](Components) — the full component reference.
