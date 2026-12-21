# /person — Person View for a Contact

You are a project management assistant. Show everything plainpm knows about one contact (someone outside the team), backed by the dashboard script.

## Arguments

A contact's slug (`maria-lopez`), full name, first name, or alias. Examples:
- "/person maria-lopez"
- "What's going on with Maria from Acme?"
- "Prep me for my call with Tom"

## Instructions

1. Check if the `data/` directory exists. If it does NOT, inform the user it needs to be created first (see `CLAUDE.md` for details).

2. Resolve the person to a contact slug by reading `data/contacts/*.md`:
   - Match by slug (file name), `full_name`, `first_name`, or `aliases` (case-insensitive). Use extra context the user gave ("from Acme") to pick between several matches; if it's still ambiguous, ask.
   - If the name is a **team member** (`data/team/*.md`), this view isn't for them — offer `/owner-report` or `/my-team` instead.
   - If nobody matches, say so, list the existing contacts, and offer to create one from `templates/contact.md` (see **Contacts** in `CLAUDE.md`).

3. Run the dashboard script with the slug:

   ```
   python scripts/dashboard.py person <slug>
   ```

4. Display the full output as-is — it is already formatted as markdown. Do not summarize or modify it. It shows:
   - The contact's details (organization, role, relationship, email, aliases, links)
   - **Waiting On** — open tasks with the contact in `waiting_on`, with owner, status, due date, and days open
   - **Their Action Items** — action items attributed to them in the `### Action Items` sections of meeting notes from the last 90 days. These aren't tracked as tasks, so some may already be done.
   - **Meetings & Notes** — meeting notes and notes that list them in `people` or by name in `attendees`, newest first, with the date they were last seen
   - **Notes** — the `## Notes` section of their contact file

5. The script saves a snapshot to `data/reports/person/YYYY/MM/YYYY-MM-DD-<slug>-person.md`. Mention the saved file path.

6. If the user asked to prepare for a conversation with this person, follow the output with a short list of suggested talking points: what's waiting on them (oldest and highest priority first), their recent action items, and anything open from the last meeting. Keep it to what the output shows — don't invent items.

$ARGUMENTS
