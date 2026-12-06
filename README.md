# Haven Overlay

A small app for Windows and Mac for EVE Online ratting with the **Haven Tracker** website (https://haven-tracker.netlify.app/).

It shows live stats on top of EVE: the site each pilot is in, its wave and hostiles left, live ISK per hour from your bounties, and escalations with a countdown to expiry. It also sends sites done and escalations to your Haven Tracker account, so you don't have to log them by hand.

## Download

- **Windows:** **[HavenOverlay-Setup.exe](https://github.com/PlayerSin/haven-overlay/releases/latest/download/HavenOverlay-Setup.exe)** (Windows 10/11, 64-bit)
- **Mac with Apple Silicon (M1–M4):** **[HavenOverlay-mac-arm64.dmg](https://github.com/PlayerSin/haven-overlay/releases/latest/download/HavenOverlay-mac-arm64.dmg)**
- **Mac with Intel:** **[HavenOverlay-mac-x64.dmg](https://github.com/PlayerSin/haven-overlay/releases/latest/download/HavenOverlay-mac-x64.dmg)**

Not sure which Mac you have? Apple menu → **About This Mac**: "Chip Apple M…" is Apple Silicon, "Processor Intel" is Intel. macOS 12 or newer.

## Install on Windows

1. Run `HavenOverlay-Setup.exe`. It installs for your Windows user only, so no administrator rights are needed.
2. The installer isn't code-signed, so Windows SmartScreen may say **"Windows protected your PC"**. Click **More info**, then **Run anyway**.
3. When the install finishes, Haven Overlay starts and opens its settings window.

## Install on Mac

1. Open the `.dmg` and drag **Haven Overlay** into **Applications**. Start it from Applications.
2. The app isn't signed by Apple, so macOS says it can't verify it. Click **Done**, open **System Settings → Privacy & Security**, scroll down and click **Open Anyway**. This is needed only once.
3. Allow it to read the screen: **System Settings → Privacy & Security → Screen & System Audio Recording**, turn on **Haven Overlay**, then quit it and start it again. Without this it can't see your EVE windows. The app opens this page itself the first time.

## Connect it to your account

1. On the website, sign in with EVE and open the **EVE link** tab.
2. Under **Overlay app**, click **Pair an overlay app** and copy the key it shows.
3. Paste the key into the overlay's settings window.

The key can only send readings to your account. It can't read your account or your EVE data. You can unpair it on the website at any time.

## Use

- **Ctrl+Alt+H** (Mac: **Control+Option+H**) locks the overlay so clicks pass through to EVE. Press it again to unlock, then drag the overlay to move it or drag its edges to resize it.
- The tray icon (Windows: bottom right of the taskbar; Mac: the menu bar) opens **Settings** and has **Quit**.
- In each EVE window, keep the **Opportunities** panel (Agency → Opportunities) visible. The app reads its text.

## Privacy

- The app reads your EVE windows and your EVE game logs on your computer only. Screenshots and logs never leave it.
- It sends only the results (site ID, wave, hostiles, escalation names, bounty totals) to your Haven Tracker account.
- It never asks for your EVE password, and it stores no EVE login.
- Your pairing key is stored encrypted by the system (Windows: DPAPI, Mac: Keychain).

## Uninstall

- **Windows:** **Settings → Apps → Installed apps → Haven Overlay → Uninstall**.
- **Mac:** drag **Haven Overlay** from Applications to the Trash. Its settings are in `~/Library/Application Support/haven-overlay`.
