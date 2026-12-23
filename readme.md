# Flight Risk

An LSPDFR plugin by **Zan** that keeps your stops and arrests from feeling too safe. Leave a suspect unattended for too long—or stop someone with something to hide—and they might actually make a run for it.

## Features

* **Cuffed On-Foot Escapes** — Walk too far away from a cuffed suspect and they can bolt while keeping their front or back cuffs on. Includes an optional override to let them run if you get into your cruiser while they're still outside.

* **Cruiser Breakouts** — Cuffed suspects in police vehicles can smash the window, force the door open, and take off if left alone.

* **Uncuffed Escapes (On-Foot & Traffic Stops)** — Stopped suspects with active warrants, probation/parole, illegal drugs, firearms, or stolen/BOLO vehicles can flee. Toggle **On-Foot** and **Vehicle** fleeing independently, choose whether they can bolt during close contact or on step-back, and vary traffic stop timing (on contact, after ID request, or only on step-out/arrest).

* **Dynamic Risk Modifiers** — Escape odds adjust based on night, back turned, active warrants, probation/parole, illegal drugs, firearms (extra for illegal/stolen/scratched), stolen/BOLO vehicles, and prior stops.

* **Guard Officer Radius** — Nearby AI backup or partner officers (on foot or in a nearby cruiser) keep suspects from bolting.

* **In-Game Menu (`F12`)** — Clean, single-screen submenus organized into **Cuffed Escapes** (On-Foot / Cruiser), **Uncuffed Escapes** (On-Foot / Traffic Stops / Triggers), **Risk Modifiers**, **NPCAI Integration**, and **Radar & System**. Tune everything live and save straight to `FlightRisk.ini`.

* **Automatic Update & Pre-Release Check** — Checks `version.txt` on GitHub when you go on duty and shows a delayed notification after other plugins finish loading (download updates from **LCPDFR.com**; disable with `CheckForUpdates = false`).

* **Clean Automatic INI Generation & Migration** — Generates a commented `FlightRisk.ini` on fresh install and automatically migrates v1.0.0 configs once (mapping `DelaySeconds` → `StepBackDelaySeconds`) without resetting your settings on future launches.

## Requirements

* **LSPDFR**

* **RAGE Plugin Hook**

* **RAGENativeUI**

## Highly Recommended

* **Policing Redefined** — Unlocks the full experience: arrested, front-cuffed, stopped, resisting, backup officer, and search item (ped/vehicle) detection, plus automatic surrender handoff when pursuits end.

* **NPCAI 4.0 (Full Integration)** — Uses `NPCAI_Callouts_API.dll` (and optional `NPCAI_World_API.dll`) for in-character escape/recapture stories, spoken lines, voice-phrase triggers (including unstopped peds you speak to directly and pat-down/search keywords), and witness world events. *Do not ship `NPCAI_Callouts_API.dll` with Flight Risk—NPCAI installs the shared copy.*

## Optional Compatibility

* **CommonDataFramework** — Enhanced warrant, probation/parole, prior stop/citation, and stolen/BOLO vehicle checks.

* **Stop The Ped** — Handcuffed, front-cuffed, and stopped detection.

## Installation

1. Copy `FlightRisk.dll` (and `RAGENativeUI.dll` if you don't already have it in your main GTA V folder) into:

   ```
   Grand Theft Auto V\Plugins\LSPDFR\
   
   
   
   ```

2. Launch the game through RAGE Plugin Hook and go on duty.

3. `Plugins\LSPDFR\FlightRisk.ini` is generated automatically with comments and defaults (and existing v1.0.0 configs are migrated cleanly once).

## Controls & Console Commands

* **`F12`** — Open / close the Flight Risk settings menu (rebindable in-menu or in `FlightRisk.ini`).

* **`SpawnWantedPed`** — Testing command that spawns a wanted ped in front of you.

* **`SpawnWantedPedInCar`** — Testing command that spawns a wanted driver in front of you.

## Default Configuration (`FlightRisk.ini`)

| Section | Key | Default | Description | 
| ----- | ----- | ----- | ----- | 
| `General` | `Enabled` | `true` | Master toggle for all escapes | 
| `General` | `SmartRiskModifiers` | `true` | Enable dynamic escape bonuses | 
| `General` | `ShowEscapeBlip` | `true` | Temporary red radar blip for escaped cuffed suspects | 
| `General` | `ShowEscapeNotifications` | `true` | Minimap notifications when a suspect escapes or flees | 
| `General` | `ShowOnDutyNotification` | `true` | Startup notification when going on duty | 
| `General` | `CheckForUpdates` | `true` | Delayed update / pre-release check on duty | 
| `General` | `BlipDurationSeconds` | `35` | How long red escape blips stay on radar (s) | 
| `General` | `GuardOfficerRadius` | `12` | Radius (m) where AI officers prevent escapes (+4m in cruisers) | 
| `General` | `EnableNPCAIBridge` | `true` | Send escape context to NPCAI 4.0 when installed | 
| `General` | `NPCAISpokenLines` | `true` | Short spoken lines on escape / recapture | 
| `General` | `NPCAIVoiceTriggers` | `true` | Immediate roll on spoken trigger phrases | 
| `General` | `NPCAIWorldEvents` | `true` | Share escapes with nearby witnesses via `NPCAI_World_API` | 
| `General` | `EnableLogging` | `true` | Write diagnostic logs to `RagePluginHook.log` | 
| `OnFootEscape` | `Enabled` | `true` | Allow cuffed suspects outside to flee | 
| `OnFootEscape` | `TriggerDistance` | `12` | Distance (m) before the timer starts | 
| `OnFootEscape` | `DelaySeconds` | `4.5` | Seconds out of range before rolling | 
| `OnFootEscape` | `EscapeChance` | `18` | Base escape chance (%) | 
| `OnFootEscape` | `RunAwayChance` | `80` | Chance to sprint vs. walk away (%) | 
| `OnFootEscape` | `IgnoreRadiusWhenPlayerInVehicle` | `true` | Allow escapes when you get into your vehicle | 
| `OnFootEscape` | `PlayerInVehicleDelaySeconds` | `4` | Grace delay (s) after entering your vehicle | 
| `VehicleEscape` | `Enabled` | `true` | Allow cuffed suspects in cruisers to break out | 
| `VehicleEscape` | `TriggerDistance` | `20` | Distance (m) from cruiser before timer starts | 
| `VehicleEscape` | `DelaySeconds` | `8` | Seconds out of range before rolling | 
| `VehicleEscape` | `EscapeChance` | `10` | Base breakout chance (%) | 
| `VehicleEscape` | `RunAwayChance` | `95` | Chance to sprint vs. walk away (%) | 
| `UncuffedEscape` | `Enabled` | `true` | Master toggle for uncuffed escapes | 
| `UncuffedEscape` | `OnFootEnabled` | `true` | Allow uncuffed suspects on foot to flee | 
| `UncuffedEscape` | `VehicleEnabled` | `true` | Allow uncuffed drivers to flee traffic stops | 
| `UncuffedEscape` | `FleeDuringContact` | `true` | Allow fleeing during close contact (`<= 5.5m`) | 
| `UncuffedEscape` | `ContactDelaySeconds` | `4.5` | Seconds of close contact before rolling | 
| `UncuffedEscape` | `FleeOnStepBack` | `true` | Allow fleeing after stepping back (`>= 6.5m`) | 
| `UncuffedEscape` | `StepBackDelaySeconds` | `3` | Seconds after stepping back before rolling | 
| `UncuffedEscape` | `EscapeChance` | `28` | Base escape chance (%) | 
| `UncuffedEscape` | `AutoStartPursuit` | `false` | Start an LSPDFR pursuit automatically | 
| `UncuffedEscape` | `ShowEscapeBlip` | `true` | Red blip when auto-pursuit is off | 
| `UncuffedEscape` | `AllowRepeatAttempts` | `false` | Allow repeat rolls after cooldown | 
| `UncuffedEscape` | `VaryVehicleFleeTiming` | `true` | Vary traffic stops (contact, ID, or step-out/arrest) | 
| `UncuffedEscape` | `RepeatCooldownSeconds` | `45` | Cooldown (s) when repeat attempts are enabled | 
| `UncuffedEscape` | `TriggerOnWarrant` | `true` | Trigger on active warrant | 
| `UncuffedEscape` | `TriggerOnProbationParole` | `true` | Trigger on probation or parole | 
| `UncuffedEscape` | `TriggerOnDrugs` | `true` | Trigger on illegal drugs (ped or vehicle) | 
| `UncuffedEscape` | `TriggerOnFirearm` | `true` | Trigger on firearms (ped or vehicle) | 
| `UncuffedEscape` | `TriggerOnStolenOrBolo` | `true` | Vehicle-only trigger on stolen or BOLO vehicles | 
| `RiskModifiers` | `NightBonus` | `8` | Night bonus (20:00–06:00) | 
| `RiskModifiers` | `BackTurnedBonus` | `7` | Back-turned bonus (plus 25% faster delay) | 
| `RiskModifiers` | `WantedCuffedBonus` | `15` | Active warrant bonus for cuffed suspects | 
| `RiskModifiers` | `ProbationParoleBonus` | `12` | Probation / parole bonus | 
| `RiskModifiers` | `DrugsBonus` | `15` | Illegal drugs found bonus | 
| `RiskModifiers` | `FirearmBonus` | `15` | Firearm found bonus | 
| `RiskModifiers` | `IllegalFirearmExtra` | `10` | Extra bonus for illegal/stolen/scratched firearms | 
| `RiskModifiers` | `StolenOrBoloBonus` | `15` | Stolen or BOLO vehicle bonus | 
| `RiskModifiers` | `PriorsBonus` | `5` | Prior stops / citations bonus | 
| `RiskModifiers` | `MaxEscapeChance` | `85` | Upper cap for total modified escape chance (%) | 
| `Menu` | `OpenKey` | `F12` | Menu toggle key | 
| `Menu` | `OpenModifier` | `None` | Optional modifier key | 
| `Menu` | `DarkMode` | `true` | `true` for Dark theme, `false` for Light | 

## Notes

* Suspects who are actively kneeling or sitting on the ground won't bolt on foot.

* All settings changed in the `F12` menu take effect live; click **Save Settings** to write them to `FlightRisk.ini`.

* Need help, want to share feedback, or interested in test builds? Join the Discord (optional): https://discord.gg/dcYswpG5Jm

## Changelog

### v1.2.0

* Added **Dynamic Risk Modifiers** (`[RiskModifiers]`) for night, back turned, warrants, probation/parole, illegal drugs, firearms (extra for illegal/stolen/scratched), stolen/BOLO vehicles, and prior stops.

* Expanded **Uncuffed Escapes** with independent `OnFootEnabled` / `VehicleEnabled` toggles, contact vs. step-back timing, varied traffic stop flee stages, repeat attempt cooldowns, and per-trigger toggles (`TriggerOnStolenOrBolo` scoped explicitly to vehicles).

* Refined uncuffed flee timing splits to **25% Contact/ID | 50% Step-Out | 25% Arrest** (vehicles) and **35% Contact/ID | 65% Arrest** (on-foot), and fixed drivers assigned later stages fleeing early on step-back.

* **Full NPCAI 4.0 Integration** — Added spoken lines, voice-phrase triggers (ID, step-out, arrest, pat-down/search keywords), unstopped-ped voice-triggered fleeing (scoped strictly to the ped you're speaking to), `NPCAI_World_API` witness events, accurate flee-moment phrasing, and fixed leftover `[YourCallouts]` log tags.

* Reorganized the `F12` menu into single-screen submenus (**Cuffed** → On-Foot / Cruiser, **Uncuffed** → On-Foot / Traffic Stops / Triggers, simplified **Risk Modifiers**, **NPCAI Integration**, and **Radar & System**), removing technical `CDF`/`PR` jargon from player-facing labels.

* Added automatic clean `FlightRisk.ini` generation and one-time v1.0.0 migration (`DelaySeconds` → `StepBackDelaySeconds`) that won't reset settings on subsequent launches.

* Delayed update checks by 12 seconds after going on duty, added pre-release detection with Discord info (`discord.gg/dcYswpG5Jm`), added `LCPDFR.com` / `CheckForUpdates = false` notes to outdated alerts, and standardized green (newer) / red (older) version colors across all version messages.

* Added `ShowEscapeNotifications`, `ShowOnDutyNotification`, and `CheckForUpdates` options.

### v1.0.0

* Initial public release (cuffed on-foot/cruiser escapes and uncuffed escapes for wanted/warrant peds only).
