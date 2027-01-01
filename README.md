<img src="assets/logo.png" alt="Symphony" width="72">

# Symphony for Claude, ChatGPT, Gemini, Cursor and other AI apps

[Symphony](https://symphony.wix.com) is a team of AI agents that helps you run your business, whatever the business, or start a new one. Add it to the AI app you already use and ask in your own words. Symphony reads what is going on, prepares the work, and asks you before anything goes out.

[Add to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Symphony&connectorUrl=https%3A%2F%2Fsymphony.wix.com%2Fagent%2Fmcp) · [Add to ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b2cef53d594819181004afd2e293eab) · [Add to Cursor](https://cursor.com/en-US/install-mcp?name=symphony&config=eyJ1cmwiOiJodHRwczovL3N5bXBob255LndpeC5jb20vYWdlbnQvbWNwP3JlZj1jdXJzb3IifQ%3D%3D) · [Add to VS Code](https://insiders.vscode.dev/redirect/mcp/install?name=symphony&config=%7B%22url%22%3A%22https%3A%2F%2Fsymphony.wix.com%2Fagent%2Fmcp%3Fref%3Dvscode%22%2C%22type%22%3A%22http%22%7D)

| | |
| --- | --- |
| **Server address** | `https://symphony.wix.com/agent/mcp` |
| **Type** | Remote MCP server, hosted by Wix. Nothing to install or run, and no API key. |
| **Sign-in** | In the browser, with your Symphony account. New here? You can create one on the way. |
| **Price** | Free to add. Work uses Symphony credits, and the free plan is enough to start. |

## What you can ask

| You want to | Say |
| --- | --- |
| See what waits for you | "What needs me today?" |
| Check your numbers | "How did my business do this week?" |
| See your day | "What's on my calendar tomorrow?" |
| Start a business | "I'm opening a small bakery. Research my market and plan the launch." |
| Prepare marketing | "Draft an email to customers who haven't come back in three months." |
| Hand over a routine | "Every Monday morning, send me a report on last week." |

## Add it to your app

| App | How |
| --- | --- |
| **Claude** | [Add to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Symphony&connectorUrl=https%3A%2F%2Fsymphony.wix.com%2Fagent%2Fmcp), or Settings → Connectors → Add custom connector, and paste the server address. |
| **ChatGPT** | Open [Symphony in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b2cef53d594819181004afd2e293eab) and add it. |
| **Claude Code** | `/plugin marketplace add wix/symphony-mcp`, then `/plugin install symphony@symphony-mcp` |
| **Gemini CLI** | `gemini extensions install https://github.com/wix/symphony-mcp` |
| **Antigravity** | `agy plugin install https://github.com/wix/symphony-mcp` |
| **Cursor** | [Add to Cursor](https://cursor.com/en-US/install-mcp?name=symphony&config=eyJ1cmwiOiJodHRwczovL3N5bXBob255LndpeC5jb20vYWdlbnQvbWNwP3JlZj1jdXJzb3IifQ%3D%3D) |
| **VS Code** | [Add to VS Code](https://insiders.vscode.dev/redirect/mcp/install?name=symphony&config=%7B%22url%22%3A%22https%3A%2F%2Fsymphony.wix.com%2Fagent%2Fmcp%3Fref%3Dvscode%22%2C%22type%22%3A%22http%22%7D) |
| **Kiro** | [Add to Kiro](https://kiro.dev/launch/mcp/add?name=symphony&config=%7B%22url%22%3A%22https%3A%2F%2Fsymphony.wix.com%2Fagent%2Fmcp%3Fref%3Dkiro%22%7D) |
| **Codex** | Add the lines below to `~/.codex/config.toml`, then run `codex mcp login symphony`. |
| **GitHub Copilot CLI** | `copilot mcp add --transport http symphony "https://symphony.wix.com/agent/mcp?ref=copilot-cli"` |
| **Goose** | `goose configure` → Add Extension → Remote Extension (Streamable HTTP), and paste `https://symphony.wix.com/agent/mcp?ref=goose`. |
| **Zed** | Settings → AI → MCP Servers → Add Server → Add Remote Server, and paste `https://symphony.wix.com/agent/mcp?ref=zed`. |
| **Warp** | Settings → Agents → MCP servers → Add, and paste `{ "symphony": { "url": "https://symphony.wix.com/agent/mcp?ref=warp" } }`. |
| **Cline** and other agents | Follow [llms-install.md](llms-install.md). |

Codex:

```toml
[mcp_servers.symphony]
url = "https://symphony.wix.com/agent/mcp?ref=codex"
```

## Skills

The Claude Code, Cursor and Gemini CLI plugins also bring three short guides that your app follows when you ask for them:

- **getting-started**: your first three things to do
- **morning-check**: what waits for you, your day and your numbers, in a few lines
- **start-a-business**: research, offer, prices and a launch plan

## You stay in control

- Anything that reaches customers, goes live, deletes or refunds waits for your approval.
- Symphony does not send or transfer your money from an AI app.
- You can disconnect an app at any time in Symphony's settings.

## Help

- **Sign-in fails or the tools are gone:** remove Symphony from your app, add it again and sign in with the account you use in Symphony.
- **You reached a credit limit:** Symphony says when your credits come back. Plans and prices are at [symphony.wix.com/s/pricing](https://symphony.wix.com/s/pricing?from=github).
- **Anything else:** [Wix Customer Care](https://support.wix.com/en/article/contacting-wix-customer-care-for-support).

[Privacy policy](https://www.wix.com/about/privacy) · [Terms of use](https://www.wix.com/about/terms-of-use)

The files in this repository are under the [MIT License](LICENSE). Symphony itself is covered by the Wix Terms of Use.
