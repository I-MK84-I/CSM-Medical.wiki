# Server settings: `CSMY_Medical.json`

Every CSM - Medical feature is configured in one JSON file on the server. This page explains where the file lives, how it's loaded, and what each setting does.

**Contents**

- [Where the file is](#where-the-file-is)
- [How the file is loaded](#how-the-file-is-loaded)
- [Full file with defaults](#full-file-with-defaults)
- [Who counts as a medic](#who-counts-as-a-medic)
- [PatientMonitor](#patientmonitor)
- [TreatmentSpeed](#treatmentspeed)
- [BloodSweep](#bloodsweep)
- [WoundReopening](#woundreopening)
- [PatientSupplies](#patientsupplies)
- [IVLine](#ivline)
- [Medication](#medication)
- [Debug logging](#debug-logging)
- [Testing presets](#testing-presets)
- [Troubleshooting](#troubleshooting)

---

## Where the file is

```
$profile:CSMY/CSMY_Medical.json
```

`$profile` is the server's profile folder (the one set with `-profile` on a dedicated server). The file sits in a `CSMY` folder inside it, next to `CSMY_Radio.json` if you also run CSM - Realistic Radio.

Examples:

| Setup | Path |
|---|---|
| Dedicated server started with `-profile D:\ArmaReforgerServer\saves\profile` | `D:\ArmaReforgerServer\saves\profile\CSMY\CSMY_Medical.json` |
| Workbench | `Documents\My Games\ArmaReforgerWorkbench\profile\CSMY\CSMY_Medical.json` |
| Hosting from the game client | `Documents\My Games\ArmaReforger\profile\CSMY\CSMY_Medical.json` |

## How the file is loaded

- **First start:** if the file doesn't exist, the server writes it with all the defaults below.
- **Later starts:** any missing section or missing setting is added with its default and noted in the server log. Values already in the file are kept. You don't need to add new settings by hand after updating the mod.
- **Old settings** that the mod no longer uses (for example `MaxLines`) are ignored if they're still in your file. You can delete them.
- **Invalid values** (wrong type, out of range) fall back to their defaults.
- **Changes need a restart** of the server or scenario.
- **Only the server's file matters.** It's read on the server, and each client receives the server's values when it takes control of a character. A player's own copy of the file has no effect on a dedicated server.

Make sure the file stays valid JSON: commas between entries, no comma after the last entry in a section, and `true` / `false` without quotes. If the file can't be read, the defaults are used.

## Full file with defaults

```json
{
 "PatientMonitor": {
  "AttachRangeM": 3,
  "SignalRangeM": 25,
  "SampleIntervalMs": 1000,
  "NoSignalAfterS": 3,
  "AllowSelfMonitor": true,
  "RequireConsciousMedic": true,
  "AllowMedicPrefabs": false,
  "MedicPrefabTokens": "medic,corpsman,sanitar,combatlifesaver",
  "SensorSetupS": 5
 },
 "TreatmentSpeed": {
  "Enabled": true,
  "MedicTreatOthersTime": 0.5,
  "MedicTreatSelfTime": 0.5,
  "NonMedicTreatOthersTime": 1,
  "NonMedicTreatSelfTime": 1,
  "ApplyToAI": true
 },
 "BloodSweep": {
  "Enabled": true,
  "MedicDurationS": 4,
  "NonMedicDurationS": 8,
  "MaxDistanceM": 3,
  "ResultDisplayS": 15,
  "ModerateBleedMlS": 10,
  "ArterialMultiplier": 2,
  "ReportWoundDamage": true,
  "WoundHealthThreshold": 0.9,
  "ReportBreathing": true,
  "ListUninjuredRegions": false,
  "RequireLyingDown": true,
  "ReportFractures": true,
  "DebugLog": false
 },
 "WoundReopening": {
  "Enabled": true,
  "ReopenChance": 0.25,
  "MinDelayS": 90,
  "MaxDelayS": 300,
  "MinorWoundHealth": 0.75,
  "HealedHealth": 0.95,
  "MaxReopens": 1,
  "DebugLog": false
 },
 "PatientSupplies": {
  "Enabled": true,
  "RefillFromPatient": true,
  "UseWhenMedicHasNone": true,
  "MedicOnly": true,
  "OnlyWhenPatientDown": false,
  "ApplyToAI": false,
  "MaxDistanceM": 5,
  "ReturnUnusedAfterS": 20,
  "DebugLog": false
 },
 "IVLine": {
  "Enabled": true,
  "PauseWhenMoved": true,
  "MoveSpeedMS": 0.5,
  "PullOutChancePerS": 0.02,
  "KeepFlowingInVehicles": true,
  "TourniquetStopsFlow": true,
  "BlockOnTourniquettedArm": true,
  "PulledOutReportS": 600,
  "NotifyPullOut": true,
  "BloodEffectOnPullOut": true,
  "DebugLog": false
 },
 "Medication": {
  "OverdoseEnabled": true,
  "OverdoseThresholdNM": 550,
  "OverdoseRatePerExcess": 0.03,
  "MetoprololMaxProtection": 0.5,
  "MetoprololHalfProtectionNM": 176,
  "LogArrhythmiaToPatient": true,
  "MedicOnlyMetoprololNaloxone": true,
  "DebugLog": false
 }
}
```

---

## Who counts as a medic

Many settings below treat medics differently. A **medic** is anyone carrying a **medical kit** (medic bag) anywhere in their inventory: backpack, vest or elsewhere. Every faction's medical kit counts, as does any modded kit built on the base game's medical kit. Pick up a bag and you're a medic straight away; drop it and you're not.

If `AllowMedicPrefabs` is `true` (in [PatientMonitor](#patientmonitor)), characters spawned from a medic prefab also count, even without a bag. This one setting applies to every feature: the monitor, treatment speed, Blood Sweep, wound reopening, patient supplies and medic-only drugs.

---

## PatientMonitor

The portable patient monitor: a medic looks at a casualty and presses **H** to see their vitals live.

| Setting | Default | Allowed | What it does |
|---|---|---|---|
| `AttachRangeM` | `3` | 1 – 10 | How close (metres) the medic must be, while looking at the casualty, to attach the monitor |
| `SignalRangeM` | `25` | `AttachRangeM` – 1000 | Distance (metres) at which the monitor disconnects |
| `SampleIntervalMs` | `1000` | 250 – 10000 | How often (milliseconds) the server reads the casualty's vitals and sends them to the medic. Lower = smoother but more network traffic |
| `NoSignalAfterS` | `3` | at least 2 × the sample interval | The monitor shows **NO SIGNAL** after this many seconds without an update |
| `AllowSelfMonitor` | `true` | `true` / `false` | Pressing H with nobody in view monitors yourself |
| `RequireConsciousMedic` | `true` | `true` / `false` | An unconscious medic can't operate the monitor |
| `AllowMedicPrefabs` | `false` | `true` / `false` | Characters spawned from a medic prefab count as medics without a medical kit, for **every** CSM - Medical feature |
| `MedicPrefabTokens` | `"medic,corpsman,sanitar,combatlifesaver"` | comma-separated text | With `AllowMedicPrefabs` on, a character counts as a medic if its prefab path (or a parent prefab's) contains one of these words. Not case-sensitive |
| `SensorSetupS` | `5` | 0 – 30 | Seconds of the **INITIALISING SENSORS** screen before vitals appear, each time the monitor is attached or switched to another casualty. `0` turns it off |

---

## TreatmentSpeed

Makes medics treat faster. Replaces the *Faster Medics* mod; **don't run both**.

Times are a **fraction of the item's normal treatment time**:

| Value | Meaning |
|---|---|
| `0.25` | 4 × faster |
| `0.5` | 2 × faster |
| `1` | normal speed |
| `2` | 2 × slower |

| Setting | Default | Allowed | What it does |
|---|---|---|---|
| `Enabled` | `true` | `true` / `false` | Turns treatment speed changes on or off |
| `MedicTreatOthersTime` | `0.5` | 0.1 – 5 | A medic treating someone else |
| `MedicTreatSelfTime` | `0.5` | 0.1 – 5 | A medic treating themselves |
| `NonMedicTreatOthersTime` | `1` | 0.1 – 5 | A non-medic treating someone else |
| `NonMedicTreatSelfTime` | `1` | 0.1 – 5 | A non-medic treating themselves |
| `ApplyToAI` | `true` | `true` / `false` | Also applies these times to AI characters |

Affects every item-based treatment: bandages, tourniquets, saline, morphine, epinephrine and the other ACE drugs, chest seals, NCD kits, SplintACE splints and RAMI menu treatments. CPR isn't affected.

---

## BloodSweep

A hold action that checks a casualty from head to toe and lists every injury found, by body region.

| Setting | Default | Allowed | What it does |
|---|---|---|---|
| `Enabled` | `true` | `true` / `false` | Shows or hides the Blood Sweep action |
| `MedicDurationS` | `4` | 0.5 – 60 | Seconds to complete a sweep while carrying a medical kit |
| `NonMedicDurationS` | `8` | 0.5 – 60 | Seconds to complete a sweep for everyone else |
| `MaxDistanceM` | `3` | 1 – 10 | Maximum distance (metres) to the casualty when the sweep finishes. The server allows 1.5 m extra for movement |
| `ResultDisplayS` | `15` | 3 – 120 | How long the result panel stays on screen |
| `ModerateBleedMlS` | `10` | above 0 | Bleeding below ACE's severe level is called **Moderate** from this many ml/s, and **Minor** below it. `10` matches the game's own Check injuries |
| `ArterialMultiplier` | `2` | 1 or more | A region is reported as **ARTERIAL BLEEDING** when it bleeds more than this × ACE's severe threshold. ACE's threshold is 20 ml/s by default, so `2` means above 40 ml/s |
| `ReportWoundDamage` | `true` | `true` / `false` | Also lists regions that are damaged but not bleeding ("Wounded, not bleeding") |
| `WoundHealthThreshold` | `0.9` | 0 – 1 | A region counts as wounded when its health is below this fraction (0.9 = 90%) |
| `ReportBreathing` | `true` | `true` / `false` | Reports airway problems (head) and suspected pneumothorax / tension pneumothorax (chest) |
| `ListUninjuredRegions` | `false` | `true` / `false` | Also lists regions where nothing was found |
| `RequireLyingDown` | `true` | `true` / `false` | The casualty must be lying down (unconscious, dead or prone). On a standing or crouching casualty the action is greyed out |
| `ReportFractures` | `true` | `true` / `false` | Reports "Possible fracture" and, with SplintACE loaded, "Splinted" on arms and legs |
| `DebugLog` | `false` | `true` / `false` | Writes each sweep's bleed rates and health per region to the server log. See [Debug logging](#debug-logging) |

How severity words are chosen:

| Word | Bleed rate in one region (defaults) |
|---|---|
| Minor bleeding | below 10 ml/s |
| Moderate bleeding | 10 – 20 ml/s |
| Severe bleeding | above 20 ml/s (ACE's threshold) |
| ARTERIAL BLEEDING | above 40 ml/s |

---

## WoundReopening

Bandages don't always hold: a bandaged wound can start bleeding again a few minutes later, unless it has healed first.

When a bandage goes on, the server rolls **once** to decide whether that bandage will fail, and if so, when. Bandages applied by a medic carrying a medical kit **always hold**.

| Setting | Default | Allowed | What it does |
|---|---|---|---|
| `Enabled` | `true` | `true` / `false` | Turns wound reopening on or off. `false` = every bandage holds |
| `ReopenChance` | `0.25` | 0 – 1 | Chance that a non-medic's bandage fails (0.25 = 25%) |
| `MinDelayS` | `90` | 5 – 3600 | Earliest a failing bandage lets go, in seconds after it was applied |
| `MaxDelayS` | `300` | `MinDelayS` – 3600 | Latest a failing bandage lets go. The actual time is random between the two |
| `MinorWoundHealth` | `0.75` | 0 – 1 | Wounds on a body part still above this health when bandaged are minor and never reopen |
| `HealedHealth` | `0.95` | 0.05 – 1 | Once the body part heals back to this health, the wound counts as healed and can't reopen |
| `MaxReopens` | `1` | 0 or more | How many times one wound can reopen. After that, a new bandage on it always holds. `0` = wounds never reopen |
| `DebugLog` | `false` | `true` / `false` | Writes every bandage roll, reopen and heal to the server log |

**Tuning tip:** body parts heal by themselves over time after bandaging. If they reach `HealedHealth` before `MinDelayS`, nothing will ever reopen. Turn on `DebugLog`, bandage a test casualty, and see how long the log takes to say "healed". Set the delays inside that window, or lower `HealedHealth`.

---

## PatientSupplies

Medics use the casualty's own medical items first, so the medic's own supply only runs down when the casualty has nothing suitable.

It works in two ways:

1. **Refill:** the medic treats with their own item, then a matching item from the casualty's inventory is moved into the medic's medical kit.
2. **Medic has none:** if the medic doesn't carry an item but the casualty does, the action still shows, and the medic treats with the casualty's item.

| Setting | Default | Allowed | What it does |
|---|---|---|---|
| `Enabled` | `true` | `true` / `false` | Turns patient supplies on or off |
| `RefillFromPatient` | `true` | `true` / `false` | Way 1: refill the medic from the casualty after treating |
| `UseWhenMedicHasNone` | `true` | `true` / `false` | Way 2: let a medic without the item treat with the casualty's |
| `MedicOnly` | `true` | `true` / `false` | Only medics use casualties' items. `false` = anyone treating someone else does |
| `OnlyWhenPatientDown` | `false` | `true` / `false` | Only when the casualty is unconscious |
| `ApplyToAI` | `false` | `true` / `false` | Also refill AI medics. (Way 2 is always players only) |
| `MaxDistanceM` | `5` | 1 – 10 | Maximum distance (metres) between medic and casualty for an item to be taken. Being in the same vehicle always counts |
| `ReturnUnusedAfterS` | `20` | 5 – 300 | If a casualty's item was taken for a treatment that didn't happen (cancelled, interrupted), it goes back to the casualty after this many seconds |
| `DebugLog` | `false` | `true` / `false` | Writes every item taken, used, refilled and returned to the server log |

Matching rules: the same item first, otherwise the same kind of item (a USSR bandage replaces a US one). Saline bags only match the same size, and each drug only matches itself. Self-treatment is never affected. If the medic's inventory is full, the casualty keeps their item.

---

## IVLine

Makes saline bags behave like real IV lines. Applies to the stock 750 ml bag and the CSM 1500 ml bag.

| Setting | Default | Allowed | What it does |
|---|---|---|---|
| `Enabled` | `true` | `true` / `false` | Turns every IV line rule on or off, including the IV row on the monitor |
| `PauseWhenMoved` | `true` | `true` / `false` | Moving the casualty stops the drip until they're still. The paused time is added back, so the whole bag still goes in |
| `MoveSpeedMS` | `0.5` | 0.1 – 10 | Above this speed (metres per second) the casualty counts as moving. Being dragged, carried or walking all count. Raise it if conscious casualties walking slowly pause their own drip too often |
| `PullOutChancePerS` | `0.02` | 0 – 1 | Chance per second of movement that each line is pulled out (0.02 = 2%). A pulled-out bag stops for good and the rest is lost. `0` = lines never come out |
| `KeepFlowingInVehicles` | `true` | `true` / `false` | Riding in a vehicle doesn't count as moving, so drips keep running during casevac |
| `TourniquetStopsFlow` | `true` | `true` / `false` | A tourniquet on the same arm stops the drip until it comes off |
| `BlockOnTourniquettedArm` | `true` | `true` / `false` | The saline action is greyed out on an arm with a tourniquet ("Tourniquet on this arm") |
| `PulledOutReportS` | `600` | 0 – 3600 | How long (seconds) Blood Sweep and the monitor keep showing a pulled-out line, or until a new bag goes into that arm |
| `NotifyPullOut` | `true` | `true` / `false` | When a line comes out, hints go to the casualty (if conscious), the medic who put the bag up, and whoever is carrying or dragging the casualty |
| `BloodEffectOnPullOut` | `true` | `true` / `false` | The casualty sees blood at the edges of the screen for a moment when their line is pulled out |
| `DebugLog` | `false` | `true` / `false` | Writes every line start, pause, restart and pull-out, with blood volume, to the server log |

How likely a line is to come out while moving, at the default 2% per second:

| Time moving | Chance the line comes out |
|---|---|
| 10 s | about 18% |
| 20 s | about 33% |
| 60 s | about 70% |

There is no limit on how many IV lines a casualty can have. (Older versions had a `MaxLines` setting; it's no longer used.)

---

## Medication

Two rules on top of ACE Medical's drugs.

### Epinephrine overdose

Once the amount of epinephrine in the blood goes above a threshold, every second carries a chance of an **arrhythmia**, which puts the casualty into ACE's cardiac arrest. CPR revives them as usual. Metoprolol lowers the risk but never removes it. There's no risk while the heart is already stopped, so epinephrine during CPR is safe until the casualty is revived.

| Setting | Default | Allowed | What it does |
|---|---|---|---|
| `OverdoseEnabled` | `true` | `true` / `false` | Turns the epinephrine overdose on or off |
| `OverdoseThresholdNM` | `550` | 50 – 100000 | Epinephrine level (nM) above which there's a risk. For reference, one shot peaks at about 245 nM around 23 s after injection |
| `OverdoseRatePerExcess` | `0.03` | 0 – 10 | How fast the risk grows above the threshold: chance per second = this × (level ÷ threshold − 1). At twice the threshold the chance is 3% per second |
| `MetoprololMaxProtection` | `0.5` | 0 – 0.95 | The most metoprolol can reduce the risk (0.5 = by half at most) |
| `MetoprololHalfProtectionNM` | `176` | 1 or more | Metoprolol level giving half of that protection. One metoprolol shot peaks at about 177 nM, so one shot takes about a quarter off the risk |
| `LogArrhythmiaToPatient` | `true` | `true` / `false` | Adds "Arrhythmia (epinephrine overdose)" to the casualty's ACE medication log, so medics can see why the heart stopped |

Expected chance of cardiac arrest with the defaults (healthy casualty):

| Epinephrine given | Chance |
|---|---|
| 1 or 2 shots at once | 0% |
| 3 shots, 30 s or more apart | 0% |
| 3 shots, 10 s apart | about 15% |
| 3 shots at once | about 21% |
| 4 shots, 10 s apart | about 43% |
| 4 shots at once | about 54% |
| 4 shots at once + 1 metoprolol | about 44% |
| 5 shots at once + 3 metoprolol | about 59% |

### Medic-only metoprolol and naloxone

| Setting | Default | Allowed | What it does |
|---|---|---|---|
| `MedicOnlyMetoprololNaloxone` | `true` | `true` / `false` | Only players carrying a medical kit can inject metoprolol and naloxone. For everyone else the actions are greyed out ("Requires a medical kit") and the items can't be used from the inventory. AI is never blocked |
| `DebugLog` | `false` | `true` / `false` | Writes the overdose risk (every 5 s while above the threshold), each arrhythmia and each refused injection to the server log |

Naloxone needs no settings: in ACE it already cancels morphine completely and wears off first.

---

## Debug logging

Most sections have a `DebugLog` setting. It writes detailed lines to the **server's** console log (on a dedicated server, the log in the server's profile folder). It doesn't affect players' clients or show anything in game.

Use it while setting up or testing, and **turn it off on live servers**: some features log every second per casualty.

| Section | What gets logged |
|---|---|
| `BloodSweep` | Each sweep's total and per-region bleed rates and health |
| `WoundReopening` | Each bandage roll and delay, each reopen and each heal |
| `PatientSupplies` | Each item taken, used, refilled and returned |
| `IVLine` | Each line start, pause, restart and pull-out, with blood volume |
| `Medication` | Overdose risk, arrhythmias and refused injections |

---

## Testing presets

Temporary values that make features easy to see while testing. Put the defaults back afterwards.

**Wound reopening, quickly:** bandage **without** a medical kit (medic bandages always hold).

```json
"WoundReopening": {
 "Enabled": true,
 "ReopenChance": 1,
 "MinDelayS": 10,
 "MaxDelayS": 15,
 "MinorWoundHealth": 0.75,
 "HealedHealth": 0.95,
 "MaxReopens": 1,
 "DebugLog": true
}
```

**IV lines, checking pauses without lines coming out:** set `"PullOutChancePerS": 0` and `"DebugLog": true`.

**IV lines, checking pull-outs:** set `"PullOutChancePerS": 1` and drag the casualty; the line comes out within a second.

**Epinephrine overdose, every time:** set `"OverdoseRatePerExcess": 1` and give 4 shots at once.

**Treatment speed, obvious difference:** set `"MedicTreatOthersTime": 0.25` and compare a medic with and without a medical kit.

---

## Troubleshooting

| Problem | Check |
|---|---|
| Changes have no effect | Restart the server or scenario. Make sure you edited the **server's** file, in the folder set by `-profile` |
| My values went back to defaults | The file probably isn't valid JSON (missing or extra comma, quotes around `true`). Check it with a JSON validator |
| A new setting isn't in my file | It's added on the next start. Look for a line in the server log about missing settings being added |
| Only one IV line works, or drugs are blocked while saline runs | *Faster Medics* is loaded. Remove it; CSM - Medical replaces it |
| Morphine doesn't work on other players in a safezone | A safezone script (for example in CSM Mission Framework) redirects it to the medic. Test outside the safezone |
| Wounds never reopen | Bandaging with a medical kit always holds; test without one. Otherwise the body part may be healing before `MinDelayS`; see the tuning tip under [WoundReopening](#woundreopening) |
| The monitor detaches by itself | The medic moved beyond `SignalRangeM`, went down, or dropped their medical kit |
