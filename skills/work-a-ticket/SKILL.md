---
name: work-a-ticket
description: "Find, read, triage, note, time and task a CommandIT ticket, and reply to the client, move or resolve it where the client's AI action rules allow it; otherwise each waits as a proposal the person finishes from the ticket."
---

# Work a ticket

Use this when the person asks about a ticket, wants a note, time or a task recorded, or wants a reply, a status change or a resolution.

## How to work

1. Find the ticket with `search_tickets`, or with `search_ticket_text` for words inside one client's tickets, updates and tasks.
2. Read it with `get_ticket` before you change anything. Keep the revision it returns; `update_ticket` needs it.
3. Read the history with `list_ticket_updates` and the plan with `list_ticket_tasks`. Read an attached file with `get_attachment` when its text matters.
4. Make the internal change: a note with `add_internal_note`, time with `log_time`, fields with `update_ticket`, tasks with `add_task`, `update_task`, `delete_task` and `reorder_tasks`.
5. Reply to the client with `reply_to_client`, move the ticket with `set_ticket_status`, and close it with `resolve_ticket`. Each one acts at once only where the client's AI action rules and this connection allow it; otherwise it waits as a proposal the person finishes from the ticket. Read the result's outcome and tell the person which happened.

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
- `delete_task`: deletes a ticket's or project's task. A task the client sees is refused as task_client_visible, and a task other tasks depend on is refused as TASK_HAS_DEPENDENTS or ANSWER_KEY_IN_USE; the person frees it and deletes it on the web. To drop a to-do, use `remove_todo` with `drop` set to true.
- `reorder_tasks`: set the order of a ticket's tasks; none may be a task the client sees.
- `follow_task`: follows a ticket's or project's task, or stops following it with `follow` set to false. A followed task shows on `list_my_todo`'s watching view; following sends no notifications.
- `attach_file`: attach a file to a ticket as an internal file, with an internal note that carries it; the client never sees it.
- `reply_to_client`: reply to the client on a ticket; its outcome is sent, proposed or refused, by the client's AI action rules.
- `set_ticket_status`: move a ticket to a status that does not close it; its outcome is moved, proposed or refused.
- `resolve_ticket`: resolve a ticket with a resolution summary the requester reads; its outcome is resolved, proposed or refused.

## Don't

- Don't write a reply to the client as an internal note; a reply is `reply_to_client`.
- Don't try to change a task the client sees; the change is refused.
- Don't look for a status field on `update_ticket`; a status change is `set_ticket_status`, and closing is `resolve_ticket`.
- Don't tell the person a reply went out or a ticket moved when the outcome is proposed; it waits for them in the ticket.
- Don't log time on a closed ticket; it takes none.
