# Apprentice

[Play Sevens against GPT v6](https://waynehaworth.github.io/sevens-touch-lab/apprentice/)

Tap a blue player and a destination. A dot marks a safe route. Numbers are the percentage chance of reaching that square before team rerolls. Preview the route and tap again to commit. Finish ends one player's action. End turn hands play over. Undo works until a roll or another irreversible decision.

The grid uses letters across the short side and numbers from the blue end to the red end. It rotates with the pitch. A blue L5 badge means Lineman #5. Click or tap a square to light its edge labels in solid gold and see its address in the corner. Moving the mouse leaves them in place.

Coach starts closed. Tap Coach to reveal a suggestion, Why? for the reasoning or Play it to follow the route until a decision. Manual targets keep their own odds. The dashed gold line marks the receiver's scoring run.

Three.js shows recorded block and six-sided rolls on the pitch. Pick a settled block die or use the named result buttons. Text results work without WebGL. The match log includes a replay of the last play.

One local match is saved per browser profile when storage is available. Use one active tab. Match options includes a new game, opponent speed, vibration and replay download.

## Build

[Source](https://github.com/WayneHaworth/bloodbowl-ai/tree/2b0f550e97afc0ef589ffbf040425f0e720d261d/src/game/touch) at 2b0f550. Run node src/game/touch/build.mjs there. Copy dist/touch into this repository, pruning superseded match assets. The former full-match links redirect to Apprentice. The standalone [early gesture drills](https://waynehaworth.github.io/sevens-touch-lab/drills/) remain separate.

Unofficial, non-commercial fan project. See [LICENSE.txt](LICENSE.txt), [Three.js](three-LICENSE.txt) and [cannon-es](cannon-es-LICENSE.txt).
