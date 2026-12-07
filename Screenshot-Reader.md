# Screenshot Reader

OmniGlass OS can read the screenshots **you take with the game's screenshot key**. It uses Windows' built-in text recognition, **on your PC only**. The screenshots themselves are **never uploaded**.

Turn it on in the app: **Read my mobiGlas screenshots**.

## What it reads

| Screen | What is kept |
|---|---|
| **mobiGlas** (any screen with your wallet) | Your aUEC balance |
| **mobiGlas › Contracts**, a contract open | Its title, **exact** reward, contractor, offer or accepted, and cargo legs (item, SCU, pick-up, drop-off) |
| **mobiGlas › Contracts**, the list on the left | Every row: title, rank range, contractor, **rounded** reward ("80k", so marked approximate) and time left |
| **mobiGlas › Rep › Career** | Your rank on that faction's ladder |

The bottom bar with your player name is **not read**.

## Contracts with several pickups
A contract with one delivery and several pickups (for example the Senior Large Haul) gives **one leg per pickup**. The screen shows one total for the delivery, so it is split evenly in whole SCU (497 SCU over three pickups reads as 166, 166 and 165). Check the legs against the contract.

## Getting the best results
- **Contracts:** open the **Offers** tab, open one contract, and take a screenshot. That one shot gives you the open contract exactly **and** every other offer in the list. Scroll the list and take another for more rows.
- **Exact rewards:** the list rounds rewards. For the exact figure and cargo legs, open the contract and screenshot it too. The exact one then replaces its rounded row.
- **Reputation:** open **Rep › Career** for a faction. The rank is the last fully green bar.
- Use the game's normal screenshot key. Screenshots land in `StarCitizen\LIVE\screenshots`.

## Where the results go
- **Wallet:** the Wallet check in [Log and Bridge](Log-and-Bridge).
- **Contracts:** [TacBoard › From your screenshots](Hauling-and-TacBoard#from-your-screenshots) (accepted ones can go onto the board by themselves), and as rewards for completed contracts in the economy ledger.
- **Ranks:** [OmniOps › Reputation](OmniOps#reputation) and the app's Reputation tab.

## Known limits
- Tested at **2560×1440**; positions are worked out within the game's 16:9 picture, so other resolutions should work. Please report a screen it misreads in [Bug Reports](https://github.com/FinTac-Omniglass/omniglass-release/discussions/8).
- Other UI languages are not read.
