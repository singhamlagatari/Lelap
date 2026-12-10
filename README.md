# Lelap

A tiny macOS menu bar app for display sleep and system sleep, without the Terminal.
*Lelap* is Indonesian for "sound asleep".

## Download

[**Download Lelap.zip**](https://github.com/singhamlagatari/Lelap/releases/latest/download/Lelap.zip) from the [latest release](https://github.com/singhamlagatari/Lelap/releases/latest).

1. Unzip it and move `Lelap.app` to your Applications folder.
2. Open Lelap. The app is not notarized by Apple, so macOS blocks the first launch. Go to **System Settings → Privacy & Security**, scroll down, click **Open Anyway** next to the message about Lelap, and confirm.
3. A desk lamp appears in the menu bar. Lelap has no Dock icon.

Requires macOS 13 Ventura or later. Runs natively on Apple Silicon and Intel.

## What it does

Click the desk lamp to open the panel.

- **On charger / On battery**: pick when the display turns off. On charger: ∞ (never), 5, 10, 15 or 30 minutes. On battery: 1, 2, 5, 10 or 15 minutes. The battery row only appears on Macs with a battery.
- **Keep display on**: keeps the screen awake without changing any settings. Below the switch, pick how long: ∞ (until you turn it off), 3, 6 or 8 hours, or Custom. Custom shows two pop-ups for hours and minutes, from 5 minutes up to 23 hours 55 minutes. When the time is up, it turns itself off and the display follows the On charger / On battery time again. If the Mac is asleep at that moment, it turns off as soon as the Mac wakes. Picking another time while it is on starts the new time from that moment. Lelap remembers your pick. The lamp in the menu bar lights up while it is on, and the panel shows when it turns off.
- **Prevent all sleep**: stops the Mac from sleeping, including when the lid is closed.
- **Restore original settings**: puts everything back in one click. On charger, the display turns off after 10 minutes and the Mac never sleeps when idle. On battery, the display turns off after 2 minutes, the Mac sleeps after 1 minute, and Low Power Mode is on. Prevent all sleep is turned off.
- **Open at login**: starts Lelap when you log in.

Changing a sleep setting asks for your administrator password in the standard macOS dialog. Lelap never sees or stores the password. Keep display on and Open at login need no password.

## How it works

- Reads the current settings with `pmset -g`, which needs no password.
- Writes them with `pmset`, run through the macOS administrator password dialog.
- Keep display on runs `caffeinate -d`, which stops when you turn the switch off, when the time you picked is up, or when you quit Lelap.

## Build from source

You need the Xcode Command Line Tools (`xcode-select --install`).

```bash
bash build.sh               # this Mac's architecture
bash build.sh --universal   # Apple Silicon and Intel
```

This creates `Lelap.app` next to the script. The whole app is one file, `Lelap.swift`.

## Uninstall

Turn off **Open at login**, quit Lelap (⌘Q), and move `Lelap.app` to the Trash. Sleep settings you changed stay as they are, so use **Restore original settings** first if you want them back.
