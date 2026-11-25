# PanoramicView 链接（URL Scheme）

[English](URL-SCHEME.md)

用链接可以打开组合，适用于快捷指令（“打开 URL”操作）或任何能打开 URL 的 App。

## 打开组合

```
App-prefs://panoramic/pair?top=com.apple.mobilesafari&bottom=com.apple.mobilenotes
```

| 参数 | 取值 | 含义 |
| --- | --- | --- |
| `top`、`bottom` | 包名 | 上下两个 App，必填。 |
| `main` | `top` 或 `bottom` | 主 App：以普通布局打开时作为当前 App 的那一个。 |
| `slideover` | `top` 或 `bottom` | 横屏时放进侧拉的 App。 |
| `name` | 文字 | 组合的名称。空格等特殊字符需要百分号编码。 |

两个 App 已经组合过，链接就打开那个组合，只改动链接里写明的项，没写的保持原样；否则新建组合。

## 与当前 App 组合

```
App-prefs://panoramic/pair?app=com.apple.mobilenotes
App-prefs://panoramic/pair?app=com.apple.mobilenotes&from=bottom
```

| 参数 | 取值 | 含义 |
| --- | --- | --- |
| `app` | 包名 | 要与当前 App 组合的 App，必填。 |
| `from` | `top` 或 `bottom` | 竖屏新建组合时，这个 App 从哪一边进入：`top` 从上方进入、停在上方，与“从通知组合”相同；`bottom` 从下方进入、停在下方，与“从其他 App 组合”相同。不写时为 `top`。 |

链接打开这个 App，并与当前 App 组成组合，不论“从通知组合”和“从其他 App 组合”是否打开：竖屏时它按 `from` 停在上方或下方，作为主 App；两个 App 已经组合过，就打开那个组合，并以它为主 App，上下位置保持不变。横屏时按“横屏组合”和“侧拉”的设置进入，与 `from` 无关。当前已经是组合时，组合里的 App 会切换为当前 App，其他 App 单独打开。在主屏幕或多任务上，或 iPhone 已锁定时，只是正常打开这个 App。

## 书写规则

- 链接要么写 `top` 和 `bottom`，要么写 `app`（可再加 `from`）。每个参数只能出现一次。参数重复、缺少 `top` 或 `bottom`，或 `app` 与它们同时出现时，不会打开组合。
- PanoramicView 不认识的参数会被忽略；`main`、`slideover`、`from` 取 `top`、`bottom` 以外的值时，也按没写处理。
- 链接里写的是 App。书签（从 Safari 添加到主屏幕的网页）不能写进链接。
- PanoramicView 关闭，或链接无法打开（例如链接里的 App 没有安装，或写了两个 App 的链接在 iPhone 锁定时打开）时，会改为打开“设置”。

## 示例

在快捷指令中添加“打开 URL”操作，填入：

```
App-prefs://panoramic/pair?top=com.apple.mobilesafari&bottom=com.apple.mobilenotes&main=bottom&name=Reading%20Notes
```

运行这个快捷指令，会打开名为“Reading Notes”的组合：Safari 在上方，备忘录在下方并作为主 App。
