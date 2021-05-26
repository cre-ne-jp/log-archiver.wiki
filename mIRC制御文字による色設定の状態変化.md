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

## 16進色

```
ASCII 0x04
```

> Some clients support an alternate form of conveying colours using hex codes.

いくつかのクライアントは、16進コードを使う、色伝達の他の形式に対応している。

> Following this character are six hex digits representing the Red, Green and Blue values of the colour to display (e.g. `FF0000` means bright red).

この文字に続くのは6桁の16進数で、表示する色の赤、緑、青の値を示す（例：`FF0000` は明るい赤色を意味する）。

> Keep the Forms of Color Codes section above in mind, as this method of formatting keeps these same rules – the exceptions being that `<CODE>` represents the hex color character (`0x04`) and `<COLOR>` represents a six-digit hex value as `RRGGBB`.

上の「色コードの形式」節を忘れずにいてほしい。なぜならば、この書式設定方法はそれらと同じルールを保っているから―例外は `<CODE>` が16進色文字（`0x04`）を示すことと、`<COLOR>` が `RRGGBB` という6桁の16進値を示すこと。

> This method of formatting is not as widely-supported as the colors above, but clients are fine to parse them without any negative effects.

この書式設定方法は上の色ほど広くサポートされていないが、クライアントは悪影響を残さずにこれらを解析すればよい。

# 色設定の状態変化

以下は、様々な状況から色設定文字を受け取ったときに色設定がどのように変化してほしいかを、具体例としてまとめたもの。

※実際のIRCクライアントと合っているかはまだ不明。

## スタイル未設定

### 非反転

|コマンド|文字色|背景色|16進文字色|16進背景色|動作|
|:-|-:|-:|-:|-:|:-|
|（初期状態）|99|99|nil|nil||
|`\x03`|99|99|nil|nil|2桁表記リセット|
|`\x0300`|**00**|99|nil|nil|文字色のみ|
|`\x0300,01`|**00**|**01**|nil|nil|文字色と背景色|
|`\x04`|99|99|nil|nil|16進表記リセット|
|`\x04010203`|99|99|**#010203**|nil|16進文字色のみ|
|`\x04010203,FFFEFD`|99|99|**#010203**|**#FFFEFD**|16進文字色と16進背景色|

### 反転

|コマンド|文字色|背景色|16進文字色|16進背景色|動作|
|:-|-:|-:|-:|-:|:-|
|（初期状態）|99|99|nil|nil||
|`\x03`|99|99|nil|nil|2桁表記リセット|
|`\x0300`|99|**00**|nil|nil|文字色のみ|
|`\x0300,01`|**01**|**00**|nil|nil|文字色と背景色|
|`\x04`|99|99|nil|nil|16進表記リセット|
|`\x04010203`|99|99|nil|**#010203**|16進文字色のみ|
|`\x04010203,FFFEFD`|99|99|**#FFFEFD**|**#010203**|16進文字色と16進背景色|

## 2桁文字色のみ設定済み

### 非反転

|コマンド|文字色|背景色|16進文字色|16進背景色|動作|
|:-|-:|-:|-:|-:|:-|
|（初期状態）|**04**|99|nil|nil||
|`\x03`|99|99|nil|nil|2桁表記リセット|
|`\x0300`|**00**|99|nil|nil|文字色のみ|
|`\x0300,01`|**00**|**01**|nil|nil|文字色と背景色|
|`\x04`|99|99|nil|nil|16進表記リセット|
|`\x04010203`|99|99|**#010203**|nil|16進文字色のみ|
|`\x04010203,FFFEFD`|99|99|**#010203**|**#FFFEFD**|16進文字色と16進背景色|

### 反転

|コマンド|文字色|背景色|16進文字色|16進背景色|動作|
|:-|-:|-:|-:|-:|:-|
|（初期状態）|99|**04**|nil|nil||
|`\x03`|99|99|nil|nil|2桁表記リセット|
|`\x0300`|99|**00**|nil|nil|文字色のみ|
|`\x0300,01`|**01**|**00**|nil|nil|文字色と背景色|
|`\x04`|99|99|nil|nil|16進表記リセット|
|`\x04010203`|99|99|nil|**#010203**|16進文字色のみ|
|`\x04010203,FFFEFD`|99|99|**#FFFEFD**|**#010203**|16進文字色と16進背景色|

## 2桁文字色＋2桁背景色設定済み

### 非反転

|コマンド|文字色|背景色|16進文字色|16進背景色|動作|
|:-|-:|-:|-:|-:|:-|
|（初期状態）|**04**|**08**|nil|nil||
|`\x03`|99|99|nil|nil|2桁表記リセット|
|`\x0300`|**00**|**08**|nil|nil|文字色のみ|
|`\x0300,01`|**00**|**01**|nil|nil|文字色と背景色|
|`\x04`|99|99|nil|nil|16進表記リセット|
|`\x04010203`|99|**08**|**#010203**|nil|16進文字色のみ|
|`\x04010203,FFFEFD`|99|99|**#010203**|**#FFFEFD**|16進文字色と16進背景色|

### 反転

|コマンド|文字色|背景色|16進文字色|16進背景色|動作|
|:-|-:|-:|-:|-:|:-|
|（初期状態）|**08**|**04**|nil|nil||
|`\x03`|99|99|nil|nil|2桁表記リセット|
|`\x0300`|**08**|**00**|nil|nil|文字色のみ|
|`\x0300,01`|**01**|**00**|nil|nil|文字色と背景色|
|`\x04`|99|99|nil|nil|16進表記リセット|
|`\x04010203`|**08**|99|nil|**#010203**|16進文字色のみ|
|`\x04010203,FFFEFD`|99|99|**#FFFEFD**|**#010203**|16進文字色と16進背景色|

## 2桁文字色＋16進背景色設定済み

### 非反転

|コマンド|文字色|背景色|16進文字色|16進背景色|動作|
|:-|-:|-:|-:|-:|:-|
|（初期状態）|**04**|99|nil|**#EFED00**||
|`\x03`|99|99|nil|nil|2桁表記リセット|
|`\x0300`|**00**|99|nil|**#EFED00**|文字色のみ|
|`\x0300,01`|**00**|**01**|nil|nil|文字色と背景色|
|`\x04`|99|99|nil|nil|16進表記リセット|
|`\x04010203`|99|99|**#010203**|**#EFED00**|16進文字色のみ|
|`\x04010203,FFFEFD`|99|99|**#010203**|**#FFFEFD**|16進文字色と16進背景色|

### 反転

|コマンド|文字色|背景色|16進文字色|16進背景色|動作|
|:-|-:|-:|-:|-:|:-|
|（初期状態）|99|**04**|**#EFED00**|nil||
|`\x03`|99|99|nil|nil|2桁表記リセット|
|`\x0300`|99|**00**|**#EFED00**|nil|文字色のみ|
|`\x0300,01`|**00**|**01**|nil|nil|文字色と背景色|
|`\x04`|99|99|nil|nil|16進表記リセット|
|`\x04010203`|99|99|**#EFED00**|**#010203**|16進文字色のみ|
|`\x04010203,FFFEFD`|99|99|**#FFFEFD**|**#010203**|16進文字色と16進背景色|

## 16進文字色のみ設定済み

### 非反転

### 反転

## 16進文字色＋16進背景色設定済み

### 非反転

### 反転

## 16進文字色＋2桁背景色設定済み

### 非反転

### 反転
