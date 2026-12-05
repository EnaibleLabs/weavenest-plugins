# Weavenest for Claude

![Weavenest: your best thinking is scattered across chats, docs and tabs. Weavenest is the one place it returns to.](assets/weavenest-banner-1280x640.png)

Weavenest is where a builder's project record lives: the specs, decisions and
plans that outlast any single conversation. Projects hold folders, folders hold
markdown pages, and the record stays canonical whichever tool you build with.
This plugin connects Claude to it, so Claude can search what you decided, read
the page it needs, and write the next decision back.

The plugin has three parts:

- the `weavenest` MCP server, a remote connector at
  `https://app.weavenest.ai/v1/mcp/protocol`
- a skill that teaches Claude how to find things, write pages well and stay safe
  in your record
- three commands: `/weavenest:capture`, `/weavenest:find` and
  `/weavenest:changelog`

You need a Weavenest account. Start at <https://weavenest.ai>.

## Install

### Claude Code, as a plugin

```
/plugin marketplace add EnaibleLabs/weavenest-plugins
/plugin install weavenest@weavenest
```

Then run `/mcp`, choose `weavenest` and select Authenticate. A browser window
opens: sign in to Weavenest, review what Claude is asking for, and approve.

### Claude Code, the connector alone

```
claude mcp add --transport http weavenest https://app.weavenest.ai/v1/mcp/protocol
```

Then run `/mcp`, choose `weavenest` and select Authenticate. You get the tools
without the skill and commands.

### Claude Desktop and claude.ai

1. Open Settings, then Connectors.
2. Choose Add custom connector.
3. Enter `https://app.weavenest.ai/v1/mcp/protocol` and select Connect.
4. Sign in to Weavenest and approve the request.

Custom connectors need a paid Claude plan. The plugin and its skill are for
Claude Code; Desktop and claude.ai use the connector alone.

Nothing in this repository holds a key or a secret. Sign-in is OAuth in your
browser, on first use.

## Commands

| Command | What it does |
| --- | --- |
| `/weavenest:capture [project] [topic]` | Saves a summary of the current work, or a decision, as a page. Shows the draft and asks before writing. |
| `/weavenest:find <query>` | Searches your projects and lists the best matching pages. Read only. |
| `/weavenest:changelog [project]` | Adds today's changes to the project's changelog page. Shows the entry and asks before writing. |

## What Claude can access

When you connect, Weavenest asks you to approve a set of scopes. Claude gets
only what you approve.

| Scope | What it allows |
| --- | --- |
| `read` | List and read your projects, folders and pages. Search them by text and by meaning. Follow links between pages. |
| `write` | Create, update and delete projects, folders and pages. Deletes need an explicit confirmation from Claude, and the skill makes Claude ask you first. |
| `ai` or one of `ai.refine`, `ai.extract`, `ai.combine`, `ai.verify`, `ai.suggest_schema`, `ai.merge` | Run Weavenest's own AI actions. These count against your daily Weavenest AI allowance, and the text you run through one goes to the model provider Weavenest uses, as the privacy policy describes. |

What stays out of reach:

- Folders and pages you have set to Locked are invisible to Claude. Read-Only
  folders and pages can be read and never changed. Claude cannot unlock
  anything; only you can, in the app.
- Your account settings, billing, password, API keys, and the tokens for your
  git and cloud storage connections.
- Other builders' projects.

Removing the connector in Claude ends Claude's use of it. To have Weavenest
revoke a grant on its side as well, write to support@weavenest.ai. What Claude
reads from your projects becomes part of your conversation with Claude, so it is
handled under Anthropic's terms as well as Weavenest's.

## Privacy, terms and support

- Privacy policy: <https://app.weavenest.ai/privacy>
- Terms of service: <https://app.weavenest.ai/terms>
- Support: support@weavenest.ai
- Source for this plugin: <https://github.com/EnaibleLabs/weavenest-plugins>

Weavenest is built by Enaible Labs Pty Ltd (ABN 19 701 572 894), West End,
Queensland, Australia.

## Licence

The plugin files are MIT licensed, see [LICENSE](LICENSE). The licence does
not cover the Weavenest service, and it grants no rights to the Weavenest name,
logo or other trademarks.
