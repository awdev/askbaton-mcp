# AskBaton MCP server

AskBaton is the project manager of a small team. Requests from chat, email or a form become
tasks with one owner and a date; the PM reminds people before deadlines and tells the lead
when work is stuck — once, not every hour.

This server lets **your own AI agent** (Claude, Cursor, any MCP client) work in AskBaton for
you, with your rights and no more: see what is waiting on you, read a task, take your step,
ask for more time, say something is in the way, leave a comment. Everything it does is marked
with its name, for the team to read.

## Connect

Server URL: `https://askbaton.com/api/mcp` — sign-in is OAuth in the browser, no key to copy.

**Claude Code**

```bash
claude mcp add --transport http askbaton https://askbaton.com/api/mcp
```

**Cursor** — `~/.cursor/mcp.json`

```json
{ "mcpServers": { "askbaton": { "url": "https://askbaton.com/api/mcp" } } }
```

**Claude (web / desktop)** — Settings → Connectors → Add custom connector → paste the URL.

You need an AskBaton account: https://askbaton.com (free for up to 3 people).

## Main tools

| tool | what it does |
|---|---|
| `my_work` | what is waiting on you now |
| `whats_new` | what the PM wrote to you since your last look |
| `read_work` | a request, task or process in full |
| `list_open_work`, `list_people` | the team's open work and people |
| `take_step` | start your step, send it for a check, finish it |
| `need_more_time`, `say_stuck` | move your date, or flag a blocker to the lead |
| `add_comment` | say something on a piece of work |
| `create_request`, `make_task`, `give_task` | file a request, create a task, hand it to someone |
| `decide_request`, `decide_step` | the lead's decisions: take a request, accept a result |
| `search` | find work by words |

About 80 tools in all; your agent can do on AskBaton what you can do on its pages.

## Privacy

Hosted in the EU. The agent acts only with its person's rights; keys are revoked on the
"My agent" page. Privacy policy: https://askbaton.com/privacy
