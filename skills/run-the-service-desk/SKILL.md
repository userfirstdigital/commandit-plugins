---
name: run-the-service-desk
description: "Run the service desk for a manager: read the queue by state and team, rank tickets by priority and due date, check proposals a technician has yet to finish, and build a client report. Reads, plus the internal work named in its steps."
---

# Run the service desk

Use this for a service-desk manager's questions: what is open in the queue, which tickets need attention first, which proposals still wait for a technician, and what a client's report shows. It reads. The changes it points to belong to other skills.

## How to work

1. Read the queue with `search_tickets`: state open, active, closed or all, the team (`mine` or a team id), an assignee (`me` or a user id), and a type. It returns 25 a page by default, newest activity first; `limit` takes up to 50. Pass page for the next one.
2. The queue has no priority filter. Each row already has the ticket's priority, status, due date, created date and assignee, so rank from the rows. With with_last_update set to true, each row also has the latest note's author, time and a short excerpt. Open a ticket with `get_ticket` only when its description or full history decides something.
3. Rank the tickets the manager asked about by priority and due date, and say how you ranked them.
4. For a ticket that needs a new holder, a note or a new priority, follow `dispatch-the-team`. For a reply, a status change or a resolution, follow `work-a-ticket`.
5. Proposals have no list tool. A reply or status change a team member made for a client waits as a proposal in **Profile → Connected AI tools** until a technician sends or applies it. Check one you made by its id with `get_proposal_status`, which shows whether it is open, used, dismissed or expired.
6. For a client report, start the Client report prompt with the client's name or id. It reads the client's devices, purchases and people, and builds the report in the session. It needs `client_records:read`. It leaves the session only when the person asks to send it to the client; that is `reply_to_client`, from `work-a-ticket`, and it may come back proposed.

## Tools

- `search_tickets`: list the tickets you may see, 25 a page (`limit` up to 50), filtered by search text, state, type, assignee or team, newest activity first. Each row has the priority, status, due date, created date and assignee; with_last_update adds the latest note's author, time and excerpt.
- `get_ticket`: read one ticket: its status, priority, type, assignee, team, due date and revision.
- `list_record_options`: the ids and names a ticket write takes, such as the priorities and statuses.
- `get_proposal_status`: a proposal you made: its state (open, used, dismissed or expired), and its result once it has been sent. Only your own proposals are readable.
- Client report prompt: builds an HTML report on a client's devices, purchases and people, in the MSP's colours. It needs `client_records:read`.

Reads of tickets need `workspace:read`. `get_proposal_status` needs `workspace:propose`.

## Alerts, patches and backups

Read these with the operations tools. Each needs `operations:read` and the person's own right to see that data. Where one is refused, say which.

- `list_alerts`: the alerts you may view, 25 a page by default (100 at most), filtered by organization, device, severity or status. Pass page for the next one.
- `get_alert`: one alert with its device, ticket and its first 50 actions. actions_has_more says when more exist.
- `get_device_patches`: one device's active patches, most recently seen first, 50 by default.
- `get_patch_compliance`: an organization's patch compliance report and its policy compliance. A part is null when you may not view it.
- `list_patch_exposure`: the devices in an organization with their patch exposure age, up to 50 by default (200 at most). has_more says more devices exist.
- `list_backup_exceptions`: an organization's backup exceptions, 10 a page by default.
- `get_backup_coverage`: backup coverage for one organization, or for every client you may view.
- `get_device_backup_status`: one device's backup job statuses, 20 by default.

## Changes, vendor cases and automations

- `list_change_requests`: the change requests you may see, by scheduled start. Give the scheduled window to see what is planned for a week. It needs `workspace:read`.
- `list_vendor_cases`: the cases open with vendors across tickets, newest first. It needs `workspace:read`.
- `plan_ticket_bulk_change`: what one change would do to a list of tickets, with the ones it would leave out. It changes nothing: the person makes the change from the ticket list in CommandIT. It needs `workspace:propose`.
- `get_team_coaching_overview`: the latest coaching scores of the technicians the person may see. It needs `coaching:read`.
- `check_distributor_seats`: the seats bought through the distributor beside the seats Microsoft 365 reports, for every client or one. It needs `client_records:read`.
- `list_automation_runs`: automation runs, newest first. Give status failed to see what broke; it covers the last 7 days unless you give days. It needs `operations:read`.

## What to tell the person

- Say which page of the queue you read and whether more pages remain. One page is not the whole queue.
- Give counts by state from the pages you read, and say that the priority of each ticket came from its `search_tickets` row.
- Report a proposal by the state `get_proposal_status` shows. `open`: it waits for a technician in Profile → Connected AI tools. `used`: it was sent. `dismissed` or `expired`: nothing was sent and nobody is working on it.

## Don't

- Don't open every ticket in a queue one by one; use the rows.
- Don't say a proposal is done while it waits in Profile → Connected AI tools. Say it is done only when `get_proposal_status` shows it used.
- Don't send a report to the client on your own initiative. That is `reply_to_client`, and only when the person asks for it.
- Don't read a proposal as sent from the queue or from a ticket's history. Only `get_proposal_status` shows its state.
