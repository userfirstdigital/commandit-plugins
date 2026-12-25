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
5. For how the service is doing, read the service reports over one date window, `YYYY-MM-DD` bounds at most 365 days apart. Start with `get_ticket_volume_report` and `get_aging_tickets_report` for volume and aging, then `get_sla_compliance_report` and `get_quality_report` for SLA and quality, then `get_tech_utilization_report` for utilization. Before a client meeting, read `get_client_summary_report` for that client over the same window. The reports need `insights:read`, and each one also needs its own report permission; a report you may not see is refused, so say which one it was.
6. For the business's own numbers and plans, call `list_scorecard_measures` for the measure keys, targets and owners, then `get_scorecard_weeks` for up to 5 measures over up to 52 weeks. The active agreement count and monthly recurring revenue are two of the measures. Read the quarter with `list_quarter_goals`, and what stands in the way with `list_business_problems`. A null week, or a measure with no source, is unknown: give the reason the read gives, and never call it zero. These need `business:read`.
7. Answer from what you read: each figure with its date and the client, quote or project it belongs to. Say which read came back empty or refused.

## Tools

- `search_clients`: find clients you may view by part of their name, up to 25 matches.
- `get_client`: one client's header with its locations and agreements; either is null when you may not view it.
- `list_client_purchases`: one client's CommandIT invoices and sales orders, newest first, with their lines and serials. It needs `client_records:read`.
- Client report prompt: builds an HTML report on a client's devices, purchases and people, in the MSP's colours, for the leader to read. It needs `client_records:read`.
- `search_quotes`: list quotes by tab, open, accepted, declined, lost or all; search matches the quote number; mine limits them to the quotes you are the salesperson on.
- `get_quote`: one quote by number or id: header, sections, lines, totals, versions and status.
- `search_projects`: search the projects you may see by name, a page at a time.
- `get_project`: one project with its tasks in order; give its id or its PRJ- number.
- `get_ticket_volume_report`: tickets opened and closed over one window, by day, week or month; a team filter narrows it to that team. It needs `insights:read`.
- `get_aging_tickets_report`: open tickets grouped into age brackets, with the average, median and oldest age, and a page of them. It needs `insights:read`.
- `get_sla_compliance_report`: response and resolution SLA compliance over one window, with the trend and a page of breaches. It needs `insights:read`.
- `get_tech_utilization_report`: each technician's logged and scheduled hours and utilization over one window, with a summary. It needs `insights:read`.
- `get_work_share`: how much of the team's work goes through AI, per person, last 7 or 30 days: the ticket updates each person wrote, split into those a connected AI wrote and the rest, and their recorded AI tool calls. Leave out user_id for the whole team. It needs `insights:read` and `reports.tech_utilization.read`, for anyone's row, your own included.
- `get_quality_report`: quality measures over one window, by day, week or month, with the escalation figures, for the teams you name. It needs `insights:read`.
- `get_client_summary_report`: one client's tickets, average resolution hours, response and resolution attainment and top categories over one window; give its id. It needs `insights:read`.
- `list_scorecard_measures`: the scorecard's measures, with what each means, its source, latest stored week, targets and owners, and the teams. It needs `business:read`.
- `get_scorecard_weeks`: the stored weekly values of 1 to 5 measures, for the company or one team. It needs `business:read`.
- `list_quarter_goals`: one quarter's goals with progress, milestones and this week's check-in. It needs `business:read`.
- `list_business_problems`: the problems the team raised, with votes and the latest decision. It needs `business:read`.

## What to tell the person

- Give each figure with its date, and name the client, quote or project it belongs to.
- Say when billing is incomplete. `list_client_purchases` holds only CommandIT's own invoices and sales orders, so a purchase from another billing source is not in it.
- Say when a field is not available to you, and never estimate it.

## Don't

- Don't describe a quote as sent, accepted, declined or lost until `get_quote` shows its status.
- Don't change a client, quote, project or ticket from this skill. A quote is for `build-a-quote`, a project or roadmap item for `plan-a-project`, and a ticket for `work-a-ticket`.
- Don't count a null field from `get_client` as a missing client. It means you may not view that part of it.
