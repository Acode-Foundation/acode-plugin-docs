---
description: Keep Acode's settings and key bindings the same on all your devices with Acode Pro.
---

# Settings Sync

Keep your settings and key bindings the same on every device you use Acode on.

Open it from **Settings** > **Settings sync**.

::: info Requirements
Settings sync needs Acode 1.13.12 or later, and Acode Pro on your Acode account. Pro bought in an app store isn't linked to the account, so it doesn't include sync.
:::

## Turning It On

1. Sign in to your Acode account.
2. Open **Settings** > **Settings sync** and turn on **Sync settings**.
3. If both your account and this device already have settings, choose which to keep: **Settings from my account** or **Settings on this device**.

Do the same on your other devices.

After that, Acode uploads changes a few seconds after you make them. It gets changes from your other devices when you open Acode, return to it or come back online. If the same settings were changed on two devices, Acode asks which to keep.

## What Is Synced

| Synced | Not synced |
| :----- | :--------- |
| App and editor settings, including your custom theme | App icon |
| Plugin settings | Passwords, tokens and API keys found in plugin settings |
| Key bindings | Which plugins are disabled |
| | Installed plugins, FTP / SFTP connections, open files and folders |

While you use the **System** theme, the editor theme isn't synced either, because it follows each device's light or dark mode.

::: warning
Acode recognizes passwords and keys by their name and format, so it can miss one that a plugin stores in an unusual way.
:::

## Options

| Option | Description |
| :----- | :---------- |
| **Sync now** | Sync right away. Also shows when settings were last synced. |
| **Earlier versions** | Go back to an earlier copy of your settings. This changes your other synced devices too. |
| **Delete synced settings** | Delete the copy in your account with all earlier versions, and turn sync off on your devices. This can't be undone. Each device keeps its current settings. |

To move installed plugins to another device, or to keep a copy without an account, use [Backup & Restore](./backup-restore).
