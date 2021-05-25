mIRC制御文字による色設定（文字色、背景色）のテストケースを作るための資料。

# 色設定コマンドの概要

参考：https://modern.ircdocs.horse/formatting.html#characters

## 色

```
ASCII 0x03
```

> This formatting character sets or resets colors on the following text.

この書式設定文字は、続くテキストの色をセットまたはリセットする。

> With this formatting code, colors are represented as ASCII digits.

この書式設定文字とともに、色がASCII数字として表現される。

### 色コードの形式

> In the following list, `<CODE>` represents the color formatting character (`0x03`), `<COLOR>` represents one or two ASCII digits (either `0-9` or `00-99`).

以下の一覧において、`<CODE>` は色設定文字（`0x03`）を示し、`<COLOR>` は1つまたは2つのASCII数字（`0-9` と `00-99` のどちらか一方）を示す。

> The use of this code can take on the following forms:
>
> * `<CODE>` - Reset foreground and background colors.
> * `<CODE>,` - Reset foreground and background colors and display the `,` character as text.
> * `<CODE><COLOR>` - Set the foreground color.
> * `<CODE><COLOR>,` - Set the foreground color and display the `,` character as text.
> * `<CODE><COLOR>,<COLOR>` - Set the foreground and background color.

このコードの使用には以下のような形がある。

* `<CODE>` - 前景色と背景色をリセットする。
* `<CODE>,` - 前景色と背景色をリセットしたうえで、文字 `,` をテキストとして表示する。
* `<CODE><COLOR>` - 前景色を設定する。
* `<CODE><COLOR>,` - 前景色を設定したうえで、文字 `,` をテキストとして表示する。
* `<CODE><COLOR>,<COLOR>` - 前景色と背景色を設定する。

> The foreground color is the first `<COLOR>`, and the background color is the second `<COLOR>` (if sent).

前景色は最初の `<COLOR>` であり、背景色は2つ目の `<COLOR>` である（もし送信されていれば）。

> If only the foreground color is set, the background color stays the same.

もし前景色のみが設定されていれば、背景色は同じ色のままになる。

# 色設定の状態変化

以下は、様々な状況から色設定文字を受け取ったときに色設定がどのように変化してほしいかを、具体例としてまとめたもの。

※実際のIRCクライアントと合っているかはまだ不明。

## スタイル未設定

|コマンド|文字色|背景色|16進文字色|16進背景色|備考|
|:-|-:|-:|-:|-:|-|
|（初期状態）|99|99|nil|nil||
|`\x03`|99|99|nil|nil|2桁表記リセット|
|`\x0300`|00|99|nil|nil|文字色のみ|
|`\x0300,01`|00|01|nil|nil|文字色と背景色|
|`\x04`|99|99|nil|nil|16進表記リセット|
|`\x04010203`|99|99|#010203|nil|文字色のみ|
|`\x04010203,FFFEFD`|99|99|#010203|#FFFEFD|文字色と背景色|