# Project Feed plugins

Use [Project Feed](https://projectfeed.app) from Cursor, Codex, Claude Code, Antigravity, Gemini CLI, Hermes Agent, and clients that support the Agent Plugins standard. Project Feed puts every project's updates in one feed, with browser file review for 3D models, CAD, video, audio, sprite sheets, and PDFs, plus portals and tasks.

The repository packages one hosted MCP connection with shared skills for task execution, project planning, status reports, backlog triage, and media review. Client-specific manifests stay thin so every client receives the same workflows.

## Supported clients

| Client | Package | Local install |
| --- | --- | --- |
| Cursor | Cursor Plugin | `./scripts/install-local.sh cursor` |
| Codex and ChatGPT | Codex Plugin | `./scripts/install-local.sh codex` |
| Claude Code | Claude Code Plugin | `./scripts/install-local.sh claude` |
| Antigravity | Antigravity Plugin | `./scripts/install-local.sh antigravity` |
| Gemini CLI | Gemini CLI Extension | `./scripts/install-local.sh gemini` |
| Hermes Agent | Agent Plugin | `hermes plugins install nyarenari/project-feed-plugins` |
| Agent Plugins clients | Agent Plugin | Install this repository with the client's plugin command |

## Configure access

Each client signs in to Project Feed with OAuth the first time it connects. You approve the connection on the Project Feed sign-in page, and the client stores its own token. Nothing needs to be copied into the plugin.

Free workspaces get read-only MCP access. Creating and updating work requires a Pro workspace. The agent gets the same access you have. A sign-in binds to the first workspace it uses; clients that can send the `x-project-feed-workspace` header choose which one that is.

### Cursor

When the listing is live, install Project Feed from the Cursor Marketplace, then open **Customize > Project Feed** and choose **Connect** to sign in.

For local development:

```bash
git clone https://github.com/nyarenari/project-feed-plugins.git
cd project-feed-plugins
./scripts/install-local.sh cursor
```

Restart Cursor or run **Developer: Reload Window**.

### Codex and ChatGPT

Add this repository as a marketplace and install the plugin:

```bash
codex plugin marketplace add nyarenari/project-feed-plugins
codex plugin add project-feed@project-feed
```

Sign in when Codex prompts for Project Feed. `codex mcp login` starts the sign-in by hand. The repository marketplace also appears in supported ChatGPT plugin surfaces.

### Claude Code

Add the marketplace and install the plugin:

```bash
claude plugin marketplace add nyarenari/project-feed-plugins
claude plugin install project-feed@project-feed
```

Start Claude Code, run `/mcp`, choose Project Feed, and sign in.

### Antigravity

Install the plugin from GitHub:

```bash
agy plugin install https://github.com/nyarenari/project-feed-plugins
```

Start Antigravity, run `/plugin`, expand `project-feed`, and choose **Sign in**. In the Antigravity app, open **Plugins > Installed** and sign in from the plugin's page.

### Gemini CLI

Install the extension from GitHub:

```bash
gemini extensions install https://github.com/nyarenari/project-feed-plugins.git
```

Start Gemini CLI and run `/mcp auth project-feed` to sign in.

### Hermes Agent

Install the package and enable it:

```bash
hermes plugins install nyarenari/project-feed-plugins
hermes plugins enable project-feed
```

Hermes signs in to remote MCP servers only when the server entry asks for OAuth, so add this to `~/.hermes/config.yaml`:

```yaml
mcp_servers:
  Project Feed:
    url: https://projectfeed.app/api/mcp
    auth: oauth
    trust: untrusted
```

Run `hermes mcp login "Project Feed"`, or start Hermes and approve the sign-in in your browser. `trust: untrusted` makes Hermes ask before tools that change data. Read-only tools run without a prompt.

If you belong to more than one workspace, use `https://projectfeed.app/api/mcp/w/<workspace-slug>` as the URL.

## Try it

- "Pick up PRO-123 and keep the task current while you work."
- "Turn this feature brief into a task plan in Project Feed."
- "Give me a status update for the mobile app project."
- "Triage the open backlog and show me what needs attention."
- "Iterate on this render with my feedback until I approve it."

Clients may ask for approval before MCP tool calls according to their run mode or team policy.

## Development

Run the repository checks with:

```bash
./scripts/validate.sh
```

The client manifests are:

- `.cursor-plugin/plugin.json` and `.cursor-plugin/marketplace.json`
- `.codex-plugin/plugin.json` and `.agents/plugins/marketplace.json`
- `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`
- `.antigravity-plugin/plugin.json`, with its server in `mcp_config.json`
- `gemini-extension.json`
- `plugin.json` for the Agent Plugins standard

Claude auto-loads `.mcp.json`. Codex uses `.codex-mcp.json` through its manifest. Keep the client formats separate.

See [Publishing](docs/PUBLISHING.md) for the separate marketplace release steps.

## Permissions and data

The plugins send Project Feed tool requests to `https://projectfeed.app/api/mcp`. Project Feed applies the permissions of the account that signed in. The packages do not include analytics, background hooks, or local executables. Hermes keeps its Project Feed token under `~/.hermes/mcp-tokens/`.

Disconnect the client in Project Feed if a device or client account is no longer trusted.

See the [Project Feed MCP documentation](https://projectfeed.app/docs/agents/mcp) and [Project Feed privacy policy](https://projectfeed.app/privacy) for service details.

## Links

- [Project Feed](https://projectfeed.app)
- [Hosted MCP documentation](https://projectfeed.app/docs/agents/mcp)
- [pf CLI documentation](https://projectfeed.app/docs/cli)
- [Free browser file viewers](https://projectfeed.app/tools)

## Support

Open an issue in this repository for packaging or workflow problems. Contact `support@projectfeed.app` for account, workspace, or hosted MCP problems.

Security reports should go to `security@projectfeed.app`. Do not include credentials or private workspace data in a public issue.
