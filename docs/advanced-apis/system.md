# System

The `system` module wraps Acode's native bridge. It is available as `window.system` and provides low-level device, file, storage, permission, intent, and shortcut utilities that Acode itself uses.

```js
const system = window.system;
```

Most methods are callback-based (`(success, error) => void`). Wrap them with `helpers.promisify` when you prefer promises:

```js
const helpers = acode.require("helpers");
const filesDir = await helpers.promisify(system.getFilesDir);
```

## Files

### `getFilesDir(success, error)`

Resolves the app's internal files directory path.

```js
const filesDir = await helpers.promisify(system.getFilesDir);
```

### `getParentPath(path, success, error)`

Resolves the parent directory of `path`.

### `listChildren(path, success, error)`

Lists the children of a directory path.

### `mkdirs(path, success, error)`

Recursively creates directories.

### `fileExists(path, countSymlinks, success, error)`

Checks whether a file exists. `countSymlinks` is a boolean passed as a string.

### `copyToUri(srcUri, destUri, fileName, success, error)`

Copies a file to a destination uri under `fileName`.

### `writeText(path, content, success, error)`

Writes text content to a file path.

### `deleteFile(path, success, error)`

Deletes a file path.

### `createSymlink(target, linkPath, success, error)`

Creates a symlink at `linkPath` pointing to `target`.

### `setExec(path, executable, success, error)`

Marks a file path as executable (`executable` is a boolean passed as a string).

### `extractAsset(assetName, destinationPath, success, error)`

Extracts an app asset to a destination path.

### `getNativeLibraryPath(success, error)`

Resolves the directory where native libraries are stored.

## Network

### `httpStream(url, options?): Promise<Response>` <Badge type="tip" text="v1010+" />

Makes an HTTP request from native code and streams the response body as it arrives. Use it for server-sent events, long downloads, and servers that don't allow browser requests (CORS).

```js
const response = await system.httpStream("https://api.example.com/chat", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ prompt: "Hello" }),
  signal: controller.signal,
});

const decoder = new TextDecoder();
const reader = response.body.getReader();
while (true) {
  const { done, value } = await reader.read();
  if (done) break;
  console.log(decoder.decode(value, { stream: true }));
}
```

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `method` | `string` | `"GET"` | HTTP method. |
| `headers` | `object` | | Request headers. |
| `body` | `string` | | Request body, sent as UTF-8 text. |
| `bodyIsBase64` | `boolean` | `false` | Decode `body` from base64 before sending it. |
| `followRedirects` | `boolean` | `true` | |
| `connectTimeout` | `number` | `30000` | In milliseconds. |
| `readTimeout` | `number` | `0` | In milliseconds. `0` means no timeout. |
| `chunkSize` | `number` | `32768` | Requested chunk size in bytes. |
| `signal` | `AbortSignal` | | Aborting it cancels the request. |

A 4xx or 5xx status is a normal response, so check `response.ok`. The promise rejects only when the request itself fails. A chunk can end in the middle of a character or an event.

## Storage management

### `isManageExternalStorageDeclared(success, error)`

Checks whether the app declares all-files access in its manifest.

### `hasGrantedStorageManager(success, error)`

Checks whether the app has been granted "All files access".

### `requestStorageManager(success, error)`

Requests the "All files access" permission.

### `manageAllFiles(success, error)`

Opens the system screen to grant all-files access.

### `isExternalStorageManager(success, error)`

Checks whether the app is currently an external storage manager.

## Permissions

### `hasPermission(permission, success, error)`

Checks whether a runtime permission is granted.

### `requestPermission(permission, success, error)`

Requests a single runtime permission.

### `requestPermissions(permissions, success, error)`

Requests multiple runtime permissions at once.

## App & device info

### `getAppInfo(success, error)`

Resolves information about the Acode app.

### `getInstaller(success, error)`

Resolves the package that installed the app (used for `window.appInstallSource`).

### `getAndroidVersion(success, error)`

Resolves the Android OS version.

### `getArch(success, error)`

Resolves the device architecture (e.g. `arm64-v8a`).

### `getWebviewInfo(success, error)`

Resolves WebView information (used by the terminal's engine detection).

### `isPowerSaveMode(success, error)`

Checks whether the device is in power-save mode.

### `getGlobalSetting(key, success, error)`

Reads a global Android setting by key.

### `clearCache(success, error)`

Clears the app's cache.

## File actions & sharing

### `fileAction(fileUri, filename, action, mimeType, error?)`

Launches an Android intent for a file. `action` is one of `VIEW`, `EDIT`, `SEND`, or `RUN` (the app prepends `android.intent.action.`). Arguments are flexible: `system.fileAction(uri, filename, action, mimeType, onFail)`.

```js
system.fileAction(fileUri, filename, "VIEW", "text/plain");
```

### `shareText(text, success, error)`

Shares a text string through the system share sheet.

### `openInBrowser(src)`

Opens a url in the system browser.

::: info Links to websites on Android
From versionCode `1034`, websites can't replace the app's own page. `window.open()`, `target="_blank"` links and navigation to a website open in the user's browser. If it wasn't caused by a tap, Acode asks the user first. To show a website inside Acode, use `inAppBrowser` or the [WebView API](./webview.md).

Websites inside an `<iframe>` can't call Acode's native functions either.
:::

### `inAppBrowser(url, title, showButtons, disableCache)`

Opens a url in Acode's in-app browser. Returns an object with `onOpenExternalBrowser` and `onError` callbacks that can be assigned:

```js
const browser = system.inAppBrowser(url, title, true, false);
browser.onOpenExternalBrowser = (url) => console.log("opened externally", url);
```

### `launchApp(app, className, extras?, success?, error?)`

Launches an Android activity by package and class name, optionally passing intent extras (string/number/boolean values).

```js
system.launchApp(
  "com.example.app",
  "com.example.app.MainActivity",
  { user: "example", premium: true },
  (msg) => console.log(msg),
  (err) => console.error(err),
);
```

### `launchAppWithFile(options, success?, error?)` <Badge type="tip" text="v1029+" />

Launches another app and gives it access to one or more files.

```js
system.launchAppWithFile(
  {
    app: "org.love2d.android",
    className: "org.love2d.android.GameActivity",
    fileUri: "file:///storage/emulated/0/Games/mygame.love",
    mimeType: "application/zip",
  },
  (result) => console.log(result.uris, result.component),
  (err) => console.error(err),
);
```

Pass `app`, a file, or both.

| Option | Type | Description |
| --- | --- | --- |
| `app` | `string` | Package name of the target app. Leave it out to let the system choose. |
| `className` | `string` | Full activity class name. Requires `app`. |
| `fileUri` | `string` | `file://` or `content://` URL of a file. |
| `fileUris` | `string[]` | Several files. `fileUri`, if given, comes first. |
| `mimeType` | `string` | Detected from the files when left out. |
| `action` | `string` | `VIEW`, `EDIT`, `SEND`, `SEND_MULTIPLE`, `RUN` or a full action name. Defaults to `VIEW` for one file, `SEND_MULTIPLE` for several and `MAIN` for none. |
| `extras` | `object` | Intent extras: strings, numbers, booleans or arrays of them. |
| `categories` | `string[]` | Intent categories, such as `"LAUNCHER"`. |
| `flags` | `Array<string \| number>` | Extra intent flags, such as `"CLEAR_TOP"`. |
| `filename` | `string` | Name to use if Acode has to make a shareable copy. |
| `clipLabel` | `string` | Label of the shared item. Defaults to the file name. |
| `writeAccess` | `boolean` | Let the app change the file. Implied by `EDIT`. |
| `attachAsStream` | `boolean` | Also put the first file in `Intent.EXTRA_STREAM`. |
| `newTask` | `boolean` | Launch in a new task. Defaults to `true`. |

`success` receives `{ uri, uris, app, className, component, action, mimeType }`.

## Shortcuts

### `addShortcut(shortcut, success, error)`

Adds a home-screen shortcut. `shortcut` is `{ id, label, description, icon, action, data }`.

### `removeShortcut(id, success, error)`

Removes a shortcut by id.

### `pinShortcut(id, success, error)`

Pins a shortcut.

### `pinFileShortcut(shortcut, success, error)`

Pins a file shortcut.

## Intents

### `getIntent(success, error)` <Badge type="tip" text="v1023+" />

Resolves the intent that launched the app (for handling external open requests): `{ action, data, type, package, extras, uris? }`.

::: warning
`getCordovaIntent` was removed in versionCode `1023`. Use `getIntent` instead.
:::

### `setIntentHandler(handler, onerror)`

Registers a handler for intents received while the app is running. `handler` receives the intent data.

## Text comparison

Used by the editor's dirty-tracking and file-change detection. Both methods compare in a background thread.

### `compareFileText(fileUri, encoding, currentText): Promise<boolean>`

Reads the file at `fileUri` and compares it to `currentText`. Resolves `true` when the content **differs**, `false` when it matches.

### `compareTexts(text1, text2): Promise<boolean>`

Compares two strings. Resolves `true` when they **differ**, `false` when equal.

```js
const changed = await system.compareFileText(file.uri, file.encoding, text);
```

## UI

### `setUiTheme(systemBarColor, theme, success?, error?)`

Sets the Android system bar colors to match a theme. `systemBarColor` is a hex color; `theme` is the theme as an object with hex colors, from [`theme.toJSON("hex")`](../helpers/theme-builder.md#tojson-colortype). A pure white color is mapped to `#fffffe` so status bar icons stay visible.

### `setInputType(type, success?, error?)`

Changes how the soft keyboard suggests text. `type` is `"NORMAL"`, `"NO_SUGGESTIONS"` or `"NO_SUGGESTIONS_AGGRESSIVE"`.

### `setNativeContextMenuDisabled(disabled, success, error)`

Enables or disables the native context menu on the WebView.
