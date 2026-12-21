# π — Tap the Pie

A playful pi counter. Tap the pie to eat a slice and see the next 10 digits of π. Turn your phone sideways and pi scrolls past like a ticker.

It's one web page. There's nothing to install, and it works on phones, tablets and computers.

## How it works

**Upright**
- The pie has 10 slices. Each tap eats one slice and shows the next 10 digits.
- The counter goes 10, 20, 30… One whole pie is 100 digits. When the last slice is gone, the pie comes back whole and your **pies eaten** count goes up.
- At digits 761–770 the six 9s in a row (the **Feynman point**) light up.

**Sideways**
- Pi scrolls past on its own.
- Tap the screen to add a line of smaller digits, up to 10 lines. The digits read like a page, flowing from one line to the next.

**Full circles**
- The app has 100,000 digits (1,000 pies). Finish them all and you come **full circle** back to 3.14, and your full-circle count goes up by one.
- Each full circle unlocks something new.

## Unlocks

| Full circle | Unlock |
|---|---|
| 0 | ORO navy colors, Pie shape (free) |
| 1–14 | A new color combo each circle: Blueberry, Key lime, Pumpkin, Cherry, Lemon meringue, Chocolate cream, Mint chip, Blackberry, Strawberry milk, Ocean, Peach, Grape soda, Paper, then **Matrix code** at 14 (pi digits falling like code rain) |
| 31–44 | A new shape each circle: Triangle, Square, Pentagon, Hexagon, Octagon, Decagon, Star, Heart, Donut, Reuleaux triangle, Cardioid, Rose curve, Koch snowflake, π |
| 45–99 | Sound packs at 45, 50, 55 … 95 and 99: Piano, Music box, Marimba, Bells, Harp, 8-bit, Synth, Steel drum, Bass, Flute, Space, Pi chord. Each digit plays a note. |
| 100 | Silver 3D finish |
| 200 | Gold 3D finish |
| 314 | **The beyond:** infinity mode (pi never starts over), Rainbow ∞ finish, and Auto-eat with a speed control (1–20 taps a second) |

Locked items show in Settings with the full circle that unlocks them.

## Settings

Tap the button in the top right corner.
- **View:** Auto (turns with your phone), Pie, or Scroll
- **Scroll speed** for the sideways view
- **Colors → Shapes → Sounds → Finish:** swipe left and right, or use the tabs
- **Auto-eat** (after 314 full circles)
- **Reset to 3.14:** clears pies, full circles and unlocks (asks twice)

Your progress is saved in your browser on that device.

## Put it on GitHub Pages

1. Create a new repository on GitHub.
2. Upload these files to the top level of the repository:
   - `index.html`
   - `pi.txt` (the 100,000 digits; it must sit next to `index.html`)
   - `README.md`
3. Go to **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, pick `main` and `/ (root)`, then **Save**.
4. After a minute or two your app is live at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

To test it on your own computer, open the folder in any local web server (for example `python3 -m http.server`) and go to `http://localhost:8000`. If you just double-click `index.html`, the browser may block `pi.txt`, and the app falls back to its built-in first 2,000 digits.

## How the digits work

- The first 2,000 digits are built into the page, so it starts instantly.
- The rest of the 100,000 digits load from `pi.txt`.
- In infinity mode, the app calculates new digits as you go with the Chudnovsky algorithm in a background worker, doubling how many it has each time you get close to the end.

## Secrets

<details>
<summary>Spoilers: tap to reveal</summary>

</details>

## Made by

Soren Michael Petersen · [Sorens.it@gmail.com](mailto:Sorens.it@gmail.com)
