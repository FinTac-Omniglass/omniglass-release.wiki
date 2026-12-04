# Changelog: December 3–4, 2026

**OmniGlass OS 1.5.2** and a big round of **omniglass.org** updates.
Game data is for **Star Citizen Alpha 4.10.3 LIVE**.

**Contents**
- [OmniGlass OS (desktop app)](#omniglass-os-desktop-app)
  - [1.5.2](#152)
  - [1.5.1](#151)
- [omniglass.org](#omniglassorg)
  - [Hauling and missions](#hauling-and-missions)
  - [Fleet and org](#fleet-and-org)
  - [Ships and 3D](#ships-and-3d)
  - [Performance (Firefox especially)](#performance-firefox-especially)
  - [Fixes and polish](#fixes-and-polish)
  - [Trust and legal](#trust-and-legal)

---

## OmniGlass OS (desktop app)

### 1.5.2

#### Whole contract lists from one screenshot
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

#### Open source
The app's source code is public under **GPL-3.0** and copied into the [omniglass-release](https://github.com/FinTac-Omniglass/omniglass-release) repository with every release.

#### New owner name
OmniGlass is published by **N & K Services DBA** (README licence section and the About screen).

### 1.5.1

#### Hours played
- Your all-time hours in Star Citizen, added up from every game log on your PC, appear at the end of the **Events** strip. Hover for sessions and the first day.
- While linked, each session goes to your profile and shows under **OmniOps › Overview** on the site.
- **Skip test servers** leaves PTU out.

---

## omniglass.org

### Hauling and missions

#### Find a mission: filters
- **Rank filter**, using each mission's minimum and maximum standing.
- **Ranks from titles.** Covalex and the other hauling firms have only a placeholder standing in the game data, so their rank is read from the title ("Senior Rank - Large Cargo Haul").
- **Hauling / Courier / Mercenary / Bounty filter**, from the faction XP each mission pays. Hauling and Courier are the two separate hauling XP paths.
- **Alliance Aid** and **uninitialized** missions are removed.
- **Covalex fix:** many Covalex missions list no system, so a system filter now keeps them instead of dropping them.

#### Find a mission: all results
The list showed only the top 25 by pay. It now says **"Showing 25 of N"** and has **Show more**.

#### Run planner (TacBoard)
From the contracts on your board, it picks which ones to take and the order of pick-ups and drop-offs.
- Aims for the **most aUEC per hour**, or the **most contracts per hour** (for XP).
- Keeps to your hold and the **10-contract limit**.
- Shows total pay, run time and a loading order.

#### Contracts from screenshots: whole lists
*Requires OmniGlass OS 1.5.2.*
- Every row of the mobiGlas contract list appears under **TacBoard › From your screenshots**, once each.
- A contract read open replaces its rounded row.
- Up to **40** are shown (was 8).
- Hauling rows have **Fill in**.

### Fleet and org

#### Live org fleet
Now the first step in **Fleet Manager**.
- Create an org or join with an invite link, sign in with **Discord**, and choose which ships to share. Everyone sees one shared fleet that updates on its own.
- Only ship models and nicknames are shared, under the RSI handle you type.
- Limits: **5 orgs** per player, **100 members** per org.
- **Delete my data** removes your memberships.

#### Fleet import
- Import a fleet from a **.json** or **.csv** file (HangarLink, CCU tools, spreadsheets). The import is at the top.
- Better name matching (for example **Constellation Taurus**).
- Re-importing the same file adds nothing new.

#### Org fleet codes
Merging skips ships you already have, so you and your crew can trade codes back and forth.

#### Concept ships
Ships still in concept (**Merchantman**, **Pioneer**, **Odin** and more) can be added to your fleet.

### Ships and 3D

#### Flagship interiors from the game files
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

#### Weak points
The old schematic is removed. The 3D view is the only view, and its colours match the lists.

#### Avionics Lab
Ship-specific guns (Vanguard, Stingray, Idris, Polaris, Perseus, Meteor, Vanduul guns, PDCs) are offered only on the slots built for them.

#### Materials
- A summary of what all your planned crafts need, and where to mine each material.
- **Materials you have** syncs with your profile.

### Performance (Firefox especially)

| Change | Before | Now |
|---|---|---|
| 3D views | Kept running on every page once opened | Draw only when something changes; stop when off screen, the tab is hidden, or nothing has moved for 0.5 s |
| Blur (Firefox) | About 20 blurred, see-through panels | Plain, slightly darker panels |
| Top bar sweep | Played forever | Plays twice |
| Prices and refinery data | Re-downloaded on every open of OmniOps or Plan | Loaded once per visit |
| Home icons | Full size | Half the bytes; heading order fixed (PageSpeed) |

### Fixes and polish
- **Trade routes:** no sideways scrolling on 1920 px screens.
- **Top bar:** the active ship sits on the left and shrinks instead of overlapping.
- **Avionics Lab:** the header no longer overlaps on narrow windows or when zoomed.
- **Labels:** the `sys://` labels are removed.

### Trust and legal
- **Security policy:** a new page at [omniglass.org/security.html](https://omniglass.org/security.html). Report issues to [security@omniglass.org](mailto:security@omniglass.org).
- **Publisher:** **N & K Services DBA** on every page, the privacy policy and the terms.
- **Privacy policy:** new sections for live org fleets and the contract-list screenshot fields.