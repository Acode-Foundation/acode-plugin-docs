---
description: Open websites, files, folders, commands and plugin tools from the Apps section of Acode's sidebar, and add them to your phone's home screen.
---

# App Drawer

<Badge type="tip" text="Requires versionCode 1035+" />

The app drawer keeps the things you open often one tap away, like the app drawer of your phone. Each app has an icon and does one thing, such as opening a website, a folder or the terminal.

Open the sidebar and tap the grid icon below **Notifications**.

<div style="text-align: center; margin: 1.5rem 0;">

![The Apps section of the sidebar with four example apps](/app_drawer.png)

</div>

The drawer starts with a few examples. They are yours to edit or delete, and deleted examples don't come back.

## Adding an App

1. Tap **+** at the top of the drawer. You can also use **Settings** > **App Settings** > **Add app**, or run **Add App to Sidebar** from the [Command Palette](./command-palette).
2. Enter a name.
3. Under **When tapped**, choose what the app does and fill in the field below it.
4. Optional: tap **Change icon** to choose an image. Without one, the app shows the initials of its name.
5. Tap **Save**.

### What an App Can Do

| Action | What to enter |
| :----- | :------------ |
| **Open website** | A web address, which opens inside Acode. |
| **Open link in another app** | Any link, such as `https://example.com` or `mailto:me@example.com`. Your phone picks the app. |
| **Run Acode command** | A command from the list, such as **Change App Theme**. |
| **Open file** | A file to open in the editor. |
| **Open folder** | A folder to show in the sidebar. |
| **Run in terminal** | A shell command, such as `npm start`. It runs in a new [terminal](./terminal). |
| **Open phone app** (Android) | The package name of an installed app, such as `com.android.chrome`. |

::: tip
You can leave out `https://`. Acode adds it for you, or `http://` for `localhost` and IP addresses, so `localhost:3000` opens your dev server.
:::

## Using Apps

- **Tap** an app to open it.
- **Touch and hold** an app to see what else you can do with it.

| Option | Your own apps | Apps from plugins |
| :----- | :-----------: | :---------------: |
| **Edit** | ✓ | |
| **Add to home screen** / **Add to Acode icon menu** | ✓ | ✓ |
| **Delete** | ✓ | |
| **Uninstall plugin** | | ✓ |

### Apps from Plugins

[Plugins](./plugins) can add apps too. Such an app belongs to its plugin, so you can't delete it on its own. Choose **Uninstall plugin** to remove the whole plugin. Acode asks you to confirm first, and all apps of that plugin go with it.

## Opening Apps from Your Phone

Touch and hold an app in the drawer, then:

- **Android**: choose **Add to home screen**. The app gets its own icon there.
- **iOS**: choose **Add to Acode icon menu**. Touch and hold the Acode icon on your home screen to open it. iOS allows four at most, so a fifth replaces the oldest.

If you delete an app on Android, its icon can stay on the home screen. Remove it there like any other icon. If you change an app's name or icon, add it to the home screen again to update it.

## Moving to a New Phone

Your own apps are part of [Backup & Restore](./settings/backup-restore), except those that open a file or folder on an FTP or SFTP server. They are added next to the examples that a new installation starts with. Apps from plugins return when their plugins are installed again. Files and folders may be stored somewhere else on the new phone, so edit those apps if they don't open.
