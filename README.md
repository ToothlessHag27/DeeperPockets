# Deeper Pockets

A 3D digging game that runs in the browser. Dig a hole, sell what you find, buy upgrades and get to the bottom, 80 metres down.

## Put it online with GitHub Pages

1. Make a new public repository on GitHub, for example `deeper-pockets`.
2. Choose **Add file > Upload files**, drop in `index.html` and `README.md`, and commit.
3. Open **Settings > Pages**. Under **Branch** pick `main` and `/ (root)`, then **Save**.
4. After a minute or so the game is at `https://YOUR-USERNAME.github.io/deeper-pockets/`.

## Controls

| | Computer | Phone or tablet |
|---|---|---|
| Dig | Hold left click | Hold **Dig**, slide to aim |
| Move | W A S D | Drag on the left side |
| Look | Mouse | Drag on the right side |
| Jump, fly | Space, hold to fly | **Jet** |
| Shop (at the surface) | E | **Shop** |
| Dynamite | Q or right click | **TNT** |

## Change the game

Everything is in `index.html`. Prices, upgrades, rocks and ground layers are in the block marked `TUNING` near the top of the script.

Progress is saved in each player's own browser. The 3D library (three.js) loads from jsDelivr, so the game needs an internet connection.
