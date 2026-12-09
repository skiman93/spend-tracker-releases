---
title: Backups and your data
---

# Backups and your data

[← Home](index.md)

Everything lives in one folder on your computer:

- **Windows:** `%APPDATA%\Spend Tracker`
- **macOS:** `~/Library/Application Support/Spend Tracker`

## Back up and restore

- **Data → Back up now** saves a `.stbackup` file with all your data, transactions included. It never includes
  your bank connection, which stays in your computer's keychain.
- **Data → Restore from backup** replaces everything in the app with a backup, then restarts. Your current data
  is set aside first, so a mistake can be undone.
- Before an update changes how data is stored, the app saves a backup automatically and keeps the last 5.

A backup holds your financial history: keep it somewhere private, such as an encrypted drive.

## Export

**Data → Export CSV** saves your transactions, categories and budgets as spreadsheet files.
