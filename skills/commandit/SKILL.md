---
name: commandit
description: "What CommandIT is and how this connection acts in it: as the signed-in person, under their permissions and audited; anything a client would see waits as a proposal unless the client's AI action rules let it happen at once; finding clients and records."
---

# CommandIT

CommandIT runs an MSP's clients, tickets, devices, quotes and projects. Read this skill first when you are unsure what a call will do, or when a tool you expected is missing.

## How calls work

1. Every call acts as the person who signed in to this connection, with that person's permissions, and is audited under their name.
2. A tool you cannot see may be one whose scope this connection does not hold, or one whose capability is not available for this account. Tell the person which tool you needed; do not look for another route to the same thing.
3. Anything a client would see is a proposal, unless this connection holds `workspace:act` and the client's AI action rules let it happen at once. The call's answer says which happened. A proposal waits in **Profile → Connected AI tools** (and at the proposal link the answer gives) for the person to send or apply it. Check on it with `get_proposal_status`.
4. The connection is limited to 60 tool calls a minute. Past that the server answers 429 with a Retry-After; wait that long before calling again.

## Scopes

This connection holds some or all of these scopes:

- `device_investigation:read`: run read-only checks on devices you can reach.
- `device_investigation:request_change`: propose a device change for a technician to confirm in CommandIT.
- `device_investigation:terminal`: open terminal sessions on devices; a person approves each one where your AI action rules say Ask.
- `ai_actions:request`: Ask CommandIT to run actions on devices and Microsoft 365, such as restarting a service or letting a blocked user sign in again. Each client's AI action rules decide: Off refuses; Suggest asks first, and for three low-risk actions your yes can come through this AI tool, where CommandIT can't tell it from the AI's own; Do it and tell me runs it at once.
- `workspace:read`: read devices, documents, tickets, ticket templates, change requests, vendor cases, vendors, people, projects, leadership requests, roadmap items, proposals, proposal templates and quotes, as you can.
- `workspace:edit`: make internal changes: notes, ticket fields, tasks, your time, draft quotes, leadership requests, ticket links and revisit dates on opportunities, proposal templates, and roadmap items and their proposals while they are internal. It sends nothing to a client, but a ticket or leadership request it opens can show in the client's portal.
- `workspace:propose`: reply to clients, move and resolve tickets through `reply_to_client`, `set_ticket_status` and `resolve_ticket`, as proposals the person reviews, and prepare a quote with `propose_quote_send`. Also plan a bulk ticket change and draft a ticket rule, without making them.
- `client_records:read`: read client records for reports, including retired devices, purchases, invoices and people's licences, what the distributor bills your company, with your costs, and Leadership opportunities, such as what is due for replacement.
- `operations:read`: read alerts, patch and backup status, and the team schedule for the clients you can see, and your automations with their runs.
- `knowledge:read`: search and read the documents you can see.
- `passwords:read`: find the passwords you can see by any detail except the secret. The password itself and its one-time code are never returned.
- `security:read`: read security events, threat indicators and staff security-awareness training, as you can.
- `insights:read`: read the service reports you can see: ticket volume, ageing, SLA, utilization, quality, client summaries and how much work goes through connected AI.
- `workspace:act`: attach files to tickets as internal files, and let a reply, a status change or a resolution happen at once where the client's AI action rules allow it.
- `workspace:tasks`: manage your to-do and tasks: add, change, finish and delete them, give them to colleagues and follow them. Nothing it does reaches a client.
- `business:read`: read the scorecard, quarterly goals, business problems and approvals, and which record sources each client has, as you can.
- `coaching:read`: read coaching assessments, scores and action items: your own, and those of people whose coaching you can see.
- `knowledge:suggest`: read the ticket templates, client differences, client rules, notes and lessons you can see, suggest better ones for a reviewer, and correct or add a note to a device or site you may edit. Nothing it does reaches a client.
- `changes:edit`: create and edit change requests and vendor cases, without emailing the client. The client can read a change request's title and description in the client portal. When a person submits it for approval, the client's approvers are emailed its title, reason, type, risk and planned start. A device linked to a change request shows by name in the client portal to people at the client who may see that device, and the client's approvers see the planned start and end. A vendor case linked to a ticket they can see shows its vendor, case number and the date it was opened on their ticket page.

## Finding clients and records

- `search_clients`: find clients you may view by part of their name, up to 25 matches.
- `get_client`: one client's header with its locations and agreements; either is null when you may not view it.
- `list_client_contacts`: the contacts a quote may name for a client, its own and its confirmed tenant-root contacts.
- `list_record_options`: the ids and names a write tool takes: ticket priorities, statuses and work types, task statuses and project stages.
- `get_proposal_status`: whether a proposal you made is open, used, dismissed or expired, and its result once the person has sent it.
- `get_client_source_coverage`: which record sources a client has (tickets, notes, chat, calls, call transcripts, meetings, knowledge documents, devices, SentinelOne, Intune, IT Glue, the Microsoft 365 directory and licences, Cloud PCs and client mailboxes), how fresh each one is, and why one is empty. It needs `business:read` and `workspace:read`. Read it before you say a client has no record of something: a source that is unavailable, failing or not connected is unknown, not empty.

## Approvals

These read only. The person answers a request in CommandIT.

- `list_my_pending_approvals`: the approval requests waiting for your own answer. It needs `business:read`.
- `get_approval`: one approval request with its stages, answers, questions and decision. It needs `business:read`.
- `list_ticket_approvals`: the approval requests raised on one ticket, and who has not answered yet.

## Change requests and vendor cases

The reads need `workspace:read`. The writes need `changes:edit`, and take an **idempotency_key**: repeat a call with the same one and it writes once.

- `list_change_requests`: the change requests you may see across clients, by scheduled start, with status, risk level and window.
- `get_change_request`: one change request with its plans, risk assessment, approvals, affected devices and tasks. It needs your own right to view change requests, not only to see them in the list.
- `list_vendor_cases`: the cases the team opened with vendors, newest first, across tickets.
- `get_vendor_case`: one vendor case and the records it is linked to.
- `list_ticket_vendor_cases`: one ticket's vendor cases, with their notes. CommandIT keeps no messages with the vendor: do not say what the vendor answered unless the summary or the notes say it.
- `list_vendors`: the vendors on file, by name. `create_vendor_case` takes the id.
- `create_change_request`: open a change request for a client, with its plans, risk and planned dates. The connected person is the requester. The client can read its title and description in the client portal. When a person submits it for approval, the client's approvers are emailed its title, reason, type, risk and planned start. Write the title, description and reason for the client to read.
- `update_change_request`: change its texts, plans, type, risk or dates. The client can read the title and description in the portal. When a person submits it for approval, the client's approvers are emailed its title, reason, type, risk and planned start. Read it first: when it is with its approvers or approved, ask the person before you edit it. The approvers see the edit, the client's own approvers included, and it does not reset the approval. While it is Pending Approval its type cannot change: a person settles the approval in CommandIT first, or you leave the type as it is. On a software upgrade the planned start sets the install time if the install job is not scheduled yet, and does not move a job that already exists.
- `link_change_request`: link a change request to a ticket or to an item it affects. A linked device shows by name in the client portal to people at the client who may see that device, and the client's approvers see the planned start and end. When a person submits the change for approval, the client's approvers are emailed its title, reason, type, risk and planned start. Check that it is the right device, and say this to the person before you link it.
- `create_vendor_case`: record a case the team already opened with a vendor. Name the ticket it is about, so it is filed with that ticket's client.
- `update_vendor_case`: change a case's number, link, summary, status or notes. Notes replace the ones there.
- `link_vendor_case`: link a case to a ticket of the same client.

No tool contacts a vendor, and no tool submits, approves or carries out a change: the person does that. The client's ticket page shows the vendor, case number and opened date of an open case linked to their ticket, so say so before you link one. When dates are refused as outside the change window, pick a time inside it, or ask a person to override it in CommandIT.

## Ticket templates

These need `workspace:read` and read only. Opening a ticket from a template is the person's own step in CommandIT.

- `find_ticket_templates`: the ticket templates (playbooks) you may see, with how many steps and questions each has.
- `get_ticket_template`: one template with its steps, questions and the ticket text it writes.

## Bulk changes and ticket rules

These need `workspace:propose`. They change nothing and save nothing, so never say the change or the rule is made.

- `plan_ticket_bulk_change`: what one change would do to up to 100 tickets. Show the person the tickets, the ones left out with the reason, and the number of client emails. They make the change from the ticket list in CommandIT.
- `draft_ticket_rule`: a ticket rule in plain words, tried on one ticket. The person creates it on the ticket rules page in CommandIT.

## Coaching

These need `coaching:read` and read only. Coaching is private staff information: share it only with the person who asked, and never put it in a ticket, a note or anything a client reads.

- `get_team_coaching_overview`: the latest skill scores of the technicians whose coaching you may see.
- `get_coaching_history`: one person's assessments and open action items, or your own when you name no one. When it finds nothing, say you found none or cannot see it. Do not guess which.

## Ticket knowledge

These need `knowledge:suggest`. The first two read only. The others put back what a ticket taught, and each names the ticket it comes from. Never put sign-in details or keys in their text; they are refused.

- `get_ticket_knowledge`: the template, client differences, client rules, notes and lessons that bear on one ticket.
- `search_knowledge`: find templates, client rules, notes, lessons and documents by words.
- `suggest_template_change`: suggest a better version of a template, for everyone or for one client. It waits for a reviewer.
- `suggest_new_template`: suggest a template for a kind of request that none covers. It waits for a reviewer.
- `suggest_client_rule`: suggest a rule staff follow on every ticket of the client. It waits for a reviewer.
- `correct_record`: correct wrong fields of a device or site. It is saved at once in the person's name when they may edit the record; otherwise it waits for a reviewer.
- `save_record_note`: write or replace a note on a device, site or client. On a device or site the person may edit, it is saved at once in their name; otherwise, and always on a client, it waits for a reviewer.

## Leadership opportunities

An opportunity is a gap CommandIT found at a client: something missing against its spec or your standard, or something due for replacement. Reading them needs `client_records:read`; linking a ticket and setting a revisit date also need `workspace:edit`.

- What is due for replacement: `list_opportunities` for that client, with the source kind lifecycle. `get_opportunity` gives one gap in full, with the devices or people it affects.
- `get_telemetry_gaps` names the clients and areas CommandIT cannot measure yet. Say so before you call a client clean.
- `get_area_matrix` compares clients by service area.
- `link_opportunity_ticket` ties the ticket that does the work, `unlink_opportunity_ticket` unties it, and `set_opportunity_revisit` sets the date to look again, or clears it with null.

## Distributor purchases

These need `client_records:read` and read CommandIT's synced copy of Pax8. They show what your company pays: never put a cost in anything a client reads. An empty list can also mean the distributor is not connected, so say that you found none, not that there are none.

- `list_distributor_subscriptions`: subscriptions for every client or one, with seats, status, terms, price and your cost.
- `list_distributor_orders`: one client's orders with the distributor.
- `list_distributor_invoices`: the invoices the distributor sent your company.
- `get_distributor_invoice`: the lines of one of those invoices, by client company.
- `list_distributor_margins`: revenue, cost and margin by client, product and month. Never add up amounts in different currencies.
- `check_distributor_seats`: the seats bought beside the seats Microsoft 365 reports. `matched` means both sides have the license, not that the numbers agree.

## Automations

These need `operations:read` and read only. They never show an automation's scripts, variables or settings.

- `list_automations`: the active automations and what each is for.
- `get_automation`: one automation with its steps, triggers and next run.
- `list_automation_runs`: recent runs with their outcome and error, for the last 7 days unless you give days.

## Client reports

These need `client_records:read`. Each list returns pages: pass its next_cursor back until it is null.

- `list_client_devices`: one client's devices, retired ones included, with last-seen dates, the last user, warranty and, when you may see it, the purchase.
- `list_client_purchases`: one client's CommandIT invoices and sales orders, newest first, with their lines and serials.
- `list_client_people`: one client's contacts, with each person's Microsoft 365 account and licences when you may see them.
- `get_branding`: the MSP's name, colours and logo link, for the report's header.

## Finding a sign-in

These need `passwords:read`. They show only what the person can see in the vault, and the secret itself is never returned.

- `search_passwords`: find a stored password by any words in its name, username, web address, notes, tags, folder, type or client. The password itself is never returned: give the person the row's `link`, and they sign in from their own browser.
- `get_password_details`: one stored password's whole notes and other details. The password itself is never returned.

When a job needs a sign-in, search for it, send the link and wait for the person to say they are in. Do not ask them to paste a secret into the chat: a secret is never returned by a tool and never belongs there.

## Microsoft 365

These need `client_records:read`. The users list returns pages: pass its next_cursor back until it is null. Both lists show the last synced data and change nothing in Microsoft 365. When a client is reported as not connected, say it is not connected, not that it has no licences or users.

- `list_m365_licences`: one client's Microsoft 365 licences, with the total, how many are assigned and how many are free. A client with no connected tenant is reported as not connected, with an empty list. Read it before you suggest a licence change.
- `list_m365_users`: one client's active directory users, guests included, with their licence part numbers and the CommandIT person each is matched to (null when none). last_synced_at says when the directory was last read.

## Actions

These need `ai_actions:request`. Each request runs one action on a device or in Microsoft 365, under the client's AI action rules.

- Before a software, licence or group action, call `list_ai_action_options` and use an id it returns. Software packages are candidates; `request_ai_action` decides whether one fits the device.
- Call `request_ai_action` with the action_key, the device or the client and directory user, and a one-line `reason` the technician reads on the record.
- If the answer is waiting_for_approval, read its answer_with and act on it:
  - chat: say why, in your own words. Then ask the technician the question from the result, word for word, with your own question tool, offering Yes and No. Send what they chose with `answer_ai_action`, as `yes` or `no`. If you have no question tool, ask in plain text and wait for their answer.
  - own_page: say why, give the technician the link from the result, and carry on with other work. Do not ask for a yes in this chat.
  - second_person: say that someone else has to approve it, and give the link.
- If the technician says they do not want a waiting action after all, whatever its answer_with, send `no` with `answer_ai_action`. A no ends any of their waiting actions; only a yes is limited to chat.
- A waiting result without answer_with is an old one sent again. Read `get_ai_action_status` first, and go by what it says.
- If nobody is there to answer, do not answer for them. Leave the question open, go on with what does not depend on it, and list the open questions at the end of your reply.
- On answer_in_commandit, give the technician the link from the refusal's details, and say who answers there: the technician if the details say "you", or a colleague if they say "someone_else".
- On run_limit, say so, and stop asking for answers.
- After `ran` or `started`, check with `get_ai_action_status`. Say the action worked only when its status is `succeeded`.
- Note the outcome with `add_internal_note` so it is on the record.

## Don't

- Don't report a proposal as done until `get_proposal_status` shows it used.
- Do not ask a person to paste a login, a key or a token into a call.
- Don't retry a call the server refused for the rate limit before its Retry-After has passed.
- Don't treat a missing tool as a fault to work around; it can mean its scope is not granted or its capability is not available for this account.
