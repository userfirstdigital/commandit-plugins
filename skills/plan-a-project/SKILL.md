---
name: plan-a-project
description: "Read CommandIT projects and work the internal roadmap: create, update, move, snooze and wake items, and attach a quote to an item's proposal."
---

# Plan a project

Use this to read a project and its tasks, or to shape the internal roadmap: items created in Draft, moved between internal stages, snoozed, and given a quote.

## How to work

1. Find the project with `search_projects`, then read it with `get_project` for its tasks in order. Give its id or its PRJ- number.
2. Find roadmap items with `list_roadmap`, for an organization or one stage, a page at a time. Read one with `get_roadmap_item`.
3. Create an item with `create_roadmap_item`; it starts in Draft, and each call makes a new item, so look first.
4. Change its fields with `update_roadmap_item`, and move it between internal stages with `move_roadmap_stage`.
5. Snooze it until a date-time with `snooze_roadmap_item`, and wake it with `wake_roadmap_item`. An item that is not snoozed is refused.
6. Attach a quote to the item's proposal with `attach_quote_to_roadmap_item`, which takes the quote's id or number.

## Tools

- `search_projects`: search the projects you may see by name, a page at a time.
- `get_project`: one project with its tasks in order; give its id or its PRJ- number.
- `list_roadmap`: the roadmap items of an organization, or in one stage, a page at a time.
- `get_roadmap_item`: one roadmap item with its stage and its proposal; give its id or its RDM- number.
- `create_roadmap_item`: create a roadmap item in Draft, an internal stage, for an organization.
- `update_roadmap_item`: change the fields of an internal roadmap item; name at least one field.
- `move_roadmap_stage`: move an internal roadmap item to another internal stage; a client-facing stage is refused.
- `snooze_roadmap_item`: snooze an internal roadmap item until an ISO 8601 date-time.
- `wake_roadmap_item`: wake a snoozed internal roadmap item.
- `attach_quote_to_roadmap_item`: attach a quote to the proposal of an internal roadmap item.

## Don't

- Don't move an item to a client-facing stage; the call is refused.
- Don't create a second item to change the first; `update_roadmap_item` changes it.
- Don't expect a roadmap change to reach a client; these tools change CommandIT only.
