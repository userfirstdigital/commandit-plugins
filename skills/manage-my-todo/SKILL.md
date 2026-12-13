---
name: manage-my-todo
description: "Find a colleague, read the person's My to-do, add a to-do or pin one to it, give a to-do to a colleague, change, finish or remove a row, and follow or stop following a task. Nothing these tools do reaches a client."
---

# Manage my to-do

Use this when the person asks about their to-do list, wants a to-do added or pinned, wants a to-do given to a colleague, or wants a row changed or removed, or a task followed or unfollowed.

## How to work

1. Read the list with `list_my_todo` first. Each row has an entry id, which `update_todo` and `remove_todo` take.
2. To give a to-do to someone else, find them with `find_colleague` before you write anything. Use the user id it returns.
3. If two people match the name, ask the person which one. Tell them apart by job title. Do not guess.
4. Make the change: `add_todo` for a new to-do, `pin_to_my_todo` for an existing task, ticket or alert, `update_todo` to move, finish or change a row, `remove_todo` to take one off, and `follow_task` to follow a task or stop following it.
5. Tell the person what happened, from the answer. A give says the colleague was told in the app. A refusal says what is missing.

## Tools

- `list_my_todo`: reads the person's My to-do. The `mine` view is the list and is the default; it can be filtered to today, week, later, done or all. The `tray` view is what is suggested for the list, with the reason. The `watching` view is the tasks the person follows.
- `find_colleague`: finds people on the person's own staff by part of a name. Each match has a user id and a job title, which is blank when none is set. It shows no email or phone.
- `add_todo`: adds a to-do for the person, on a list. Give a colleague's user id as the owner to hand it to them. A to-do given to a colleague goes on nobody's list, and they are told in the app.
- `pin_to_my_todo`: puts a task, a ticket or an alert the person can see on their list. It can also pin an action item the person owns or wrote, one from a meeting they facilitate, or one owned by someone they support. Pinning one already there moves it. It changes only the person's list, not the record. An alert can be pinned only when the connection also has the device checks scope; without it the alert answers NOT_FOUND.
- `update_todo`: moves a row to a list and a position, finishes or unfinishes it, and sets or clears its reminder. For an action item it also changes the title, notes or due date, or hands it to a colleague. Only the owner or the writer changes an action item's fields. It never finishes a ticket's task the client sees, or one whose finishing reaches the client: that is finished on its ticket.
- `remove_todo`: takes a row off the person's list. The task, ticket, alert or action item stays. An action item is deleted for everyone only with `drop` set to true, and only an action item can be dropped.
- `follow_task`: follows a ticket's or project's task, or stops following it with `follow` set to false. A followed task shows in the `watching` view of `list_my_todo`. Following sends no notifications. A to-do the person owns cannot be followed.

## When a tool is missing

If none of these tools is offered, the connection does not have the "Manage your to-do and tasks" permission, which is the `workspace:tasks` scope. Tell the person to remove CommandIT from their AI tool, add it again, and tick that permission. Do not look for another route to the same thing.

## Don't

- Don't give a to-do to a colleague before `find_colleague` has found them.
- Don't guess between two people with the same name. Ask, and use their job titles.
- Don't drop an action item unless the person wants it deleted for everyone. A plain remove only takes it off their list.
- Don't retry a refused change until the cause is put right.
