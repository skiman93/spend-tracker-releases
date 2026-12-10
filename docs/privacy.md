---
title: Privacy and security
---

# Privacy and security

[← Home](index.md)

**What leaves your computer:** requests to SimpleFIN Bridge to fetch your accounts and transactions, when
the app opens and when you press Sync, and, only if you turn update checks on, one request to GitHub for the
list of Spend Tracker releases. Nothing else.

**What doesn't:** your transactions, balances, settings and backups stay on your computer. There is no Spend
Tracker server, no account, no analytics and no crash reporting. If an opt-in, anonymous usage count is ever
added, it will be off unless you turn it on, and the release notes will say exactly what it sends.

**Read-only:** Spend Tracker can't move money, pay bills or change anything at your bank. SimpleFIN itself only
gives read access.

**Your bank connection** is encrypted with your computer's keychain. On Linux, the app refuses to save it if
no keyring is available rather than store it in plain text.

**Inside the app:** the app's pages are served only to the app's own window, on your computer, with a key that
changes every launch. Other programs and websites can't open them.

**Bill reminders** export as an `.ics` file you import into your calendar yourself. The app never connects to
your calendar.

**Updates (version 0.2.0 and later):** update checks are off until you say yes. The app asks once, the first
time it starts, and you can change it any time on the Updates page. When they're on, the app asks GitHub for
this project's public list of releases each time it starts, and when you press Check for updates. Nothing else
is sent: no account, no ID and nothing about your data, only what every web request carries (your IP address
and the app's version). Nothing is downloaded or installed unless you choose Update now.

Found a security problem? Please open an issue that says only that you found one, without details, and we'll
arrange a private way to share them.
