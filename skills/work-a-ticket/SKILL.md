---
name: work-a-ticket
description: "Find, read, triage, note, time and task a CommandIT ticket, and draft a reply or status change as a proposal the person reviews and sends or applies from the ticket."
---

# Work a ticket

Use this when the person asks about a ticket, wants a note, time or a task recorded, or wants a reply or status change drafted.

## How to work

1. Find the ticket with `search_tickets`, or with `search_ticket_text` for words inside one client's tickets, updates and tasks.
2. Read it with `get_ticket` before you change anything. Keep the revision it returns; `update_ticket` needs it.
3. Read the history with `list_ticket_updates` and the plan with `list_ticket_tasks`. Read an attached file with `get_attachment` when its text matters.
4. Make the internal change: a note with `add_internal_note`, time with `log_time`, fields with `update_ticket`, tasks with `add_task`, `update_task` and `reorder_tasks`.
5. A reply to the client, or a status change, is a proposal: `propose_client_reply` or `propose_status_change`. The person reviews it and sends or applies it from the ticket.

## Tools

- `search_tickets`: list up to 25 tickets you may see, filtered by text, state, type, assignee or team, newest activity first.
- `search_ticket_text`: search one client's tickets, their updates and their tasks for words; up to 20 matches, each with a snippet.
- `get_ticket`: read one ticket by id or number, with the revision `update_ticket` takes.
- `get_attachment`: read a file attached to a ticket or one of its updates: its stored text, up to 50,000 characters, and a download link that works for 5 minutes.
- `list_ticket_updates`: a ticket's notes and history, newest first, 20 a page, each row marked client visible or not.
- `list_ticket_tasks`: a ticket's tasks in their order, each with its status, assignee, due date and whether the client sees it.
- `create_ticket`: open an Incident or Service Request, the default, for a client.
- `add_internal_note`: add a note the client never sees; it records that it came from this connected AI tool.
- `log_time`: record your own time on a ticket: a work type, a start and an end in ISO 8601 UTC, an optional note and a task; a closed ticket takes none.
- `update_ticket`: change priority, impact, urgency, type, subtype, assigned user or assigned team, with the revision from `get_ticket`.
- `add_task`: add an internal task to a ticket's task plan; the client neither sees it nor can complete it.
- `update_task`: change a task's name, instructions, assignee, due date or status; completing a task is setting a closed status.
- `reorder_tasks`: set the order of a ticket's tasks; none may be a task the client sees.
- `attach_file`: attach a file to a ticket as an internal file, with an internal note that carries it; the client never sees it.
- `propose_client_reply`: draft a reply to the client for the person to review; nothing is sent until the person sends it from the ticket.
- `propose_status_change`: propose a status change for the person to review and apply from the ticket; nothing changes until then.

## Don't

- Don't write a reply to the client as an internal note; a reply is `propose_client_reply`.
- Don't try to change a task the client sees; the change is refused.
- Don't look for a status field on `update_ticket`; a status change is `propose_status_change`.
- Don't log time on a closed ticket; it takes none.
