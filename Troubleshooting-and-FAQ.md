# Troubleshooting and FAQ

## OmniGlass problems

### The site and app will not link
1. Sign in with Discord on the site first.
2. Make sure OmniGlass OS is running (tray icon).
3. Copy a **fresh** pairing code from the app (**Settings › Profile & sync**; in 1.6.0 and earlier, the status pill) and enter it in **Log & Bridge › Desktop Bridge**.
4. If the browser asks to allow the site to reach devices on your PC, allow it.
5. Still stuck? Use **Link with a profile code instead** (see [Linking the App and Site](Linking-the-App-and-Site#if-the-pairing-code-does-not-work)).

### Windows says "Windows protected your PC"
The installer is not code-signed yet. Choose **More info › Run anyway**, and check the file against `SHA256SUMS.txt` if you like. See [Installing OmniGlass OS](Installing-OmniGlass-OS#check-the-download-optional).

### An antivirus flags the installer
A small number of engines flag unsigned installers. Compare the file's SHA-256 with `SHA256SUMS.txt` on the release; if it matches, it is the published file. Signing is coming.

### No events show on the site
- The app must be linked, and reading the right `Game.log` (check the Game.log status in the app under **Settings › Profile & sync**).
- Events appear after the game writes them. Starting a session or accepting a contract is a quick test.

### Contract rewards show "priced in game"
Many contracts are priced by the game when they are offered, so the game files have no amount. Screenshot the contract or the Offers list; see [Screenshot Reader](Screenshot-Reader).

### The site feels slow
Update to the latest version of the site (a hard refresh, **Ctrl+F5**). 3D views now sleep when nothing moves, and Firefox gets lighter panels. If it is still slow, record a profile in Firefox (**Shift+F5** to start and stop, then **Upload**) and post the link in [Bug Reports](https://github.com/FinTac-Omniglass/omniglass-release/discussions/8).

### Can I scan my history while the game is running?
Yes. Scan history only reads the game's `logbackups` folder; it never changes or deletes anything.

## In-game workarounds
These are general workarounds, and the game changes every patch. Check the [Issue Council](https://issue-council.robertsspaceindustries.com) for what is open now.

| Problem | Try |
|---|---|
| **Ship will not spawn** (hangar or ASOP) | Wait a minute and request again. Claim a different ship first, then retry. Store loose cargo before you request, and log out only at a station or in a bed |
| **Freight elevator will not deliver** | Close the panel, walk away and use it again. Move items one batch at a time. If a batch vanishes, check station inventory and the item bank before reporting it |
| **Inventory shows the wrong items** | Log out and back in. Store everything you want to keep into station inventory before logging out |
| **Disconnect with error 30000** | A server or connection drop. Note the shard with `r_displaySessionInfo 1` (press `~`, paste, Enter) and report it. Rejoining another shard often helps |
| **Tractor beam launches objects** | Lower the beam strength, keep the target clear of hulls and walls, and release before moving quickly |

## FAQ

**Is OmniGlass free?** Yes, the site and the app.

**Is it allowed?** OmniGlass only reads the game's log, its files and your screenshots. It never touches game memory or sends input, the same approach as other community tools.

**Which patch is the data for?** Each list shows its build (for example `LIVE 4.10.3`). Data is read from the game files and updated with each patch.

**What do ILLEGAL, CHAIN and ONCE ONLY mean?** See [Plan: Crafting and Blueprints](Plan-Crafting-and-Blueprints#blueprint-catalog).

**Does it work on my phone?** The website does. You can install omniglass.org as an app from your browser's menu: its own icon, full screen and the same sign-in. The desktop app is Windows only.

**Is the code open?** The desktop app is GPL-3.0; its source is in [`source/`](https://github.com/FinTac-Omniglass/omniglass-release/tree/main/source).
