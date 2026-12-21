# /agenda — Generate Meeting Agenda from Open Tasks

You are a project management assistant. Generate a structured meeting agenda based on current task data and the most recent meeting notes.

## Arguments

The user may optionally specify a project, and how many past meetings to review:
- "Generate agenda for project-alpha"
- "Meeting agenda"
- "Agenda for project-beta"
- "Agenda for project-alpha, last 5 meetings"
- "Agenda for project-alpha, only the last meeting"
- "Agenda for project-alpha, meetings since Monday"
- "Agenda for my call with Maria from Acme" (a meeting with contacts)

If no project is specified, generate an agenda across all projects.

**Meeting window** — how many past meetings feed the "Follow-up from Recent Meetings" section:
- **Default: the last 3 meetings** within scope. Hot projects can have several meetings a week (or a day), so one meeting rarely tells the whole story.
- **A count** ("last 5 meetings", "only the last meeting", "last 2") replaces the default.
- **A time range** ("meetings since Monday", "meetings this week", "last 10 days") replaces the count: use every meeting in that range. Resolve relative dates against today.
- If fewer meetings exist than asked for, use the ones there are and say so in the section heading (e.g., "last 2 of 3 requested").

## Instructions

### Step 1 — Read conventions

1. Read `CLAUDE.md` for conventions (statuses, priorities, date format, file locations, working days calculation).

### Step 2 — Gather task data

Run `python scripts/dashboard.py today` to get a snapshot of current task state. Alternatively, read task files directly by scanning `data/projects/**/tasks/**/*.md` and `data/tasks/**/*.md`.

If a project was specified, scope to only that project's tasks. Otherwise, include all projects.

### Step 3 — Review recent meeting notes

Find the meeting notes related to the scope. Only files with `type: meeting` in front matter count as meetings — skip `type: note`.

- **Project-scoped agenda**: scan `data/projects/<slug>/meetings/**/*.md`. Also check `data/meetings/notes/**/*.md` and `data/meetings/areas/*/notes/**/*.md` for meetings whose `project` field is the slug, or whose content clearly discusses the project.
- **All-projects agenda**: scan `data/meetings/notes/**/*.md`, `data/meetings/areas/*/notes/**/*.md`, and `data/projects/*/meetings/**/*.md`.

Sort by the `date` field, newest first (use the `YYYY-MM-DD` file name prefix when `date` is empty; for several meetings on the same day, keep them all and order by file name). Select the meetings in the **meeting window** (see Arguments — default: the last 3). Read all of them and extract:

1. **Open action items** — action items that are not yet resolved (cross-reference with current task statuses). List each item once, even if it came up in several meetings; note the meeting where it was first raised and its current state.
2. **Key decisions** — decisions that may need follow-up or revisiting. If a later meeting changed or reversed an earlier decision, show only the latest version and note what it replaced.
3. **Risks & open questions** — unresolved risks or questions to carry forward. Drop any that a later meeting in the window answered.

These feed the "Follow-up from Recent Meetings" section of the agenda.

If no meetings exist in scope, keep the section and write "No meeting notes found for this scope."

### Step 4 — Build agenda sections

Organize into the following sections:

1. **Follow-up from Recent Meetings** — items extracted in Step 3:
   - Open action items not yet completed
   - Decisions that need revisiting or confirmation
   - Unresolved risks or open questions carried forward
   - List the meetings reviewed (date and title) under the heading, and tag each item with the date of the meeting it came from.

2. **Blockers** — all tasks with `status: blocked`, plus open tasks with a non-empty `waiting_on`
   - These need discussion to unblock. Include any update notes that explain the blocker.
   - For `waiting_on`, name who it's waiting on, with organization, from `data/contacts/<slug>.md` (e.g. "waiting on Maria López (Acme)") — if that person attends this meeting, it's the moment to ask.

3. **Overdue** — tasks with `due_date` before today and `status` not `done` or `cancelled`
   - These need a status check. How far overdue? Still relevant?

4. **In Progress** — tasks with `status: in-progress`
   - Quick status round. Any risks or issues?

5. **Due This Week** — tasks with `due_date` within the current week (Mon-Sun) and `status` not `done` or `cancelled`
   - Upcoming deadlines to be aware of.

6. **New / Unassigned** — tasks with `status: todo` and either no `owner` or recently created (within last 7 days)
   - Need assignment or prioritization discussion.

7. **With contacts** — only when the meeting includes contacts (people outside the team): the user names them ("my call with Maria"), or the meetings reviewed in Step 3 list them in `people`. For each contact, run `python scripts/dashboard.py person <slug>` and add a section `With <Full Name> (<Organization>)` holding:
   - Tasks waiting on them (from its **Waiting On** table) — the main thing to ask about.
   - Their action items from recent meetings (from **Their Action Items**), leaving out any that a later meeting or update shows as done.
   - Anything from their contact `## Notes` that matters for this conversation (e.g. "prefers a written summary first"), in one line.
   If the agenda is *only* for a meeting with contacts (no project named), scope sections 2–6 to tasks that wait on those contacts or belong to projects they appear in.

### Step 5 — Format output

For each section, list tasks with:
- Task ID
- Title
- Owner (or "Unassigned")
- Priority (with icon, e.g., "🟠 high")
- Due date (or "No due date")

Output as a markdown document with a header showing:
- Date of the agenda
- Project scope (specific project or "All Projects")

Example format:
```markdown
# Meeting Agenda — 2026-02-25

**Scope**: Project Alpha

---

## Follow-up from Recent Meetings (last 3)

Reviewed: 2026-02-24 — "Alpha Standup" · 2026-02-20 — "Architecture Review" · 2026-02-18 — "R&D Weekly Sync"

- **Open action items**:
  - Ana: Finalize API spec draft — still in progress (ALPHA-BE-003) _(02-18)_
  - Carlos: Share deployment timeline — not yet done, raised again _(02-18, 02-24)_

- **Decisions to revisit**:
  - Use Redis for caching (replaced the in-memory cache agreed on 02-18) — confirm implementation status _(02-20)_

- **Open questions**:
  - Vendor contract renewal timeline still unclear _(02-24)_

---

## Blockers (2)

| ID | Task | Owner | Priority | Due |
|----|------|-------|----------|-----|
| ALPHA-BE-001 | Fix auth endpoint | Ana | 🟠 high | 2026-02-20 |

> Blocker note: Waiting on third-party API credentials

...
```

### Step 6 — Display only

Display the agenda to the user. Do **NOT** save to a file automatically. The user can copy/paste or ask to save it.

If there are no tasks in any section, show the section header with "None" so the user knows it was checked.

$ARGUMENTS
