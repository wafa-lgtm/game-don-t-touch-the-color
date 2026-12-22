# Don't Touch The Color

A small browser game about quick reactions. Coloured tiles fly across the board, and one colour is forbidden. The forbidden colour keeps changing, and the game gets faster every 10 seconds.

**[Play it](https://wafa-lgtm.github.io/game-don-t-touch-the-color/)**

![The white player, moving tiles and the colour to avoid](docs/screenshots/gameplay.png)

## How to play

Move with **WASD** or the **arrow keys**. Avoid tiles of the colour shown at the top. Your score is how long you survive.

## Technologies and structure

HTML, CSS and JavaScript, using Canvas for drawing and the Web Audio API for sound. The music and effects are generated in code, so there are no audio files.

- `script.js` holds the game loop, tiles, collisions, levels and sound.
- Movement depends on elapsed time, so speed is the same on slow and fast screens.
- Ten levels are defined in a table. After level 10, a formula keeps raising the difficulty.

## Run it locally

Download the repository and open `index.html`. There is nothing to install.

## Known limitations

- It needs a keyboard, so it cannot be played on a phone.
- Best times are not saved.
- There are no automated tests.
