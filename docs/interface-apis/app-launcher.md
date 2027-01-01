---
title: App Launcher
description: Add an icon for your plugin to the app drawer in Acode's sidebar, which users can also put on their home screen.
---

# App Launcher

<Badge type="tip" text="Requires versionCode 1035+" />

The `appLauncher` module adds an app with an icon and a name to the [app drawer](../../user-guide/app-drawer) in the sidebar. Use it if the user opens your plugin with a tap, for example to show a page.

```js
const appLauncher = acode.require("appLauncher");
```

Set `minVersionCode` to at least `1035` if your plugin requires it, or check that `acode.require("appLauncher")` returns something before you use it.

::: tip App launcher or sidebar app?
A [sidebar app](./sidebar-apps) takes a place of its own in the sidebar and draws a panel there. An app in the drawer is only an icon that runs your code, so it doesn't crowd the sidebar. Most plugins with a page need only the drawer.
:::

## Example

```js
import plugin from "../plugin.json";

acode.setPluginInit(plugin.id, async (baseUrl, $page) => {
  const appLauncher = acode.require("appLauncher");
  if (!appLauncher) return; // older version of Acode

  const base = baseUrl.endsWith("/") ? baseUrl : `${baseUrl}/`;
  appLauncher.add({
    id: plugin.id,
    title: "GitHub",
    icon: `${base}icon.png`,
    onclick: () => $page.show(),
  });
});
```

You don't need to remove the app in your unmount function. Acode does that for you.

## `appLauncher.add(app)`

```ts
appLauncher.add(app: {
  id: string;
  title: string;
  icon?: string;
  onclick: () => unknown;
}): void
```

- `id`: unique id of the app. Start it with your **plugin id** so that it can't clash with another plugin. Keep it the same between versions, because home screen shortcuts refer to it.
- `title`: name below the icon. Keep it short: it has room for about two short lines.
- `icon`: an image URL or an icon class. See [Icons](#icons).
- `onclick`: called when the user taps the app or its home screen shortcut. If it throws, or returns a promise that rejects, Acode shows the error.

Adding an app with an `id` that is already there replaces it, so you can call `add` again to change the title or icon.

A missing `id`, `title` or `onclick` throws a `TypeError`.

::: warning Add apps every time your plugin loads
Acode doesn't save the apps of plugins. Call `add` in your init function, before slow work such as network requests. A home screen shortcut can only open the app once it has been added.
:::

## `appLauncher.remove(id)`

```ts
appLauncher.remove(id: string): void
```

Removes an app, for example when the user turns off a feature of your plugin. Nothing happens if there is no app with that `id`.

## Icons

| `icon` | Result |
| --- | --- |
| Image URL, such as `` `${base}icon.png` `` | The image fills the icon and keeps its colors. A square image works best. |
| Icon class, such as `"github"` | A glyph in the theme's color. Use a built-in class or your own from [`acode.addIcon`](../global-apis/acode.md#addicon-iconname-iconsrc-options). |
| Left out | The initials of the title on a colored background. |

Anything that contains `/` or `:` is treated as an image URL.

On Android, the home screen shortcut uses the same icon. An image from another website needs to allow cross-origin use (CORS). Otherwise the shortcut shows the initials, so prefer an image from your plugin.

## What the user can do

The user can touch and hold your app to:

- **Add it to the home screen** on Android, or to the menu of the Acode icon on iOS.
- **Uninstall your plugin**, after confirming it.

The user can't edit or delete an app that a plugin added. It goes away only when your plugin removes it or is uninstalled or disabled.

Acode knows which plugin an app belongs to from the script that calls `add`. Call it from your plugin's own files, not from code run with `eval` or loaded from another website. Otherwise the app has no **Uninstall plugin** option and isn't removed with your plugin.

## Home screen shortcuts

You don't need to do anything for shortcuts to work. Tapping one opens Acode if needed, waits for your plugin to load and calls `onclick`. Pages that are open are closed first, unless one is asking the user something.

Websites and other apps can't open your app through a link. To offer a link of your own, handle it with the [Intent API](../advanced-apis/intent).
