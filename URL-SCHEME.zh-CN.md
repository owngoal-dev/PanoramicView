# PanoramicView 链接（URL Scheme）

[English](URL-SCHEME.md)

用链接可以直接打开组合。你可以在快捷指令的“打开 URL”操作里使用，也可以从任何能打开网址的 App 打开。

链接有两种写法：

| 写法 | 用途 |
| --- | --- |
| `pair?top=…&bottom=…` | 打开由两个指定 App 组成的组合 |
| `pair?app=…` | 让一个 App 与当前 App 组成组合 |

链接里的 App 用包名表示，例如 Safari 是 `com.apple.mobilesafari`，备忘录是 `com.apple.mobilenotes`。

## 打开指定的组合

```
App-prefs://panoramic/pair?top=com.apple.mobilesafari&bottom=com.apple.mobilenotes
```

| 参数 | 必填 | 取值 | 说明 |
| --- | --- | --- | --- |
| `top` | 是 | 包名 | 上方的 App |
| `bottom` | 是 | 包名 | 下方的 App |
| `main` | 否 | `top` 或 `bottom` | 主 App，即打开组合后正在使用的那一个 |
| `slideover` | 否 | `top` 或 `bottom` | 横屏时放进侧拉的那一个 |
| `name` | 否 | 文字 | 组合的名称。空格等特殊字符需要百分号编码，例如空格写作 `%20` |

- 这两个 App 还没有组合过：新建组合。
- 已经组合过：打开原来的组合，只改动链接里写了的项，其余保持不变。

## 与当前 App 组合

```
App-prefs://panoramic/pair?app=com.apple.mobilenotes
App-prefs://panoramic/pair?app=com.apple.mobilenotes&from=bottom
```

| 参数 | 必填 | 取值 | 说明 |
| --- | --- | --- | --- |
| `app` | 是 | 包名 | 要与当前 App 组合的 App |
| `from` | 否 | `top` 或 `bottom` | 竖屏时从哪一边加入：`top` 从上方加入，与“从通知组合”相同；`bottom` 从下方加入，与“从其他 App 组合”相同。不写时为 `top` |

打开链接时：

- **正在全屏使用一个 App**：打开链接里的 App，与它组成组合，链接里的 App 成为当前 App。
  - 竖屏时，按 `from` 从上方或下方加入。
  - 横屏时，按“横屏组合”和“侧拉”的设置加入，`from` 不起作用；“横屏组合”关闭时只是正常打开。
  - 这两个 App 已经组合过时，打开原来的组合，上下位置不变。
- **正在使用一个组合**：链接里的 App 在这个组合里，就切换到它；不在，就单独打开它。
- **在主屏幕、多任务上，或 iPhone 已锁定**：只是正常打开链接里的 App。

这种链接不受“从通知组合”和“从其他 App 组合”开关的影响。

## 书写规则

- 每个链接只用一种写法：要么写 `top` 和 `bottom`，要么写 `app`（可加 `from`）。两种混写、缺少 `top` 或 `bottom`，或同一个参数写了两次，链接都无效。
- 不认识的参数会被忽略。`main`、`slideover`、`from` 写了 `top`、`bottom` 以外的值，按没写处理。
- 链接里只能写 App，不能写书签（从 Safari 添加到主屏幕的网页）。
- 以下情况会改为打开“设置”：链接无效、PanoramicView 已关闭、链接里的 App 没有安装，或在 iPhone 锁定时打开写了两个 App 的链接。

## 示例

### 用快捷指令打开固定的组合

在快捷指令中添加“打开 URL”操作，填入：

```
App-prefs://panoramic/pair?top=com.apple.mobilesafari&bottom=com.apple.mobilenotes&main=bottom&name=Reading%20Notes
```

运行后会打开名为“Reading Notes”的组合：Safari 在上方，备忘录在下方，正在使用的是备忘录。

### 把备忘录加到当前 App 下方

```
App-prefs://panoramic/pair?app=com.apple.mobilenotes&from=bottom
```

例如正在全屏使用 Safari 时打开这个链接，备忘录会从下方加入，与 Safari 组成组合，并成为当前 App。
