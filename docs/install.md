---
title: Install
---

# Install

[← Home](index.md)

Get the installer for your computer from the **[Download page](download.md)**: one link each for Windows,
Mac with Apple silicon and Mac with an Intel processor.

Each release lists a SHA-256 checksum for every file, so you can check that a download wasn't changed.

## The installers aren't signed yet

Signing certificates cost money each year, so early releases are unsigned. Your computer will warn you the
first time. That warning means "we don't know who made this"; it doesn't mean a virus was found. Only download
Spend Tracker from the Download page or this project's Releases page.

### Windows

1. Run the `.exe`. If **Windows protected your PC** appears, click **More info**, then **Run anyway**.
2. Choose where to install it. It installs for your user only and doesn't need administrator rights.
3. Open **Spend Tracker** from the Start menu.

### macOS

1. Open the `.dmg` and drag **Spend Tracker** into **Applications**.
2. Open it from Applications. macOS will say it can't verify the app. Click **Done** (not "Move to Trash").
3. Open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** next to the message
   about Spend Tracker. Confirm with your password.
4. Open Spend Tracker again. You only need to do this once.

## Uninstall

- **Windows:** Settings → Apps → Spend Tracker → Uninstall.
- **macOS:** drag Spend Tracker from Applications to the Trash.

Uninstalling keeps your data, in case you reinstall. To remove it too, delete the app's data folder:

- **Windows:** `%APPDATA%\Spend Tracker`
- **macOS:** `~/Library/Application Support/Spend Tracker`

Back up first if you may want it later. See [Backups and your data](backups.md).
