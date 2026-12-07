# Hauling and TacBoard

The **Hauling** hub has three tabs: **TacBoard**, **Trade routes** and **GridMaster**.

---

## TacBoard
Find missions, stack the contracts you've accepted, and see your cargo manifest checked against your **active ship's hold**.

### Find a mission
Search the full mission database for the current patch (from the [Star Citizen Wiki API](https://api.star-citizen.wiki)).

| Filter | What it does |
|---|---|
| **Search** | Every word must match the title, contractor, system or category |
| **Kind** | Hauling · Courier · Mercenary · Bounty. Hauling contractors pay into **two separate XP paths**, Hauling and Courier; their combat jobs count as Mercenary |
| **System** | Stanton, Pyro or Nyx. Missions that list **no system** (many Covalex contracts) are kept, not dropped |
| **Rank** | Any rank · No rank needed · a specific rank. The list follows the kind and system you picked and is grouped by faction. Covalex and other hauling firms are ranked from their titles ("Senior Rank - Large Cargo Haul") |

- Results show **25 at a time** with a count. Use **Show more** for the rest.
- **Alliance Aid** event missions and uninitialized templates are left out.
- Each result shows the contractor, system, kind, rank needed, the reward from the game files and whether its cargo **fits your hold**.
- Many hauling contracts are **priced by the game when offered**, so their reward shows as *priced in game*. For the real figure, use the [Screenshot Reader](Screenshot-Reader).
- **Fill in** puts a hauling mission into the contract form; **Add** puts a bounty or job straight on the board.

### From your screenshots
With the desktop app linked and its screenshot reader on, contracts you screenshot in **mobiGlas › Contracts** appear here:
- **The open contract**, with its **exact** reward and every cargo leg. **Add** puts each leg on the board.
- **Every row of the list** beside it (Offers or Accepted), with its **rounded** reward ("about ¤80,000"), rank range and time left. Hauling rows have **Fill in**.
- Each contract shows once. A contract read open replaces its rounded row. Up to 40 are listed.
- **Add accepted contracts to the board** (on by default): contracts you screenshot under **Accepted** go onto the board by themselves, once, with one leg per pickup. Contracts you finished or removed are not put back.

### The board
- **Hauling stacker:** each leg's pick-up, drop-off, SCU and item. TacBoard checks the total against your hold and the game's **10-contract limit**.
- **Cargo manifest:** what to drop where, stop by stop.
- **Bounty & job stacker:** bounties and other jobs, grouped by system.

### Run planner
The planner sits at the top of the right-hand column, above **Cargo grid & box sizes**. From the contracts on your board, it chooses **which ones to take** and **the order of pick-ups and drop-offs**.

1. Press **Plan my run** after choosing the goal: **most aUEC per hour**, or **most contracts per hour** (for XP).
2. Optionally set where you start, and the minutes you spend at each stop (default 4).
3. Read the plan: the stops in order, total pay, run time, aUEC per hour, the contracts left out and why, and a **loading order** (load first what you drop last).

How it works:
- It keeps to your hold (unload before load) and the 10-contract limit.
- It adds whichever contract improves the run's rate most, then drops any contract that slows the run down.
- Travel times come from [UEX](https://uexcorp.space) orbit distances plus your ship's quantum speed and spool time. Where a distance is unknown, it uses a cautious estimate and marks it.

> The planner works from **your board**: no public source lists the contracts the game is offering you right now. Screenshot your Offers list to fill the board quickly, or use **Contracts you can get** below.

### Contracts you can get
Under **Browse contracts you can get** in the run planner: the hauling contracts your rank unlocks, from the game files, best first for a run from where you start.

| Control | What it does |
|---|---|
| **Faction** | Every hauling faction, with how many contracts it has |
| **Contract type** | Local, Planetary, Solar and the intro contracts |
| **Rank** | Your rank with that faction. It is taken from [OmniOps › Reputation](OmniOps#reputation) when you set it there, and remembered per faction. With *All hauling factions*, each faction uses your own rank with it |
| **Only this rank** | Keeps just the contracts that ask for exactly that rank (contracts also show to higher ranks) |

- Each row shows the pay, SCU, an estimated time and aUEC (or contracts) per hour. Pick the **cargo**, **pickup** and **drop-off** mobiGlas gave you, then **Add** puts it on the board.
- mobiGlas picks one pickup and one drop-off from each list when it offers the contract, so times and per-hour rates are estimates (`* Est`). Pay, rank and SCU are the game's.
- **Data gap:** the game data we read so far only has **Covalex** hauling contracts. Dead Saints, Ling Family Hauling and Red Wind Linehaul are listed as *no contracts in the game data yet*.

---

## Trade routes

### OmniRoute: best trade runs
The cheapest place to buy and the dearest place to sell each commodity, from the latest [UEX](https://uexcorp.space) prices.
- Only prices with stock or demand seen in the **last 7 days** count, and the run size is capped by both.
- Set your **cargo SCU**, limit to the **same system**, and rank by **run total** or **aUEC per Gm**.
- **Two-stop runs:** sell at a middle stop, buy the best load there and carry it on.
- A distance marked `*` is between the two orbits the terminals sit in, so it is approximate.

### Route builder
Build your own run leg by leg: what you buy, where, where you sell it and the SCU. Each leg shows its profit and the run shows the total. Chain the next leg from where the last one sold, or close the loop.

---

## GridMaster
How a load splits into the standard container sizes (1, 2, 4, 8, 16 and 32 SCU), and where the boxes go in each cargo grid of the ship you pick (your active ship to start with). Draw it in **3D** or **top-down, layer by layer**; **turn 90°** to see it from another corner.

- **Automatic:** type **Cargo SCU** and it splits the load largest-first. The box counts show what the plan actually fits in that ship.
- **Your own boxes:** change any box count (32, 16, 8, 4, 2 or 1 SCU) and the plan places exactly those. Boxes that find no room are named by size. **Split Cargo SCU for me** goes back to automatic.
- **From the run planner:** *See it in GridMaster* packs each drop-off in loading order and colours the boxes by stop.

Grid sizes come from the game-file data on the [Star Citizen Wiki](https://starcitizen.tools). The placement is a simple estimate, so the in-game layout may differ. Ore pods and other extra storage are not counted.
