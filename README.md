[English](#english)

# つづけ字プリント ガチャ状 / Tsuzukeji Print Gacha Jo / Cursive Print Gacha Letter

くずし字の平仮名を、画（ストローク）の組み合わせからその場で生成し、つづけ字で印刷するブラウザアプリです。
引くたびに字形が変わります。宛名・本文・レイアウトなど、印刷紙面を作るのに必要な機能は一通り揃っています。

![ガチャ状の画面。左が紙面、右が設定の欄](images/main.jpg)

- アプリ：https://app.iaxis.net/tj_jo/
- 利用規約：https://app.iaxis.net/tj_jo/terms.html

## 使い方 / Usage

| 文字入力 | ガチャ | 完成 |
| :---: | :---: | :---: |
| <img src="images/text_input.jpg" width="240" alt="文字の枠に文章を入力しているところ"> | <img src="images/gacha.jpg" width="240" alt="［ガチャ］で字形を引き直したところ"> | <img src="images/print.jpg" width="240" alt="仕上がった年賀状の紙面"> |

### 1. 文字を入力する / Type text
- 紙の上の文字の枠をダブルクリック（スマホはダブルタップ）すると、その枠に直接入力できます。
- 打つたびに、つづけ字で組み直されます。字を確定すると、墨が飛び散る演出が出ます。
- ［枠追加］を押してから紙の上をドラッグすると、文字の枠が増えます。枠はドラッグで動かし、四隅のハンドルで大きさを変えます。
- ［縦中へ］を押すと、その位置で字のつながりを切ります。

### 2. ガチャで字形を引き直す / Redraw glyphs with Gacha
- ［ガチャ］を押すと字形を引き直します。入力中は直前の 1 字（字を選んでいればその字）、枠を選んでいるだけなら枠の全部が対象です。
- 崩壊度（0〜9）で、字形の崩し方の強さを枠ごとに変えられます。0 は字をそのまま、数字が大きいほど画の配置が大きく揺らぎます。
- フォントは、ガチャ（源氏物語）のほか、明朝体・ゴシック体などの端末のフォントや、手元の .otf／.ttf も選べます。
- 向き（縦書き・横書き）、色、字の大きさ、太さ、行間、字間、枠の背景の色も、枠ごとに設定できます。

### 3. 紙面を整えて出力する / Finish and output the page
- 紙の大きさは、はがき・A5・A4。
- 背景は、和紙・源氏物語・年賀の 7 種から選べます。手元の画像も使えます。
- 写真などの画像を紙の上に置けます（ファイルかクリップボードから）。
- ［ファイル］から、クリップボード出力・PNG ダウンロード（150〜600dpi）・印刷・作業ファイルの保存と読み込みができます。

## 動作 / Requirements
- 1 つの HTML ファイルで動きます。`index.html` と `gacha_genji_nenga.js` を同じフォルダーに置き、ブラウザで開いてください（ダブルクリックで開けます）。
- 外部への通信はしません。
- パソコンとスマホのブラウザで使えます。

## ライセンス / License
- コード：MIT（LICENSE）
- ガチャフォントセット（`gacha_genji_nenga.js`）：CC BY-SA 4.0。『日本古典籍くずし字データセット』（国文研ほか所蔵/CODH加工） doi:10.20676/00000340 を下絵として使用し、画分解および外形調整してベクター化したもの。
- 画像・キャラクター・名称・ロゴ：MIT の対象外。転載・再配布不可。

## dev_tools/ / Development tools
ガチャフォントセットを作るための開発用ツールです（フォント用ガチャ・開発用ガチャの 2 種）。動作は保証しません。詳しくは [dev_tools/README.md](dev_tools/README.md)。

## English

A browser app that generates cursive hiragana (kuzushiji) on the spot by combining strokes, and prints them as connected script (tsuzuke-ji).
The glyphs change every time you draw. It has everything you need to make a printed page: address, body text and layout.

- App: https://app.iaxis.net/tj_jo/
- Terms of use (Japanese): https://app.iaxis.net/tj_jo/terms.html

The app's screens are in Japanese. Button names are given below as they appear on screen, with an English gloss.

### Usage

#### 1. Type text
- Double-click (double-tap on a phone) a text frame on the paper to type into it directly.
- The text is reset in connected script as you type. When a character is confirmed, an ink-splash effect appears.
- Press ［枠追加］ (Add frame), then drag on the paper to add a text frame. Drag a frame to move it, and use the handles at its four corners to resize it.
- Press ［縦中へ］ to break the connection between characters at that point.

#### 2. Redraw glyphs with Gacha
- Press ［ガチャ］ (Gacha) to redraw glyphs. While typing, it redraws the last character (or the selected character); when a frame is only selected, it redraws the whole frame.
- 崩壊度 (collapse level, 0–9) sets, per frame, how strongly the glyphs are broken down. 0 keeps the glyph as it is; higher numbers make the stroke placement sway more.
- Besides Gacha (Genji Monogatari), you can choose fonts on your device such as Mincho or Gothic, or a local .otf/.ttf file.
- Direction (vertical or horizontal), color, size, weight, line spacing, letter spacing and frame background color can be set per frame.

#### 3. Finish and output the page
- Paper sizes: postcard (hagaki), A5, A4.
- Choose from 7 backgrounds: washi, Genji Monogatari and New Year cards. You can also use your own image.
- Place photos and other images on the paper (from a file or the clipboard).
- From ［ファイル］ (File): copy to clipboard, PNG download (150–600 dpi), print, and save / open a work file.

### Requirements
- Runs as a single HTML file. Put `index.html` and `gacha_genji_nenga.js` in the same folder and open it in a browser (double-clicking works).
- It makes no external connections.
- Works in browsers on computers and phones.

### License
- Code: MIT (LICENSE)
- Gacha font set (`gacha_genji_nenga.js`): CC BY-SA 4.0. Vectorized by stroke decomposition and outline adjustment, using 『日本古典籍くずし字データセット』 (held by the National Institute of Japanese Literature and others / processed by CODH) doi:10.20676/00000340 as the underlying drawing.
- Images, characters, names and logos: not covered by MIT. No reproduction or redistribution.

### dev_tools/
Development tools for building the Gacha font set (two tools: Font gacha and Development gacha). No guarantee of operation. See [dev_tools/README.en.md](dev_tools/README.en.md).

© 2026 Otsutamichi / 運営：株式会社イマジナリーアクシス
