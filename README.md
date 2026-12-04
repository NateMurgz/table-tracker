# Table Tracker - GM Screen (5e 2024)

A GM screen for D&D 5e (2024 rules) on your CORSAIR XENEON EDGE. Turn order, HP, conditions, concentration, monster stat blocks, party sheets and a rules reference sit on the touchscreen under your monitor.

Get it on the **Elgato Marketplace**. This page is for help and support.

![Combat on the Edge](images/1-combat.png)

## What you need
- A CORSAIR XENEON EDGE with iCUE on Windows
- **For live sync:** Foundry VTT v13 or later, running on the same PC, with the free [Edge Bridge](https://github.com/NateMurgz/edge-bridge) module and the dnd5e system
- **Without Foundry:** nothing else. Manual mode runs by touch at any table.

Best at **XL** (full width). It works at smaller sizes, with less on screen.

## Set up with Foundry VTT
1. Add the widget to your Edge in iCUE.
2. In Foundry's **Setup** screen, go to **Add-on Modules → Install Module** and paste this manifest URL:
   ```
   https://github.com/NateMurgz/edge-bridge/releases/latest/download/module.json
   ```
3. In your world, enable **Edge Bridge (Table Tracker)** in **Manage Modules**. Log in as the GM.
4. Start a combat. The Edge picks it up within a couple of seconds.

**See your party between fights:** in the Actors tab, create a **Group** actor, drag your characters into it, then right-click it and choose **Set as Primary Party**.

## Manual mode (no Foundry)
In the widget's settings, set **Source** to **Manual**, then fill in the **Party** and **Enemies** boxes:

```
Party:   Aria lvl9, Bram lvl9, Cass lvl9
Enemies: Goblin x3 hp3d6 ac15 +2 cr1/4, Ogre hp59 ac11 -1 cr2
```

| Token | Meaning | Example |
|---|---|---|
| `xN` | how many | `Goblin x3` |
| `hpN` or `hpNdM+K` | hit points, fixed or rolled | `hp59`, `hp3d6+2` |
| `acN` | Armor Class | `ac15` |
| `+N` / `-N` | initiative bonus | `+2` |
| `lvlN` | player level (encounter difficulty) | `lvl5` |
| `crN` / `xpN` | monster CR or XP | `cr1/2`, `xp1800` |
| `laN` / `lrN` | legendary actions / resistances | `la3 lr3` |
| `inlair` | 2024 monster fighting in its lair | `inlair` |
| `lair` / `lair20` | 2014-style lair action at initiative 20 | `lair` |
| `speed:` | speeds | `speed:40/fly80hover` |
| `res:` `imm:` `vul:` | damage traits | `res:fire/cold` |

Tap **Roll initiative**, enter each player's roll, and run the fight by tapping creatures.

## Features
- **Combat:** initiative order, HP with temp and max HP changes, AC changes, conditions with durations, concentration with save DC prompts, exhaustion, death saves, legendary actions and resistances, lair actions, reactions, a turn timer
- **Header:** encounter difficulty (2024 XP budget), party, NPC and enemy health, scene name, who's concentrating
- **Monster stat blocks:** actions, recharge, saves, damage, spells and speeds with 2024 condition rules
- **Between fights:** party cards with race and classes, a tap-through character sheet, and a GM screen with DCs, encounter budget, travel pace, rests, weather and the full rules reference
- **After a fight:** damage dealt and taken, healing, finishing blows, who went down, plus a running recap for the session
- **Optional:** turn reminders, condition tips, sounds, portraits

## Screenshots

**Monster stat blocks at a tap**
![Monster stat block](images/2-monster.png)

**Your party and a GM screen between fights**
![Party view and GM screen](images/3-party.png)

**Tap a hero for their sheet**
![Character sheet](images/4-sheet.png)

**Who did what, when the dust settles**
![End-of-combat summary](images/5-summary.png)

## Troubleshooting
**"Waiting for Foundry VTT"**
- Is Edge Bridge enabled in this world, and are you logged in as the GM?
- Press **F12** in Foundry. The Console should show `murgz-edge-bridge | ready`.
- After installing or updating Edge Bridge, restart Foundry fully.
- Is Foundry on port 30000 on the same PC? Other ports, other computers, The Forge and Docker aren't supported yet.

**After updating the widget, nothing changed.**
Remove the widget from the Edge and add it again. iCUE keeps the old copy.

**The party view is empty.**
Set a Primary Party (see above), or assign each player a character.

**Something changed in Foundry but not on the Edge.**
The Edge shows what Foundry reports. If a spell or attack has no active effect, Foundry has nothing to send.

## Support
Open an **Issue** on this page with your iCUE version, Foundry version, dnd5e version and a photo or screenshot of the Edge.

How it's made
Designed, tested and maintained by me, a GM, at my own table. Built with AI coding assistance.

## Credits
This work includes material from the System Reference Document 5.2.1 ("SRD 5.2.1") by Wizards of the Coast LLC, available at https://www.dndbeyond.com/srd. The SRD 5.2.1 is licensed under the Creative Commons Attribution 4.0 International License, available at https://creativecommons.org/licenses/by/4.0/legalcode.

Table Tracker is unofficial and isn't endorsed by Wizards of the Coast, Foundry Gaming or CORSAIR.
