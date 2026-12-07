# Hangar and Fleet

The **Hangar** hub has six tabs: **Hangar Command**, **Fleet Manager**, **Ship Loadouts**, **Avionics Lab**, **Flagship** and **Fit Check**. This page covers the fleet tabs. See also [Avionics Lab and Loadouts](Avionics-Lab-and-Loadouts) and [Flagship and Fit Check](Flagship-and-Fit-Check).

---

## Hangar Command

### My fleet
The ships and vehicles you have, and how you got each one (pledge, aUEC, rental and so on).

**Summary strip:** ships, cargo of the ships you can fly, Pledge store (USD), In-game spending (aUEC, with rentals and REC) and the roles your fleet covers. Only the costs you type in count; nothing is read from your RSI account.

**The table:** one row per ship, with its picture, maker, SCU, roles, how you got it, cost, who flies it and its status. A ship with no source shows **Set how you got it**. On a phone a row shows the picture, the ship (with SCU and source) and the status.

**Click a row** to open it in a side panel:
| Field | What it does |
|---|---|
| **Status** | **Stored**, **Active** or **Primary**. Active ships count in Fleet Manager. The **Primary** ship's cargo and quantum figures feed Hauling, Mining and the ship card at the foot of the menu. Make another ship primary before setting the primary one to Stored |
| **Nickname** | Your name for it |
| **How you got it** | Pledge Store, CCU, dealership, rental, Wikelo, loaner and so on, with the cost or rental days for that kind |
| **Flown by** | You, or someone from your [Org roster](#org-roster) |
| **Loadout** | Stock or your saved loadout, with a link to the Avionics Lab |
| **Remove** | Takes it out of your fleet |

Press **Escape** or **×** to close the panel.

Signed in, your fleet follows you to every device. **Who flies each ship stays in this browser**, because it holds other players' names.

### Adding ships
| Way | How |
|---|---|
| **Search** | Type a ship name and add it |
| **Ship catalog** | **+ Fleet** on any ship |
| **Paste names** | Under **Import**: one per line. A pledge list works; anything after a dash or comma is ignored |
| **Import a file** | Under **Import**: A `.json` or `.csv` export from HangarXPLOR, FleetYards, another hangar tool, or a spreadsheet with a *name*, *model* or *ship* column |

About file imports:
- You see what was found **before** anything is added.
- Custom ship names and counts come across. Upgrades (CCUs), skins and other non-ship items are left out.
- **Re-importing the same file is safe:** ships already in your fleet are skipped.
- Store names such as *Constellation Taurus* are matched to the right ship. A name that could be more than one ship is left for you to pick.

### Concept ships
Ships still in concept (**Merchantman**, **Pioneer**, **Odin** and more) can be added to your fleet. They are marked as concept and have no stats or loadout.

### Ship catalog
Ships and ground vehicles as a picture grid (three across on PC), with their stats and where to buy them in game.
- **Filters:** search, ships or ground vehicles, **manufacturer**, career and size (1 to 5, and 6+ for capital ships). Sort by name, size or cargo.
- **+ Fleet** adds a ship to My fleet. Ships you have show **In your fleet**.
- Open a ship for its details in a side panel: compare up to three ships, set it as your active ship, stats and where to buy it.

---

## Fleet Manager

### Org roster
The people in your org you fly with, and their rank as shown on the RSI website. Pick them as a ship's pilot in My fleet or as a captain in Role assignment. **Names stay in this browser**: never sent to OmniGlass and never put in a fleet code.

### Live org fleet
One shared fleet for your org that **updates on its own**.

**Create an org**
1. Sign in with Discord.
2. Under **Create an org**, type the org name and your RSI handle, then press **Create**.
3. Share the **invite link** in your org's Discord. You can reset it any time.

**Join an org**
1. Open the invite link (or paste the code under **Join an org**), type your RSI handle and press **Join**.
2. Every ship in your fleet is shared when you join. **Untick any you'd rather not share.**

**What is shared:** only each ship's **model and nickname**, under the RSI handle you type. Your Discord account and the rest of your profile are never shown. The view refreshes every minute while open.

**Ranks and assigned ships:** under **Members**, the org's owner types a rank for each member (their own words) and assigns one of the ships that member shares, then presses **Save**. Every member sees the list. Your rank and assigned ship also show under **Orgs** in your account panel (click your name at the foot of the menu), where **Make it my primary** makes the assigned ship your primary ship.

**Limits:** you can be in **5 orgs** and own **3**. An org holds up to **100 members**. The owner can remove members and delete the org. **Delete my data** removes your memberships and the orgs you own.

### Fleet summary
Active and standby ships, active and total cargo SCU, and active crew. *Active* is every ship set to Active, plus the primary; *Active crew* adds the crew on roles marked Active.

### Role assignment
Give each role (for example *Hauler*, *Escort*, *Light Mining*) a ship, a captain and crew, and track its status.

### Group fleet exporter: fleet codes
One **org fleet code** (it starts `OGF1.`) carries a fleet, its roles and the org wishlist. Costs are never in the code.
- **Copy** or **Copy for Discord**, and send it to your crew.
- Under **Load an org fleet code**:
  - **Merge into my fleet** adds the code's ships, **skipping any already in your fleet**, so you and your crew can trade codes back and forth.
  - **Replace my fleet** swaps your fleet and roles for the code's.

### Org fleet wishlist
Ships your group wants next, with the **pledge price** (real money), the **cheapest in-game price** and the **cheapest in-game rental** so you can try one first. The wishlist rides along in the fleet code.

---

## Ship Loadouts
Builds you saved in the Avionics Lab with **Save loadout**.
- Tick each part as bought on the **Shopping list** (Item Finder › Shopping list).
- When every part is bought, **Add to fleet** puts the ship in My fleet with this loadout.
- Signed in, saved loadouts follow you to every device.
