# MCP Server — `@the-metro/mcp`

A Model Context Protocol server over `@the-metro/cli`. Two transports, two
different tool lists.

```sh
pnpm add -D @the-metro/mcp
themetro-mcp                          # stdio, full tool list
themetro-mcp --http                   # HTTP, read-only tool list, port 7070
themetro-mcp --http --port 9000 --host 0.0.0.0
```

The standalone `themetro` binary works the same way, without the npm
install: `themetro mcp [--http] [--port <n>] [--host <addr>]`, or a
`themetro-mcp` symlink to it.

## Connecting a client

The server reads configs from its **working directory**, so point it at the
infrastructure repo:

```json
{
  "mcpServers": {
    "the-metro": {
      "command": "themetro-mcp",
      "cwd": "/path/to/your/infra/repo"
    }
  }
}
```

No credential is needed to connect over stdio. HTTP has no auth layer either
(see "Not remote-ready" below) — that's exactly why HTTP only gets the
read-only tools.

## Tools

**Read-only — on both stdio and HTTP:**

| Tool | Arguments | Returns |
|---|---|---|
| `list_deployments` | `dir?` (default `configs`), `tag?` | Every deployment config with its tags, host and containers, plus the tag index. `tag` previews what `deploy --tag` would select. |
| `list_hosts` | `dir?` | Every host declared across the directory, one entry per address, with the files that mention it. |
| `validate` | `dir?` | Which configs compile and render. A broken file is a result, not an error. |
| `manifest` | `dir?` | The resolved export of each config. Secrets are `{"$secret": "<path>"}`. |
| `vault_schema` | `vaultPath?` (default `.metro/vault.yaml`) | Vault key names and leaf types, from the committed sidecar. |
| `status` | `dir?`, `tag` | Each matched deployment's container state, restart count, healthcheck, and `<Management>` checks. Connects to the target host(s) to read this; changes nothing. |

**Mutating and secret-touching — stdio only, never registered on HTTP at all
(not present-and-refusing — simply absent from the tool list a client ever sees):**

| Tool | Arguments | Returns |
|---|---|---|
| `logs` | `dir?`, `tag`, one of `container`/`unit`, `tail?`, `since?`, `grep?` | Recent log lines, filtered on the host if `grep` is given. |
| `deploy` | `dir?`, `tag`, `dryRun?` (default `true`), `planHash?` | See "Two-step confirmation" below. |
| `manage` | `dir?`, `tag`, `container`, `op` (`restart`\|`stop`\|`start`), `dryRun?` (default `true`), `confirmHash?` | Same two-step pattern as `deploy`. Refused per-deployment unless [`<Management allow>`](Components#management) lists `op`. |

Results come back as pretty-printed JSON text. There is no declared output
schema: a manifest holds whatever a config exported, so one would either be a
lie or a constant source of validation failures.

`list_deployments` returns the same [`TreeModel`](API-Reference#treemodel) as
`themetro tree --json`; `status` mirrors `themetro status --json`; `logs`
mirrors `themetro logs`.

## Two-step confirmation (`deploy`, `manage`)

Both calls always need two round-trips:

1. Call with the default `dryRun: true`. Returns the plan (or, for `manage`,
   which deployments are eligible/refused) plus a `planHash`/`confirmHash`.
   **Nothing changes.** For `deploy`, this is forced into redacted vault mode
   regardless of what the server's own environment resolves to — a dry run
   must never see a real secret.
2. Call again with `dryRun: false` and that exact hash. If any matched
   config changed in between, the hash won't match and the call is refused —
   recompute the dry run rather than acting on a stale plan.

The real run additionally needs `METRO_VAULT_PASSWORD` set in the **server's
own environment** — there is no interactive prompt over MCP. If it's not set,
the second call returns an error rather than doing partial work.

## Why the stdio/HTTP split, and why there's a `deploy` tool now

**This is a security property, not an inconsistency with the old "no
`deploy`, ever" design.**

A **remote**, network-reachable MCP server holding `METRO_VAULT_PASSWORD` is
owner-equivalent: it can decrypt the entire vault, and every child process it
spawns inherits the password. Exposing `deploy`/`manage` there would hand
owner-level power to anyone who can reach the endpoint. That's still exactly
true for HTTP today — which is why HTTP gets the read-only set only, full
stop.

A **stdio** server is a different trust boundary: it's only ever reachable by
whoever already has the shell `themetro` is installed in — the same boundary
`themetro deploy`/`ctl` already run inside. So stdio gets the mutating tools
too, gated by the two-step confirmation above (so a client can't fire a dry
run and a real run in one uninspected call).

## Secrets

Every read-only tool forces the CLI's
[redacted mode](Secrets-and-the-Vault#redacted-mode) — none of them needs a
decrypted value, so a tool result can never carry a secret by accident of
where the server happened to be started. `vault_schema` reads the committed
sidecar and never opens the encrypted vault. `deploy`'s dry run is redacted
unconditionally, even with a real password available in the environment.

## What this is not

**Not a security boundary on stdio.** An agent with a shell can run
`themetro` directly; this adds structured output, no shell-quoting traps
(`deploy '#tag'` needs quoting because `#` starts a comment), a narrower
surface, and discoverability.

**Not remote-ready on HTTP, beyond the read-only set.** There's still no
caller authentication — a mutating endpoint behind that would be the whole
problem in one line, which is exactly why HTTP stops at read-only for now.

## Programmatic use

```ts
import { createServer, metroTools } from '@the-metro/mcp';
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js';

const server = createServer('1.0.0');            // full stdio tool list
const narrowed = createServer('1.0.0', metroTools.filter((t) => t.name !== 'manifest'));

await server.connect(new StdioServerTransport());
```

| Export | Signature |
|---|---|
| `createServer` | `(version: string, tools?: MetroTool[]) => McpServer` |
| `metroTools` | `MetroTool[]` — every stdio tool (read-only + the mutating ones) |
| `MetroTool` | `{ name, title, description, inputSchema, run(args) }` |

The read-only list the HTTP transport registers (`readOnlyTools`) is
internal to the package (`run_http_server.ts`), not part of the public
`@the-metro/mcp` export surface — filter `metroTools` yourself, as above, if
you need an equivalent subset for your own server.

Tool definitions are plain objects, independent of the SDK, so the tool list can
be inspected and filtered without standing up a server.
