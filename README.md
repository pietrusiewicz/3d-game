# Virsliga Maze 3D

A first-person 3D maze game built with plain HTML, CSS, and JavaScript. This project is a customized raycasting game with a TonyBet Virsliga theme, inspired by Latvia's top football league.

## How to Run

Open `index.html` in a browser. No libraries, Node.js setup, or build step are required.

## Controls

- Mouse: look around after clicking the game screen
- W A S D or arrow keys: move
- Shift: sprint
- Space: jump over training hurdles
- Esc: release the mouse cursor

## Difficulty

The main menu has one Minecraft-style difficulty button. Each click cycles the setting:

- Easy: slow defenders, recommended for finishing the game comfortably
- Medium: faster defenders
- Hard: the fastest defenders, for a bigger challenge

Difficulty changes defender speed only. Level layouts, ball count, sprinting, and the win condition stay the same. You can also click the difficulty label in the HUD while playing.

## Player Role

You choose your player club in the main menu. FK Liepaja is selected by default. The first-person view uses the selected club's colors for the kit, so the game feels more like stepping onto the pitch than moving through a plain maze.

## Objective

Collect every match ball in the level. Once all balls are collected, the exit gate turns green and you can move to the next stadium maze. Rival defenders patrol the map; contact with them ends the game.

This version is tuned to be easy to finish: the campaign has 3 levels, defenders move slowly, defenders wander more than they chase, and each level starts with a short grace period.

## Virsliga Theme

Levels and colors are inspired by 2026 Virsliga clubs: Riga FC, RFS, FK Liepaja, FK Auda, BFC Daugavpils, FS Jelgava, FK Tukums 2000, SK Super Nova, FK Grobina, and Ogre United.

The project does not copy official crests or trademarks. Player sprites, balls, hurdles, gates, and the first-person kit are drawn procedurally in `script.js`. Local stadium-style sound effects are stored in `sounds/`.

## Files

- `index.html` - menus, instructions, HUD, and game screen
- `style.css` - menu, HUD, and message styling
- `script.js` - raycasting engine, levels, controls, defender AI, sounds, and sprites
- `sounds/` - local WAV effects for kickoff, ball collection, tackles, and level completion

## Tech Stack

HTML, CSS, and vanilla JavaScript. The 3D view is rendered with raycasting on a single `<canvas>`.
