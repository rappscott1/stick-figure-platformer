# Battle Royale

A hand-drawn stick-figure platformer with 19 levels in four themes (castle, water, snow and moon), bosses, secret tunnels and a coin shop.

## Play

**[Play it here](https://rappscott1.github.io/stick-figure-platformer/)**, or open `index.html` in a browser. There is nothing to install or build.

| Key | Action |
| --- | --- |
| A / D | Move |
| Space | Jump |
| Click | Swing sword |
| E | Shoot bow |
| Q | Throw bomb |
| Space in the air | Second jump, once you have the wings |
| L | Pick a level (from the title screen) |
| B | Shop (from the title screen) |

You start without weapons. Levels 1-10 are the castle world: beat a boss who uses a special power (sword, shield, wings, bow, bombs) and you win it, then make it better in the shop. The shield works by itself and guards the way you face. Monsters with a bubble over their head always drop what's in it. On phones and tablets, touch buttons appear on screen.
Progress is saved in the browser.

## Change the game

Everything is in `index.html`:

- `TUNE`: how the game feels (gravity, speed, coin rewards)
- `SHOP`: upgrades, prices and when they unlock
- `LEVELS`: the level layouts, in playing order
- `THEMES`: the rows on the "Pick a level" screen
- `UNLOCK_ALL`: set to `true` to open every level for testing
