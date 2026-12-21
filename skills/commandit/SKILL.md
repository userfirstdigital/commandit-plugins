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
- `workspace:read`: read devices, documents, tickets, people, projects, roadmap items, proposals and quotes, as you can.
- `workspace:edit`: make internal changes: notes, ticket fields, tasks, your time, draft quotes, and roadmap items and their proposals while they are internal. Nothing it does reaches a client.
- `workspace:propose`: reply to clients, move and resolve tickets through `reply_to_client`, `set_ticket_status` and `resolve_ticket`, as proposals the person reviews, and prepare a quote with `propose_quote_send`.
- `client_records:read`: read client records for reports, including retired devices, purchases, invoices and people's licences.
- `operations:read`: read alerts, patch and backup status, and the team schedule for the clients you can see.
- `knowledge:read`: search and read the documents you can see.
- `security:read`: read security events, threat indicators and staff security-awareness training, as you can.
- `insights:read`: read the service reports you can see: ticket volume, ageing, SLA, utilization, quality, client summaries and how much work goes through connected AI.
- `workspace:act`: attach files to tickets as internal files, and let a reply, a status change or a resolution happen at once where the client's AI action rules allow it.
- `workspace:tasks`: manage your to-do and tasks: add, change, finish and delete them, give them to colleagues and follow them. Nothing it does reaches a client.

## Finding clients and records

- `search_clients`: find clients you may view by part of their name, up to 25 matches.
- `get_client`: one client's header with its locations and agreements; either is null when you may not view it.
- `list_client_contacts`: the contacts a quote may name for a client, its own and its confirmed tenant-root contacts.
- `list_record_options`: the ids and names a write tool takes: ticket priorities, statuses and work types, task statuses and project stages.
- `get_proposal_status`: whether a proposal you made is open, used, dismissed or expired, and its result once the person has sent it.

## Client reports

These need `client_records:read`. Each list returns pages: pass its next_cursor back until it is null.

- `list_client_devices`: one client's devices, retired ones included, with last-seen dates, the last user, warranty and, when you may see it, the purchase.
- `list_client_purchases`: one client's CommandIT invoices and sales orders, newest first, with their lines and serials.
- `list_client_people`: one client's contacts, with each person's Microsoft 365 account and licences when you may see them.
- `get_branding`: the MSP's name, colours and logo link, for the report's header.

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
