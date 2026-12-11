# RankOrg SEO Blog plugin

Run your SEO blog from Grok Build, Claude Code and other AI agents. The plugin connects
your agent to [RankOrg](https://rankorg.com): it researches the searches your website can
win, writes and schedules posts for them, and publishes them on a fast hosted blog that
Google can index.

## What you can ask

- "Show my topical map and the searches I have no post for yet."
- "Plan a post for my best open search and write it now."
- "What is scheduled for the next 7 days? Move Friday's post to Monday."
- "How did my blog do in Google over the last 3 months?"
- "Create a content map for example.com."

## What is inside

| File | What it is |
|---|---|
| `mcp.json`, `.mcp.json` | The hosted RankOrg MCP server, `https://rankorg.com/api/mcp` (one file under both names) |
| `skills/rankorg/SKILL.md` | A skill that teaches the agent how to use the tools well |
| `plugin.json` in `.cursor-plugin/`, `.grok-plugin/`, `.claude-plugin/` and `.plugin/` | The plugin manifest, the same file where Grok, Cursor and Claude Code each look for it |

## Install

**Grok Build**

```bash
grok plugin install RankOrg/rankorg-plugin --trust
```

**Any other MCP client** (Claude, ChatGPT, Cursor, Codex): add the remote server URL.

```text
https://rankorg.com/api/mcp
```

Setup for each client: [rankorg.com/docs/mcp](https://rankorg.com/docs/mcp).

## Sign in

On first use your agent sends you to RankOrg. You log in, pick the workspace and
approve. Clients without sign-in can send an API key from Settings, API keys as
`Authorization: Bearer rko_...`.

You need a RankOrg account. Tools that publish or cost money need an active plan. The
content map for any website is free, up to 3 new sites a day.

## Tools

| Read | Write |
|---|---|
| `listSites` | `updateContent` |
| `getSiteContext` | `publishContent` |
| `listContent` | `rescheduleContent` |
| `getContent` | `mergeContent` |
| `previewArticle` | `unmergeContent` |
| `getTopicalMap` | `researchKeywords` |
| `getPublishStatus` | `generateArticle` |
| `getSearchPerformance` | `addSearches` |
| `getBlogMetrics` | `planPost` |
| `getResearchStatus` | `createPost` |
| | `generateContentMap` |

What each tool does and its arguments: [rankorg.com/docs/mcp](https://rankorg.com/docs/mcp#tools).

## Security and data

- The plugin runs no code on your machine: no hooks, no scripts, no local server.
- It calls one endpoint, `https://rankorg.com/api/mcp`, over HTTPS.
- It acts as you, with your role in the workspace you approve. Disconnect it any time
  in RankOrg under AI access.
- Privacy policy: [rankorg.com/privacy-policy](https://rankorg.com/privacy-policy).

## Links

- Website: [rankorg.com](https://rankorg.com)
- MCP documentation: [rankorg.com/docs/mcp](https://rankorg.com/docs/mcp)
- Free SEO tools: [rankorg.com/tools](https://rankorg.com/tools)

## License

MIT
