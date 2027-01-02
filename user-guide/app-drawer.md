---
description: Open websites, plugin tools and the web apps and scripts you make from the Apps section of Acode's sidebar, and add them to your phone's home screen.
---

# App Drawer

<Badge type="tip" text="Requires versionCode 1035+" />

The app drawer keeps the things you open often one tap away, like the app drawer of your phone. Each app has an icon and does one thing: it opens a website, a web app or script that you made, or a tool from a plugin.

Open the sidebar and tap the grid icon below **Notifications**.

<div style="text-align: center; margin: 1.5rem 0;">

![The Apps section of the sidebar with two example apps](/app_drawer.png)

</div>

The drawer starts with two examples. They are yours to edit or delete, and deleted examples don't come back.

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
| **Open file** | An HTML or Markdown file, which opens as an app of its own. Any other file opens in the editor. |
| **Run script** | A JavaScript file (`.js`) on your device. |
| **Open phone app** (Android) | The package name of an installed app, such as `com.android.chrome`. |

::: tip
You can leave out `https://`. Acode adds it for you, or `http://` for `localhost` and IP addresses, so `localhost:3000` opens your dev server.
:::

## Making Your Own Apps

To make an app from a file, touch and hold the file in the sidebar's file list and choose **Add to app drawer**. This works for HTML, Markdown and local JavaScript files. You can also add an app in the drawer and choose the file there.

### Web Apps

An HTML file opens in full screen, without Acode's toolbars, like an app you installed. For example, a calculator made with HTML, CSS and JavaScript needs only its `index.html` in the drawer.

- The page can use the other files of its folder, such as styles, scripts and images, but nothing outside that folder.
- Each app keeps its own saved data, such as `localStorage`. Deleting the app deletes that data too.
- Acode shows the files as you last saved them, so open the app again to see your changes.
- To close the app, go back on Android, or swipe from the left edge on iOS. Only one web app is open at a time.

::: tip
On Android, choose the HTML file from a folder that you added to Acode. If you pick a single file from the phone's file picker, Acode can't read the styles and scripts next to it.
:::

### Markdown Files

A Markdown file opens as a formatted page without the editor. Links to other Markdown files open in the same page, so a folder of notes works like a small app.

### Scripts

A script runs inside Acode and can do what a [plugin](./plugins) can, such as show a page or change the open file. This one counts the words in the open file:

```js
const file = editorManager.activeFile;
if (file?.type === "editor") {
  const words = file.session.doc.toString().split(/\s+/).filter(Boolean);
  acode.alert(file.filename, `${words.length} words`);
}
```

See [Scripts](../docs/interface-apis/app-launcher#scripts) in the plugin documentation for what a script gets.

::: warning
A script has the same access to Acode and your files as a plugin. Only run scripts that you wrote or trust.
:::

## Using Apps

- **Tap** an app to open it.
- **Touch and hold** an app to see what else you can do with it.

| Option | Your own apps | Apps from plugins |
| :----- | :-----------: | :---------------: |
| **Edit** | ✓ | |
| **Add to home screen** | ✓ | ✓ |
| **Add to Acode icon menu** (iOS) | ✓ | ✓ |
| **Delete** | ✓ | |
| **Uninstall plugin** | | ✓ |

### Apps from Plugins

[Plugins](./plugins) can add apps too. Such an app belongs to its plugin, so you can't delete it on its own. Choose **Uninstall plugin** to remove the whole plugin. Acode asks you to confirm first, and all apps of that plugin go with it.

## Opening Apps from Your Phone

Touch and hold an app in the drawer and choose **Add to home screen**.

### Android

The app gets its own icon on the home screen. If you change the app's name or icon, add it to the home screen again to update it. If you delete the app, its icon can stay there. Remove it like any other icon.

### iOS

iOS doesn't let Acode add icons to the home screen, so your apps appear in Acode's widget. To put the widget there:

1. Touch and hold an empty spot on the home screen.
2. Tap **Edit**, then **Add Widget**.
3. Search for Acode, choose a size and tap **Add Widget**.

| Widget size | What it shows |
| :---------- | :------------ |
| Small | One app. To choose which, touch and hold the widget and tap **Edit Widget**. |
| Medium | The first 8 apps that you added to it |
| Large | The first 16 apps that you added to it |

Changes to your own apps show up in the widget, and deleted apps leave it. To take an app out yourself, touch and hold it in the drawer and choose **Remove from home screen**.

You can also choose **Add to Acode icon menu**. Touch and hold the Acode icon on your home screen to open the app from there. iOS allows four at most, so a fifth replaces the oldest.

## Moving to a New Phone

Your own apps are part of [Backup & Restore](./settings/backup-restore), except those that open a file on an FTP or SFTP server. They are added next to the examples that a new installation starts with. Apps from plugins return when their plugins are installed again. The files of your web apps, Markdown files and scripts aren't in the backup, and neither is the data that web apps saved. Copy the files to the new phone yourself, then edit those apps if they don't open.
