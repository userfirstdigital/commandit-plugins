---
name: work-a-ticket
description: "Find, read, triage, note, time and task a CommandIT ticket, and reply to the client, move or resolve it as the client's AI action rules allow: each acts at once, waits as a proposal the person finishes from the ticket, or is refused."
---

# Work a ticket

Use this when the person asks about a ticket, wants a note, time or a task recorded, or wants a reply, a status change or a resolution.

## How to work

1. Find the ticket with `search_tickets`, or with `search_ticket_text` for words inside one client's tickets, updates and tasks.
2. Read it with `get_ticket` before you change anything. Keep the revision it returns; `update_ticket` needs it.
3. Read the history with `list_ticket_updates`: 10 at a time by default (`limit` up to 20). A note over 1,000 characters is cut and marked body_truncated; pass `full` set to true, with a small `limit`, for up to 4 KB of each note when the exact wording matters, such as before a reply or a diagnosis. Read the plan with `list_ticket_tasks`. Read an attached file with `get_attachment` when its text matters.
4. Search the documents with `search_documents`, and read the one that bears on the fix with `get_document` before you make the change. Both tools need the "Search and read the documents you can see" permission, which is the `knowledge:read` scope; if they are not offered, tell the person and do not look for another route to the same thing.
5. Make the internal change: a note with `add_internal_note`, time with `log_time`, fields with `update_ticket`, tasks with `add_task`, `update_task`, `delete_task` and `reorder_tasks`.
6. Only when the person asks, reply to the client with `reply_to_client`, move the ticket with `set_ticket_status`, or close it with `resolve_ticket`; never do these on your own initiative. Each one first checks the ticket can take that action (a closed ticket returns an error for a reply, and a project ticket refuses a resolve), then follows the client's AI action rule. At "Do it and tell me" it acts at once, except that it is a proposal the person finishes from the ticket when the connection lacks `workspace:act`, when you lack the permission to take that action directly at the client, or when CommandIT's content screen flags the text of a reply or a resolution summary, so the person checks it first. At Suggest it is a proposal. A project-stage move is a proposal unless the client's rule is Off, which refuses it. At Off it is refused and nothing is done. A reply that comes back `sent` was posted to the client's ticket. The emailed_to field lists the addresses selected for email, which may be none; whether one is delivered depends on the ticket's email dispatch. If a reply comes back proposed, do not resolve the ticket until the person has sent that reply from the ticket. Read the result's outcome and tell the person which happened. When `get_ticket_knowledge` is offered, say for each applied template whether it fitted, and write what should change only when you will not send a template suggestion. Decide that with step 8 before you call `resolve_ticket`.
7. When the job needs a website sign-in or a long run, hand the ticket to the AI technician with `hand_to_ai_technician`, and write the instruction as the steps a person would need. The call only assigns the ticket: the AI technician starts on its own afterwards, so tell the person it has not started yet. If the call is refused as ai_technician_unavailable, tell the person the reason it gives and work the ticket yourself.
8. **What did this ticket teach?** Read `get_ticket_knowledge` before you start and use it here. Most tickets teach nothing new. If this one did not, say so in one line and stop. If the tools below are not offered, tell the person what should change, and that reconnecting CommandIT adds them. Otherwise send each thing to one home:
   - A wrong or missing fact on a device or site: `correct_record`.
   - Something true of one device or site that has no field: `save_record_note`.
   - The steps should change for everyone: `suggest_template_change`, applies to everyone.
   - They should change for this client only: `suggest_template_change`, applies to this client.
   - The client gave a standing instruction: `suggest_client_rule`.
   - No template fits this kind of work, and it will come again: `suggest_new_template`.

   Send only what you saw on this ticket. Do not guess. Do not repeat what is already there. Never put a client's names, addresses or serial numbers in a template for everyone. Never send anything that signs someone in.
   Then tell the technician, one line each: what was saved, what waits for a reviewer, and anything you left out and why.

## Tools

- `search_tickets`: list the tickets you may see, 25 a page (`limit` up to 50), filtered by text, state, type, assignee or team, newest activity first.
- `search_ticket_text`: search one client's tickets, their updates and their tasks for words; up to 20 matches, each with a snippet.
- `get_ticket`: read one ticket by id or number, with the revision `update_ticket` takes.
- `get_attachment`: read a file attached to a ticket or one of its updates: its stored text, up to 50,000 characters with only the values the content screen flags removed, and a download link: a link CommandIT signs works for 5 minutes, and a file stored at an external link is handed out as that link, whose lifetime the external host sets.
- `list_ticket_updates`: a ticket's notes and history, newest first, 10 a page (`limit` up to 20), each row marked client visible or not. A note over 1,000 characters is cut and marked body_truncated; with `full` true the cut is at 4 KB.
- `list_ticket_tasks`: a ticket's tasks in their order, each with its status, assignee, due date and whether the client sees it.
- `find_ticket_templates` and `get_ticket_template`: the steps your team follows for this kind of ticket. Read them when the person asks how it is usually handled.
- `get_ticket_knowledge` and `search_knowledge`: the template, client differences, client rules, notes and lessons that bear on this ticket, and a search of them and of documents by words. Both need the "Suggest improvements" permission, which is the `knowledge:suggest` scope.
- `suggest_template_change`: suggest a better version of a template from what this ticket showed, for everyone or for this client only. It waits for a reviewer in the Knowledge Inbox, and nothing changes until they decide.
- `suggest_new_template`: suggest a template for a kind of request that no template covers, from how this ticket was solved. Look with `search_knowledge` first; when a template is close, suggest a change to it instead. It waits for a reviewer in the Knowledge Inbox.
- `suggest_client_rule`: suggest a rule staff must follow on every ticket of this client, such as who approves access. A fact about one device or site goes to `save_record_note`. It waits for a reviewer in the Knowledge Inbox.
- `correct_record`: correct the fields of a device or site of this client that are wrong, each with its right value. It is saved at once in the person's name when they may edit that record, and it can be undone on the ticket; otherwise it waits for a reviewer. The answer's outcome says which.
- `save_record_note`: write a note worth keeping about a device, a site or this client. On a device or site it is saved at once in the person's name when they may edit that record, and it can be undone on the ticket; otherwise, and always on a client, it waits for a reviewer. The answer's outcome says which.
- `list_ticket_vendor_cases`: the cases opened with a vendor for this ticket, with their status, summary and notes. Read it before you say a vendor has not been asked.
- `create_vendor_case`: record a case the team opened with a vendor for this ticket, and link it. The vendor id comes from `list_vendors`. It never contacts the vendor, and the client's ticket page shows the vendor, case number and the date it was opened. It needs `changes:edit`.
- `update_vendor_case`: change a case's number, link, summary, status or notes; notes replace the ones there. It needs `changes:edit`.
- `create_ticket`: open an Incident or Service Request, the default, for a client.
- `add_internal_note`: add a note the client never sees; it records that it came from this connected AI tool.
- `hand_to_ai_technician`: assign the ticket to the AI technician, with an instruction of 10 to 2,000 characters that is kept as a private note; its result says the ticket is assigned and has not started yet. It is refused as ai_technician_unavailable, with a `reason`, when no AI technician is hired, when more than one is, when it already has the ticket, when the client has opted out, when it is in Shadow mode, or when it is paused.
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
- `resolve_ticket`: resolve a ticket with a resolution summary, which is saved on the ticket; the client's resolution email does not carry it. When the tech asks you to tell the client the fix, send it with `reply_to_client` before `resolve_ticket`, because a closed ticket returns an error for a reply. If that reply comes back proposed, resolve only after the tech has sent it from the ticket. Its outcome is resolved, proposed or refused.

## Don't

- Don't write a reply to the client as an internal note; a reply is `reply_to_client`.
- Don't try to change a task the client sees; the change is refused.
- Don't look for a status field on `update_ticket`; a status change is `set_ticket_status`, and closing is `resolve_ticket`.
- Don't tell the person a reply went out or a ticket moved when the outcome is proposed; it waits for them in the ticket.
- Don't log time on a closed ticket; it takes none.
- Don't edit a document to record what a ticket taught; send it to its home in the last step.
- Don't put a client's names, addresses or serial numbers in a template for everyone.
- Don't send a suggestion and leave it out of your closing line to the technician.
