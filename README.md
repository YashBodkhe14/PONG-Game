# Pong

**The arcade classic, rebuilt in Lua.**

![Gameplay](screenshots/gameplay.jpg)

Two players, one keyboard, first to 10. There are no extra libraries: every paddle, bounce and serve is written by hand.

## Highlights

- **Head-to-head local multiplayer**
- **Hand-written game logic**, including collision detection
- **Unpredictable rallies:** every serve launches at a random speed
- **Resizable window** that adapts the court
- Separate sounds for paddle hits, wall hits and points

## Controls

| Player | Up | Down |
| --- | --- | --- |
| Player 1 (left) | W | S |
| Player 2 (right) | Up arrow | Down arrow |

Space starts the game and serves. Esc quits.

![Start screen](screenshots/start.jpg)

## Run it

1. Install [LÖVE](https://love2d.org) (tested with 11.5).
2. Clone this repository and run `love .` inside it, or drag the folder onto the LÖVE app.

All of the game is in `main.lua`. `Pong_Zip.zip` is a packaged copy of the original 2021 version.
