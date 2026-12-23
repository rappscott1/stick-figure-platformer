# Battle Royale

A hand-drawn stick-figure platformer with 17 levels in four themes (castle, water, snow and moon), bosses, secret tunnels and a coin shop.

## Play

**[Play it here](https://rappscott1.github.io/stick-figure-platformer/)**, or open `index.html` in a browser. There is nothing to install or build.

| Key | Action |
| --- | --- |
| A / D | Move |
| Space | Jump |
| Click | Swing sword |
| E | Shoot bow |
| Q | Throw bomb |
| F | Shield |
| R | Dragon wings (hold Space to go up, S to go down) |
| H | Drink your healing potion (once per round) |
| T | Dragon Power (fire breath, speed and big jumps) |
| L | Pick a level (from the title screen) |
| B | Shop (from the title screen) |
| C | Type the secret admin code (from the title screen) |

You start without weapons and buy them in the shop. On phones and tablets, touch buttons appear on screen.
Progress is saved in the browser.

## Change the game

Everything is in `index.html`:

- `TUNE`: how the game feels (gravity, speed, coin rewards)
- `SHOP`: upgrades, prices and when they unlock
- `LEVELS`: the level layouts, in playing order
- `THEMES`: the rows on the "Pick a level" screen
- `UNLOCK_ALL`: set to `true` to open every level for testing
