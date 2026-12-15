# Redline Rally

A 3D arcade racing game that runs in the browser. Pick from five cars and eight wild tracks full of hills, jumps and moving roads, race up to 11 rival drivers with their own driving styles, and spend the credits you win on upgrades in the garage.

## Play

**https://hcumming-sys.github.io/3d-racing-game/**

The link works once GitHub Pages is switched on for this repository (see below).

To play offline instead, download `index.html` and open it in a browser. It needs an internet connection the first time, to load the 3D engine (three.js) and fonts.

## Controls

| Key | Action |
| --- | --- |
| W / ↑ | Accelerate |
| S / ↓ | Brake and reverse |
| A / D or ← / → | Steer |
| Space | Handbrake (drift) |
| Shift | Nitro (collect blue nitro cans to fill it) |
| C | Change camera |
| R | Put the car back on the track |
| M | Sound on or off |
| Esc / P | Pause |

On phones and tablets, on-screen buttons appear during a race.

## Features

- **Cars:** Comet GT, Viper R, Wisp, Brute 4x4 and Thunder 69, each handling differently, in eight paint colours.
- **Tracks:** Sunset Coast, Red Canyon, Frostpeak Pass, Neon District, Jungle Ruins, Volcano Rim, Lunar Base (low gravity) and Cloud Coaster (high above the clouds).
- **Wild roads:** big rolling hills, banked corners, kicker jumps, rows of humps that throw you into the air, booster ramps that launch you over chasms, sections where the road heaves like a wave, tunnels, sliding pistons and spinning bars.
- **Big worlds:** each track sits in its own landscape: an island in the sea, terraced desert mesas, snowy peaks with a ski lift, a neon city with searchlights and a Ferris wheel, jungle hills with stone arches, a volcano with lava geysers, a cratered moon with a rocket and radar dishes, and floating islands with drifting balloons.
- **Car physics:** each axle has its own tyre grip, so cars understeer when you push too hard, slide and drift with the handbrake or power, and can spin. Grip grows with speed, braking shifts weight to the front, and cars tilt with slopes and banking, fly off crests and bounce on their springs when they land.
- **Crashes:** cars are solid boxes that hit at the corner that touches, so a clipped nose or a tap on the rear spins you. Walls throw sparks, hits dent the body and knock off spoilers, a badly damaged car smokes and loses a little top speed, and a big enough crash wrecks the car: it tumbles, sheds parts and is put back on the track. Tyres leave skid marks.
- **Pickups:** you start with an empty nitro tank, and nitro only comes from blue cans on the track. Boost pads give a free burst of speed, and gold coins pay credits.
- **Rivals:** 11 named drivers, including a blocker, a hothead, a drifter, a nitro junkie and a late braker.
- **Garage:** earn credits from races and time-trial laps, and spend them on engine, turbo, tyre and nitro upgrades and underglow.
- **Modes:** races of 1 to 8 laps on three difficulty levels, or time trial with saved best laps.

Credits, upgrades, best laps and settings are saved in your browser, so they stay on that device and browser only.

## Turning on GitHub Pages

1. Open the repository's **Settings**, then **Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Choose the branch **main** and the folder **/ (root)**, then **Save**.

After a minute or two the game is live at the link above. Every push to `main` updates it.

GitHub Pages on a private repository needs a paid GitHub plan (Pro, Team or Enterprise). On the free plan, make the repository public first. The Pages site itself can be opened by anyone with the link.

## How it's built

Everything is in `index.html`: plain JavaScript with [three.js](https://threejs.org/) r128 loaded from a CDN. There is no build step.
