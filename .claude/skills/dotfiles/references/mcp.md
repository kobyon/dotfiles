# System-level MCP servers for Claude Code

This is how we install MCP servers that Claude Code should use on this computer, in every project. "System level" means Claude Code's **user scope** (`--scope user`), stored in `~/.config/claude/.claude.json` on this machine (Claude Code uses `CLAUDE_CONFIG_DIR=~/.config/claude`; the default is `~/.claude.json`). It is not a project's `.mcp.json`.

## The convention

1. **Run the server in Docker** with its official image, using the stdio transport. Then there's nothing to install or update on the host except `docker pull`.
2. **Keep secrets in an env file**, never in `~/.claude.json` and never in this repo:
   - Path: `~/.config/mcp-<server>/env`, e.g. `~/.config/mcp-grafana/env`.
   - Folder `0700`, file `0600`, owned by the user.
   - Plain `KEY=value` lines, no quotes and no `export` (the `docker --env-file` format).
3. **Register it at user scope** and point Docker at the env file. The entry in `~/.claude.json` holds only the command and the file path:

   ```sh
   claude mcp add --scope user <server> -- \
     docker run -i --rm --env-file "$HOME/.config/mcp-<server>/env" <image> <args>
   ```

   Write the path out in full: `claude mcp add` stores the argument as given, and Docker doesn't expand `~`.
4. **Enter secrets without them landing in chat or shell history.** When Claude sets this up, it asks for the token in a private input box (T3 `request_secret`, file delivery) and writes the env file from that. When doing it by hand, use an editor, not `echo TOKEN=… >`.
5. **Restart Claude Code**, then check with `claude mcp list` (or `/mcp`).

To change the URL or rotate a token, edit the env file and restart Claude Code. You don't need to re-register the server. To remove a server: `claude mcp remove --scope user <server>` and delete `~/.config/mcp-<server>/`.

## Not in the repo, on purpose

The env files hold tokens and per-machine URLs, so `~/.config/mcp-*` is **not** linked or tracked. `~/.claude.json` isn't tracked either: it's Claude Code state. This page is the record of what to set up on a new machine.

## Installed servers

| Server | Image | Env file | Variables | Notes |
|---|---|---|---|---|
| `grafana` | `grafana/mcp-grafana` (args `-t stdio`) | `~/.config/mcp-grafana/env` | `GRAFANA_URL`, `GRAFANA_SERVICE_ACCOUNT_TOKEN` | Token comes from a Grafana service account. Use the Viewer role for read-only access; give it Editor only if Claude should change dashboards. |

Grafana registration:

```sh
claude mcp add --scope user grafana -- \
  docker run -i --rm --env-file "$HOME/.config/mcp-grafana/env" grafana/mcp-grafana -t stdio
```

| `linear` | `node:24-alpine` running `mcp-remote` (pinned version) | `~/.config/mcp-linear/env` | `LINEAR_API_KEY` | Linear has no official image; its MCP server is hosted at `https://mcp.linear.app/mcp`. The container is a stdio bridge to it. Key: Linear → Settings → Security & access → Personal API keys. |

Linear registration:

```sh
claude mcp add --scope user linear -- \
  docker run -i --rm --env-file "$HOME/.config/mcp-linear/env" \
  -v mcp-linear-npm:/root/.npm node:24-alpine \
  sh -c 'exec npx -y mcp-remote@0.16.6 https://mcp.linear.app/mcp --header "Authorization: Bearer $LINEAR_API_KEY"'
```

- The `sh -c` wrapper is there so `$LINEAR_API_KEY` is expanded **inside** the container, from the env file. Keep it as `$VAR`, not `${VAR}`: Claude Code expands `${VAR}` itself, on the host, where the key isn't set.
- The `mcp-linear-npm` volume caches the npm download so the server starts fast. To upgrade `mcp-remote`, change the version in the registration (remove and re-add). Pick a version that is at least a week or two old.
- With an empty or wrong key, `mcp-remote` falls back to a browser sign-in that can't finish inside the container, so the server shows "connection timed out". Fix the key and restart Claude Code.
- The claude.ai Linear connector (`mcp__claude_ai_Linear__*`) may be connected at the same time. Both work; the local one shows up as `mcp__linear__*`.

When you add a server, add a row to the table.

## Policy

Tokens are confidential under the Upheads data-protection policy. Keep them in the env file only. Before connecting Claude to a system that holds customer data, check with the AI team.
