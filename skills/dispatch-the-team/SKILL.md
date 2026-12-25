---
name: dispatch-the-team
description: "Dispatch the team's tickets: list and read them, see who holds each one, reassign a ticket to a person or team, and leave an internal note for colleagues. Every change here is internal; a reply to a client is work-a-ticket's."
---

# Dispatch the team

Use this when the person wants to see who holds which tickets, wants a ticket given to someone else, or wants a note left for colleagues. Every change this skill makes is internal.

## How to work

1. List the tickets with `search_tickets`. Filter by state (open, active, closed or all), by assignee (`me` or a user id), by team (`mine` or a team id), and by type. It returns 25 a page by default, newest activity first; `limit` takes up to 50. Pass page for the next one.
2. Read a ticket with `get_ticket` only when you will act on it or its description matters. Keep the revision it returns; `update_ticket` needs it. Each row already has the priority, so rank a queue from the rows.
3. Read the history with `list_ticket_updates` when the person asks why a ticket is where it is: 10 at a time by default (`limit` up to 20), with a note over 1,000 characters cut and marked body_truncated. Pass `full` set to true, with a small `limit`, for up to 4 KB of each note when the exact wording matters. Read the plan with `list_ticket_tasks` when they ask who has which task.
4. Look up the ids you need. `list_record_options` with kind `ticket` gives the priorities every ticket takes. `find_colleague` finds a person's user id by part of a name; it needs `workspace:tasks`. If it is not offered, ask the person for the colleague; do not guess an id.
5. Reassign with `update_ticket`: pass the revision from `get_ticket` as the expected revision, then the assignee user id or the assignee team id. Null clears that assignee. Moving a ticket from one team to another also needs a team change reason: a reason code from the escalation menu, and the reason text when the code is other. Without it the call is refused as TEAM_CHANGE_REASON_REQUIRED. If the call says the ticket changed, read it again with `get_ticket` before you retry.
6. Leave a note for colleagues with `add_internal_note`. The client never sees it, and it records that it came from this connected AI tool.
7. Confirm with `get_ticket` after a change, and tell the person what changed.

## Tools

- `search_tickets`: list the tickets you may see, 25 a page (`limit` up to 50), filtered by search text, state, type, assignee or team, newest activity first.
- `get_ticket`: read one ticket by id or number: its status, priority, type, assignee, team, due date and revision.
- `list_ticket_updates`: a ticket's notes and history, newest first, 10 a page (`limit` up to 20); a note over 1,000 characters is cut and marked body_truncated; with `full` true the cut is at 4 KB.
- `list_ticket_tasks`: a ticket's tasks in their order, each with its status, assignee and due date.
- `list_record_options`: the ids and names a ticket write takes, such as the priorities and statuses.
- `find_colleague`: find people on your own staff by part of a name, with a user id and job title. It needs `workspace:tasks`.
- `update_ticket`: change priority, impact, urgency, type, subtype, assigned user or assigned team, with the revision from `get_ticket`. It needs `workspace:edit`.
- `add_internal_note`: add a note the client never sees; it records that it came from this connected AI tool. It needs `workspace:edit`.
- `list_schedule_entries`: technician schedule entries in one window, `from` and `to` at most 45 days apart; user_id narrows it to one technician. It needs `operations:read` and the right to see the team schedule.

The other reads need `workspace:read`. `update_ticket` and `add_internal_note` need `workspace:edit`.

## What to tell the person

- Name the ticket by its number, and say who holds it now, from a fresh `get_ticket`.
- For a queue, say which page you read and whether more pages remain, so a count is not taken as final.
- Say when a move was refused and why. A refusal for a team change means the reason is missing.

## Don't

- Don't reassign a ticket to a name you have not matched with `find_colleague`. When two people match one name, ask the person and use their job titles.
- Don't move a ticket to another team without a team change reason; the call is refused.
- Don't retry a refused update with the same revision. Read the ticket again first.
- Don't change a ticket's status or subject here. A status change is `set_ticket_status`, closing is `resolve_ticket`, and both belong to `work-a-ticket`.
- Don't write a reply to the client as a note. A reply is `reply_to_client`, from `work-a-ticket`.
