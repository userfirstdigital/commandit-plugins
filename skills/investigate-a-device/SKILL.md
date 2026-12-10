---
name: investigate-a-device
description: "Run a device investigation from symptom to finding: start it, read before any live diagnostic, record findings, and propose a change only as a request the technician approves; fleet questions too."
---

# Investigate a device

Use this for why a device failed or is faulty, what changed on it, or a fleet question such as which devices fail a security check. The `investigate_device` prompt walks the same steps.

## How to work

1. Find the device with `search_devices`, then read it with `get_device`: its summary and the live checks it can run now.
2. Open an investigation with `start_investigation` for the reason the technician gave. Call it before any diagnostic, and open one for each question; diagnostics and findings attach to it.
3. Read before you run anything live: the stored history with `get_device_timeline`, what CommandIT itself did with `get_agent_activity`, and the collectors the device supports with `list_collectors`.
4. Run a live check with `run_diagnostic`, and fetch its result with `get_diagnostic_result` if it is still running. When no collector answers the question, use `run_device_read`, one read-only pipeline, only if it is offered to you; a missing `run_device_read` can mean its scope was not granted or its capability is not available for this account.
5. Record each conclusion with `record_finding`: a headline, the conclusion in one sentence, the hypothesis, its verdict, and the evidence it rests on.
6. A change to one device is only ever `request_device_change`, which the technician approves in CommandIT. Check its outcome with `get_device_change_status`.
7. For a fleet question, read the checks with `query_fleet_posture`. To act on many devices, use the fleet path instead: `plan_fleet_action` proposes one command as a fleet run and returns its id and status. Nothing runs yet; the run waits for a technician with approval rights in CommandIT, and each device runs only after that. No tool here reports a fleet run's later status, so give the person the run id and say it is waiting for approval.

## Tools

- `search_devices`: find devices in your working organization by name, up to 25.
- `get_device`: one device's summary, with the live checks it can run now; those are null when you may not run them.
- `get_device_timeline`: the stored history of changes, installs, updates and events; stored, not live.
- `get_agent_activity`: what CommandIT itself did on the device recently, its commands and agent updates; use it to check whether CommandIT is the cause.
- `start_investigation`: open an investigation on a device for the technician's reason; a question about a fault needs one before you answer.
- `list_collectors`: the live collectors this device supports now, with their parameters, and the PowerShell host and its allowlist.
- `run_diagnostic`: run one read-only live diagnostic, a collector from `list_collectors` or, where the grant allows, a restricted PowerShell script. Waits up to a minute.
- `get_diagnostic_result`: the result of a live diagnostic that is still running; waits up to 20 seconds on the device.
- `run_device_read`: one read-only pipeline on a Linux device, with no network and no writes, when no collector answers the question and it is offered to you.
- `record_finding`: record one finding with its verdict and the evidence it rests on, each item naming the diagnostic or timeline row it quotes.
- `query_fleet_posture`: the security posture of the devices you can see, one row per device: disk encryption, firewall, antivirus, local administrators and users without MFA.
- `plan_fleet_action`: propose one command for up to 500 devices, or the matches of a posture query, as a fleet run; it returns the run's id and status, and waits for a technician with approval rights in CommandIT.
- `request_device_change`: propose a script for the technician to run on one device; nothing runs until the technician confirms it in CommandIT.
- `get_device_change_status`: a change proposal you made: pending, confirmed, declined or expired, and the command's output once it is confirmed.

## Don't

- Don't run a live diagnostic before the investigation is open.
- Don't answer a question about a fault from the timeline alone; open the investigation and run the check.
- Don't propose a change to one device by any route but `request_device_change`, and don't tell the person a change has run until `get_device_change_status` shows it. Don't propose a fleet action by any route but `plan_fleet_action`, and don't tell the person a fleet run has started; it only waits for approval.
