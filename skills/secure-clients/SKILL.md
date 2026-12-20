---
name: secure-clients
description: "Check a client's devices for exposure: find them, read each one's history and what CommandIT did on it, run read-only checks, record findings, and propose a change for a technician to confirm. Nothing changes on a device without that confirmation."
---

# Secure clients

Use this for a security question about a client's devices: which devices are exposed, what changed on one, whether a fix is needed, or how the fleet's protection looks. It reads and investigates. A change is only ever proposed.

## How to work

1. Find the device with `search_devices` by its name, up to 25 matches, then read it with `get_device`: its summary and the live checks it can run now. The live checks are null when you may not run them.
2. For the fleet picture, read `query_fleet_posture`: one row per device you can see, with disk encryption, firewall, antivirus, local administrators and users without MFA.
3. Read before you run anything live. `get_device_timeline` gives the stored history of changes, installs, updates and events. `get_agent_activity` shows what CommandIT itself did on the device, so you can tell whether CommandIT caused a change. `list_collectors` shows the live collectors the device supports now.
4. Open an investigation with `start_investigation` for the reason the person gave. Do it before any live check; each question gets its own.
5. Run one read-only check with `run_diagnostic`, a collector from `list_collectors`. If it is still running, fetch its result with `get_diagnostic_result`.
6. Record each conclusion with `record_finding`: a headline, the conclusion in one sentence, the hypothesis, its verdict, and the evidence it rests on, naming the diagnostic or timeline row it quotes.
7. A fix to one device is only ever `request_device_change`. It waits for a technician to confirm it in CommandIT. Check it with `get_device_change_status`. A fix across many devices is `plan_fleet_action`, which waits for a technician with approval rights. For terminal sessions and the rest of the change steps, follow the `investigate-a-device` skill.

## Tools

- `search_devices`: find devices in your working organization by name, up to 25.
- `get_device`: one device's summary, with the live checks it can run now; those are null when you may not run them.
- `query_fleet_posture`: the security posture of the devices you can see, one row per device: disk encryption, firewall, antivirus, local administrators and users without MFA.
- `get_device_timeline`: the stored history of changes, installs, updates and events; stored, not live.
- `get_agent_activity`: what CommandIT itself did on the device recently, its commands and agent updates.
- `list_collectors`: the live collectors this device supports now, with their parameters.
- `start_investigation`: open an investigation on a device for the person's reason.
- `run_diagnostic`: run one read-only live diagnostic, a collector from `list_collectors`. Waits up to a minute.
- `get_diagnostic_result`: the result of a live diagnostic that is still running.
- `record_finding`: record one finding with its verdict and the evidence it rests on.
- `request_device_change`: propose a script for the technician to run on one device; nothing runs until the technician confirms it in CommandIT.
- `get_device_change_status`: a change proposal you made: pending, confirmed, declined or expired, and its output once confirmed.
- `plan_fleet_action`: propose one command for up to 500 devices, or the matches of a posture query, as a fleet run; it waits for a technician with approval rights in CommandIT.
- `list_security_events`: the security events at one client, with filters for device, category, escalation, `since` and `until`; one page, with has_more.
- `get_security_event`: one security event by its id, with its category.
- `list_threat_indicators`: the active threat indicators in the workspace's own list, matched on `q` and filtered by `type`.
- `get_training_status`: the security-awareness training status of the MSP's own staff.

The read and investigation tools need `device_investigation:read`. The change tools, `request_device_change`, `get_device_change_status` and `plan_fleet_action`, need `device_investigation:request_change`.

The four security tools need `security:read`.

## The week's review

For a review of the week, use the security tools for three things:

- Events since a date: `list_security_events` with `since`, a UTC date-time such as 2026-01-31T00:00:00Z. Read one event with `get_security_event` when a line needs its detail.
- The active indicators of a type: `list_threat_indicators` with `type`, and `q` to narrow it.
- Staff behind on training: `get_training_status`.

Events are read one client per call. Take the clients the person names, or those `query_fleet_posture` or `list_alerts` shows; where you have only a client's name, find its id with `search_clients`. Call `list_security_events` once for each client, and say which clients were covered.

Training status covers the MSP's own staff, not the clients' users.

This plugin has no reputation lookup. The indicators are the workspace's own list, so do not present one as a reputation verdict on a value.

## What to tell the person

- Say which facts came from the stored timeline and which from a live check you ran, and when.
- Say a change is waiting for the technician until `get_device_change_status` shows it confirmed. Then give its output.
- Say when a value is not available to you, and never estimate it.

## Don't

- Don't run a live check before `start_investigation` has opened the investigation.
- Don't call a device exposed or safe from the timeline alone; run the check, then record the finding.
- Don't propose a change by any route but `request_device_change` for one device or `plan_fleet_action` for many.
- Don't tell the person a change has run, or a fleet run has started, when it only waits for approval.
