# EverQuest Legends DPS Meter

A free, unofficial Windows desktop tool that reads your EverQuest Legends combat log. Compare damage and DPS by player, break down spells and pet damage, track buffs, and get an audible warning when an NPC starts casting Gate.

## Start here

1. Download the ZIP from [Releases](../../releases) and extract the entire folder.
2. Install [Python 3.10 or newer for Windows](https://www.python.org/downloads/windows/) with Tkinter if you don't have it.
3. Double-click **Launch Meter.cmd**. Open the bundled demo log to try it, or enable logging in EverQuest Legends with **/log on** and select your character's log. Turn on **Follow live** for live tracking and Gate warnings.

This is Python source with a Windows launcher, not an EXE installer. No API key, AI model, or account is required. The meter processes logs locally and does not send them anywhere. Only a synthetic demo log is included.

| Feature | What you get |
| --- | --- |
| Combat breakdown | Encounter damage, DPS, crits, abilities and pet contributions |
| Buff tracking | Avatar, Spirit of the Puma and Promised Renewal where supported by the log |
| Gate warning | A separate live sound and banner; ambiguous or missing log messages can make an alert late or absent |
| CSV export | Save a report to review outside the app |

Read the [full user guide](USER_GUIDE.md) for setup, settings, troubleshooting and limitations. For bug reports, please include the meter version and a **sanitized** example, not a full combat log or private chat.

Fan-made and not affiliated with Daybreak Game Company.
