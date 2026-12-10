# Spend Tracker

Spend Tracker is a personal spending tracker that runs on your own computer. It reads your bank and card
transactions through [SimpleFIN Bridge](https://beta-bridge.simplefin.org/), sorts them into categories, and
shows where your money goes: spending trends, recurring charges, budgets, bills, debts and payoff plans.

- **Your data stays on your computer.** There is no Spend Tracker server and no account to create.
- **Read-only.** It can never move money or change anything at your bank.
- **No tracking.** The app sends nothing about you anywhere. It only talks to SimpleFIN to fetch your
  transactions, when it opens and when you press Sync, and to GitHub for new versions if you turn update
  checks on.

**[⬇ Download Spend Tracker](docs/download.md)** for Windows or Mac.

This repository holds the downloads, the
**[documentation and FAQs](https://skiman93.github.io/spend-tracker-releases/)**, and the release notes. The
app's source code is not here.

> **Early preview.** The installers are not signed yet, so Windows and macOS will warn you before opening
> them. The [install guide](docs/install.md) explains what you'll see.

## Documentation

- [Download](docs/download.md)
- [Install](docs/install.md)
- [Connect your bank](docs/connect-bank.md)
- [Use it on more than one computer](docs/more-computers.md)
- [Backups and your data](docs/backups.md)
- [Privacy and security](docs/privacy.md)
- [FAQ](docs/faq.md)

## Reporting a problem

Open an [issue](../../issues). **Never paste a SimpleFIN token, an Access URL, account numbers, or real
transactions** into an issue: this repository is public.
