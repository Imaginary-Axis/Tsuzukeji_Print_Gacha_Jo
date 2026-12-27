# dev_tools

Development tools for building the Gacha font sets (`gacha_genji_nenga.js`) used by Gacha Jo.
They are published as works in progress. No guarantee of operation or support.

## Contents
There are two development tools.

### `font.html`: Font gacha
Lists the random-generation results for every hiragana, one character per cell. Strokes borrowed from other characters are colored by their source character. Change the placement rules (coordinate randomness, random seed, each rule on or off) to compare how all characters come out.

![Font gacha screen](images/font.jpg)

### `gacha_dev.html`: Development gacha
Sets the text you type vertically in connected (tsuzuke-ji) characters. Adjust the random-generation parameters and placement rules in the right panel to check how characters connect. Click a character to redraw only that one.

![Development gacha screen](images/gacha_dev.jpg)

## Usage
Open `font.html` or `gacha_dev.html` in a browser. Load a gacha JSON exported by Tsuzukeji Builder Den; results are shown on screen (no files are written). To use the bundled Gacha sets, choose `../gacha_genji_nenga.js` with the load button. Both can be opened by double-clicking.

## License
- Code: MIT (LICENSE at the repository root)
