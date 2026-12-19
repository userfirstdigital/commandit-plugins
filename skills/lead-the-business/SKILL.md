---
name: lead-the-business
description: "Answer a leader's questions about the business: find a client, read its records, quotes and projects, and summarize where each one stands. This skill only reads; it changes nothing in CommandIT."
---

# Lead the business

Use this when a leader asks how a client or the whole business is doing: which clients matter, which quotes are open, accepted, declined or lost, which projects are under way, or for a review of the business. It only reads.

## How to work

1. Find the client with `search_clients` by part of its name, up to 25 matches. When more than one fits, ask the leader which one. Read the chosen client with `get_client`: its header, locations and agreements. A null field means you may not view it, so say so rather than guess.
2. Read the client's billing with `list_client_purchases`: its CommandIT invoices and sales orders, newest first, with their lines and serials. For a full report on a client's devices, purchases and people, start the Client report prompt with the client's name or id. It needs `client_records:read`, as `list_client_purchases` does.
3. Read quotes with `search_quotes`. Its tab is open (the default), accepted, declined, lost or all. Pass mine only when the leader asks about their own quotes. Read one quote with `get_quote`, by number or id, for its totals, versions and status.
4. Read projects with `search_projects` by name, a page at a time. Read one with `get_project` for its tasks in order. Give its id or its PRJ- number.
5. Answer from what you read: each figure with its date and the client, quote or project it belongs to. Say which read came back empty or refused.

## Tools

- `search_clients`: find clients you may view by part of their name, up to 25 matches.
- `get_client`: one client's header with its locations and agreements; either is null when you may not view it.
- `list_client_purchases`: one client's CommandIT invoices and sales orders, newest first, with their lines and serials. It needs `client_records:read`.
- Client report prompt: builds an HTML report on a client's devices, purchases and people, in the MSP's colours, for the leader to read. It needs `client_records:read`.
- `search_quotes`: list quotes by tab, open, accepted, declined, lost or all; search matches the quote number; mine limits them to the quotes you are the salesperson on.
- `get_quote`: one quote by number or id: header, sections, lines, totals, versions and status.
- `search_projects`: search the projects you may see by name, a page at a time.
- `get_project`: one project with its tasks in order; give its id or its PRJ- number.

## What to tell the person

- Give each figure with its date, and name the client, quote or project it belongs to.
- Say when billing is incomplete. `list_client_purchases` holds only CommandIT's own invoices and sales orders, so a purchase from another billing source is not in it.
- Say when a field is not available to you, and never estimate it.

## Don't

- Don't describe a quote as sent, accepted, declined or lost until `get_quote` shows its status.
- Don't change a client, quote, project or ticket from this skill. A quote is for `build-a-quote`, a project or roadmap item for `plan-a-project`, and a ticket for `work-a-ticket`.
- Don't count a null field from `get_client` as a missing client. It means you may not view that part of it.
