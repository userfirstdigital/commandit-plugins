---
name: investigate-a-device
description: "Run a device investigation from symptom to finding: start it, read before any live diagnostic, record findings, and propose a change only as a request the technician approves, or run commands in a terminal session when one is offered; fleet questions too."
---

# Investigate a device

Use this for why a device failed or is faulty, what changed on it, or a fleet question such as which devices fail a security check. The `investigate_device` prompt walks the same steps.

## How to work

1. Find the device with `search_devices`, then read it with `get_device`: its summary and the live checks it can run now.
2. Open an investigation with `start_investigation` for the reason the technician gave. Call it before any diagnostic, and open one for each question; diagnostics and findings attach to it.
3. Read before you run anything live: the stored history with `get_device_timeline`, what CommandIT itself did with `get_agent_activity`, and the collectors the device supports with `list_collectors`.
4. When a device is offline or unreachable, read what its network controllers report with `get_network_device_state` before any live check. Compare the controller's observed_state and offline_since with the agent's last report on the device, and tell the person which one the outage matches. The tool needs the "Read what your network controllers report about a network device" permission, which is the `device_investigation:read` scope; if it is not offered, tell the person and do not look for another route to the same thing. An empty list means no controller observes the device, so go on without it.
5. Run a live check with `run_diagnostic`, and fetch its result with `get_diagnostic_result` if it is still running. When no collector answers the question, use `run_device_read`, one read-only pipeline, only if it is offered to you; a missing `run_device_read` can mean its scope was not granted or its capability is not available for this account.
6. Record each conclusion with `record_finding`: a headline, the conclusion in one sentence, the hypothesis, its verdict, and the evidence it rests on.
7. A change you propose for one device is only ever `request_device_change`, which the technician approves in CommandIT. Check its outcome with `get_device_change_status`.
8. When the fix needs commands no collector or change script covers, ask for a terminal session with `open_terminal_session`, giving the reason. The technician approves it at its approval link unless the client's rules allow it; if the open returns awaiting approval, poll `get_terminal_session` every 5 seconds for up to 30 minutes, and stop when it is active, rejected, expired or ended, telling the person why if it did not start. Don't poll a session the open returned active. Run one command at a time with `run_terminal_command`, read a command still running with `get_terminal_command_result`, and close the session with `end_terminal_session` when the work is done.
9. For a fleet question, read the checks with `query_fleet_posture`. To act on many devices, use the fleet path instead: `plan_fleet_action` proposes one command as a fleet run and returns its id and status. Nothing runs yet; the run waits for a technician with approval rights in CommandIT, and each device runs only after that. No tool here reports a fleet run's later status, so give the person the run id and say it is waiting for approval.

## Tools

- `search_devices`: find devices in your working organization by name, up to 25.
- `get_device`: one device's summary, with the live checks it can run now; those are null when you may not run them.
- `get_device_timeline`: the stored history of changes, installs, updates and events; stored, not live.
- `get_network_device_state`: what each network controller last observed for one device, its observed state, when it was last seen, its health and any controller-side outage; empty when no controller observes the device.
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
- `open_terminal_session`: ask to open a terminal session on one device; it waits for the technician's approval unless the client allows it, and returns its approval link.
- `get_terminal_session`: a terminal session's status (awaiting approval, active, ended, rejected or expired), its device and shell, and its command count against the limits.
- `run_terminal_command`: run one command in an active terminal session and wait up to 25 seconds for its result.
- `get_terminal_command_result`: a terminal command's status, exit code and output; waits for a command still running.
- `end_terminal_session`: end a terminal session when the work is done.

## Don't

- Don't run a live diagnostic before the investigation is open.
- Don't answer a question about a fault from the timeline alone; open the investigation and run the check.
- Don't propose a change to one device by any route but `request_device_change`; commands you run yourself go only through a terminal session that is offered to you, and don't tell the person a change has run until `get_device_change_status` shows it. Don't run a command in a terminal session until `get_terminal_session` shows it active, and don't leave a session open once the work is done. Don't propose a fleet action by any route but `plan_fleet_action`, and don't tell the person a fleet run has started; it only waits for approval.
