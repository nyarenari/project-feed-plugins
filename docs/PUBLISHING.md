# Publishing

Each client has a separate public listing and review process. A merged manifest does not publish the plugin automatically.

## Cursor

Submit `https://github.com/nyarenari/project-feed-plugins` through the Cursor Marketplace publisher form. The repository root contains the Cursor marketplace and plugin manifests.

## Codex and ChatGPT

The repository marketplace supports local and team installation. For the shared ChatGPT and Codex Plugins Directory, prepare a separate public ZIP with listing metadata, review cases, and a working demo recording URL. Provide the dedicated review account only through the portal's secure reviewer-access fields.

Upload the completed ZIP through the OpenAI Platform plugin dashboard, connect the hosted MCP server with OAuth, and complete the saved-version tests, scans, and publisher requirements. Keep private `.app.json` bindings out of the public upload. Submission for review and publication after approval are separate steps.

## Claude Code

The repository can be installed directly as a Claude Code marketplace. An organization owner submits its GitHub source through the [Claude directory portal](https://claude.ai/directory/manage). Submit the hosted MCP connector and plugin bundle separately. Run `claude plugin validate --strict --profile directory .` before submitting the bundle.

## Antigravity

Submit through the [Antigravity plugin form](https://forms.gle/2EX5RFYPoJe1UgxR9). Google handles Marketplace and MCP Store listings there, not in its forum. The form has no repository field, so put the repository URL in the plugin description. It also asks the company to accept a set of plugin commitments, so get the owner's approval first.

Run `agy plugin validate .` before submitting. It should report no errors. Warnings about `.mcp.json`, `mcp.json`, and the root `plugin.json` are expected because those files belong to other clients.

- `.antigravity-plugin/plugin.json` takes precedence over the root `plugin.json`, and `.antigravity-plugin/README.md` is the listing page.
- Server names in `mcp_config.json` can use only letters, digits, `_`, and `-`. Antigravity adds the plugin and server names to every tool name, so keep the server name short.
- `assets/logo-padded.svg` is `assets/logo.svg` with the 10% transparent margin the listing asks for. Update both together.
- Sign-in uses `https://antigravity.google/oauth-callback` on local installs and `https://antigravity.google.com/oauth/callback` for Remote Agents.

## Gemini CLI

Add the `gemini-cli-extension` topic to the public GitHub repository. Gemini CLI discovers gallery entries from public tagged repositories with `gemini-extension.json` at the repository root.

## Hermes Agent

The Hermes plugin catalog lists `plugin-catalog/project-feed.yaml` in `NousResearch/hermes-agent`, pinned to a full commit SHA. Run `hermes plugins validate . --install-deps` at the commit you pin. Each release needs a new catalog PR that bumps `sha` and `version`, and a maintainer reviews the commit range before it reaches Hermes users.

## skills.sh

skills.sh lists this repository's skills from `npx skills add nyarenari/project-feed-plugins` install telemetry. There is nothing to submit.

## Release checklist

1. Run `./scripts/validate.sh`.
2. Test the package locally in each installed client.
3. Confirm the hosted MCP endpoint and authentication flow from that client.
4. Bump every client manifest to the same version.
5. Tag the repository only after the client packages agree.
6. Submit or refresh each public listing separately.
