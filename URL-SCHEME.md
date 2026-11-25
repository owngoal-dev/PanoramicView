# PanoramicView Links (URL Scheme)

[简体中文](URL-SCHEME.zh-CN.md)

A link opens a pair. Use it from Shortcuts (the Open URLs action) or from any app that can open a URL.

## Open a pair

```
App-prefs://panoramic/pair?top=com.apple.mobilesafari&bottom=com.apple.mobilenotes
```

| Parameter | Value | Meaning |
| --- | --- | --- |
| `top`, `bottom` | Bundle identifier | The two apps, top and bottom. Required. |
| `main` | `top` or `bottom` | The main app: the one in use when the pair opens in the ordinary layout. |
| `slideover` | `top` or `bottom` | The app kept in Slide Over in landscape. |
| `name` | Text | The pair's name. Percent-encode spaces and other special characters. |

If the two apps are already paired, the link opens that pair and changes only what it specifies; everything it leaves out stays as it was. Otherwise it pairs the two apps.

## Pair with the current app

```
App-prefs://panoramic/pair?app=com.apple.mobilenotes
App-prefs://panoramic/pair?app=com.apple.mobilenotes&from=bottom
```

| Parameter | Value | Meaning |
| --- | --- | --- |
| `app` | Bundle identifier | The app to pair with the current app. Required. |
| `from` | `top` or `bottom` | The side the app comes in from when it forms a new pair in portrait: `top` brings it in on top, as Pair from Notifications does; `bottom` brings it in at the bottom, as Pair from Other Apps does. Without it, `top`. |

The link opens the app and pairs it with the current app, whether or not Pair from Notifications or Pair from Other Apps is on: in portrait, the app goes on top or at the bottom, as `from` says, as the main app; if the two apps are already paired, that pair opens with it as the main app, each app keeping its place. In landscape, Pair in Landscape and Slide Over apply, whatever `from` says. If a pair is already open, an app in that pair becomes the current app, and any other app opens on its own. From the Home Screen or the App Switcher, or while the iPhone is locked, the app simply opens.

## Writing links

- A link names either `top` and `bottom`, or `app` (optionally with `from`). Each parameter may appear once. A link that repeats a parameter, leaves out `top` or `bottom`, or combines `app` with them does not open a pair.
- Parameters PanoramicView does not recognize are ignored, and so is a `main`, `slideover` or `from` value other than `top` or `bottom`.
- A link names apps. Bookmarks (web pages added to the Home Screen from Safari) cannot be named in a link.
- If PanoramicView is turned off, or the link cannot be opened (for example, an app it names is not installed, or the iPhone is locked when the link names two apps), Settings opens instead.

## Example

In Shortcuts, add the Open URLs action with:

```
App-prefs://panoramic/pair?top=com.apple.mobilesafari&bottom=com.apple.mobilenotes&main=bottom&name=Reading%20Notes
```

Running the shortcut opens Safari on top and Notes at the bottom as the main app, in a pair named “Reading Notes”.
