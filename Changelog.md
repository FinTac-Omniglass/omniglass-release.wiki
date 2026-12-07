# Changelog

Newest first. Releases of the app are also on the [releases page](https://github.com/FinTac-Omniglass/omniglass-release/releases).

## December 4–7, 2026

**OmniGlass OS 1.5.3, 1.6.0 and 1.7.0**, and the **omniglass.org 2.0** look (WebOS v2.1).
Game data is for **Star Citizen Alpha 4.10.3 LIVE**.


### OmniGlass OS (desktop app)

#### 1.7.0: a quieter title bar
- The title bar keeps only the view switch (In-game HUD, Local engine, OmniOps web) and the window buttons.
- The **theme** picker is in **Settings › Profile & sync › Display**.
- The **sync status pill** and its drop-down are gone. The Game.log status, pairing code (Copy and New code), game data status and Open the web companion are at the top of **Settings › Profile & sync › Link with omniglass.org**.
- The **shard pill** is gone. The shard stays on the Events tab, where you can note it and mark it as bad.
- **Show my code** (on a PC that isn't linked yet) opens Settings › Profile & sync with the pairing code.

#### 1.6.0: the omniglass.org look
The window and the in-game HUD now look like the website: see-through panels, rounded corners, plain sentence case and fewer bright colours.

- **Themes:** the same ten as omniglass.org. **Royal Bureau** (navy and gold) is the new default, plus the nine ship makers. Bureau amber, Polar ice, Reactor phosphor and Night ops red are retired; if you used one, the app opens in Royal Bureau.
- **Tags** are a coloured dot and a word (Can take, Locked, Owned, Illegal…) instead of boxed capitals.
- **Events strip:** two labelled groups.
  - **Today:** missions, contracts, blueprints, kills (PvE and PvP), ships lost and deaths.
  - **All time:** hours played, sessions, average session and your first day, with a small line of hours per week.
- **Reputation** no longer repeats "Standing" on every row. **Settings** shows each status line once.
- **In-game HUD:** same look; where your cards sit and their sizes are unchanged.
- Text uses Windows' Bahnschrift and Segoe UI.

#### 1.5.3
- **Contracts with several pickups:** a contract with one delivery and several pickups (the Senior Large Haul has three) now gives one leg per pickup. The total is split evenly in whole SCU (497 SCU over three pickups reads as 166, 166 and 165), so check the legs against the contract.
- **Event list:** "Hide hangar noise" is now four switches: remove hangar elevator lines, fold them into one row, hide area changes, and hide ship pulls and spawns. Your old setting carries over.
- **Reputation:** the hauling ladder is listed first in each faction.

---

### omniglass.org

#### The 2.0 look
- **Left rail:** the 12 sections in four groups (Command, Fleet & gear, Industry, System). Each group folds, and you can **pin** any section or area to a **Favorites** group at the top (up to 8). With *Sync display preferences too* on, pins follow you.
- **Top bar:** the section's areas as pills, the patch stamp, QT Search and the clock.
- **Themes:** Royal Bureau is the default, plus the nine manufacturer themes, each with its maker's mark. Bureau amber, Polar ice, Reactor phosphor and Night ops red are retired.
- **Cards and tables:** calm panels, sentence case everywhere, numbers right-aligned, details sliding in from the right on mid-size screens.
- **Phones:** a new top bar (menu, title, pin, search), a menu with the folding groups and Favorites, and one row of area pills that sticks under the top bar. Screens that were wider than the phone now fit.
- **New addresses:** `#omniops`, `#item-finder`, `#salvaging` and `#log-bridge`. The old ones still work. An area opens straight from its address (`#hauling/gridmaster`).
- The **primary ship** is set in **Hangar**, or from your account panel for the ship your org assigned you. The ship card at the foot of the menu shows it.
- **Your account menu:** your Discord picture and name at the foot of the menu open an account panel on the left: **Display** (theme, sky and star field), **Orgs** (your rank and assigned ship), Profile sync, Bring your profile over, Browser vault, Your data and Sign out. Calculator and Refresh sit just above it.
- **Sky:** one of four, or **Auto** (a different sky for each section), in the account panel's Display. It syncs with your display preferences.
- **Help › Guide** is this wiki, on the site: contents, search across every page, and links between pages that stay on the site. Under it, **Still stuck?** opens a bug report or idea thread with a short template copied (website version, browser, and the app version when it's linked), or e-mails support.
- **Help › What's new:** the website's changes, the desktop app's release notes, a **Roadmap** (Now, Next, Later and Shipped, no dates) and the newest threads **From Discussions**.
- Fixed: on desktop, the phone menu's Theme, Calculator, Stars and Refresh buttons showed under Sign in.

#### Search (SCOmniAI)
- Fixed: every question failed with "the AI model name was not accepted". Questions are answered again.

#### OmniOps
- **Economy** on Overview: your wallet balance over time and money in and out per day (14, 30 or 90 days), from Economy Ledger.
- **Reputation:** one row per faction (job ladder beside Standing), grouped by type, a **Mine / All** switch, a summary of your ranks, and ranks set in the side panel with the points to the next rank. See [OmniOps](OmniOps#reputation).
- **Lifetime board:** three groups. **Time played** (with a line of hours per week), **Combat** (kills and deaths per week, ships lost by cause) and **Missions** (completed and failed per week, success meter).
- **Kill board** is now a chart: an NPC / player ring with your total, picture cards for your top four ships, bars for the next six, and the full list in a fold.
- **Contract outcomes** is now a chart: a ring of done, failed, abandoned and "no end in the log" across every contract, with done % of those that ended, then one bar per contract type.
- **Recent events** and the kill-by-kill combat list are gone from Overview. Live session and the desktop app show recent events, and Log & Bridge › Combat Logs keeps the full timeline.

#### Hauling
- **Contracts you can get** (TacBoard): the hauling contracts your rank unlocks, from the game files, best aUEC (or contracts) per hour first from where you start. Pick the cargo, pickup and drop-off, then **Add** it to the board.
  - Pick a **hauling faction** and a **contract type** (Local, Planetary, Solar). Each faction uses your own rank with it.
  - **Only this rank** keeps just the contracts that ask for the rank you chose.
  - Only Covalex contracts are in the game data we read so far. Dead Saints, Ling Family Hauling and Red Wind Linehaul are listed as "no contracts in the game data yet".
- The **run planner** now sits at the top of the right column, above Cargo grid & box sizes.
- **Accepted contracts from screenshots** go onto the board by themselves, once, one leg per pickup (switch in *From your screenshots*).
- **Find a mission:** ranks follow the kind and system you picked, grouped by faction.
- **GridMaster:**
  - Set how many boxes of each size you want (32, 16, 8, 4, 2, 1 SCU) and the plan places exactly those. *Split Cargo SCU for me* goes back to the automatic split, which now matches what the plan actually fits.
  - Boxes that don't fit are named by size.
  - "See it in GridMaster" from the run planner packs each drop-off in order and colours boxes by stop.
- The TacBoard's stacker and manifest no longer scroll sideways, and screenshot rows wrap.

#### Hangar
- **My fleet** is one table:
  - **Summary strip:** ships, cargo, pledge store (USD), in-game spending (aUEC) and the roles you cover. It replaces the Fleet cost ledger.
  - **One row per ship.** Click a row to edit it in a side panel: status (**Stored**, **Active** or **Primary**), nickname, how you got it, cost or rental, who flies it, loadout and Remove.
  - **Import** (file or pasted names) sits behind one button.
- **Ship catalog:** a picture grid (three across on PC) with manufacturer, career and size filters, sorting by name, size or cargo, **+ Fleet** on every ship and an **In your fleet** mark.
- **Friends you fly with** is now **Org roster**, in **Fleet Manager** above the org fleet wishlist. It is still kept in your browser only.
- **Org ranks and assigned ships:** the org's owner gives each member a rank and assigns one of the ships they share (Fleet Manager › Members). See [Hangar and Fleet](Hangar-and-Fleet#live-org-fleet).
- Real-money amounts read as **USD** ("840 USD"), never with a dollar sign.
- **Flagship:** every carrier's hangars and pads take craft by measured size, with the limits CIG has stated (Polaris, Idris, 890 Jump, Carrack, Starlancer TAC, Liberator).

#### Plan: Wikelo barter
- **Every Wikelo contract** from the game files: what you get (with a picture), what he asks for and the rep it pays. Search and filter by kind.
- **Standing card** at the top: type your Wikelo rep (kept in your browser) to see your standing, a meter to the next one, and the contracts that get you there in the fewest turn-ins. Every contract card shows its rep and how many turn-ins reach your next standing.
- Contracts that give blueprints have **+ Blueprint wishlist** buttons.

#### Smaller fixes
- Plain words and sentence-case labels across the site; headings match the area names.
- "Musashi Industrial and Starflight Concern" now shows in full everywhere.
- File-picker buttons are no longer in capitals.
- Faster loading: hidden panels wait until shown and 3D views sleep when off screen.

---

## December 3–4, 2026

**OmniGlass OS 1.5.2** and a big round of **omniglass.org** updates.
Game data is for **Star Citizen Alpha 4.10.3 LIVE**.


### OmniGlass OS (desktop app)

#### 1.5.2

##### Whole contract lists from one screenshot
A screenshot of **mobiGlas › Contracts** now reads every row of the list on the left (**Offers** or **Accepted**), not just the open contract.

| Read per row | Example |
|---|---|
| Title | Junior Rank - Direct Medium Cargo Haul |
| Rank range | 50-2000 |
| Contractor | Covalex Independent Contractors |
| Reward | ~80,000 (approximate) |
| Time left | 1h 11m |

- The list rounds rewards ("80k"), so they are marked as **approximate**. The open contract still gives its **exact** reward and cargo legs, and replaces its own row.
- Rows with the same title count as separate contracts.

##### Open source
The app's source code is public under **GPL-3.0** and copied into the [omniglass-release](https://github.com/FinTac-Omniglass/omniglass-release) repository with every release.

##### New owner name
OmniGlass is published by **N & K Services DBA** (README licence section and the About screen).

#### 1.5.1

##### Hours played
- Your all-time hours in Star Citizen, added up from every game log on your PC, appear at the end of the **Events** strip. Hover for sessions and the first day.
- While linked, each session goes to your profile and shows under **OmniOps › Overview** on the site.
- **Skip test servers** leaves PTU out.

---

### omniglass.org

#### Hauling and missions

##### Find a mission: filters
- **Rank filter**, using each mission's minimum and maximum standing.
- **Ranks from titles.** Covalex and the other hauling firms have only a placeholder standing in the game data, so their rank is read from the title ("Senior Rank - Large Cargo Haul").
- **Hauling / Courier / Mercenary / Bounty filter**, from the faction XP each mission pays. Hauling and Courier are the two separate hauling XP paths.
- **Alliance Aid** and **uninitialized** missions are removed.
- **Covalex fix:** many Covalex missions list no system, so a system filter now keeps them instead of dropping them.

##### Find a mission: all results
The list showed only the top 25 by pay. It now says **"Showing 25 of N"** and has **Show more**.

##### Run planner (TacBoard)
From the contracts on your board, it picks which ones to take and the order of pick-ups and drop-offs.
- Aims for the **most aUEC per hour**, or the **most contracts per hour** (for XP).
- Keeps to your hold and the **10-contract limit**.
- Shows total pay, run time and a loading order.

##### Contracts from screenshots: whole lists
*Requires OmniGlass OS 1.5.2.*
- Every row of the mobiGlas contract list appears under **TacBoard › From your screenshots**, once each.
- A contract read open replaces its rounded row.
- Up to **40** are shown (was 8).
- Hauling rows have **Fill in**.

#### Fleet and org

##### Live org fleet
Now the first step in **Fleet Manager**.
- Create an org or join with an invite link, sign in with **Discord**, and choose which ships to share. Everyone sees one shared fleet that updates on its own.
- Only ship models and nicknames are shared, under the RSI handle you type.
- Limits: **5 orgs** per player, **100 members** per org.
- **Delete my data** removes your memberships.

##### Fleet import
- Import a fleet from a **.json** or **.csv** file (HangarLink, CCU tools, spreadsheets). The import is at the top.
- Better name matching (for example **Constellation Taurus**).
- Re-importing the same file adds nothing new.

##### Org fleet codes
Merging skips ships you already have, so you and your crew can trade codes back and forth.

##### Concept ships
Ships still in concept (**Merchantman**, **Pioneer**, **Odin** and more) can be added to your fleet.

#### Ships and 3D

##### Flagship interiors from the game files
- Rooms, vehicle bays, cargo holds and landing pads for **201 ships** (Liberator, Polaris, Idris, Carrack, 890 Jump, Hercules, Galaxy and more), from the room outlines the game itself uses.
- Everything is placed on the same hull as the 3D model, so it sits where it really is.
- **Fit Check** now uses these pads and bays.

**Liberator**

| Area | From the game files |
|---|---|
| Top pads | Two, about 34 × 26 m |
| Vehicle bay | One enclosed bay, about 47 × 20 m, with rearm and refuel |
| Ramps | Front and rear |
| Cargo hold | The real hold |
| Forward pad | Removed: the game has none |

##### Weak points
The old schematic is removed. The 3D view is the only view, and its colours match the lists.

##### Avionics Lab
Ship-specific guns (Vanguard, Stingray, Idris, Polaris, Perseus, Meteor, Vanduul guns, PDCs) are offered only on the slots built for them.

##### Materials
- A summary of what all your planned crafts need, and where to mine each material.
- **Materials you have** syncs with your profile.

#### Performance (Firefox especially)

| Change | Before | Now |
|---|---|---|
| 3D views | Kept running on every page once opened | Draw only when something changes; stop when off screen, the tab is hidden, or nothing has moved for 0.5 s |
| Blur (Firefox) | About 20 blurred, see-through panels | Plain, slightly darker panels |
| Top bar sweep | Played forever | Plays twice |
| Prices and refinery data | Re-downloaded on every open of OmniOps or Plan | Loaded once per visit |
| Home icons | Full size | Half the bytes; heading order fixed (PageSpeed) |

#### Fixes and polish
- **Trade routes:** no sideways scrolling on 1920 px screens.
- **Top bar:** the active ship sits on the left and shrinks instead of overlapping.
- **Avionics Lab:** the header no longer overlaps on narrow windows or when zoomed.
- **Labels:** the `sys://` labels are removed.

#### Trust and legal
- **Security policy:** a new page at [omniglass.org/security.html](https://omniglass.org/security.html). Report issues to [security@omniglass.org](mailto:security@omniglass.org).
- **Publisher:** **N & K Services DBA** on every page, the privacy policy and the terms.
- **Privacy policy:** new sections for live org fleets and the contract-list screenshot fields.
