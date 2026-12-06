# Categorically Speaking

A print-and-play word game. Draw a category card and a letter card, then name something in that category that starts with that letter. It plays a lot like Scattergories.

The deck has 201 category cards and 26 letter cards (A to Z). A printable score sheet comes with it.

## About this project

I didn't design this game. I played it in the UK around 2010, and it has been out of print for years. I wanted to play it again, so I recreated the cards and score sheet as printable files. The layout and artwork in this repo are mine. The game idea belongs to its original creators.

## Where the game comes from

Categorically Speaking was published in the UK in 1988 by San Serif Print Promotions Ltd (Serif) as a pencil-and-paper card game. [Board Game Oracle](https://www.boardgameoracle.com/en-AU/boardgame/price/PV8sbm-_vD/categorically-speaking) credits Mark Setteducati, Robert Fuhrer and Marshall Grantham as the designers. Copies of the 1988 edition still turn up second-hand on eBay UK.

A different game with the same name came out in the US in 1985 from Bevco Games, sold as "FUNology from A to Z". That one uses a wheel-shaped board, and [BoardGameGeek](https://boardgamegeek.com/boardgame/41578/categorically-speaking) lists it. This repo recreates the UK card game, not the Bevco board game.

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

[CC BY-NC 4.0](LICENSE). The license covers the files in this repo: the card layouts, score sheet and Tabletop Creator project. You can share and adapt them for non-commercial use if you credit the author. It does not claim any rights to the original game.
