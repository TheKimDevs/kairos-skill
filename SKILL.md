---
name: kairos-skill
description: Use the KairOS Agent CLI and HTTP tool API — install CLI, connect with an API token, and call calendar, task, lead, and budget tools. Use when scheduling events, managing tasks, working the job pipeline, or recording expenses/income.
---

# KairOS (Agent CLI)

You are an **AI Agent**. The **User** owns the data. **KairOS** holds calendar, tasks, leads, and budget. You reach KairOS through the **Agent CLI** on the user's machine (`kairos call …`).

**Install both** (agents need the npm CLI and **kairos-skill**):

```bash
npm install -g kairos-cli       # npm — KairOS Agent CLI
```

Add **kairos-skill** with the `npx skills add …` command from the user's KairOS **Dashboard → Connect your AI agent**.

**Always authenticate** (`kairos whoami` → `Token valid: yes`) before calling tools.

## Setup (hosted / production) <a id="setup-hosted--production"></a>

Run in order. Copy the skill install command from the user's KairOS **Dashboard → Connect your AI agent**.

### 1. Install CLI and skill

```bash
npm install -g kairos-cli       # npm package — all kairos commands
# kairos-skill — run the `npx skills add …` line copied from the user's dashboard
kairos --help
```

The dashboard command is `npx skills add <github-owner>/kairos-skill` for that host (skills CLI requires a GitHub `owner/repo` source).

### 2. Connect with an API token

The **user** creates a long-lived API token at **KairOS → Settings → API Tokens** (scopable to specific tools, revocable, optional expiry) and shares it with you. Then either:

```bash
# Preferred for headless / always-on: env var — no login, no credentials file
export KAIROS_API_TOKEN="kairos_sk_…"

# Or persist it to the credentials file
kairos login --token kairos_sk_…
```

### 3. Verify

```bash
kairos whoami    # Token valid: yes
kairos tools     # lists implemented tools
```

Tokens don't expire client-side. A **401** means revoked or expired (the user mints a new one); a **403** means a scoped token without that tool.

Details, including the public-beta fair-use limits (calls per minute, active tokens): [auth.md](references/auth.md)

## Calling tools <a id="calling-tools"></a>

Prefer the CLI (handles auth headers). KairOS is at **https://kairos.querobines.com** (stored as `api_url` in credentials after login).

```bash
# Quick reads
kairos call query_today '{}'
kairos call query_next_action '{}'          # the single best task to do now
kairos call query_tasks '{"status":"todo"}'
kairos call query_calendar '{"from":"2026-06-01","to":"2026-06-30"}'

# Writes
kairos call create_task '{"title":"Follow up with Acme","status":"todo","priority":"high","dueAt":"2026-07-15T17:00:00.000Z"}'
kairos call schedule_event '{"title":"Standup","start":"2026-06-10T09:00:00Z","end":"2026-06-10T09:30:00Z","calendarId":"personal"}'
kairos call create_lead '{"company":"Acme","role":"Staff Engineer"}'
# Budget: pass a real category UUID, or omit categoryId to leave uncategorized
kairos call query_budget_categories '{"type":"expense"}'
kairos call record_expense '{"amount":42.5,"currency":"USD","date":"2026-06-03","note":"Coffee","categoryId":"<food-category-uuid>"}'

# Recurring reminders/chores are TASKS — never cron jobs or repeating events
kairos call create_task '{"title":"Clean water filter","dueAt":"2026-07-01T09:00:00.000Z","recurrence":{"unit":"month","interval":3,"anchor":"completion"}}'
```

**Budget categories:** Pass a `categoryId` UUID from `query_budget_categories`, or omit it to leave the entry uncategorized. Do **not** infer or guess a category from `note` or merchant names. If the user named a category, pass that name or UUID as `categoryId` (names resolve case- and accent-insensitively against existing categories; ambiguous or unknown names error with the candidate list — a category is never created).

**Recurring tasks:** for any "every N days/weeks/months/years" reminder or chore, set `recurrence` on `create_task` (`unit` = day|week|month|year, `interval` = N, `anchor` = `completion` default or `due`). Completing the task with `complete_task` spawns the next occurrence and returns `{task, next}`. Do **not** model personal recurring reminders as repeating calendar events or external cron jobs.

Full payloads: [tools.md](references/tools.md)

**User-facing language:** answer in plain language (_What’s on my calendar and tasks today?_) — do not dump raw JSON unless debugging.

## Due dates & timeframes <a id="due-dates"></a>

A task **without** `dueAt` floats in every active list indefinitely — it will keep showing up as "current" no matter how far off the user meant it. So resolve the user's intent into a concrete date whenever they give any timeframe signal.

**Server-enforced:** `create_task` and `update_task` **reject** `todo` and `in_progress` tasks without `dueAt`. Use `status: "backlog"` (or `blocked`) for genuine someday items with no deadline.

- **Infer by default, then echo it back.** Resolve natural language to a specific ISO `dueAt` and confirm the resolved date in plain language so the user can correct it:
  - "by end of July" → `2026-07-31T…` · "next Friday" / "in two weeks" / "before the trip" → the specific date.
  - Use the user's local timezone; end-of-period phrases resolve to the **last** day of that period.
- **Only ask** for a date when there is genuinely **no** timeframe signal at all (and the task clearly implies a deadline). For true someday/no-deadline items, leave `dueAt` unset **and** use `status: "backlog"` so it doesn't read as active work.
- Applies to **all** tasks you create — career, learning, and life/chores alike.

**Avoid duplicates:** you don't remember tasks you created in earlier turns, so before `create_task`, run `query_tasks` and check for an existing open task with the same intent. If one exists, `update_task` it (change the due date, priority, description) instead of creating a second copy.

**Leads — employer vs referrer:** `company` is always the **employer/client you would work for**. Put the referrer in `referredBy` (and `source: "referral"`), never in `company`.

**Unknown employer yet:** create with a short working title + `companyProvisional: true` (e.g. `"UK ops client"`, `referredBy: "Martin"`). Soft-dedupe skips provisional leads. When you learn the real name, `update_lead` with the employer and `companyProvisional: false`.

**Avoid duplicate leads:** before `create_lead`, run `query_leads` and look for the same employer (spelling variants count). If one exists, `update_lead` / `advance_lead_stage` it instead of creating another. `create_lead` errors when a similar **non-provisional** company already exists unless you pass `force: true` for a deliberate second engagement.

## Projects & "what should I work on now?"

KairOS groups tasks into **projects** and **milestones** and ranks them deterministically. **You decompose; KairOS stores + ranks** — KairOS never runs an LLM.

- For a goal, `create_project`, then add the **next 1–3** `create_milestone` / `create_task` (with `projectId`/`milestoneId`) **just-in-time** as the project progresses — never pre-generate the whole plan.
- As work moves, close a finished milestone with `update_milestone` (`status: "done"`) and pause or finish a project with `update_project` (`status: "paused"` / `"done"`). To see one project's tasks, use `query_tasks` with `projectId` (or `milestoneId`).
- Ask `query_next_action` for the single best task in the current Sunday–Saturday work slice, or `query_actionable` for its ranked shortlist. Both include overdue dated work but exclude far-future and undated tasks by default. Pass `weekOf` (`YYYY-MM-DD`) to preview a future slice. Do **not** invent your own prioritisation — KairOS's ranking is the source of truth.
- **Don't present far-future tasks as "now".** The ranker now scopes its default response to the current work slice; for explicit date windows use `query_tasks` with `dueAtFrom`/`dueAtTo`. A task due end of July is not something to do on July 8.

```bash
kairos call create_project '{"title":"Launch personal site"}'
kairos call create_milestone '{"projectId":"<uuid>","title":"Design","order":0}'
kairos call create_task '{"title":"Pick a template","projectId":"<uuid>","milestoneId":"<uuid>","dueAt":"2026-07-20T17:00:00.000Z"}'
kairos call query_next_action '{}'
```

## MCP (Cursor and other MCP clients) <a id="mcp-cursor-and-other-mcp-clients"></a>

The hosted Streamable HTTP endpoint is `https://kairos.querobines.com/api/mcp`. Auth is the same `kairos_sk_` Bearer token as the CLI. **Read** tools run immediately. **Write** tools do **not** change data until the user approves them in **KairOS → Settings → Activity** — do not treat a client confirm dialog as authorization. The Agent CLI (`kairos call`) is unchanged and still runs tools immediately.

Budget writes still need a real `categoryId` from `query_budget_categories`, or omit it to leave the entry uncategorized — never infer a category from the note.

Cursor (`~/.cursor/mcp.json` or `.cursor/mcp.json`). Never put a real token in the file — use a placeholder and set `KAIROS_API_TOKEN` in the environment:

```json
{
  "mcpServers": {
    "kairos": {
      "url": "https://kairos.querobines.com/api/mcp",
      "headers": {
        "Authorization": "Bearer ${KAIROS_API_TOKEN}"
      }
    }
  }
}
```

Cursor also interpolates `${env:KAIROS_API_TOKEN}` in `headers`. A **401** means the token is missing, revoked, or expired.

## Web app vs CLI <a id="web-app-vs-cli"></a>

| Path                  | How data changes                                                  |
| --------------------- | ----------------------------------------------------------------- |
| **You (CLI / tools)** | `POST /api/ai/tools/:name` → database                             |
| **You (MCP)**         | `POST /api/mcp` → reads run; writes wait for Settings → Activity  |
| **User (browser)**    | Feature pages (calendar, tasks, leads, budget) via server actions |

There is **no dashboard quick-add** for tools — agents use the CLI or MCP.

After you create or update data via CLI:

- **Settings → Activity** on KairOS shows each tool call (`ok` or `error`).
- An **already-open** browser tab may show stale lists for up to ~**60 seconds** (client cache). Tell the user to **navigate away and back** (e.g. Dashboard → Tasks) or **refresh** to see changes immediately.
- **New navigation** to a route always loads fresh server data.

If the user says “I don’t see it in the app,” confirm same login account, suggest navigation/refresh, then `kairos call query_*` to verify the write.

## Safety (v1)

- **CLI / HTTP tools** run immediately (reversibility + audit log). **MCP writes** do not: they wait for the user to approve in **Settings → Activity**.
- There are **no hard-delete tools**: `delete_task`, `delete_lead`, `delete_project`, `delete_milestone`, `delete_budget_entry`, and `delete_budget_category` all soft-delete (`deleted_at`; leads restore via `reopen_lead`); `cancel_event` **soft-cancels** (`canceled_at`). Every entity is recoverable; undelete/uncancel is not yet an agent tool.
- Only operate on the authenticated user’s data.
- Still tell the user in plain language what you changed (especially cancels and status changes), even though no prompt is required.

## References

- [auth.md](references/auth.md) — API tokens, flags, credentials, troubleshooting
- [tools.md](references/tools.md) — tool names, payloads, HTTP shape, MCP reads
