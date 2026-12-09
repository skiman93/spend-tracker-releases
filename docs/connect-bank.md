---
title: Connect your bank
---

# Connect your bank

[← Home](index.md)

Spend Tracker gets your transactions from [SimpleFIN Bridge](https://beta-bridge.simplefin.org/). SimpleFIN
Bridge is a separate, paid service that links to thousands of banks and card issuers and gives apps
**read-only** access. Check their site for current pricing and supported banks.

1. Create an account at [SimpleFIN Bridge](https://beta-bridge.simplefin.org/) and link your banks there.
2. In SimpleFIN Bridge, create a new **app connection** and copy the **setup token** it shows you.
3. In Spend Tracker, open **Bank connection** in the sidebar, paste the token, and click **Connect**.
4. Press **Sync now**. The first sync fetches up to a year of history, so it can take a minute.

The token works once: Spend Tracker trades it for a private connection that is saved on your computer and
encrypted by its keychain (Windows: DPAPI; macOS: Keychain). It never leaves your computer except to talk to
SimpleFIN.

## When it syncs

Once each time the app opens, and whenever you press **Sync now**. There is no background service: if Spend
Tracker is closed, nothing runs.

SimpleFIN allows about 24 requests a day per connection, and disables connections that go well over. Spend
Tracker keeps count and waits at least 5 minutes between syncs, so normal use stays well inside the limit.

## Stop access

Open **Bank connection → Disconnect** to delete the saved connection from your computer, and revoke the app
connection in SimpleFIN Bridge to cut off access completely.

**Never share your setup token** or post it anywhere, including in an issue on this site.
