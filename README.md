# capacitor-plugin-status-bar

**A Capacitor plugin for the status bar and navigation bar on iOS and Android.** Set the status bar color and light or dark
style, show or hide the status bar and the Android navigation bar, let web content extend behind the status bar on iOS, and
read the safe area insets.

Requires Capacitor 8 or later.

## Install

```bash
npm install capacitor-plugin-status-bar
npx cap sync
```

## Usage

```typescript
import { CapacitorStatusBar, Style } from 'capacitor-plugin-status-bar';

// Status bar color
await CapacitorStatusBar.setStyle({ style: Style.CUSTOM, color: '#1E40AF' });

// Light or dark style
await CapacitorStatusBar.setStyle({ style: Style.DARK });

// Hide the status bar and navigation bar, then show them again
await CapacitorStatusBar.hide();
await CapacitorStatusBar.show();

// Safe area insets, in CSS pixels
const { top, bottom } = await CapacitorStatusBar.getSafeAreaInsets();
```

## Configuration

### iOS

For the `show()` and `hide()` methods to work on iOS, you need to configure your app's `Info.plist`:

1. Open `ios/App/App/Info.plist`
2. Add or modify the following key:

```xml
<key>UIViewControllerBasedStatusBarAppearance</key>
<false/>
```

**Note:** Starting with iOS 13, Apple deprecated the application-level status bar control API in favor of view controller-based appearance. Setting `UIViewControllerBasedStatusBarAppearance` to `false` allows this plugin to control the status bar programmatically. This is the recommended approach for Capacitor plugins.

### Android

No additional configuration required. The plugin works out of the box on Android.

## API

<docgen-index>

* [`setStyle(...)`](#setstyle)
* [`show()`](#show)
* [`hide()`](#hide)
* [`setOverlaysWebView(...)`](#setoverlayswebview)
* [`showNavigationBar()`](#shownavigationbar)
* [`hideNavigationBar()`](#hidenavigationbar)
* [`getSafeAreaInsets()`](#getsafeareainsets)
* [Type Aliases](#type-aliases)
* [Enums](#enums)

</docgen-index>

<docgen-api>
<!--Update the source file JSDoc comments and rerun docgen to update the docs below-->

### setStyle(...)

```typescript
setStyle(options: StatusBarOptions) => Promise<void>
```

Set the status bar and navigation bar style and color.

| Param         | Type                                                                    | Description                                          |
| ------------- | ----------------------------------------------------------------------- | ---------------------------------------------------- |
| **`options`** | <code><a href="#statusbarstyleoptions">StatusBarStyleOptions</a></code> | - The options to set the status bar style and color. |

--------------------


### show()

```typescript
show() => Promise<void>
```

Show the status bar and navigation bar.

--------------------


### hide()

```typescript
hide() => Promise<void>
```

Hide the status bar and navigation bar with a slide animation.

--------------------


### setOverlaysWebView(...)

```typescript
setOverlaysWebView(options: StatusBarSetOverlaysWebViewOptions) => Promise<void>
```

Set whether the status bar overlays the web view.

**iOS only** - On Android this is a no-op (resolves without error).

- `true`: Web content extends behind the status bar (transparent background),
  allowing content to be visible through the status bar area on scroll.
- `false`: Restores the status bar background to the color set by `setStyle`
  or falls back to the default style from Capacitor config.

| Param         | Type                                                                                              | Description                                            |
| ------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| **`options`** | <code><a href="#statusbarsetoverlayswebviewoptions">StatusBarSetOverlaysWebViewOptions</a></code> | - The options to set the status bar overlays web view. |

--------------------


### showNavigationBar()

```typescript
showNavigationBar() => Promise<void>
```

Show the navigation bar.

--------------------


### hideNavigationBar()

```typescript
hideNavigationBar() => Promise<void>
```

Hide the navigation bar with a slide animation (hides completely from screen).

--------------------


### getSafeAreaInsets()

```typescript
getSafeAreaInsets() => Promise<SafeAreaInsets>
```

Get the safe area insets.
Returns the insets for status bar, navigation bar, and notch areas.
Values are in CSS pixels (dp) on all platforms.

**Returns:** <code>Promise&lt;<a href="#safeareainsets">SafeAreaInsets</a>&gt;</code>

--------------------


### Type Aliases


#### StatusBarOptions

<code><a href="#statusbarstyleoptions">StatusBarStyleOptions</a></code>


#### StatusBarStyleOptions

<code><a href="#statusbarstylenodefaultoptions">StatusBarStyleNoDefaultOptions</a> | { style: <a href="#style">Style.CUSTOM</a>; color: <a href="#statusbarcolor">StatusBarColor</a>; }</code>


#### StatusBarStyleNoDefaultOptions

<code>{ style: <a href="#style">Style</a>; }</code>


#### StatusBarColor

Full HEX color format only (6 or 8 digits).
- 6 digits: #RRGGBB (e.g., #FFFFFF, #000000, #FF5733)
- 8 digits: #RRGGBBAA with alpha channel (e.g., #FFFFFF00, #FF5733CC)

Note: Short 3-digit format (#FFF) is NOT supported.

<code>`#${string}`</code>


#### StatusBarSetOverlaysWebViewOptions

<code>{ value: boolean; }</code>


#### SafeAreaInsets

<code>{ top: number; bottom: number; left: number; right: number; }</code>


### Enums


#### Style

| Members      | Value                 |
| ------------ | --------------------- |
| **`LIGHT`**  | <code>'LIGHT'</code>  |
| **`DARK`**   | <code>'DARK'</code>   |
| **`CUSTOM`** | <code>'CUSTOM'</code> |

</docgen-api>
