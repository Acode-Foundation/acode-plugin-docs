# SideBar Apps

The SideBar Apps API allows you to add mini app to the sidebar of the Acode editor. This provides a way to extend the editor's functionality with custom UI components that are easily accessible from the sidebar.

::: tip
If you only need an icon that opens your plugin's page, use the [App Launcher](./app-launcher) instead.
:::

## Usage

To use the `SideBarApps` module, import it at the top of your plugin main file:

```javascript
const sideBarApps = acode.require('sidebarApps');
```

## Methods

### `add(icon: string, id: string, title: string, initFunction: (container: HTMLElement)=>void, prepend: boolean, onSelected: (container: HTMLElement)=>void ): void`

Adds a new app to the sidebar.

Parameters:
- `icon`: String - Icon class name to display for the app
- `id`: String - Unique identifier for the app
- `title`: String - Display title of the app
- `initFunction`: Function - Called when app is first initialized, receives container element
- `prepend`: Boolean - Whether to add app at start (true) or end (false) of sidebar
- `onSelected`: Function - Called whenever app tab is selected, receives container element

Example:
```javascript
sideBarApps.add(
  'icon_class', // Icon for the app
  'my_app_id',  // Unique ID
  'My App',     // Display title
  (container) => {
    // Initialize app UI
    container.innerHTML = '<div>App Content</div>';
  },
  false,        // Add to end of sidebar
  (container) => {
    // Handle when app is selected
    console.log('App selected');
  }
);
```
#### Icon appearance

From versionCode `1034`, all sidebar icons are drawn at the same visible size, and image icons are turned into a single-color mask that follows the theme. You don't need to change anything for this. A simple shape on a transparent background gives the best result.

To keep the original colors, pass `monochrome: false` to [`acode.addIcon`](../global-apis/acode.md#addicon-iconname-iconsrc-options):

```javascript
// baseUrl comes from your init callback and may not end with "/"
const base = baseUrl.endsWith('/') ? baseUrl : `${baseUrl}/`;
acode.addIcon('my-logo', `${base}logo.png`, { monochrome: false });
sideBarApps.add('my-logo', 'my_app_id', 'My App', init);
```

If your icon class comes from your own stylesheet, set `--sidebar-icon` on it instead:

```css
.icon.my-logo {
  background: url("logo.png") no-repeat center / 24px;
  --sidebar-icon: original;
}
```

### `get(id: string): HTMLElement`

Gets the container element for the app with the given ID.

Parameters:
- `id`: String - ID of the app to get

Returns:
- `HTMLElement` - The container element for the app

Example:
```javascript
const container = sideBarApps.get('my_app_id');
```

### `remove(id: string): void`

Removes the app with the given ID from the sidebar.

Parameters:
- `id`: String - ID of the app to remove

Example:
```javascript
sideBarApps.remove('my_app_id');
```

## Troubleshooting

### Scrolling Issues

If you encounter scrolling issues in your sidebar app, you need to add the `scroll` class to the element that should be scrollable and apply these essential CSS properties:

- `max-height`: Sets height constraints for the scrollable area
- `overflow-y: auto`: Enables vertical scrolling when content overflows

Note: The `scroll` class alone doesn't contain these properties, so you must apply them manually.

Example:
```javascript
sideBarApps.add(
  'icon_class',
  'scrollable_app',
  'Scrollable App',
  (container) => {
    const content = document.createElement('div');
    content.className = 'scroll'; // Add the scroll class
    content.style.maxHeight = '300px'; // Set max height
    content.style.overflowY = 'auto'; // Enable vertical scrolling
    content.innerHTML = `
      <div>Item 1</div>
      <div>Item 2</div>
      <div>Item 3</div>
      <!-- More items that might overflow -->
    `;
    container.appendChild(content);
  },
  false,
  (container) => {
    console.log('Scrollable app selected');
  }
);
```

Both the `scroll` class and these CSS properties are required for proper scrolling functionality in sidebar apps.
