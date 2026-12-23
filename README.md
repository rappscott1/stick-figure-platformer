# Battle Royale

A hand-drawn stick-figure platformer with 13 levels, bosses, secret tunnels and a coin shop.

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
| B | Shop (from the title screen) |

You start without weapons and buy them in the shop. On phones and tablets, touch buttons appear on screen.
Progress is saved in the browser.

## Change the game

Everything is in `index.html`:

- `TUNE`: how the game feels (gravity, speed, coin rewards)
- `SHOP`: upgrades, prices and when they unlock
- `LEVELS`: the level layouts
- `UNLOCK_ALL`: set to `true` to open every level for testing
