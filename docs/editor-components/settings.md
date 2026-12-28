# Settings

The Settings module provides a way to interact with Acode's settings, allowing you to read, update and listen for changes to settings values.

## Getting Started

To use the Settings module, first import it:

```js
const settings = acode.require('settings');
```

## Basic Usage

### Reading Settings

Use the `get()` method to read a setting value:

```js
// Get current font size
const fontSize = settings.get('fontSize');

// Get current theme
const theme = settings.get('appTheme');
```

### Adding New Fields 

Add one field or more then one subfields using `value[]` attribute:

```js
// make sure to follow proper JSON syntax, these fields will be directly added to settings 

// syntax 
settings.value["your-superkey"] = {
    key: value,
    key: value
    // repeat as per your needs 
}

// Example Use 
settings.value["my-acode-plugin.id"] = {
    fontSize: "16px",
    port: 5000,
    user: "john doe"
}
```


::: warning Settings sync
From versionCode `1034`, Acode Pro users can sync their settings between devices, and that includes the values your plugin adds here. Acode leaves out values that look like passwords, tokens or keys, but it can only guess from the name and the value. Store secrets with [`ctx.setSecret()`](../plugin-essentials/plugin-context.md), and keep values that only make sense on one device, such as file paths, out of settings.
:::

### Updating Settings

Update one or more settings using the `update()` method:

```js
// Update single setting
settings.update({
		fontSize: '16px'
});

// Update multiple settings
settings.update({
		fontSize: '16px',
		appTheme: 'dark',
		tabSize: 4
});
```

### Resetting Settings

Reset settings to their default values:

```js
// Reset all settings
settings.reset();

// Reset specific setting
settings.reset('fontSize');
```

## Event Handling

The settings module allows you to listen for setting changes using event handlers.

### Listening for Changes

```js
// Listen for font size changes
settings.on('update:fontSize', (newValue) => {
		console.log('Font size changed to:', newValue);
});

// Listen for theme changes
settings.on('update:appTheme', (newTheme) => {
		console.log('Theme changed to:', newTheme);
});
```

### Changes Made Outside the Settings Pages <Badge type="tip" text="v1034+" />

Settings can also change when the user saves `settings.json`, runs **Reload settings**, or gets changes from settings sync. `settings.value` is then updated in place and `update:<setting>` listeners run as usual. `reload` runs once after all of them:

```js
settings.on('reload', () => {
		render(settings.value["my-acode-plugin.id"]);
});
```

### Removing Event Listeners

```js
const handler = (value) => {
		console.log('Font size:', value);
};

// Add listener
settings.on('update:fontSize', handler);

// Remove listener when no longer needed
settings.off('update:fontSize', handler);
```

## API Reference

### Methods

#### `get(setting: string)`
Gets the value of a setting

Parameters:
- `setting`: Name of the setting to get

Returns: The current value of the setting

#### `getDefault(setting: string)` <Badge type="tip" text="v1034+" />
Gets the default value of a setting

Parameters:
- `setting`: Name of the setting

Returns: The default value, or `undefined` for a setting Acode doesn't know

#### `update(settings: object, showToast?: boolean)`
Updates one or more settings

Parameters:
- `settings`: Object containing settings to update
- `showToast`: Whether to show a confirmation toast (default: true)

#### `reset(setting?: string)`
Resets settings to default values

Parameters:
- `setting`: Optional specific setting to reset. If omitted, resets all settings

#### `on(event: string, callback: Function)`
Adds an event listener

Parameters:
- `event`: One of:
	- `update:<setting>`: the setting changed
	- `update:<setting>:after`: the same, after the settings file is saved
	- `reset`: settings were reset
	- `reload`: settings changed outside the settings pages (versionCode `1034`+)
- `callback`: Function to call when event occurs

#### `off(event: string, callback: Function)`
Removes an event listener

Parameters:
- `event`: Event name
- `callback`: Function to remove
