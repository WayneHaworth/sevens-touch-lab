# Apprentice

[Play Sevens against GPT v6](https://waynehaworth.github.io/sevens-touch-lab/apprentice/)

Tap a blue player and a destination. A dot marks a safe route. Numbers are the percentage chance of reaching that square before team rerolls. Preview the route and tap again to commit. Finish ends one player's action. End turn hands play over. Undo works until a roll or another irreversible decision.

The grid uses letters across the short side and numbers from the blue end to the red end. It rotates with the pitch. A blue L5 badge means Lineman #5. Solid gold labels mark the selected or suggested square. The corner address tracks the mouse instantly. Pause on a square for 200 ms to tint its edge labels.

Coach starts closed. Tap Coach to reveal a suggestion, Why? for the reasoning or Play it to follow the route until a decision. Manual targets keep their own odds. The dashed gold line marks the receiver's scoring run.

Three.js shows recorded block and six-sided rolls on the pitch. Pick a settled block die or use the named result buttons. Text results work without WebGL. The match log includes a replay of the last play.

One local match is saved per browser profile when storage is available. Use one active tab. Match options includes a new game, opponent speed, vibration and replay download.

## Build

[Source](https://github.com/WayneHaworth/bloodbowl-ai/tree/905f3f12822a59d7df8d92e06144e1bda5295ad1/src/game/touch) at 905f3f1. Run node src/game/touch/build.mjs there. Copy dist/touch into this repository, pruning superseded match assets. The former full-match links redirect to Apprentice. The standalone [early gesture drills](https://waynehaworth.github.io/sevens-touch-lab/drills/) remain separate.

Unofficial, non-commercial fan project. See [LICENSE.txt](LICENSE.txt), [Three.js](three-LICENSE.txt) and [cannon-es](cannon-es-LICENSE.txt).
