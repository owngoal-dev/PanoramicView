# PanoramicView Links (URL Scheme)

[简体中文](URL-SCHEME.zh-CN.md)

Links open pairs directly. Use them in the Open URLs action in Shortcuts, or from any app that can open a URL.

There are two kinds of link:

| Link | What it does |
| --- | --- |
| `pair?top=…&bottom=…` | Opens the pair of two apps you name |
| `pair?app=…` | Pairs an app with the current app |

Apps are named by bundle identifier, for example `com.apple.mobilesafari` for Safari and `com.apple.mobilenotes` for Notes.

## Open a pair

```
App-prefs://panoramic/pair?top=com.apple.mobilesafari&bottom=com.apple.mobilenotes
```

| Parameter | Required | Value | Description |
| --- | --- | --- | --- |
| `top` | Yes | Bundle identifier | The app on top |
| `bottom` | Yes | Bundle identifier | The app at the bottom |
| `main` | No | `top` or `bottom` | The main app: the one in use when the pair opens |
| `slideover` | No | `top` or `bottom` | The app kept in Slide Over in landscape |
| `name` | No | Text | The pair’s name. Percent-encode spaces and other special characters, for example a space as `%20` |

- If the two apps aren’t paired yet, the link pairs them.
- If they are, the link opens that pair and changes only what it specifies; everything else stays as it was.

## Pair with the current app

```
App-prefs://panoramic/pair?app=com.apple.mobilenotes
App-prefs://panoramic/pair?app=com.apple.mobilenotes&from=bottom
```

| Parameter | Required | Value | Description |
| --- | --- | --- | --- |
| `app` | Yes | Bundle identifier | The app to pair with the current app |
| `from` | No | `top` or `bottom` | Where the app comes in, in portrait: `top` on top, as with Pair from Notifications; `bottom` at the bottom, as with Pair from Other Apps. The default is `top` |

When the link opens:

- **An app is open full screen**: the app in the link opens and pairs with it, and becomes the current app.
  - In portrait, it comes in on top or at the bottom, as `from` says.
  - In landscape, Pair in Landscape and Slide Over apply, and `from` has no effect. With Pair in Landscape off, the app simply opens.
  - If the two apps are already paired, that pair opens, with each app in its usual place.
- **A pair is open**: if the app in the link is in the pair, the pair switches to it; otherwise it opens on its own.
- **On the Home Screen or in the App Switcher, or while iPhone is locked**: the app simply opens.

This link works whether or not Pair from Notifications and Pair from Other Apps are on.

## Writing links

- Use one form per link: either `top` and `bottom`, or `app` (optionally with `from`). A link that mixes the two, leaves out `top` or `bottom`, or repeats a parameter is invalid.
- Parameters PanoramicView doesn’t recognize are ignored. A `main`, `slideover` or `from` value other than `top` or `bottom` counts as not given.
- Links name apps only. Bookmarks (web pages added to the Home Screen from Safari) can’t be named in a link.
- Settings opens instead when the link is invalid, PanoramicView is turned off, an app in the link isn’t installed, or a link naming two apps is opened while iPhone is locked.

## Examples

### Open a fixed pair from Shortcuts

In Shortcuts, add the Open URLs action with:

```
App-prefs://panoramic/pair?top=com.apple.mobilesafari&bottom=com.apple.mobilenotes&main=bottom&name=Reading%20Notes
```

Running the shortcut opens the pair named “Reading Notes”: Safari on top and Notes at the bottom, with Notes in use.

### Add Notes below the current app

```
App-prefs://panoramic/pair?app=com.apple.mobilenotes&from=bottom
```

Open this link while using Safari full screen, and Notes comes in at the bottom, paired with Safari, as the current app.
