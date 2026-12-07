# Linking the App and Site

One pairing code connects the website to OmniGlass OS on your PC **and** links the app to your profile, so the app's events reach the site on every device.

## Link
1. On **[omniglass.org](https://omniglass.org)**, **sign in with Discord**.
2. In **OmniGlass OS**, open **Settings › Profile & sync** and copy the **pairing code** (in 1.6.0 and earlier it is under the status pill at the top right).
3. On the site, open **Log & Bridge › Desktop Bridge** and enter the code.
4. Your browser may ask to allow the site to reach devices on your PC. Allow it: the page talks to the app at `127.0.0.1:47841`.

You can link up to **8 PCs** and unlink any of them under **Linked PCs** on the same page.

### If the pairing code does not work
Use **Link with a profile code instead**: make a code on the site and type it into the app under **Settings › Profile & sync**. It works once, for 10 minutes.

## What syncs
| Data | How it syncs |
|---|---|
| Blueprints you own | Only ever added, never removed |
| Reputation ranks | The newest choice wins, both ways |
| Blueprint wishlist and shopping list | Merged from both sides; the app shows them in its overlay |
| Timers | Shown on the site and in the overlay |
| Game events (contracts, payouts, kills, losses, hours played) | Sent by the app; shown in OmniOps and Log & Bridge |
| Screenshot readings (wallet, contracts, ranks) | Sent by the app when the screenshot reader is on |

Everything is sent by default. Switch off what you do not want in the app under **Settings › Profile & sync**.

## Profile sync on the website
Signed in, everything the site keeps in a browser syncs to your profile: fleet, loadouts, wishlists, timers, Flagship, Economy Ledger, inventory, contracts, trade routes, builds, crafting goals and checklist. **The newest change wins.**

Some things are **not synced, on purpose**, because they hold other players' names: crew roles, your Org roster, who flies which ship and the squad.

## Moving browsers without signing in
**Log & Bridge › Browser vault** exports everything this browser keeps into one JSON file, and imports it elsewhere. The desktop pairing token is never included.

## Bringing an old profile over
**Log & Bridge › Bring your profile over** accepts a JSON export from an older profile or an OmniGlass settings backup. Owned blueprints are only added, ranks are kept if newer, and the wishlist is added to. Nothing is removed.
