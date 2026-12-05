# Haven Overlay

A small Windows app for EVE Online ratting with the **Haven Tracker** website (https://haven-tracker.netlify.app/).

It shows live stats on top of EVE: the site each pilot is in, its wave and hostiles left, live ISK per hour from your bounties, and escalations with a countdown to expiry. It also sends sites done and escalations to your Haven Tracker account, so you don't have to log them by hand.

## Download

**[Download HavenOverlay-Setup.exe](https://github.com/PlayerSin/haven-overlay/releases/latest/download/HavenOverlay-Setup.exe)** (Windows 10/11, 64-bit)

## Install

1. Run `HavenOverlay-Setup.exe`. It installs for your Windows user only, so no administrator rights are needed.
2. The installer isn't code-signed, so Windows SmartScreen may say **"Windows protected your PC"**. Click **More info**, then **Run anyway**.
3. When the install finishes, Haven Overlay starts and opens its settings window.

## Connect it to your account

1. On the website, sign in with EVE and open the **EVE link** tab.
2. Under **Overlay app**, click **Pair an overlay app** and copy the key it shows.
3. Paste the key into the overlay's settings window.

The key can only send readings to your account. It can't read your account or your EVE data. You can unpair it on the website at any time.

## Use

- **Ctrl+Alt+H** locks the overlay so clicks pass through to EVE. Press it again to unlock, then drag the overlay to move it or drag its edges to resize it.
- The tray icon (bottom right of the taskbar) opens **Settings** and has **Quit**.
- In each EVE window, keep the **Opportunities** panel (Agency → Opportunities) visible. The app reads its text.

## Privacy

- The app reads your EVE windows and your EVE game logs on your PC only. Screenshots and logs never leave your PC.
- It sends only the results (site ID, wave, hostiles, escalation names, bounty totals) to your Haven Tracker account.
- It never asks for your EVE password, and it stores no EVE login.
- Your pairing key is stored encrypted with Windows (DPAPI).

## Uninstall

Go to Windows **Settings → Apps → Installed apps → Haven Overlay → Uninstall**.
