# Log and Bridge

The **Log & Bridge** hub has four tabs: **OmniDash**, **Economy Ledger**, **Combat Logs** and **Desktop Bridge**.

## OmniDash
Your **second-monitor board**. Pick the widgets you want; they refresh on their own. **Full screen** hides everything else.

## Economy ledger
Log what you earn and spend. One line is enough:

```
+245k haul Covalex to Area18 +50 rep
buy 142500 laranite at Port Tressler
```

- Your linked app's missions, kills and losses appear alongside.
- **Wallet check:** compare your balance with the start of today, the start of this game session or 7 days ago. The app can read your balance from a screenshot ([Screenshot Reader](Screenshot-Reader)).
- Filter by all time, today, the last 7 days or the last 30 days.
- **Export** and **Import** the ledger as JSON.

### Contract rewards
The game log records when you finish a contract **but not what it paid**. So each completed contract counts as income using the best figure available, in this order:
1. what you typed as **paid** on its ledger row;
2. the reward on **your screenshot** of that contract;
3. the value you set for that kind of contract;
4. the game-file estimate, marked **est.** (one contract name can pay different amounts).

Turn off **Count estimated contract rewards** to leave estimates out. **Edit rewards** sets your own value per kind of contract.

## Combat logs
Every ship kill, loss and time you went down that your linked app read from `Game.log`:
- **Combat** board: kills, deaths and K/D, with kills and deaths per week.
- **Timeline:** each kill, loss and down, newest first.
- **Kill board:** the same chart as OmniOps (NPC / player ring, your top ships, the rest in a fold).
- **Combat income you logged.**

On-foot kills are not written to the game log, so they cannot appear.

## Desktop Bridge
- **Link OmniGlass OS:** see [Linking the App and Site](Linking-the-App-and-Site).
- **Account link:** your linked app's activity over the last 24 hours.
- **Your data:** **Delete my data** removes your profile, linked PCs, events, blueprints, ranks and wishlist from omniglass.org.
- **Bring your profile over:** import an older profile export or an OmniGlass settings backup.
- **Profile sync:** **Sync now**, and whether display preferences sync too.
- **Browser vault:** export or restore everything this browser keeps, in one JSON file.
