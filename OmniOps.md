# OmniOps

**OmniOps** is your command view. It has three tabs: **Overview**, **Waypoint** and **Reputation**.

## Overview
Built from the events your linked app reads in `Game.log`:

| Card | What it shows |
|---|---|
| **Lifetime board** | **Time played** (hours, sessions and a line of hours per week), **Combat** (kills, deaths, K/D, ships lost by cause, per-week bars) and **Missions** (completed, failed, success meter, per-week bars) |
| **Kill board** | A ring of ships you destroyed, NPC against player, with the total; picture cards for your top four ships; bars for the next six; the full list in a fold. Nobody is named |
| **Contract outcomes** | A ring of every contract: done, failed, abandoned and taken with no end in the log, with the done % of those that ended. Then one bar per contract type. A type you fail often is flagged, because it may be bugged on the patch |
| **Live session** | The current session, with hours played |
| **Active timers** | The same timers as Log & Bridge › OmniDash; signed in, they also show in the app's overlay |
| **Pre-launch checklist** | Your own checklist; ticked items go stale after a patch so you check them again |
| **Squad transponder** | Opt-in: your wingmen and whether they are on your shard |
| **Location pins** | Places you saved |
| **Flagship** | A small copy of your [Flagship](Flagship-and-Fit-Check) |
| **Briefing** | Quick picks for industry from live prices and refinery yields |

> Events need the desktop app linked. See [Linking the App and Site](Linking-the-App-and-Site). The kill-by-kill timeline is in [Log and Bridge › Combat logs](Log-and-Bridge#combat-logs).

> The game log doesn't say which kill belonged to which contract, so the kill board covers every ship you destroyed.

## Waypoint

### Recon Map
Every place in **Stanton, Pyro and Nyx** from the game files, on a 3D globe of its planet or moon: Onyx facilities, bunkers, distribution centres, contested zones, labs, outposts and more.

- **Filters** by kind of place.
- **Places with no quantum marker** show where to jump and which way to fly (surface distance and bearing from the nearest marked place).
- **Day and night** on the globe, using star positions measured by [VerseTime](https://github.com/dydrmr/VerseTime).
- **PvP risk** from the system's law and any armistice zone around the place.

### Nearest to me
Pick where you are to list every location in that system **by distance**, with the **quantum time for your active ship**. Filter by what you need (refuel, repair, shops and so on).

## Reputation
Every reputation ladder in the game data, with your current rank. Hauling ladders are listed first.

- Pick a rank to set it. Signed in, it syncs with OmniGlass OS **both ways**.
- The app can also read your rank from a screenshot of the in-game **Reputation** screen. See [Screenshot Reader](Screenshot-Reader).
- Filter for ladders whose ranks unlock blueprints.
