---
title: Background Running
description: Keep Acode running behind other apps while your plugin finishes work the user started.
---

# Background Running

<Badge type="tip" text="Requires versionCode 1034+" />

Android and iOS pause an app soon after the user switches to another one. The `background` module keeps Acode running for as long as your plugin needs it, for example while it uploads files or serves a preview to a browser.

```js
const background = acode.require("background");
```

This module was added in Acode versionCode `1034`. Set `minVersionCode` to at least `1034` if your plugin requires it, or check that `acode.require("background")` returns something before you use it.

## Example

```js
const background = acode.require("background");
const SOURCE = "com.example.sync"; // your plugin id

async function syncFiles(files) {
  try {
    await background.enable(SOURCE, {
      title: "Syncing files",
      summary: `${files.length} files`,
    });
  } catch (error) {
    console.warn("Sync will pause when Acode is left:", error);
  }

  try {
    for (const file of files) await upload(file);
  } finally {
    await background.disable(SOURCE);
  }
}
```

## How sources work

Several plugins, and Acode itself, can need the background at the same time. Each one is a **source** with its own name:

- The first `enable` turns background running on. Later ones are only recorded.
- `disable` removes one source. Background running turns off when the last source is gone.
- Acode uses the names `terminal` and `preview` for itself. Use your **plugin id** as the name: it cannot clash, and Acode removes it when the plugin is uninstalled.

You never need to check whether someone else has already turned it on.

## `background.enable(source, options?)`

```ts
background.enable(source: string, options?: {
  title?: string;
  summary?: string;
  whileCommandsRun?: boolean;
}): Promise<void>
```

- `source`: name of the source. An empty name throws a `TypeError`.
- `options.title`, `options.summary`: tell the user what is running. They are shown in the Android notification and the iOS Live Activity, joined with those of other sources.
- `options.whileCommandsRun`: set it to `true` if you only need the background while a [terminal](./terminal.md) or [`Executor`](./executor.md) command runs. By default Acode keeps running until you call `disable`.

Call `enable` again with the same name to change the text.

::: warning Call it while Acode is open
Android does not allow an app to start this from the background. The promise can then reject, and the source is not recorded. Turn it on before you open a browser or another app.
:::

## `background.disable(source)`

```ts
background.disable(source: string): Promise<void>
```

Removes `source`. Nothing happens if it was not enabled.

## `background.isEnabled(source?)`

```ts
background.isEnabled(source?: string): boolean
```

Returns whether `source` is on, or whether any source is on when you leave it out. It returns `false` after the user presses **Exit** in the Android notification.

## `pause` and `resume` events

While a source is on, Acode keeps running, so the `pause` and `resume` events on `document` are **not fired** when the user switches apps. If the system stops Acode anyway, or the user presses **Exit**, `pause` fires at that moment and `resume` fires when the user returns.

Keep saving your state on `pause` as before. If you need to know about every switch, listen to these events instead. They always fire:

```js
document.addEventListener("appbackground", () => {
  // The user left Acode
});
document.addEventListener("appforeground", () => {
  // The user is back
});
```

## What each system allows

| | Android | iOS |
| --- | --- | --- |
| What the user sees | An ongoing notification with an **Exit** button | A Live Activity with a **Stop** button, on iOS 26 and later |
| How long it runs | Until the last source is off or the user presses **Exit** | About 30 seconds. On iOS 26 and later, up to an hour if the system allows it |

The system can still stop Acode at any time, for example when memory or battery is low. Save progress as you go, so that work can continue later.

## Good practice

- Turn it on only for work the user started, and turn it off as soon as that work ends. App stores reject apps that keep running without a visible reason.
- Always call `disable` in a `finally` block, so an error does not leave Acode running.
- Give a `title` that says what is happening. The user sees it outside Acode.
- You do not need this module to keep a terminal running. Acode does that by itself, unless the user turned off **Keep running in background** in the terminal settings.
