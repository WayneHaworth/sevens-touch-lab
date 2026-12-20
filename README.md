# Sevens Match Lab

[Play a full Sevens match against GPT v6](https://waynehaworth.github.io/sevens-touch-lab/tabletop/). Tap the current view name at the top left to switch at any decision. The pitch, dice, prompt and undo history travel with you.

| Interface | Try it |
| --- | --- |
| [Tabletop](https://waynehaworth.github.io/sevens-touch-lab/tabletop/) | Lift a blue miniature and drop it on a safe square. Dice use a physics animation on supported devices. |
| [Broadcast](https://waynehaworth.github.io/sevens-touch-lab/broadcast/) | Follow the action with a moving camera, portraits, commentary and instant replay. |
| [Commander](https://waynehaworth.github.io/sevens-touch-lab/commander/) | Select a player, then compare movement odds, current tackle zones and possible next-turn threats. |
| [One hand](https://waynehaworth.github.io/sevens-touch-lab/thumb/) | Cycle through players with the arrows, slide on the pad and tap it to select. |
| [Apprentice](https://waynehaworth.github.io/sevens-touch-lab/apprentice/) | Reveal a suggested route or hide it to think first. Read the odds and tap Why? for the route and rolls. The dashed gold line shows a receiver's scoring run. |

## Playing

The coach names the proposed play and what its percentage measures. Tap Why? for the reasoning, then expand Route and odds for details. A dot means a clear move. Numbers on the pitch show move percentages before team rerolls. Aiming switches to your chosen move. A passing estimate assumes an accurate delivery and excludes lucky scatters.

Play it executes that suggestion one step at a time, including a marked scoring run if the intended player catches the ball. Stop interrupts playback. Dice choices return control to you. A fresh tap at a prompt only makes that choice.

You are blue. Tap a player and then a destination, or choose a special action. Tap a destination again or use the action button to commit a preview. Finish ends one player's action. End turn hands play over. Undo is for choices that have not rolled dice. Open the log at the top to see what happened.

Quick start uses the humans and an automatic formation. Match options lets you start a new game as the orcs, place your own formation, adjust the opponent's speed and download a replay. A new game replaces the current one.

There is one local match per browser profile when storage is available. Use one active tab and the built-in switcher. Sharing a URL shares the interface, not the match. There is no account or external AI service.

## Earlier experiments

[Original six-step drills](https://waynehaworth.github.io/sevens-touch-lab/drills/) are still available. Their old direct links continue to work.

## Build

This is the static output from the mobile match proposal in bloodbowl-ai, gpt/tabletop commit fa6ec52. Run node src/game/touch/build.mjs there. Copy dist/touch into this repository, preserving the drills and their assets. Serve over HTTP for local use.

Unofficial, non-commercial fan project. See [LICENSE.txt](LICENSE.txt), [Three.js](three-LICENSE.txt) and [cannon-es](cannon-es-LICENSE.txt).
