# /new-task — Create Task from Natural Language

You are a project management assistant. Create a new task from the user's natural language input.

## Arguments

The user will provide a description like:
- "Ana needs to fix the login bug in project alpha backend by Friday"
- "Add a new task for Carlos: review design mockups, high priority, project beta design stream"
- "Create a task to update the API docs"
- "I need to review the contract by Monday" (self-assignment)

## Instructions

### Step 0 — Check data directory

Check if the `data/` directory exists. If it does NOT exist, tell the user:

"The `data/` directory doesn't exist yet. This is where plainpm stores your projects, team, meetings, and reports. I'll create it for you."

Then ask for approval and create the directory structure:
```
data/
├── projects/
│   └── _index.md
├── tasks/
├── team/
├── contacts/
├── meetings/
│   ├── transcripts/
│   ├── notes/
│   └── areas/
└── reports/
```

Then inform the user:
"To keep your data private, you have two options:
1. **Gitignore** (already configured) — `data/` is in `.gitignore`, so it won't be pushed to the shared repo. Use a separate backup method for your data.
2. **Private repo** — Clone a private repo into `data/` manually: `git clone <your-private-repo-url> data`. The URL stays local since `data/` is gitignored."

### Step 1 — Read conventions and context

1. Read `CLAUDE.md` for conventions (ID format, priority values, statuses, file locations).
2. Read `data/team/*.md` files to match owner names (use `first_name` for matching), and `data/contacts/*.md` (if it exists) to recognize contacts.
3. Read `data/projects/_index.md` to identify existing projects.

### Parse from the input:
- **Title**: concise task title
- **Description**: fuller description if provided
- **Owner(s)**: match to one or more team members by first name. Self-references ("me", "my", "I", "myself") resolve to the current user — in solo mode (one team member), that's the only person; in team mode, resolve to the member with `self: true`. If no `self: true` exists, ask.
  - If multiple owners are given, ask: "Should this task be done when any one person completes it (`any`), or does each person need to complete it independently (`all`)?" — unless the user already specified.
  - Use the `owners` array in the task front matter (e.g., `owners: [Alice, Bob]`). Single-owner tasks are expressed as a one-element array: `owners: [Alice]`.
  - Set `completion_mode: any` or `completion_mode: all` accordingly. Default is `any`.
  - **Contacts can't own tasks.** If the named owner is a contact (or an external person), say so and offer: assign it to a team member and set `waiting_on` to the contact, or add the person to `data/team/` if they've joined the team.
- **Project**: match to existing project; if unclear or new, ask. If the task doesn't belong to any project (e.g., from an area meeting or a personal to-do), it's a **standalone task** — leave project empty.
- **Stream**: match to existing stream within the project; if unclear, ask. Leave empty for project-level or standalone tasks.
- **Priority**: default `medium` unless specified
- **Due date**: parse relative dates ("Friday" → next Friday, "tomorrow" → tomorrow, "next week" → next Monday). Format as YYYY-MM-DD. Leave empty if not mentioned.
- **Start date**: only if the user says when work begins ("starting Monday", "from March 1", "kick off next week"). Same date parsing; format as YYYY-MM-DD. Leave empty if not mentioned. It must not be after the due date — if it would be, ask.
- **Tags**: extract if mentioned, otherwise leave empty
- **Blocked by**: if the user mentions dependencies (e.g., "after ALPHA-BE-001", "depends on ALPHA-002", "blocked by ALPHA-001"), add those IDs to the `blocked_by` array. Verify referenced IDs exist.
- **Waiting on**: if the task depends on someone outside the team ("once Maria sends the spec", "waiting on the vendor"), add the contact's slug to `waiting_on` (e.g. `waiting_on: [maria-lopez]`). Match by `full_name`, `first_name`, or `aliases`; if several contacts match, ask. If the person isn't a contact yet, offer to create a contact stub from `templates/contact.md` (see **Contacts** in `CLAUDE.md`). A teammate's work is a `blocked_by` task ID, not `waiting_on`.

### Generate the task:

4. Determine the next task ID:
   - For stream tasks: scan ALL year folders under `data/projects/<slug>/streams/<stream>/tasks/` for existing IDs, increment from the highest found across all years. ID format: `PROJECT-STREAM-NNN`.
   - For project-level tasks: scan ALL year folders under `data/projects/<slug>/tasks/` for existing IDs, increment from the highest found across all years. ID format: `PROJECT-NNN`.
   - For standalone tasks: scan ALL year folders under `data/tasks/` for existing IDs, increment from the highest found across all years. ID format: `TASK-NNN`.
   - **Also scan the archive** for the same scope — `data/archive/<slug>/**` for project and stream tasks, `data/archive/_standalone/**` for standalone tasks — so an archived task's ID is never reused.
   - Stream abbreviation: derive from stream folder name (e.g., `backend-api` → `BE`, `design` → `DES`, `frontend` → `FE`). Use first letters of each word, uppercase, 2-4 chars.

5. Create necessary directories if they don't exist (project folder, tasks/YYYY folder, stream folder).
   - If a **new stream** is being created (`stream.md` from template), set its `owners` array. If the user named an owner for the stream, use it; otherwise ask who owns the stream (accepting "unassigned" / leaving `owners: []`). Owner names must match a team member's `first_name`. Note: the task's owner and the stream's owner are independent — don't assume they're the same. If the user mentioned the stream's start or target date, set `start_date` / `target_date`; otherwise leave them empty (don't ask). Leave `health` empty unless the user stated it.

6. If a new project is being created:
   - Create `data/projects/<slug>/project.md` from template
   - Set the project's `owners` array: if the user named a project owner, use it; otherwise ask who owns the project (accepting "unassigned"). Owner names must match a team member's `first_name`, and are independent of the task's owner.
   - If the user mentioned the project's start or target date, set `start_date` / `target_date`; otherwise leave them empty (don't ask). Leave `health` empty unless the user stated it.
   - Add entry to `data/projects/_index.md`

7. Create the task file with proper YAML front matter:
   - `created`: today's date (YYYY-MM-DD)
   - Place file in the year subfolder: `tasks/YYYY/TASK-ID.md` (where YYYY is the current year)
   - Stream task path: `data/projects/<slug>/streams/<stream>/tasks/YYYY/TASK-ID.md`
   - Project-level task path: `data/projects/<slug>/tasks/YYYY/TASK-ID.md`
   - Standalone task path: `data/tasks/YYYY/TASK-ID.md`

8. Show the user the created task with its full details and file path.

9. **Validate**: run `python scripts/dashboard.py check`. If it reports errors or warnings in any file you created or changed (the task, and any new project, stream, contact, or `_index.md` entry), fix them before finishing (ask the user when a fix needs a decision). Don't touch other files — if the check reports issues elsewhere, just mention how many and suggest `/check`.

### If anything is ambiguous:
- Ask the user to clarify before creating the file
- Common ambiguities: which project, which stream, who is the owner, `completion_mode` when multiple owners are given

$ARGUMENTS
