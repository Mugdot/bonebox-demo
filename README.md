# BONEBOX, test build

Play it: https://mugdot.github.io/bonebox-demo/

A cut-down build of BONEBOX for testers, made from the same source as the full
game (`VITE_DEMO=1 vite build`).

What is cut:

- **one dungeon.** Every dungeon is still in the build and a run visits one of
  them, rolled fresh each run. Clear its boss and the run is won.
- **ten characters.** Dealt at random out of the full roster when the page
  loads, already unlocked. Reload for a different ten.
- **no ending.** The run finishes on the recap screen.

Everything else is the real game: the same enemies, bosses, items, power-ups,
gacha, collection and online play.

Saves live in this page's own browser storage, separate from the full game.
