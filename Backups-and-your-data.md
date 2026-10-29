# Backups and your data

## Where your data lives

Everything the app saves is in **one folder** (called `data`). Your habits, reports, settings, plugins and backups are all inside it. That is the only thing you need to protect.

- With Docker: the `data` folder inside the project.
- On umbrelOS: `Apps / tombino104-personal-os / data` in the Files app.

Nothing is sent to anyone, and there is no tracking.

## Automatic backups

The app makes a backup **every night** (03:00 by default, you can change the time or turn it off). If the device was off, it is made as soon as it is on again. The last 7 are kept, in the `backups` folder inside `data`.

## In Settings > Account > Backups

- **Back up now** and download the file.
- **Restore** from a saved backup, or from a file you upload. Before a restore, the app backs up the current state first, so you can undo it.
- **Export your data** as spreadsheets (CSV), JSON and your journal as plain text. An export is for reading or taking your data elsewhere. It is not a backup.

## Keep a copy elsewhere

A backup on the same machine does not help if the machine dies. Now and then, download a backup and keep it on another device or a cloud drive of your choice.

## Erasing everything

**Settings > Account** (or the "start over" link on the login page) erases all data for good. It needs the code from `setup-code.txt` in the data folder. Make a backup first if you might want your data back.

## Your data and the code

The code is open source (AGPL-3.0) on [GitHub](https://github.com/tombino104/PersonalOS). The code is not in the data folder: it lives in the app image, so updates never touch your data.
