# 🏎️ Racing Game

A pseudo-3D arcade racing game in the style of OutRun. Drive an orange car down a snowy mountain highway, dodge the traffic, and see how long you can survive.

**▶ Play it live:** https://YOUR-USERNAME.github.io/racing-game/

## Features

- Pseudo-3D road with curves, perspective and moving stripes
- Snowy scenery with mountains, clouds and pine trees
- Blue and green traffic in three lanes
- Score counter (cars passed) and live speed display
- Best score saved for the current session
- Keyboard and touch controls, works on laptop and phone

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Steer left / right | Left / Right arrow, or A / D | Hold left / right half of the screen |
| Speed up | Up arrow or W | Automatic |
| Brake | Down arrow or S | - |
| Restart after a crash | Space or Enter | Tap the screen |

Click the game once before using the keyboard.

## How to play

1. Stay on the road. Driving onto the snow slows you down.
2. Pass cars to earn points.
3. Hitting a car ends the run.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in any browser. No install or internet needed.

```bash
git clone https://github.com/YOUR-USERNAME/racing-game.git
cd racing-game
```

## Tech

- HTML5 Canvas
- Vanilla JavaScript (single file, no libraries)

## Tweak the game

Search for these in `index.html`:

| Code | Effect |
|---|---|
| `Math.min(speed,240)` | Top speed |
| `spawn=45+Math.random()*50` | Traffic density |
| `cs:45+Math.random()*30` | Traffic speed |
| `Math.abs(c.l-px)<.36` | Crash width |

## License

MIT
