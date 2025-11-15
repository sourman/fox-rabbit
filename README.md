# Fox Rabbit Platformer

Simple Phaser 3 + Matter.js prototype where a rabbit needs to outrun a fox for 60 seconds while collecting carrots. Each carrot adds weight (slowdown), so staying light matters.

## Quick start

1. Open `index.html` in any modern browser. No build tools required.
2. Use the arrow keys to move left/right, press `↑` or `Space` to jump.
3. Collect carrots to score, but watch the speed indicator as each pickup reduces top speed by 10%.
4. Survive 60 seconds or avoid being tagged by the fox to win.

## Project structure

```
.
├── assets/          # Placeholder sprites for fox, rabbit, carrot, platforms
├── index.html       # Standalone Phaser scene and UI overlay
└── README.md
```

Feel free to swap the placeholder PNGs inside `assets/` with real sprites—the scene loads whatever files live at the same paths.

