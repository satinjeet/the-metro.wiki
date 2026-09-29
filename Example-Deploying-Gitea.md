# Worked Example — Gitea behind a private registry

A real-shaped deployment: one Debian host, a private registry that needs login,
a MySQL peer on a shared network, secrets from the vault, and reboot survival.

Every snippet here is the actual API. Build it up in order.

## 1. The vault

```sh
themetro vault init

printf %s 'correct-horse'     | themetro vault set apps.gitea.db.password
printf %s 'gitea'             | themetro vault set apps.gitea.db.user
printf %s 'ci'                | themetro vault set registry.user
printf %s 'registry-token'    | themetro vault set registry.password
printf %s 'deploy-password'   | themetro vault set hosts.elrond.sshPassword

themetro vault types          # -> .metro/vault.d.ts, commit it
```

Check what is there without decrypting anything:

```sh
$ themetro vault view
apps:
  gitea:
    db:
      password: string
      user: string
registry:
  password: string
  user: string
hosts:
  elrond:
    sshPassword: string
```

## 2. The host

`configs/hosts/elrond.tsx` — its own file, because more than one deployment will
use it.

```tsx
import { Host, Machine, OS, AptGet } from '@the-metro/cli';

export default (
  <Host address="elrond" description="debian box, runs gitea + mysql">
    <Machine arch="amd64" />
    <OS name="debian" version="12" packageManager={new AptGet()} />
  </Host>
);
```

> `configs/hosts/` is **not scanned**. It is imported, not discovered.
> `themetro tree` will tell you the directory exists and is skipped.

## 3. Host preparation, once

Rootless podman needs a subuid range and a storage migration, and the private
registry needs its cert exception and a login. All of that belongs in an
`onConnected` hook on the host — it runs before any container.

```tsx
import {
  Host, Machine, OS, AptGet, Podman, onConnected,
  useVault,
} from '@the-metro/cli';

const { val } = useVault();
const runtime = new Podman();

function Elrond() {
  onConnected(async ({ connection, install }) => {
    // Per-OS package names: `shadow` is a real Alpine package, while Debian
    // ships that tooling in the pre-installed `passwd`.
    await install({ alpine: ['shadow', 'podman'], debian: ['podman'] });

    // Guarded: `podman system migrate` stops every running container on the
    // host, so this must not re-run on each deploy.
    await runtime.prepareRootless(connection);

    await runtime.allowInsecureRegistry(connection, 'git.whisker.net');
    await runtime.login(
      'git.whisker.net',
      val('registry.user'),
      val('registry.password'),
      connection,
    );
  });

  return (
    <Host address="elrond">
      <Machine arch="amd64" />
      <OS name="debian" version="12" packageManager={new AptGet()} />
    </Host>
  );
}

export default <Elrond />;
```

`runtime.login` sends the password on **stdin**, never argv — it would otherwise
sit in the host's `ps` table.

## 4. The deployment

`configs/gitea-elrond.deployment.tsx`:

```tsx
import {
  Deployment, Container, Port, EnvVar, Network, VolumeMount, Volume,
  Podman, SshConnection, useVault,
} from '@the-metro/cli';
import elrond from './hosts/elrond.js';

const { val } = useVault();
const giteaData = Volume({ path: '/srv/gitea' });

export default (
  <Deployment
    tags="prod, gitea"
    runtime={new Podman()}
    host={elrond}
    connectVia={new SshConnection({
      user: 'sfeonix',
      password: val('hosts.elrond.sshPassword'),
    })}
  >
    <Container
      runtime="podman"
      image="git.whisker.net/artifacts/gitea:1.26.1"
      name="gitea"
      detach
      restart="always"
      persist
    >
      <Port from={14022} to={14022} />
      <Port from={3000} to={3000} />

      <Network name="lumi_net" alias="gitea" />

      <EnvVar name="GITEA__database__DB_TYPE" value="mysql" />
      <EnvVar name="GITEA__database__HOST" value="database:3306" />
      <EnvVar name="GITEA__database__USER" value={val('apps.gitea.db.user')} />
      <EnvVar name="GITEA__database__PASSWD" value={val('apps.gitea.db.password')} />

      <VolumeMount volume={giteaData} mountPath="/data" />
    </Container>
  </Deployment>
);
```

Notes on what is happening:

- `val('…')` is **typed** because `.metro/vault.d.ts` exists — no `as string`.
- `<Network alias="gitea">` is how the MySQL container reaches this one by name,
  and `HOST=database:3306` is MySQL's own alias on the same network.
- `persist` installs a systemd **user** unit here, because the host is Debian.
  On an Alpine host the same prop writes an OpenRC `local.d` script instead.
- The DB password never reaches the command line; it goes into a mode-`0600`
  `--env-file` that is deleted after the run.

## 5. Look before you deploy

```sh
$ themetro tree configs --tag prod
configs/  (deployments tagged "prod" - what `deploy --tag prod` would select)
└─ gitea-elrond.deployment.tsx   prod, gitea
     elrond · debian 12 · amd64 · sfeonix
     └─ gitea   git.whisker.net/artifacts/gitea:1.26.1   14022:14022, 3000:3000   net lumi_net   persist

tags   gitea x1   prod x1

note   hosts/ hold config files that are NOT scanned - `validate` and `deploy`
       do not descend into subdirectories either.
```

Confirm nothing leaks into the manifest:

```sh
$ themetro manifest configs < /dev/null | grep -A2 PASSWD
        "GITEA__database__PASSWD": {
          "$secret": "apps.gitea.db.password"
        }
```

`< /dev/null` removes the TTY, which puts the vault in
[redacted mode](Secrets-and-the-Vault#redacted-mode) — exactly what CI and an
agent see.

## 6. Deploy

```sh
themetro deploy --tag prod
# Vault password (.metro/vault.yaml):
```

In order: connect → the host's `onConnected` hook (install, prepareRootless,
registry login) → ensure `lumi_net` → pull → run → install the boot unit →
disconnect.

## 7. A privileged port, from a rootless container

Samba wants 445. Rootless podman cannot bind below 1024. One declaration:

```tsx
<Container runtime="podman" image="samba:latest" name="samba" detach restart="always">
  <PortRedirect from={445} to={1445} />
</Container>
```

The container publishes `1445:445`, and the host gets a `nat` REDIRECT sending
445 → 1445. Previously those were two unrelated declarations in two files, which
had already drifted apart.

## 8. A config file on the host

Rather than building a file body with template literals:

```tsx
import { iniFile, systemdUnit, shellScript, onConnected } from '@the-metro/cli';

onConnected(async ({ connection }) => {
  await connection.writeFile(
    '/etc/gitea/app.ini',
    iniFile('app.ini', [
      { name: 'server', entries: { DOMAIN: 'git.example.net', HTTP_PORT: 3000 } },
      { name: 'security', entries: { INSTALL_LOCK: true } },
    ]),
    { mode: '0640', owner: 'git', group: 'git', asRoot: true },
  );
});
```

Strings are quoted, numbers and booleans are not — the distinction a template
literal loses the moment a value comes from a variable. For file bodies that are
genuinely yours, import a `.tmpl` asset instead; see
[API Reference → Assets](API-Reference#assets).

## 9. Something idempotent

```tsx
onConnected(async ({ connection }) => {
  const changed = await connection.ensure({
    check: `grep -q "^vm.max_map_count" /etc/sysctl.conf`,
    apply: `echo 'vm.max_map_count=262144' >> /etc/sysctl.conf`,
    applyAsRoot: true,
    label: 'sysctl vm.max_map_count',
  });
  if (changed) await connection.runAsRoot('sysctl -p');
});
```

`ensure` returns whether it changed anything, so the follow-up only runs when it
must. A non-zero `check` is its *answer*, not a failure, so it never throws.
