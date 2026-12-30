# Data, privileges and removal

| Activity | What happens |
| --- | --- |
| Local counters | Physical Wi-Fi and Ethernet adapter counters include local transfers. No packet payload archive is written. |
| App tracking | ETW events supply byte counts and process IDs. The app resolves executable names and uses local addresses to classify traffic. Unresolved IDs may remain in history. |
| Saved preferences | `%LOCALAPPDATA%\TitaniumLite\options.json` includes preferences, startup path and executable-specific limits. |
| History | `%LOCALAPPDATA%\TitaniumLite\traffic.json` stores daily totals by adapter and app. These are ordinary local JSON files. Old history is retained until removed. |
| Connectivity checks | Ping or connection alerts can trigger ICMP to 1.1.1.1, then TCP connections to 1.1.1.1 or 8.8.8.8 on port 443. Turn **both** Ping and alerts off to stop periodic checks. |
| Manual test | The test exchanges synthetic data with speed.cloudflare.com over HTTPS. Like any contacted service, remote endpoints can see the connecting IP address. |

The app does not send traffic history to a project server. Saved logs can reveal app usage. Keep them out of public issues.

## System changes

A desktop shortcut may be created on first launch. Optional startup uses the **TitaniumLite** value under `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`. The tray menu controls administrator prompts on startup. Elevated app tracking uses a local ETW session. Upload rules use the Windows QoS ActiveStore with names starting with `TitaniumLite_71A_`. Saved rules may be reapplied on the next elevated launch.

## Update or uninstall

Exit the old instance from the tray before replacing it. A shortcut created for an older filename may need updating. Keep the same local data folder to retain history.

For removal, clear limits and disable startup first. Choose **Exit** and wait for cleanup. Remove the executable and shortcut. To erase history, back up anything needed and remove the dedicated data folder, including any backup files. Older Titanium Lite versions may share that folder.
