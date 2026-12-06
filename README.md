# Categorically Speaking

A print-and-play word game. Draw a category card and a letter card, then name something in that category that starts with that letter.

The deck has 201 category cards and 26 letter cards (A to Z). A printable score sheet comes with it.

## How to play

1. Shuffle the category deck and the letter deck separately.
2. Flip one card from each deck.
3. Each player writes an answer on their game sheet that fits the category and starts with the letter.
4. Compare answers and score the round.

Example: with "Things found in a kitchen" and "S", "spatula" works.

## Printing

All print-ready files are in `printables/`.

| File | Contents |
| --- | --- |
| `printables/category-cards.pdf` | Category cards, fronts and backs on alternating pages |
| `printables/letter-cards.pdf` | Letter cards |
| `printables/score-sheet.pdf` | Score sheet, one copy per player |

Each card is 68 x 45 mm. The card PDFs use US Letter paper in landscape (279 x 216 mm) at 300 DPI, with cut lines and no bleed. Print the category PDF double-sided, then cut along the lines.

## Repository layout

```
data/          Card text as CSV (categories_data.csv, letter_data.csv)
printables/    Print-ready PDFs (cards and score sheet)
game-sheet/    Score sheet source (.designcraft)
tcp-project/   Tabletop Creator Pro project that builds the cards
```

## Editing the cards

The cards are built with [Tabletop Creator Pro](https://store.steampowered.com/app/861590/Tabletop_Creator_Pro/). Open `tcp-project/tcp-project.tcp` in it to change the layout, fonts or borders.

To add or change categories, edit `data/categories_data.csv` and import it into the `categories_english` set in Tabletop Creator. Each row has an amount, the category text and an optional note. Export to PDF and copy the result from `tcp-project/output/` into `printables/`, renaming it to `category-cards.pdf` or `letter-cards.pdf`.

Tabletop Creator writes backups, exports and thumbnails to `tcp-project/backups/`, `output/` and `temp/`. Git ignores those folders.

The game sheet is a DesignCraft document (`game-sheet/game-sheet.designcraft`). Export it to PDF and save it as `printables/score-sheet.pdf`.

The cards use the Nunito font, which is licensed under the SIL Open Font License.

## License

[CC BY-NC 4.0](LICENSE). You can share and adapt this game for non-commercial use as long as you credit the author.
