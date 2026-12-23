# π — Tap the Pie

A playful pi counter. Tap the pie to eat a slice and see the next 10 digits of π. Turn your phone sideways and pi scrolls past like a ticker.

It's one web page. There's nothing to install, and it works on phones, tablets and computers.

<p align="center">
  <img src="screenshots/01-pie.png" width="230" alt="A whole pie with the first 10 digits, 3.141592653">
  <img src="screenshots/07-matrix-code.png" width="230" alt="Matrix code colors, with pi digits falling like code rain behind a glowing green pie">
  <img src="screenshots/13-beyond.png" width="230" alt="The rainbow 3D pie with an infinity sign, past digit 100,000">
</p>

## How it works

**Upright**
- The pie has 10 slices. Each tap eats one slice and shows the next 10 digits.
- The counter goes 10, 20, 30… One whole pie is 100 digits. When the last slice is gone, the pie comes back whole and your **pies eaten** count goes up.
- At digits 761–770 the six 9s in a row (the **Feynman point**) light up.

<p align="center">
  <img src="screenshots/02-eating.png" width="230" alt="A pie with three slices eaten, at 1,240 digits and 12 pies eaten">
  <img src="screenshots/03-feynman.png" width="230" alt="The Feynman point: six 9s in a row shown in red">
</p>

**Sideways**
- Pi scrolls past on its own.
- Tap the screen to add a line of smaller digits, up to 10 lines. The digits read like a page, flowing from one line to the next.

<p align="center">
  <img src="screenshots/04-sideways.png" width="440" alt="Sideways view with one big line of scrolling digits">
  <img src="screenshots/05-sideways-10-lines.png" width="440" alt="Sideways view with ten lines of smaller digits">
</p>

**Full circles**
- The app has 100,000 digits (1,000 pies). Finish them all and you come **full circle** back to 3.14, and your full-circle count goes up by one.
- Each full circle unlocks something new.

<p align="center">
  <img src="screenshots/06-full-circle.png" width="230" alt="Back at 3.14 with 3 full circles and a message about a new unlock">
</p>

## Opening

Every launch plays a short opener (about 15 seconds): the animated One Represents One logo, the animated Sorens.IT logo, then a pie eating its 10 slices. The two logo videos are `oro.mp4` and `sorens.mp4`.

## Unlocks

Each full circle unlocks one new item, in six sections of 15:

| Full circles | Section |
|---|---|
| 1–15 | **Colors:** Blueberry, Key lime, Pumpkin, Cherry, Lemon meringue, Chocolate cream, Mint chip and more, Royal Sorens at 14, Matrix code at 15 |
| 16–30 | **Digit styles:** LED display, Chalk, Neon sign, Typewriter, Roman numerals, Binary, Pixel, Morse code, Tally marks, Golden and more |
| 31–45 | **Bites:** how a slice leaves, from crumbs and confetti to bite marks, flips and a π swarm |
| 46–60 | **Toppings:** whipped cream, sprinkles, lattice crust, fruit, chocolate drizzle, and pepperoni, mushroom and veggie pizzas |
| 61–75 | **Shapes:** triangle to Koch snowflake, gear and π (every shape still splits into 10 slices) |
| 76–90 | **Celebrations** when you finish a pie: fireworks, trophy, balloons, galaxy swirl, crown and more |
| 100 | Silver 3D finish |
| 200 | Gold 3D finish |
| 314 | **The beyond:** infinity mode (pi never starts over), Rainbow ∞ finish, and Auto-eat (1–20 taps a second) |

Free from the start: 10 animated backgrounds (Starfield, Rainy window, Math chalkboard, Sunset ocean, Bakery counter, Snowfall, Desert night, Aurora, Fireflies, Bubbles) and 5 sounds (Mouse click, Keyboard click, 8-bit, Bubble pop, Chime) that play on every tap or on every finished pie.

**Unlock early:** each section can be unlocked for $3.14, or all six for $13.14. In this web version the shop is in test mode: nothing is charged. Silver, Gold and Rainbow ∞ are earned only.

**Colors**

<img src="screenshots/08-colors.png" alt="Six color combos side by side: Blueberry, Key lime, Pumpkin, Strawberry milk, Ocean and Grape soda">

**Shapes** (every shape still splits into 10 slices)

<img src="screenshots/09-shapes.png" alt="All 15 shapes: Pie, Triangle, Square, Pentagon, Hexagon, Octagon, Decagon, Star, Heart, Donut, Reuleaux, Cardioid, Rose, Snowflake and Pi">

**Finishes**

<img src="screenshots/10-finishes.png" alt="A silver 3D pie, a gold 3D star and a rainbow 3D snowflake with an infinity sign">

## Settings

Tap the button in the top right corner.
- **View:** Auto (turns with your phone), Pie, or Scroll
- **Scroll speed** for the sideways view
- **Preview:** a live preview at the top shows every pick before you close Settings.
- **Colors, Digits, Bites, Toppings, Shapes, Celebrate, Finish, Scenes, Sounds:** swipe left and right, or use the tabs. Locked items show the full circle that unlocks them.
- **Unlock early** shop
- **Auto-eat** (after 314 full circles)
- **Reset to 3.14:** clears pies, full circles and earned unlocks (asks twice). Shop purchases stay.

<p align="center">
  <img src="screenshots/11-settings-colors.png" width="230" alt="Settings showing color combos, some unlocked and some locked">
  <img src="screenshots/12-settings-shapes.png" width="230" alt="Settings on the Shapes tab, with locked shapes showing their full circle">
</p>

Your progress is saved in your browser on that device.

## Put it on GitHub Pages

1. Create a new repository on GitHub.
2. Upload these to the top level of the repository:
   - `index.html`
   - `pi.txt` (the 100,000 digits; it must sit next to `index.html`)
   - `oro.mp4` and `sorens.mp4` (the opener's logo videos)
   - `icon.png` (the app icon)
   - `README.md`
   - the `screenshots` folder (only needed for this README)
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

- **Secret jump:** open Settings and quickly tap the line "You're at digit…" three times. A **Jump to pie** box appears. Type a pie number and tap Go.
- **Preview:** type `3.14` in the jump box to try every unlock for that visit only.
- **The 13-digit code:** type `3.141592653589` in the jump box to unlock everything and jump to 314 full circles. It stays unlocked until you reset.

</details>

## Logos and name

The code is open source. The Pi game name, the One Represents One and Sorens.IT logos, the logo videos and the app icon belong to Soren Michael Petersen and are not covered by the code license.

## Made by

Soren Michael Petersen · [Sorens.it@gmail.com](mailto:Sorens.it@gmail.com)
