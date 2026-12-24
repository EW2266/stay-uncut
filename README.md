# Stay Uncut

A fruit-slicing game in reverse: **you are the fruit.** Katanas are coming, so keep rolling.

**[▶ Play it in your browser](https://ew2266.github.io/stay-uncut/)** (nothing to install)

![A watermelon sliced in two by a katana](docs/cut.png)

## How to play

- A **red line** shows where a katana is about to land. Get off it before the blade arrives.
- You score 10 points for every second you survive, and **25 more for each close call**.
- The game speeds up over the first minute, adding crossed cuts, parallel rakes and chains of three.
- Pick from nine fruits. Bigger ones are harder to keep safe.

| Action | Controls |
|---|---|
| Move | Mouse, touch drag, WASD or arrow keys |
| Start | Space or Enter |
| Pause | P or Esc |

| Pick a fruit | Dodge the blades |
|---|---|
| ![Start screen with nine fruits to choose from](docs/menu.png) | ![A katana narrowly missing a watermelon while a red line warns of the next one](docs/play.png) |

## How it works

The whole game is one file, [`index.html`](index.html): plain JavaScript on a 2D canvas, with no libraries, build step or image files.

- **Katanas aim ahead.** Each one targets where you will be when it lands, based on your current velocity, so changing direction beats running in a straight line.
- **Hitboxes match the drawing.** Collisions are tested against each fruit's real outline, and only the part of the line the blade has already crossed can cut you.
- **Real slicing.** The fruit's outline is split as a polygon along the cut, and any other blades still landing cut the pieces again.
- **Fair on any screen.** The board changes shape to fit the window but always keeps the same area.
- **Generated sound.** Every effect is synthesized with the Web Audio API.
- **Reduced motion.** If your system asks for it, the screen shake, flash, sparks and slow motion are turned off.

## Run or change it

Download the repo and open `index.html` in a browser. There is nothing to build.

- `chooseTarget()`, at the top of the script, decides where each katana aims.
- The `T` object holds the tuning values: speed, warning time, scoring and difficulty.
- To add a fruit, add an entry to `FRUITS` with its outline, colors and markings.
- While playing, `game.S` (state) and `game.T` (tuning) are available in the browser console.
