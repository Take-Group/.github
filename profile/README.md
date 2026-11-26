<p align="center"><a href="https://takegroup.pl"><img src="https://github.com/Take-Group/.github/raw/main/profile/assets/takegroup-logo.jpg" alt="Take Group logo" width="140" height="140"></a></p>

<h1 align="center">Take Group</h1>

**Take Group builds AI tools and AI agents that scale the work of a small team.** We are a bootstrapped software company from Katowice, Poland. Every system we run has its own MCP server, so our AI agents write code, answer customers and look after more than 5,000 websites.

We build two products: **[Cotlet](https://cotlet.dev)**, a cloud browser for AI agents, and **[Open Revoke](https://openrevoke.com)**, open source SaaS onboarding and offboarding.

## Cotlet: let your AI agent use apps that have no API

<a href="https://cotlet.dev"><picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/Take-Group/.github/raw/main/profile/assets/cotlet-dark.svg"><img src="https://github.com/Take-Group/.github/raw/main/profile/assets/cotlet-light.svg" alt="Cotlet logo" height="40"></picture></a>

[Cotlet](https://cotlet.dev) lets ChatGPT, Claude, Claude Code, Codex, Cursor or any other AI agent work in web apps that have no API or MCP server. You sign in to your apps once in your own Chrome that runs in the cloud 24/7, and your agent does the work there. To the agent, Cotlet works like an MCP server. Cotlet does not save your passwords.

- **Cloud Browser**: your own Chrome in the cloud, signed in to your apps. Your laptop can sleep.
- **Automations**: jobs that run on a schedule, as often as every 15 minutes, without asking the AI each time.
- **Custom API**: turn a job your AI did once into your own API endpoint.
- **For** developers who use coding agents and automation agencies that automate client apps with no API.

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1
```

[Website](https://cotlet.dev) · [How it works](https://cotlet.dev/how-it-works) · [Docs](https://cotlet.dev/docs) · [Pricing](https://cotlet.dev/pricing) · [GitHub](https://github.com/cotletdev/cotlet)

## Open Revoke: open source SaaS onboarding and offboarding

<a href="https://openrevoke.com"><picture><source media="(prefers-color-scheme: dark)" srcset="https://github.com/Take-Group/.github/raw/main/profile/assets/openrevoke-dark.svg"><img src="https://github.com/Take-Group/.github/raw/main/profile/assets/openrevoke-light.svg" alt="Open Revoke logo" height="36"></picture></a>

[Open Revoke](https://openrevoke.com) creates a new hire's SaaS accounts and removes every one of them when the person leaves, so nobody keeps access or a paid seat after they go. It also works in apps without an API or SCIM. It is open source and self-hosted: [Take-Group/openrevoke](https://github.com/Take-Group/openrevoke).

- **Three ways into every app**: the official API (Google Workspace, GitHub), SCIM 2.0 through one generic connector, and a signed-in browser session for admin panels that have neither (Slack, Claude Team, ChatGPT Business).
- **An admin approves every removal**, and each removal is checked by reading the app's account list again.
- **SaaS inventory and costs**: who has which account, which accounts nobody owns, and the monthly cost per app and per person.
- **Runs on your server**: no admin passwords stored, connector secrets encrypted with your own key, an MCP server for Claude Code, Codex and Cursor.

[Website](https://openrevoke.com) · [Source code](https://github.com/Take-Group/openrevoke) · [Self-host with Docker Compose](https://github.com/Take-Group/openrevoke#readme)

## Open source

| Repository | What it is |
| --- | --- |
| [openrevoke](https://github.com/Take-Group/openrevoke) | Self-hosted SaaS access, costs and offboarding, through API, SCIM or a browser session |
| [llmbenchmark-mcp](https://github.com/Take-Group/llmbenchmark-mcp) | MCP server that says which LLM to use for which task, from benchmark scores and API prices |

## How we work

- **AI-native**: AI agents are part of every process, not a slide in a pitch deck.
- **Bootstrapped**: no venture capital, growth from our own revenue.
- **Remote-first**, with the team based in Poland.

## Contact

- Website: [takegroup.pl](https://takegroup.pl)
- Careers: [takegroup.pl/kariera](https://takegroup.pl/kariera)
- Email: [kontakt@takegroup.pl](mailto:kontakt@takegroup.pl)
