# EverQuest Legends DPS Meter

A local Python desktop meter for EverQuest Legends combat logs. Click a player to see damage by ability, spell, and pet source.

## Version 1.9.4

Double-click **Launch Meter.cmd** in this folder. If you downloaded the ZIP, extract the entire ZIP first. Close the previous meter to avoid duplicate sound reminders.

On first launch the meter looks for settings in `Downloads\EverQuest_DPS_Avatar_1.9.3`. If needed, it checks 1.9.2, 1.9.1, versions 1.9 through 1.2, the original Avatar folder in Downloads, and `C:\everquest_dps`, in that order. The new version saves its own `settings.json` next to its launcher. If you edited `manual_roster.csv` or `class_rules.csv`, copy your custom entries into the new files.

### NPC Gate warnings

Keep **Follow live** on. Under **Alarm**, enable **Sound on live NPC Gate casts** and choose a volume above zero. Use **Test alarm** to check that you can hear it over the game. The test plays even when automatic sound is muted.

Version 1.9.4 recognizes both `begins to cast the gate spell.` and `begins casting Gate.` The first line is enough to start a warning. When the other form arrives for the same name in the same or next logged second, the meter keeps the original timer and sounds only once.

Another spell from a mob with the same name no longer cancels a Gate warning. The banner groups overlapping casts by name, so **Granite keeper ×2** means two pending casts. An interruption, completion, death or disappearance clears the oldest matching cast. Each warning expires five seconds after its first message. The log gives names without individual mob IDs, so matching simultaneous casts is approximate.

On Windows, the meter watches for log writes and checks again on a short timer in case Windows delays the notification. The reader requests the prepared siren as soon as it recognizes an active NPC Gate in a live batch. The red banner updates separately from the damage table. Opening a file, catching up after a pause, and reading a replacement file are silent. Wait for **Following live** before relying on alerts.

A local test appended 30 synthetic single-line casts per version to an open file. The median time from writing a line to requesting Windows audio playback was 9.75 ms in both 1.9.3 and 1.9.4. A second test in 1.9.4 mixed single and paired messages in both orders, each followed by another spell with the same caster name. All 32 attempts produced one sound request each. These measurements exclude the time it takes the game to log a cast, audio hardware delay and the time it takes an interrupt to reach the server. The game must write the complete cast line while there is still time to react.

## Changes in 1.9.2

Scrollbars appear only when there is more to see. The player table checks width and height separately. The ability chart and buff tracker show a vertical bar when their rows no longer fit. The bars disappear automatically as you resize the window, move the divider or switch to shorter lists.

## Changes in 1.9.1

- Large logs load faster. Combat messages skip unrelated player, pet and spell checks, and repeated hits reuse their existing totals.
- The live display reuses player rows and keeps the selected encounter when its highest-damage target changes. Buff timers and Gate alerts continue to update between hits.
- An empty log is ready to follow immediately. **Start fresh** checks for a rewritten log before the first new line arrives. A temporary read error retries the interrupted batch.
- Quoting a death in chat no longer clears your buffs or interrupts a pending Puma application.

## Main window

The main window starts at 1040 pixels wide and can shrink to 900. The small **Track Player** button sits below the tracker on Shaman loadouts.

Select a player for one scrollable chart with a colored bar for every ability and aligned Damage, DPS, Hits and Crit % columns. The 12 colors repeat by rank. Each bar compares damage with the strongest ability for that player. Matching ability names combine across sources and damage types, with critical percentage based on total critical hits divided by total hits. Teal names indicate pet contributions. The header retains pet damage and CSV exports retain source detail.

**Buff tracker** sits to the right of Open log. Scroll for overflow. **Details** opens the full roster and Talisman history. On Shaman loadouts, **Track Player** opens pins, switches and fade reminder controls. Only the log owner's independently confirmed or inferred classes enable the relevant display. Classes are never shown.

- Avatar and Spirit of the Puma show green lights for active buffs and yellow lights near expiry. They each list every enabled player with a confirmed fade (red), uncertain expiry (orange) or unknown state (gray). When everyone is covered, only the shortest timer per spell appears. Yellow means 60 seconds or less for Avatar and 30 for Puma. Uncertain melee eligibility defaults on. Change Track in Details to override both buffs.
- Clerics see one active Promised Renewal per recipient, including applications from other casters. Shortest first, with a red light for the full active countdown. The ~18s starting estimate uses Legends client spell 9755 and 209 observed self triggers spanning 12 to 19 seconds. Logged fulfillment, infusion, trigger heal, death, fade or timeout clears the row. The server tick is unknown. No missing reminders. Only current group recipients and the log owner are shown.
- If a role is missing, use /who to generate a class-bearing entry, or re-memorize and cast a listed spell. A login or spell set load resets automatic owner evidence to avoid stale roles. For a fixed loadout, add a line such as Aria,WAR/BRD/SHM to manual_roster.csv and reload the meter. Update that line when switching loadouts. A cast alone cannot establish spellbook access or a landing.
- The NPC Gate banner works on every loadout. Keep Follow live enabled. Gate starts must match a known NPC or recent combat opponent of a recognized player. Known players and pets are filtered. Unidentified casters can be missed. Combat alone cannot distinguish every friendly, unrecognized pet or PvP opponent. If a cast has already ended in the same batch, the meter skips its warning.
- **Alarm** adjusts Gate sound independently. The test button plays the siren even if live sound is disabled. Start at low volume. The alarm uses Windows audio without changing system settings. Replay and paused mode are silent. Tildes indicate estimated times.

## Detail window

- **Has** follows a logged application or refresh. **Needs** follows a confirmed fade. **Unknown** means the meter cannot establish the current state. **Track** switches Avatar and Puma together in either window. Use **Use auto** in Avatar to reset an override. The top grid uses elapsed time since the logged effect. A refresh restarts the clock. A cast start never identifies a target or implies success. Even when a cast immediately precedes a landing, the effect caster stays Unknown unless the message identifies them. A named “Your ... spell has worn off of ...” line establishes the log owner as caster of that fading effect.
- The grid returns to Unknown after an unconfirmed duration, a death or ambiguous evidence. The elapsed-time checks use Legends log observations of Avatar (1,093 seconds), Spirit of the Puma (180 seconds) and the two Talismans (3,280 seconds). These are estimates. The original Avatar panel keeps its orange Check cue.
- Legends client messages from spells_us_str.txt (1598, 6906, 1570 and 1571) distinguish named recipients. A self Puma countdown needs both a Puma cast and the shared feline application line in the same or next second. A named landing consumes the pending cast. A competing feline spell, missed cast, or an unmatched application leaves the effect uncertain. Timing is estimated from the application. The effect caster remains unknown. The common Talisman self-fade makes active Jasinth and Shadoo uncertain. Missing evidence stays Unknown.
- **All seen** includes earlier recipients and players. The Avatar window's pins also appear here. Logging limits, stale information and missed events can affect the display.

## Avatar tracker

Click **Track Player** beneath the buff tracker on a Shaman loadout. A saved log opens automatically. Use **Open log** to change it. Keep **Follow live** enabled during play.

The headline names players to refresh first, even when the panel is closed. The separate panel can stay on top. It tracks the latest log state across fights, even if the damage meter is showing an earlier encounter.

| Light | Status | What to do |
| --- | --- | --- |
| Red | Needs Avatar | The log recorded a fade. The + timer shows how long Avatar has been down. |
| Yellow | Soon | About one minute or less remains on the estimate. |
| Orange | Check | The estimate ran out without a fade or a death was logged during an active buff. Check in game. |
| White | Unknown | No application or fade has been seen. Check the player before casting. |
| Green | Active | A landing was seen. A new application restarts that player's timer. |
| Gray | Off or past | No reminders. The meter still records the player's buff messages. |

**Sound reminders**

- Open **Track Player** for the shared **Avatar + Puma** sound controls. Sound starts enabled on a fresh install. Upgrades keep the existing Avatar settings. A confirmed new fade turns the light red immediately. After 30 seconds without a new application, the meter plays a short two-note chime. It repeats every 30 seconds while an eligible player is overdue. All overdue players and both buffs share one reminder. A refresh clears that player’s reminder for that buff.
- **After** sets the grace period and **Repeat** sets the minimum gap between sounds. Both offer 10 to 120 seconds. The countdown shows when the next chime is due. **Test** previews the sound even if reminders are muted.
- Uncheck **Avatar + Puma** to mute both buff reminders. The Gate alarm has separate settings. Click a player's **On** switch to disable tracking for that player. These choices are saved. Closing the Avatar panel leaves reminders running in the meter.
- Only live, confirmed fades can trigger a reminder. Old fades from before the meter loaded, estimated expirations, departed players, demo replays and paused logs stay silent. For missed or out-of-range reapplications, verify the buff in game and mute the affected player if needed.
- Keep `eqmeter/avatar_chime.wav` with the app. If Windows cannot play the file, the meter requests a system bell. The meter uses your current system volume.

**Landed** and **Faded** show the last event of each type, in local log time. A fade can belong to an earlier cast. A tilde marks the estimated time left. The 18m 13s estimate is the observed median of 21 completed intervals for Avatar X. Other ranks, casters, loading screens and effects may change this. A cast start, a blocked spell and a target change never start the timer. Someone else's cast can generate a visible landing without a later fade in your log.

**Roster**

- Click **On** or **Off** in the Track column, or select a name and press Space. **Use auto** restores class rules. Preferences persist by name. Unknown classes start On.
- Run `/who` in game if useful. The meter can read a bracketed class row such as `[55 WAR/BRD/SHM]` if written to the log. Any warrior, paladin, shadow knight, ranger, monk, bard, rogue, beastlord or berserker slot enables tracking. Only three known caster or priest slots default Off. The app does not infer a class from damage.
- Live buff tracking includes you and confirmed group members. A join, group leader message or group chat confirms membership. Targeting, /who, raid chat, invites, nearby effects and combat alone never add people. All seen is optional history and cannot trigger reminders. The DPS list remains independent.
- A logged departure or removal clears that member. A new group, disband, leaving the party, a solo notice or new login clears the old group. A missing departure can leave stale names. If logging starts mid-group, have a missing member speak in group chat. On a Shaman loadout you can also use Track Player and Pin name to confirm someone manually for the current group. Pins expire on leave or log reload. Saved tracking switches still apply when someone rejoins.
- **Start fresh** discards earlier evidence. Loading the full file can recover it. **Paused** and **Replay** use the last logged time. A file more than an hour away from the PC clock at initial load opens as a replay. Fresh events switch it back to live.

## Start

On Windows, double-click **Launch Meter.cmd**. Python 3.10 or newer with Tkinter must be installed; there are no pip dependencies. Python 3.15 with Tkinter was verified on the development computer.

Alternatively, open a terminal in this folder:

```powershell
python run_meter.py
```

Choose **Open log…**, select a combat log, and wait for loading to finish. The app automatically reads the character name from `eqlog_Character_server.txt`; the Character field is editable. Use **Load demo** to try the interface with a small synthetic log.

The usual Legends log folder is:

```text
C:\Users\Public\Daybreak Game Company\Installed Games\EverQuest Legends\Logs
```

Enable logging in-game with `/log on`. Your combat chat filters and viewing range determine what the game writes. The meter reads the file; it does not interact with the game, alter its files, or send log contents anywhere.

## Use

- **Player table:** damage, DPS, damage share, and identity status, sorted by damage.
- **Click a player:** bars and a detailed table show abilities/spells, damage source, damage, DPS, hit count, and critical rate. Pet rows are highlighted.
- **Encounter selector:** latest fight, a recent individual fight, or all loaded combat. The last 200 fights remain selectable; totals for the whole file are retained.
- **Follow live:** read new lines as the game appends them. Unchecking pauses live updates after initial loading; rechecking catches up.
- **Start fresh (from now):** discard the meter's current totals and follow from the end of the log. It does not clear the log itself.
- **Quiet period:** defaults to 30 seconds without damage before a new encounter. Reload after changing it.
- **Export CSV:** save one row per player/ability/source for the selected scope. The report includes damage, DPS, critical hits, and combat duration.
- **Always on top:** keep the meter visible over other windows.

Large files load in a background thread with a progress indicator. The reader handles partial writes, log truncation, and replacement without duplicating damage. On rotation/truncation, totals reset for the new file contents.

## Players and pets

Your own character is always identified. Other players are confirmed from player targets, `/who` rows, group/raid joins, and group/raid/guild chat evidence. Confirmed players are shown by default. **Include unconfirmed actors** exposes additional named attackers; these can include NPCs. Use **Confirm player**, **Exclude actor**, or **Players & pets** to correct uncertain identities.

Pet grouping uses owner-named pets such as `Nym pet`, pet leader announcements, and explicit pet command responses. An NPC's pet is not automatically treated as a player's pet. Charmed pet damage is attributed only after ownership evidence, until an observed charm expiry, death, or zone transition. A missing ownership or charm-break message cannot be reconstructed.

In **Players & pets**, add stable manual mappings using one per line:

```text
Fluffy = Nym
Another pet = Varyn
```

Manual mappings apply retroactively to all loaded damage. Avoid using a generic NPC name for a charmed pet that changes owners. Player names, manual mappings, exclusions, and the last log path are saved in `settings.json` next to the app.

## How DPS is calculated

For an individual fight:

```text
duration = max(1 second, last damage time - first damage time)
player DPS = player damage including attributed pets / duration
```

Every player and ability uses the same encounter duration, including players who joined late. Encounter boundaries and duration use all observed attributable incoming/outgoing damage, not only the displayed players. **All loaded combat** sums the durations of the separate encounters and excludes the quiet gaps; it is not DPS averaged over days of idle log history. Filtering actors changes displayed totals, not the denominator.

Supported damage includes melee and combat skills, named direct spells, damage-over-time ticks, damage shields, and critical modifiers. When a shield line does not identify its spell, the breakdown labels it **Damage Shield** rather than inventing a spell name. Damage without an identifiable attacker is omitted. **Parser notes** explains these limits and shows a bounded sample of unrecognized damage-like lines.

On a 54 MB Legends log with 648,805 lines and 211,607 damage events, median read and processing time fell from 6.05 seconds in 1.9 to 2.39 seconds in 1.9.1. Each version ran three times on the same machine using Python 3.15, a five-second encounter gap and batches of 2,000 lines. Timings exclude window startup and CSV export. The session reports, 200 retained encounters and exported CSV matched across versions. Results depend on hardware and log contents.

## Command-line reports

```powershell
python run_meter.py "C:\path\eqlog_Character_server.txt" --analyze
python run_meter.py "C:\path\eqlog_Character_server.txt" --analyze --csv report.csv
python run_meter.py "C:\path\eqlog_Character_server.txt" --analyze --include-unconfirmed
python run_meter.py "C:\path\custom.log" --character Character --gap 45
```

The first three commands print JSON without opening the interface. The last opens the interface with an explicit character and encounter gap. CLI reports use identities from the log, not GUI settings or manual mappings.

## Development and tests

The application uses only Python's standard library. Local Qwen4 generated the initial combat parsing helpers; they were reviewed and corrected against actual log samples. See `QWEN_BUILD.md` for provenance. Running the meter does not require Qwen, Ollama, a GPU, or a network connection.

```powershell
python -m unittest discover -s tests -v
```

The suite covers parser formats, common DPS denominators, encounter boundaries, pet ownership over time, manual reassignment, player/NPC filtering, live append/rotation/truncation, GUI selection, character inference, CLI arguments, and CSV reconciliation. Tk tests require a desktop session.

Files:

- `eqmeter/parser.py`: combat and identity records.
- `eqmeter/engine.py`: encounter aggregation, identity filtering, and pet ownership.
- `eqmeter/tail.py`: incremental log reading.
- `eqmeter/app.py`: Tkinter interface and CSV reports.
- `sample_logs/`: synthetic demonstration data; no personal combat log is bundled.

If startup fails, `run_meter.py` records a traceback in `crash.log` beside the app. If a future patch adds a new combat format, use Parser notes to find an example and add a focused parser test before extending its patterns.

## Internal evidence configuration

No class labels or reasons appear in the UI. Close the meter before editing the CSVs, then restart and reload the full file. Use UTF-8. Invalid configuration disables inference for that load and writes rule_errors.txt. Keep a backup before editing.

* manual_roster.csv accepts player,classes. Use one row per player, e.g. Mira,CLR/BRD. One to three codes in any order. Only specified classes are confirmed. Do not reuse a stale roster after changing loadouts.
* class_rules.csv stores the ability, exact event template, possible classes, mode, Legends source, exceptions and evidence. {rank} represents a space and a Roman rank I through XI. Only exact attributed cast/singing lines match. An exact unranked local memorized rule is supported for Armor of the Faithful.
* observe keeps the clue internal without inferring. memorized requires a matching local "You have finished memorizing ..." event and a matching cast before forgetting, zoning or death. Class eligibility comes from exclusive spellbook access. A click or proc on its own cannot qualify. The rank or event spelling alone does not establish exclusivity.
* No ordinary named-player cast in the shipped table bypasses the item-source check. The optional exclusive mode is for a human-audited, single-class Legends cast format only. Its evidence must begin with VERIFIED: and document how the event excludes all item clicks, procs, consumables, shared abilities and pets. The meter trusts this human audit. Never enable it for indistinguishable sources. Player identity must already be established. Explicit pet and NPC evidence suppresses class tracking.
* Internally engine.classes.view(name).entries returns alphabetical class, label and reason triples with Unknown placeholders. review holds conflicting or excess evidence, notes holds nondecisive clues. A changed loadout in the same file can yield review flags. Use Start fresh and a new /who to separate sessions. No inferred data is persisted or added to damage exports.
* Only three consistent, confirmed caster/priest classes turn automatic melee tracking off. Any melee slot, missing evidence or unresolved conflict keeps tracking on, subject to the manual switch. Class evidence cannot create, refresh or remove any buff.

Source notes: Legends client spells_us.txt and spells_us_str.txt, Legends wiki pages linked per CSV row and sanitized message formats. Beastlord access to Jasinth or Shadoo at this level is unverified. No original EQ class tables were used.

