# plainpm — Conventions & Configuration

## Data Directory

All user data (projects, team, contacts, meetings, reports) lives in the `data/` subdirectory. This separation keeps framework files (scripts, templates, prompts, agent configs) apart from personal data, so the framework repo can be shared on GitHub without exposing private information.

**Setup options:**
- **Gitignore** (default) — `data/` is listed in `.gitignore`, so it won't be pushed to the shared repo. Use a separate backup method for your data.
- **Private repo** — Clone a private repo into `data/` manually: `git clone <your-private-repo-url> data`. Since `data/` is gitignored, the URL is never exposed in the public repo. Do **not** use `git submodule` — that would leak the private repo URL in `.gitmodules`.

If `data/` doesn't exist when a command runs, the agent will offer to create the directory structure for you.

## Solo vs. Team Use

plainpm works for both **individual users** and **team managers**.

- **Solo mode**: only one `data/team/*.md` file exists (yours). When you say "me", "my task", or "assign to me", the agent assigns ownership to your `first_name`. The `/my-team` dashboard shows your personal workload. Meeting attendees who aren't you are external — no task files are created for them.
- **Team mode**: multiple `data/team/*.md` files exist. Owner matching works by `first_name` across the roster. `/my-team` shows everyone's workload.

The agent detects the mode automatically by counting files in `data/team/`. No configuration needed.

## Team Roster

Team members are defined in `data/team/*.md` files (template: `templates/team-member.md`). Each has `full_name`, `first_name`, and `role` in YAML front matter. Use first names for natural language matching. **Include yourself** — create a file for the main user with `self: true` in the front matter.

Below the front matter, a `## Notes` section holds freeform comments about the person — working style, preferences, context, or anything useful to remember.

**Self-references**: phrases like "me", "my", "myself", "I" in owner context should resolve to the current user. In solo mode, that's the only team member. In team mode, the agent looks for the team member with `self: true` in their front matter. If no member has `self: true`, ask the user to clarify.

**External people** (clients, vendors, stakeholders not in `data/team/`) are NOT tracked as task owners. Their action items appear in meeting notes only — never create task files for them. You can still record them as **contacts** (see below).

## Contacts

Contacts are the people you work with who aren't on your team: clients, vendors, partners, stakeholders, colleagues from other teams. plainpm remembers who they are and what you're waiting on from them, but never tracks their work.

Each contact is a file `data/contacts/<slug>.md` (template: `templates/contact.md`):

```yaml
type: contact
full_name: Maria López
first_name: Maria
organization: Acme Corp
role: CTO
relationship: client
email:
aliases: [Mari]
tags: []
links: []
created: 2026-12-21
```

- **The slug is the file name** (lowercase-kebab-case of the full name, e.g. `maria-lopez`). Tasks and notes refer to contacts by slug, never by first name, so a contact can share a first name with a team member without ambiguity. If two contacts would get the same slug, add the organization (`maria-lopez-acme`).
- `relationship`: freeform; suggested values `client`, `vendor`, `partner`, `stakeholder`, `colleague`, `other`.
- `aliases`: other names the person goes by (nicknames, spellings in transcripts) — used to recognize them in meetings.
- Below the front matter, `## Notes` holds whatever is useful to remember: background, preferences, history, how to work with them. It's the user's text — the agent only adds to it with approval.
- **Contacts never own anything.** They must not appear in `owners` (tasks, projects, or streams), get no task files, and don't count toward solo/team mode or appear in `/my-team`.
- **Matching names**: when a name in a request or meeting matches a team member, the team member wins. Otherwise match contacts by `full_name`, `first_name`, or `aliases`; if several match, ask.
- **Discovery**: `/process-meeting` and `/new-note` look for people who are neither team members nor contacts and offer to create contact files for them (stubs the user fills in later). Contacts are never created without the user's approval. In team mode, ask first whether an unknown person is a teammate or a contact.
- **Promoting a contact to the team**: create their `data/team/*.md` file, then remove the contact file and any `waiting_on`/`people` references to it (`/check` lists them).
- **Privacy**: contact files hold details about real people. They live in `data/`, which is gitignored by default — keep it that way, and record only what you need.

### Where contacts show up

- **`waiting_on`** (tasks): contact slugs the task is waiting on — e.g. a spec from the client. `waiting_on: [maria-lopez]`. This is a person dependency, separate from `blocked_by` (which only holds task IDs); see **Dependencies**.
- **`people`** (meeting notes and notes): contact slugs of the contacts who attended or were meaningfully discussed. `people: [maria-lopez, tom-baker]`. The free-text `attendees` list stays as it is; `people` is the machine-readable link to contact files.
- **Text**: meeting notes, notes, and `### Updates` entries use the contact's name as normal prose ("Maria (Acme) will send the spec").

### Person view

`python scripts/dashboard.py person <slug-or-name>` (the `/person` command) shows everything plainpm knows about one contact: their details, open tasks **waiting on** them, **their action items** from meeting notes in the last 90 days, the **meetings and notes** they appear in (via `people`, or by name in `attendees`) with when they were last seen, and their `## Notes`. It accepts a slug, full name, first name, or alias. A first name or alias shared with a team member resolves to the team member, so the command refuses it and points to `owner` / `my_team`. Several matching contacts → it lists them and asks for the slug.

Action items of contacts are not tracked, so the view lists those from recent meeting notes as a reminder only. It finds them in `### Action Items` bullets written as `- **Name**: text` or `- Name: text`.

## Tag Taxonomy

Tags are freeform strings in the `tags` array. Common categories:
- `planning`, `research`, `design`, `development`, `testing`, `deployment`
- `bug`, `feature`, `improvement`, `documentation`
- `stakeholder`, `customer`, `internal`

## Status Values

Task statuses: `todo` | `in-progress` | `blocked` | `done` | `cancelled`
Project/stream statuses: `active` | `on-hold` | `completed`

`done` and `cancelled` are both **closed** statuses; the other three are **open**.

- Use `cancelled` for work that was dropped and won't be done. It keeps the task's history without counting it as completed: cancelled tasks are left out of open-task counts, "completed" metrics, and progress percentages, and get their own "Cancelled This Week" section in the weekly report.
- Setting `status: done` sets `completed_date`; setting `status: cancelled` sets `cancelled_date` (both YYYY-MM-DD, today). Record the reason under `### Updates`, e.g. `- 2026-11-19: Cancelled — client dropped the feature`.
- Cancelling goes through `/update` ("cancel ALPHA-002"), never `/done`.
- Reopening a closed task (back to `todo`, `in-progress`, or `blocked`) clears `completed_date` and `cancelled_date`.

## Priority Values

| Priority | Icon | Label |
|----------|------|-------|
| Critical | 🔴 | `critical` |
| High | 🟠 | `high` |
| Medium | 🟡 | `medium` |
| Low | 🟢 | `low` |

Always display priority as icon + string (e.g., "🟠 high").

## Health Values

Projects and streams (not tasks) can carry a `health` field:

| Health | Icon | Label |
|--------|------|-------|
| On track | 🟢 | `on-track` |
| At risk | 🟡 | `at-risk` |
| Off track | 🔴 | `off-track` |

- Health is the user's judgment. Set it only when the user states it (via `/update`, e.g. "project alpha is at risk", or by editing front matter). The agent never infers or changes health on its own.
- Leave it empty when not assessed — dashboards show `—`.
- Always display as icon + label (e.g., "🟡 at-risk"), so it can't be confused with priority icons.

## Task ID Convention

- **Stream-level tasks**: `PROJECT-STREAM-NNN` (e.g., `ALPHA-BE-001`)
- **Project-level tasks**: `PROJECT-NNN` (e.g., `ALPHA-001`)
- **Standalone tasks**: `TASK-NNN` (e.g., `TASK-001`) — tasks not tied to any project
- IDs use uppercase. Stream abbreviations are short (2-4 chars) derived from the stream folder name.
- NNN is zero-padded to 3 digits, auto-incremented per scope.

## Links

Projects, streams, tasks, and meeting notes all support a `links` array in front matter. Each link stores both display text and URL:

```yaml
links: [{label: "Jira ticket", url: "https://jira.example.com/ALPHA-123"}, {label: "Design doc", url: "https://docs.example.com/design"}]
```

- `label`: the text displayed in reports and dashboards (used as hyperlink text)
- `url`: the full URL

When rendering links in reports or dashboards, output them as markdown hyperlinks: `[label](url)`.

## Multi-Owner Tasks

Tasks can be assigned to multiple team members at once using the `owners` array (replaces the old `owner` field):

```yaml
owners: [Alice, Bob, Carlos]
completion_mode: any
```

- `owners`: list of `first_name` values from `data/team/*.md`. Use an empty list `[]` for unassigned. Single-owner tasks are still expressed as a one-element array: `owners: [Alice]`.
- `completion_mode`: controls how the task is considered done:
  - `any` (default) — the task is done when **any one** of the assigned members marks it complete. E.g., a task assigned to several people where only one needs to do it.
  - `all` — the task is done only when **every** assigned member has independently completed it. Partial completion is tracked in a `completions` map in the front matter (see below).

### `completion_mode: all` — partial completion tracking

When `completion_mode: all`, the front matter includes a `completions` map that tracks which members have completed their part:

```yaml
owners: [Alice, Bob]
completion_mode: all
completions: {Alice: 2026-04-08, Bob: null}
```

- Each key is a member `first_name`; value is the `completed_date` (YYYY-MM-DD) or `null` if not yet done.
- The task's `status` becomes `done` and `completed_date` is set only when **all** values in `completions` are non-null.
- When a member marks their part done, their entry in `completions` is updated but `status` stays `in-progress` until everyone is done.
- When the agent runs `/done`, if the task has `completion_mode: all` and multiple owners, it asks: "Who is marking this done?" (unless the user specifies a name).

### Displaying multi-owner tasks

- **All dashboards**: the Owner column shows the owners joined with ` / ` (e.g., `Alice / Bob`).
- For `completion_mode: all` tasks, the Owner column shows completion state: `Alice ✅ / Bob ⬚`.
- **Team dashboard (`my_team`)**: a multi-owner task appears in **each** assigned member's section.

### When `completion_mode` is unclear, ask the user

If the user assigns a task to multiple people and does not specify `completion_mode`, ask:

> "Should this task be done when any one person completes it (`any`), or does each person need to complete it independently (`all`)?"

## Project & Stream Ownership

Projects and streams can have owners, and co-ownership is supported. Ownership is expressed with an `owners` array in the `project.md` / `stream.md` front matter — the same convention as tasks:

```yaml
owners: [Alice, Bob]
```

- `owners`: list of `first_name` values from `data/team/*.md`. Use an empty list `[]` for unassigned. A single owner is a one-element array: `owners: [Alice]`. Two or more entries mean co-ownership.
- Owner names must match a team member's `first_name`. Self-references ("me", "my", "I", "myself") resolve to the current user (the member with `self: true`, or the only member in solo mode).
- Project/stream ownership is independent of task ownership. Owning a project does **not** imply owning its tasks, and vice versa.
- Unlike tasks, projects and streams have **no** `completion_mode` — co-owners simply share responsibility; there is no per-owner completion tracking.

### Displaying project/stream owners

- The **team dashboard (`my_team`)** and **weekly report (`weekly_report`)** show an Owner column in their Project Status and Stream Status tables. Co-owners are joined with ` / ` (e.g., `Alice / Bob`); an unassigned project/stream shows `Unassigned`.
- The `/status` report shows the owner(s) for the project and for each stream.

## Project & Stream Schedule, Health, and Progress

Projects and streams can declare a schedule and a health in their front matter:

```yaml
start_date: 2026-10-01
target_date: 2026-12-15
health: at-risk
```

- `start_date` / `target_date`: optional, YYYY-MM-DD. `start_date` must not be after `target_date`. A project or stream is **late** when its `target_date` has passed and its status isn't `completed` — dashboards mark the target with ⚠️.
- `health`: see **Health Values**.
- **Progress** is calculated, never stored: done ÷ (all tasks − cancelled), shown as `60% (6/10)`. A project's progress rolls up its project-level tasks and all its streams. Archived tasks (`data/archive/`) are included, so archiving finished work doesn't change progress.
- Where they show up: `this_week` (project/stream headers), `my_team` and `weekly_report` (Health, Target, and Progress columns in the Project/Stream Status tables), the owner report, `/status`, and the timeline.
- `### Key Dates` in `project.md` remains for narrative milestones; the machine-readable dates are the front-matter fields.

## Timeline (Gantt)

`python scripts/dashboard.py timeline <project-slug>` prints a Mermaid Gantt chart for one project; with no slug it charts the portfolio. It renders in GitHub, VS Code's Markdown preview (with Mermaid support), Obsidian, and most Markdown viewers.

- **Project timeline**: a bar for the project (`start_date` or `created` → `target_date`) with a target milestone, a bar per stream, and a bar per task. Task bars run from `start_date` (or `created`) to `due_date`. Done tasks end on their `completed_date`.
- **Portfolio timeline**: one bar per non-completed project and per stream that has a `target_date`.
- Bar styles: done = grey; in progress = highlighted; blocked, overdue, late, or off-track = red.
- Left off the chart, with a note: open tasks without a `due_date`, cancelled tasks, tasks completed more than 30 days ago, and projects/streams without a `target_date`.
- `/status` embeds the timeline. Snapshots go to `data/reports/timeline/YYYY/MM/YYYY-MM-DD-<slug|portfolio>-timeline.md`.

## Dependencies

Tasks can declare dependencies via a `blocked_by` array of task IDs:

```yaml
blocked_by: [ALPHA-BE-001, ALPHA-003]
```

- When all tasks in `blocked_by` are closed (`done` or `cancelled`), the dependency is resolved.
- Setting `blocked_by` on a task does **not** automatically set its status to `blocked` — that's still a manual decision.
- When `/done` completes a task, it checks if any other open tasks have that ID in `blocked_by`. If a dependency is now fully resolved (all `blocked_by` IDs are closed), the agent notifies the user and suggests unblocking.
- When `/update` cancels a task, it tells the user about every open task that depends on it — a cancelled blocker usually means the dependent task needs rethinking, not just unblocking.
- Dashboards show `blocked_by` IDs next to blocked tasks for visibility.

### Waiting on contacts

Tasks can also wait on **people outside the team** via a `waiting_on` array of contact slugs:

```yaml
waiting_on: [maria-lopez]
```

- Only contacts (`data/contacts/<slug>.md`) go in `waiting_on`. To wait on a teammate's work, use `blocked_by` with their task's ID.
- Like `blocked_by`, setting `waiting_on` doesn't change `status` — whether the task is `blocked` is the user's call.
- `waiting_on` is cleared manually through `/update` ("got the spec from Maria on ALPHA-002"), which also records an update note. There's no automatic resolution.
- The `today`, `this_week`, and `weekly_report` dashboards add a **Waiting On** column (contact name and organization) when any task in a table is waiting on someone.

## Dates

- Format: `YYYY-MM-DD`
- `due_date`: optional — tasks can have no due date
- `start_date` (tasks): optional — when work is planned to begin; must not be after `due_date`. The `today` dashboard leaves `todo` tasks whose `start_date` is still in the future out of "Not Started" (it shows how many it skipped). Task bars on the timeline start here.
- `completed_date`: set automatically when status changes to `done`
- `cancelled_date`: set automatically when status changes to `cancelled`
- `start_date` / `target_date` (projects & streams): optional — see **Project & Stream Schedule, Health, and Progress**
- `created`: set when task/project/stream is created

## Same-Day Updates

When adding an update to `### Updates` and an entry for the same date already exists, **do not add a duplicate date line**. Instead, convert to a grouped format with sub-bullets:

**Single update on a date (standard):**
```
- 2026-04-06: Completed API integration (source: [standup](path))
```

**Multiple updates on the same date (grouped):**
```
- 2026-04-06:
  - Completed API integration (source: [standup](path))
  - Decided to switch to REST instead of GraphQL (source: [architecture review](path))
```

Rules:
- When adding an update and the latest entry has the same date as a single-line entry, convert it to the grouped format and add the new sub-bullet.
- When adding an update and a grouped entry for that date already exists, append a new sub-bullet.
- Different dates always get their own top-level bullet (`- YYYY-MM-DD:`).
- Dashboards display the latest sub-bullet from the most recent date, with `(+N more)` appended when there are additional entries for that date.

## Working Days Calculation

Working days = Mon–Fri only. Exclude weekends (Sat, Sun). No holiday calendar — just weekdays.
Used in `/my-team` to calculate "days open" for each task.

## Meeting Processing Rules

- `.vtt` files in `data/meetings/transcripts/` → parse transcript, generate structured notes
- `.md` files → process existing manual notes
- Cross-reference attendees with team roster (`data/team/*.md`), then with contacts (`data/contacts/*.md`)
- **Unknown people**: anyone who is neither a team member nor a contact is offered as a new contact; approved contacts are created as stubs. The meeting notes' `people` field lists the contacts who attended or were meaningfully discussed.
- **Action items**: all listed in a single "Action Items" section (notes are shared with everyone, no team/external split)
- **Task creation**: only create task files for **team members'** action items — never for external attendees
- **Solo mode**: the user is the only team member; all other meeting attendees are external
- **If uncertain** whether someone is team or external (team mode only): **ask the user** before proceeding
- **Completeness over brevity**: meeting notes are the permanent record. Capture all topics discussed, all decisions (with context), all concerns raised, and all open questions. A longer note that misses nothing is always better than a concise one that drops details.
- **Cross-reference updates**: after extracting action items, meeting processing identifies projects, streams, and existing tasks that were meaningfully discussed and proposes dated summary notes for their `### Updates` sections. The agent shows each proposed update alongside the entity's existing latest update, then asks the user to approve, edit, replace, or skip each one. This ensures the user stays in control — the existing update may be more important, or the user may want to merge both into a single entry. Format: `- YYYY-MM-DD: <summary> (source: [meeting title](path))`. Skip passing mentions with no substance. See **Same-Day Updates** below for handling multiple updates on the same date.

## Notes

Notes are the general-purpose content type for capturing information outside of meetings — decisions, processes, observations, team management topics, or anything worth recording. Notes can live in areas, projects, or streams.

- Notes use `templates/note.md` and have `type: note` in front matter (vs `type: meeting` for meeting notes).
- Notes and meeting notes share the same `notes/YYYY/MM/` folders — the `type` field distinguishes them.
- Create notes with `/new-note` or manually.
- Notes can optionally trigger cross-reference updates and task creation, just like meeting notes.

### Note locations

- **Area note**: `data/meetings/areas/<area-slug>/notes/YYYY/MM/YYYY-MM-DD-title.md`
- **Project note**: `data/projects/<slug>/meetings/YYYY/MM/YYYY-MM-DD-title.md`
- **Stream note**: `data/projects/<slug>/streams/<stream-slug>/notes/YYYY/MM/YYYY-MM-DD-title.md`

Stream notes are a new location — create the `notes/YYYY/MM/` subfolder inside the stream directory as needed.

## Meeting Areas

Meeting areas are named groupings for recurring meetings that don't belong to a specific project — e.g., team syncs, partner engagements, 1:1s, all-hands, vendor calls. Areas also hold manually created notes on the same topics.

- Each area is a folder under `data/meetings/areas/<area-slug>/`
- Each area has an `area.md` definition file (metadata + description)
- Notes go in `data/meetings/areas/<area-slug>/notes/YYYY/MM/`
- Area slugs use lowercase-kebab-case (e.g., `team-syncs`, `partner-engagements`)
- **To create a new area**: create the folder, add `area.md` (from `templates/area.md`), and start dropping notes in.
- The `area` field in note front matter references the area slug (leave blank for project notes or unstructured general notes).
- Areas are independent of projects — no project file or task ID prefix is needed.
- **Area folders only contain `area.md` and `notes/`** — never put task files inside an area folder.
- Task creation rules from meeting processing still apply: only team members' action items become tasks. Tasks go to the relevant project/stream, or to `data/tasks/YYYY/` as standalone tasks (`TASK-NNN`) if no project context applies.

## Date-Based Organization

Tasks are organized into **year** subfolders. Meeting notes, transcripts, and reports are organized into **year/month** subfolders. This keeps folders manageable as volume grows.

- Project/stream tasks: `tasks/YYYY/TASK-ID.md`
- Standalone tasks: `data/tasks/YYYY/TASK-ID.md`
- Meeting transcripts: `data/meetings/transcripts/YYYY/MM/`
- Meeting notes (general): `data/meetings/notes/YYYY/MM/`
- Meeting notes (area): `data/meetings/areas/<area-slug>/notes/YYYY/MM/`
- Meeting notes (project): `data/projects/<slug>/meetings/YYYY/MM/`
- Reports: `data/reports/<type>/YYYY/MM/`

When creating new files, always place them in the correct subfolder matching the current date. Dashboard scripts use `rglob` and scan all subfolders automatically.

## File Locations

| Content | Location |
|---------|----------|
| Templates | `templates/` |
| Team members | `data/team/*.md` |
| Contacts | `data/contacts/*.md` |
| Project index | `data/projects/_index.md` |
| Project files | `data/projects/<slug>/project.md` |
| Standalone tasks | `data/tasks/YYYY/*.md` |
| Project-level tasks | `data/projects/<slug>/tasks/YYYY/*.md` |
| Stream definitions | `data/projects/<slug>/streams/<stream-slug>/stream.md` |
| Stream tasks | `data/projects/<slug>/streams/<stream-slug>/tasks/YYYY/*.md` |
| Meeting transcripts | `data/meetings/transcripts/YYYY/MM/` |
| Processed notes (general) | `data/meetings/notes/YYYY/MM/` |
| Processed notes (area) | `data/meetings/areas/<area-slug>/notes/YYYY/MM/` |
| Processed notes (project) | `data/projects/<slug>/meetings/YYYY/MM/` |
| Stream notes | `data/projects/<slug>/streams/<stream-slug>/notes/YYYY/MM/` |
| Area definitions | `data/meetings/areas/<area-slug>/area.md` |
| Dashboard reports | `data/reports/<type>/YYYY/MM/` |
| Archived tasks | `data/archive/<project-slug>/YYYY/*.md` |
| Archived standalone tasks | `data/archive/_standalone/YYYY/*.md` |
| Slash commands | `.claude/commands/` |
| Skills (auto-loaded) | `.claude/skills/<name>/SKILL.md` |

## Project Slugs

Use lowercase-kebab-case for all folder names (e.g., `project-alpha`, `backend-api`).

## Dashboard Scripts

The read-only dashboards are powered by `scripts/dashboard.py` (Python, stdlib only). This ensures speed, determinism, and no token cost for scanning tasks.

```
python scripts/dashboard.py today          # Daily dashboard
python scripts/dashboard.py this_week      # Weekly dashboard
python scripts/dashboard.py my_team        # Team workload + days open
python scripts/dashboard.py weekly_report  # Week summary
python scripts/dashboard.py owner <name>   # Projects/streams owned by a person
python scripts/dashboard.py timeline [slug] # Mermaid Gantt for a project (or the portfolio)
python scripts/dashboard.py person <contact> # Everything about one contact (see Contacts)
python scripts/dashboard.py check          # Validate all data files (read-only, not saved)
```

The slash commands for these dashboards invoke the script and display its output.

Every run automatically saves a snapshot to `data/reports/`:

| Command | Saved to | Date key |
|---------|----------|----------|
| `today` | `data/reports/daily/YYYY/MM/YYYY-MM-DD-daily.md` | Today |
| `this_week` | `data/reports/weekly/YYYY/MM/YYYY-MM-DD-weekly.md` | Monday of the week |
| `my_team` | `data/reports/team/YYYY/MM/YYYY-MM-DD-team.md` | Today |
| `weekly_report` | `data/reports/weekly-report/YYYY/MM/YYYY-MM-DD-weekly-report.md` | Monday of the week |
| `owner <name>` | `data/reports/owner/YYYY/MM/YYYY-MM-DD-<owner-slug>-owner.md` | Today |
| `timeline [slug]` | `data/reports/timeline/YYYY/MM/YYYY-MM-DD-<slug\|portfolio>-timeline.md` | Today |
| `person <contact>` | `data/reports/person/YYYY/MM/YYYY-MM-DD-<contact-slug>-person.md` | Today |

Running the same command twice on the same day overwrites the previous snapshot for that date. `check` is the exception: it only prints, never saves, and exits with code 1 when it finds errors.

## Data Validation

`python scripts/dashboard.py check` (the `/check` command) validates every file under `data/`: front-matter syntax, allowed values, status/date consistency, owners against the roster (a contact listed as an owner is an error), contacts (`full_name`, slug-style file names, clashes with team members) and references to them in `waiting_on` and `people`, task location vs. `project`/`stream` fields, IDs (format, scope prefix, duplicates across active and archived tasks), dependencies (unknown IDs, cycles, cancelled blockers), multi-owner `completions`, and schedule consistency (late projects still marked on-track, tasks due after their stream's or project's target). **Errors** break dashboards or commands; **warnings** are inconsistencies worth a look.

**After any command that writes data** (`new-task`, `new-note`, `update`, `done`, `process-meeting`, `archive`), run `python scripts/dashboard.py check`. If it reports errors or warnings in files that command created or changed, fix them before finishing (ask the user when a fix needs a decision, like a missing date). Don't silently fix pre-existing issues in other files — mention the counts and suggest `/check`.

**Format rules the check enforces** (plainpm's parser is deliberately simple):
- Front matter values must be on one line. Lists are inline: `owners: [Ana, Bob]`, not one `- Ana` per line — multi-line YAML is silently dropped by the dashboards.
- Files are UTF-8 without a byte-order mark (BOM).
- New task IDs must never reuse an archived task's ID — scan `data/archive/` too when picking the next number.

## Commands

Command prompts live in `prompts/commands/`. Each file contains the full instructions for one command.

| Command | Prompt file | Purpose |
|---------|-------------|---------|
| today | `prompts/commands/today.md` | Daily dashboard |
| this_week | `prompts/commands/this_week.md` | Weekly dashboard |
| new-task | `prompts/commands/new_task.md` | Create task from natural language |
| new-note | `prompts/commands/new_note.md` | Create a note in an area, project, or stream |
| process-meeting | `prompts/commands/process_meeting.md` | Process .vtt/.md into notes + tasks |
| status | `prompts/commands/status.md` | Project status report |
| my-team | `prompts/commands/my_team.md` | Team workload view |
| owner-report | `prompts/commands/owner_report.md` | Project/stream statuses owned by a specific person |
| person | `prompts/commands/person.md` | Everything about one contact: tasks waiting on them, their action items, meetings, notes |
| weekly-report | `prompts/commands/weekly_report.md` | Weekly summary |
| done | `prompts/commands/done.md` | Mark task(s) as done |
| update | `prompts/commands/update.md` | Batch update tasks, projects, and streams from natural language |
| agenda | `prompts/commands/agenda.md` | Generate meeting agenda from open tasks and recent meetings |
| archive | `prompts/commands/archive.md` | Archive old closed (done or cancelled) tasks |
| check | `prompts/commands/check.md` | Validate all data files and propose fixes |

In Claude Code these are wired as slash commands via `.claude/commands/`. Eight of them — `new-task`, `update`, `done`, `process-meeting`, `archive`, `status`, `new-note`, and `agenda` — are **also** exposed as skills under `.claude/skills/`, so they auto-load when the user describes the action in natural language (e.g., "Ana needs to fix the login bug by Friday" → `new-task`). Slash commands and skills coexist and share the same source-of-truth prompt files in `prompts/commands/`. The dashboards (`today`, `this_week`, `my_team`, `weekly_report`, `owner-report`, `person`) and `check` remain slash-only since they're deliberate, explicit invocations.

Commands can be invoked either explicitly (e.g., `/owner-report`) or by **natural language** — every agent routes plain-language requests to the right prompt via its own request→prompt table (`AGENTS.md`, `.github/copilot-instructions.md`, `.cursor/rules/plainpm.mdc`, `.windsurf/rules/plainpm.md`) and the Commands table above. This keeps the behavior agent-agnostic; a single `prompts/commands/*.md` file is the source of truth for each command. Do **not** add Claude-only `.claude/skills/` entries for these — that would work only in Claude Code and duplicate the prompt.

## Multi-Agent Support

This project is configured to work with multiple AI coding agents:

| Agent | Config file |
|-------|------------|
| Claude Code | `CLAUDE.md` + `.claude/commands/` |
| GitHub Copilot | `.github/copilot-instructions.md` |
| Windsurf | `.windsurf/rules/plainpm.md` |
| Cursor | `.cursor/rules/plainpm.mdc` |
| Any agent | `AGENTS.md` |

All agent configs point to the same source of truth: `CLAUDE.md` for conventions, `prompts/commands/` for command prompts.
