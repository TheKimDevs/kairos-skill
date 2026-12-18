# KairOS AI tools (v1)

**CLI:** install `kairos-cli` from npm (`npm install -g kairos-cli`), then `kairos call …`.

**KairOS** base URL: **https://kairos.querobines.com** (stored as `api_url` in credentials after login).

Agents call tools via the CLI, or via MCP at `POST /api/mcp` (read tools only; a write over MCP fails as an unknown tool — use the CLI). The web app has no dashboard quick-add for tools. The Agent CLI is unchanged.

## Before calling tools

1. `kairos whoami` — need `Token valid: yes` (user completed login).
2. If not, follow [auth.md](./auth.md) — user must authorize on KairOS.
3. KairOS must be reachable at that base URL.

Auth: `Authorization: Bearer <access_token>` from `~/.config/kairos/credentials.json`.

## After calling tools

- Writes persist immediately in the database.
- User can verify in **Activity** (top menu; `ai_tool_call_log`).
- A write by id that is not the user's (or does not exist) fails with `<Entity> not found: <id>`, and so does a link to one (`leadId`, `projectId`, `milestoneId`, `categoryId`). Deleting something twice succeeds.
- Open browser tabs may lag ~60s — see [SKILL.md § Web app vs CLI](../SKILL.md#web-app-vs-cli).

## HTTP shape

**Success:** `{ "ok": true, "data": <tool result> }`

**Error:** `{ "ok": false, "error": "<message>" }` (400 validation / tool error, 401 unauthorized, 404 unknown tool)

List tools: `GET /api/ai/tools` → `{ "ok": true, "data": [{ "name", "description", "implemented" }] }`

## Calendar

### `query_calendar`

`POST /api/ai/tools/query_calendar`

```json
{
  "from": "2026-05-18",
  "to": "2026-05-25"
}
```

`from` and `to` are days in the user's time zone, both inclusive. Returns calendar events (ISO date strings for `start`/`end`).

### `schedule_event`

`POST /api/ai/tools/schedule_event`

```json
{
  "title": "Meeting",
  "start": "2026-05-19T14:00:00.000Z",
  "end": "2026-05-19T15:00:00.000Z",
  "allDay": false,
  "calendarId": "personal", // "personal" | "work" | "leads"
  "description": "optional",
  "recurrence": { "unit": "week", "interval": 1, "byweekday": [0, 2, 4] }
}
```

**All-day events** (birthdays, holidays) need `"allDay": true`. Send `start` as noon on the first day and `end` as noon on the day after the last day, both in the person's time zone. A one-day event on 5 Nov in Manila (UTC+8) is `"start": "2026-11-05T04:00:00.000Z"`, `"end": "2026-11-06T04:00:00.000Z"`. Do not send midnight-to-23:59 UTC with `"allDay": false`: that is a timed event, and it shows as 8:00 AM to 7:59 AM the next day in Manila.

Optional `reminders` is an array of `{ "minutesBefore": number, "channel": "push" | "email" }` (push is the delivered channel today). Optional `recurrence` for **fixed calendar series** (meetings, classes) — `unit`: `day`|`week`|`month`|`year`, `interval` (default 1), optional `byweekday` (0=Mon…6=Sun), `until`, `count`. For chores that reset when done, use task `recurrence` (Tasks below).

### `update_event`

`POST /api/ai/tools/update_event`

```json
{
  "id": "<uuid>",
  "title": "Updated title"
}
```

### `cancel_event`

Soft-cancels a user-created calendar event (sets `canceled_at` — hidden from the calendar and reminders; row kept, not hard-deleted). Runs immediately; no confirmation. Uncancel is not an agent tool yet.

`POST /api/ai/tools/cancel_event`

```json
{
  "id": "<uuid>"
}
```

## Tasks

Task objects use ISO strings for `dueAt`, `createdAt`, and `updatedAt`.

**Status values:** `backlog`, `todo`, `in_progress`, `blocked`, `done`

**Priority values:** `low`, `medium`, `high`

**Recurring tasks** are the right home for personal recurring reminders and chores (e.g. "clean the water filter every 3 months") — do **not** use repeating calendar events or cron jobs for these. A task carries an optional `recurrence`:

```json
{
  "unit": "month",
  "interval": 3,
  "anchor": "completion"
}
```

- `unit`: `day` | `week` | `month` | `year`. `interval`: every N units (default 1).
- `anchor`: `completion` (next due counts from when you finish it — default, best for chores) or `due` (next due counts from the previous due date — best for fixed schedules).
- Optional `until` (ISO date) and `count` (total occurrences) bound the series.

### `query_tasks`

`POST /api/ai/tools/query_tasks`

```json
{
  "status": "todo",
  "activeOnly": true,
  "leadId": "<uuid>",
  "projectId": "<uuid>",
  "milestoneId": "<uuid>",
  "dueAtFrom": "2026-05-01",
  "dueAtTo": "2026-05-31"
}
```

All fields optional. Soft-deleted tasks are always excluded. `activeOnly` excludes `done` (DB filter, same as projects). `projectId` / `milestoneId` return only tasks linked to that project or milestone. `dueAtFrom` / `dueAtTo` filter by due-date range (tasks without a due date are excluded): a day (`YYYY-MM-DD`) covers that whole day in the user's time zone; an ISO date-time is an exact bound. Returned tasks include their `recurrence` when set.

### `create_task`

`POST /api/ai/tools/create_task`

```json
{
  "title": "Clean water filter",
  "description": "optional",
  "status": "todo",
  "priority": "high",
  "dueAt": "2026-05-22",
  "leadId": "<uuid>",
  "projectId": "<uuid>",
  "milestoneId": "<uuid>",
  "order": 0,
  "recurrence": { "unit": "month", "interval": 3, "anchor": "completion" }
}
```

`status` defaults to `todo` when omitted. All of `leadId`, `projectId`, `milestoneId`, `order`, and `recurrence` are optional (omit for a standalone one-off task). `order` sequences the task within its milestone/project (lower runs first).

**Server-enforced due dates:** `todo` and `in_progress` tasks **require** `dueAt`; what to use instead for someday items: [SKILL.md § Due dates](../SKILL.md#due-dates).

**Set `dueAt` whenever the user gives any timeframe.** Resolve natural language to a concrete day (end-of-period → last day of the period, e.g. "end of July" → `"2026-07-31"`) and echo the resolved date back. A day (`YYYY-MM-DD`) means that day in the user's time zone and shows all day; send an ISO date-time (e.g. `2026-05-22T17:00:00.000Z`) only for a specific time. A task with no `dueAt` stays in every active list indefinitely; only leave it unset for genuine no-deadline items, and pair that with `status: "backlog"`. See [SKILL.md § Due dates & timeframes](../SKILL.md).

### `update_task`

`POST /api/ai/tools/update_task`

```json
{
  "id": "<uuid>",
  "title": "Renamed task",
  "status": "in_progress",
  "dueAt": "2026-05-22T17:00:00.000Z",
  "recurrence": { "unit": "week", "interval": 1, "anchor": "completion" }
}
```

At least one field besides `id` is required. Set `recurrence` to change it, `"recurrence": null` to clear it, or `"recurrence": { ..., "paused": true }` to stop spawning without losing the rule. **Server-enforced due dates:** the merged task must have `dueAt` when `status` is `todo` or `in_progress` — e.g. promoting `backlog` → `todo` without a due date is rejected.

### `complete_task`

`POST /api/ai/tools/complete_task`

```json
{
  "id": "<uuid>"
}
```

Marks the task `done`. For a recurring (non-paused) task it also creates the next occurrence and returns `{ "task": <completed>, "next": <new task or null> }` (`next` is `null` once `until`/`count` is exhausted).

### `schedule_task`

`POST /api/ai/tools/schedule_task`

Creates a calendar event and links it on the task (`scheduledEventId`).

```json
{
  "taskId": "<uuid>",
  "start": "2026-05-19T14:00:00.000Z",
  "end": "2026-05-19T15:00:00.000Z"
}
```

## Leads

Lead objects use ISO strings for milestone `occurredAt` and timestamps.

**Stage values:** `sourced`, `applied`, `phone_screen`, `interview`, `final_round`, `offer`, `negotiation`, `accepted`, `onboarded`, `rejected`

**Comp period:** `hourly`, `monthly`, `yearly`

### `query_leads`

`POST /api/ai/tools/query_leads`

```json
{
  "stage": "interview",
  "activeOnly": true,
  "sortBy": "ev",
  "sortDir": "desc"
}
```

All fields optional. `sortBy` may be `company`, `role`, `stage`, `probability`, `ev`, `position` (manual kanban order; default, ascending), or `updated_at`; `sortDir` is `asc` or `desc`. `update_lead` and `update_task` accept an optional numeric `position` to reorder manually (fractional, ascending).

### `create_lead`

`POST /api/ai/tools/create_lead`

```json
{
  "company": "UK ops client",
  "role": "Ops engineer",
  "source": "referral",
  "referredBy": "Martin Stellar",
  "companyProvisional": true
}
```

`company` must be the **employer/client** — not the referrer. Put who referred you in `referredBy` and set `source` to `referral`.

When the real employer is unknown, use a short working title and `"companyProvisional": true`. Soft-dedupe **ignores** provisional leads, so you can later create/update with the real name without fighting the similar-company guard.

Stage defaults to `sourced`. `source` (`referral` | `inbound` | `job_board` | `outbound`, default `outbound`) records how the lead came in — referral leads start at 20% probability, inbound (the candidate messaged you directly) at 15%, versus the flat 5% for job-board/outbound leads at the `sourced` stage. Pass an explicit `probability` to override.

If an existing **non-provisional** lead has a similar company name, the call **errors** with those ids. Prefer `update_lead` / `advance_lead_stage` on an existing id; pass `"force": true` only when intentionally creating a second engagement at the same employer.

### `update_lead`

`POST /api/ai/tools/update_lead`

```json
{
  "id": "<uuid>",
  "company": "Alba Group",
  "companyProvisional": false,
  "source": "referral",
  "referredBy": "Martin Stellar"
}
```

Partial update. Prefer this over `create_lead` when the employer already exists (fix spelling, set `source`/`referredBy`, or resolve a provisional title). `company` must remain the employer/client.

### `advance_lead_stage`

`POST /api/ai/tools/advance_lead_stage`

```json
{
  "leadId": "<uuid>",
  "toStage": "phone_screen"
}
```

### `set_lead_probability`

`POST /api/ai/tools/set_lead_probability`

```json
{
  "leadId": "<uuid>",
  "probability": 0.25
}
```

### `set_lead_comp`

`POST /api/ai/tools/set_lead_comp`

```json
{
  "leadId": "<uuid>",
  "compAmount": 180000,
  "compCurrency": "USD",
  "compPeriod": "yearly"
}
```

### `get_lead_ev`

`POST /api/ai/tools/get_lead_ev`

```json
{
  "leadId": "<uuid>"
}
```

## Budget

### `record_expense`

`POST /api/ai/tools/record_expense`

```json
{
  "amount": 42.5,
  "currency": "USD",
  "date": "2026-05-22",
  "note": "Coffee",
  "categoryId": "<food-category-uuid>"
}
```

`currency` is optional — when omitted it falls back to the user's default currency (set in **Settings → Preferences**). Pass an explicit ISO 4217 code to override for a single entry. `date` (`YYYY-MM-DD`) is optional too and defaults to today in the user's time zone.

`categoryId` takes a UUID from `query_budget_categories` or a category name the user gave; leave it out for an uncategorized entry. The category rules (never guess one, how names resolve): [SKILL.md § Calling tools](../SKILL.md#calling-tools).

Calling with the same `amount`, `date`, `note`, and `categoryId` within 5 minutes of a prior call returns the existing entry instead of creating a duplicate — safe to retry after a timeout or unclear response without double-recording an expense.

### `record_income`

`POST /api/ai/tools/record_income`

```json
{
  "amount": 5000,
  "currency": "USD",
  "date": "2026-05-01",
  "categoryId": "<salary-category-uuid>"
}
```

`currency` and `date` are optional here too (default: the user's saved currency, and today). Same rule as `record_expense`: pass a UUID from `query_budget_categories` or omit `categoryId` (uncategorized). Do not infer a category from the note or a merchant name. If the user named a category, a unique name also resolves to an existing category; ambiguous or unknown names error with candidates (never auto-created). Same 5-minute dedupe behavior as `record_expense`: an identical repeat call within 5 minutes returns the existing entry rather than inserting a duplicate.

### `query_budget`

`POST /api/ai/tools/query_budget`

```json
{
  "month": "2026-05"
}
```

### `query_budget_entries`

`POST /api/ai/tools/query_budget_entries`

```json
{
  "month": "2026-05",
  "type": "expense"
}
```

Both fields optional (omit to list every month/type). Returns entries for the current user, each with `id`, `type`, `amount`, `currency`, `date`, `categoryId`, `note`, `createdAt`:

```json
[
  {
    "id": "<uuid>",
    "type": "expense",
    "amount": 42.5,
    "currency": "USD",
    "date": "2026-05-22",
    "categoryId": null,
    "note": "Coffee",
    "createdAt": "2026-05-22T09:15:00.000Z"
  }
]
```

Use this to find an entry's `id` — e.g. to spot and remove a duplicate with `delete_budget_entry`, or to patch an entry with `update_budget_entry`.

Optional `categoryId` filter (UUID, or `null` for uncategorized only).

### `update_budget_entry`

`POST /api/ai/tools/update_budget_entry`

```json
{
  "id": "<uuid>",
  "amount": 75,
  "note": "Updated description"
}
```

All fields except `id` are optional (same shape as create: `amount`, `currency`, `date`, `categoryId`, `note`, `type`). Use `query_budget_entries` to find the `id` first.

### `categorize_budget_expenses`

`POST /api/ai/tools/categorize_budget_expenses`

```json
{
  "month": "2026-11",
  "items": [
    {
      "entryId": "<uuid>",
      "categoryId": "<expense category uuid>",
      "expectedCategoryId": null
    }
  ]
}
```

Sets **only** the category on existing expenses in `month`. `expectedCategoryId` is the entry's current category from `query_budget_entries` (`null` if uncategorized); if any entry changed since you read it, the whole batch is rejected. 1–50 items, unique `entryId`s, no other fields. Each entry must be an expense you own in that month (not a recurring template) and each category an active expense category you own. All-or-nothing: one bad item changes nothing. Leave ambiguous expenses out instead of guessing. Returns `{ month, updated, changes: [{ entryId, before, after }] }`.

### `query_budget_by_category`

`POST /api/ai/tools/query_budget_by_category`

```json
{
  "month": "2026-05"
}
```

Returns per-category totals for the month — useful for questions like "how much did I spend on Food?":

```json
[
  {
    "categoryId": "<uuid>",
    "categoryName": "Food",
    "type": "expense",
    "currency": "USD",
    "total": 320.5
  }
]
```

`month` is optional (defaults to the current month).

### `query_budget_categories`

`POST /api/ai/tools/query_budget_categories`

```json
{
  "type": "expense"
}
```

Lists categories (`id`, `name`, `type`, `color`) so you can find a `categoryId` for `record_expense`/`record_income`, or check for duplicates before creating a new one. `type` is optional (omit to list both income and expense categories). Seeds a few defaults (Salary, Freelance, Rent, Food, …) on first call if the user has none yet.

### `create_budget_category`

`POST /api/ai/tools/create_budget_category`

```json
{
  "name": "Travel",
  "type": "expense",
  "color": "#f59e0b"
}
```

`color` is optional. Call `query_budget_categories` first to avoid creating a duplicate.

### `delete_budget_entry`

`POST /api/ai/tools/delete_budget_entry`

```json
{
  "id": "<uuid>"
}
```

Soft-deletes a budget entry (recoverable). Runs immediately; no confirmation.

### `delete_budget_category`

`POST /api/ai/tools/delete_budget_category`

```json
{
  "id": "<uuid>"
}
```

Soft-deletes a category (recoverable). Existing entries keep their reference; the name can be reused.

## Projects

KairOS **stores and ranks**; **you decompose**. For a goal, create a project, then add the **next 1–3** milestones/tasks just-in-time — never the whole tree, and KairOS never calls an LLM. Projects have status `active` | `paused` | `done`; milestones have status `open` | `done` and an `order`.

### `query_projects`

`POST /api/ai/tools/query_projects`

```json
{
  "activeOnly": true
}
```

Optional. Returns projects with their `milestones` array.

### `create_project`

`POST /api/ai/tools/create_project`

```json
{
  "title": "Launch personal site",
  "description": "optional"
}
```

### `create_milestone`

`POST /api/ai/tools/create_milestone`

```json
{
  "projectId": "<uuid>",
  "title": "Design",
  "order": 0,
  "targetDate": "2026-07-01"
}
```

`order` (lower runs first) and `targetDate` are optional. Returns the updated project.

### `update_project`

`POST /api/ai/tools/update_project`

```json
{
  "id": "<uuid>",
  "title": "Launch personal site v2",
  "description": "optional",
  "status": "paused"
}
```

At least one field besides `id` is required. `status` is `active` | `paused` | `done`: `paused` drops the project out of `query_next_action` / `query_actionable` without closing it, `done` closes it, `active` resumes it. `"description": null` clears the description. Returns the updated project.

### `update_milestone`

`POST /api/ai/tools/update_milestone`

```json
{
  "id": "<uuid>",
  "title": "Design",
  "status": "done",
  "order": 1,
  "targetDate": "2026-07-15"
}
```

At least one field besides `id` is required. `status` is `open` | `done` — marking a milestone `done` moves the ranking on to the next open milestone. `order` resequences it (lower runs first). `"targetDate": null` clears the target date. Returns the updated project.

### `query_next_action`

`POST /api/ai/tools/query_next_action`

```json
{}
```

Returns the single best task in the current Sunday–Saturday work slice (including
overdue dated work), or `null` when nothing is actionable. Pass `weekOf` to plan
a future slice; past overdue work does not leak into future weeks.

```json
{
  "weekOf": "2026-08-09"
}
```

### `query_actionable`

`POST /api/ai/tools/query_actionable`

Returns the ranked current-week work slice by default. Tasks without due dates and
far-future tasks are deliberately excluded; overdue dated tasks remain visible in
the current week. `weekOf` selects a future Sunday–Saturday slice.

```json
{
  "limit": 5,
  "weekOf": "2026-08-09"
}
```

Same deterministic ranking as `query_next_action`; use it for a weekly briefing
or focus/switch picker.

### `log_time`

`POST /api/ai/tools/log_time`

```json
{
  "taskId": "<uuid>",
  "minutes": 25
}
```

Adds focus minutes to the task's running `timeLoggedMin` total. Call it **universally** — after any focus session or completed time block on a task. `minutes` must be a positive integer. Additive and low-stakes; runs immediately like all mutating tools.

### `delete_project`

`POST /api/ai/tools/delete_project`

```json
{
  "id": "<uuid>"
}
```

Soft-deletes a project (recoverable). Its milestones and task links are preserved; the project drops out of lists and the next-action ranking.

### `delete_milestone`

`POST /api/ai/tools/delete_milestone`

```json
{
  "id": "<uuid>"
}
```

Soft-deletes a milestone (recoverable); returns the updated project. Tasks linked to it keep their data.

## Deleting things

Everything is **soft-deletable** (recoverable) and runs immediately (no confirmation). Use the right verb per entity: tasks → `delete_task`; leads → `delete_lead` (restore with `reopen_lead`); calendar → `cancel_event`; projects → `delete_project`; milestones → `delete_milestone`; budget entries/categories → `delete_budget_entry` / `delete_budget_category`.

## Cross-feature

### `query_today`

`POST /api/ai/tools/query_today`

```json
{}
```

Optional `date` (`YYYY-MM-DD`) overrides today. The day runs midnight to midnight in the time zone set in KairOS Settings.

### `query_expected_value_summary`

`POST /api/ai/tools/query_expected_value_summary`

```json
{
  "activeOnly": true
}
```
