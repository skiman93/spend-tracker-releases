---
title: Privacy and security
---

# Privacy and security

[← Home](index.md)

**What leaves your computer:** only requests to SimpleFIN Bridge to fetch your accounts and transactions,
when the app opens and when you press Sync. Nothing else.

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

**Updates:** when update checks arrive, they will be opt-in and ask before installing anything.

Found a security problem? Please open an issue that says only that you found one, without details, and we'll
arrange a private way to share them.
