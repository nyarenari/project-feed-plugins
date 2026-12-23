# Project Feed for Antigravity

[Project Feed](https://projectfeed.app) keeps a project's updates, tasks, docs, and file reviews in one feed. This plugin connects Antigravity to your workspace so the agent can work from your real tasks and keep them current.

## Before you start

- You need a Project Feed account. Free workspaces get read-only access. Creating and updating work needs a Pro workspace.
- There is no API key to copy. You sign in with your browser.

## Connect

1. Add the plugin, then choose **Sign in** on its page under **Plugins > Installed**. In the CLI, run `/plugin`, expand `project-feed`, and choose **Sign in**.
2. On the Project Feed page that opens, choose the workspace Antigravity can use.
3. Choose read-only access, or access to read and manage.

## What's included

The plugin adds the hosted Project Feed MCP server and four skills:

| Skill | Use it to |
| --- | --- |
| `/task-workflow` | Work from a task and keep its status, checklist, and comments current |
| `/plan-project` | Turn a brief into tasks with scope, checklists, and verification steps |
| `/project-status` | Summarize progress, blockers, and decisions for a standup or report |
| `/work-triage` | Find stale or duplicate tasks and get an ordered queue |

The server also covers posts, comments, docs, files, chat, and client portals.

## Try it

- "Pick up PRO-123 and keep the task current while you work."
- "Turn this feature brief into a task plan in Project Feed."
- "Give me a status update for the mobile app project."

## Permissions and data

The agent sees only what your account can open in the workspace you chose. Tools that delete or overwrite work are marked as destructive, so Antigravity can ask before running them.

The plugin has no hooks, background processes, or analytics. Tool requests go to `https://projectfeed.app/api/mcp`. To disconnect, open **Settings > Tools & tokens > Connected apps** in Project Feed.

## Help

- [Setup and tool reference](https://projectfeed.app/docs/agents/mcp)
- [Privacy policy](https://projectfeed.app/privacy) and [terms](https://projectfeed.app/terms)
- Support: `support@projectfeed.app`
