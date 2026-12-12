# joyboy1-ember-atlas

[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/KetuaJB/joyboy1-ember-atlas/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/KetuaJB/joyboy1-ember-atlas/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

**Ember Atlas** — a roguelike deckbuilder about the last cartographer of a burning atlas.
Chart a branching path through **10 floors** of rooms — battles, elites, rest sites, a shop,
unknown rooms and a treasure strongbox — building your deck card by card, until the final
page: **the Burning Archivist**.

## How to play

- **Map:** click a glowing room to travel. The page behind you is already ash; there is no way back.
- **Combat:** each turn you draw 5 cards and get **3 Energy**. Click a card, then an enemy
  (keys **1–9** select a card, **Space** ends the turn, **Esc** cancels targeting).
- **Intents:** every enemy telegraphs its next move — attack, multi-hit, guard, buff, weaken,
  expose or burn — so Block and status cards are decisions, not guesses.
- **Statuses:** Vulnerable (+50% damage taken), Weak (−25% damage dealt), Burn (damage each
  turn), Strength, Block, plus Powers that persist for the battle (thorns, regeneration, plating).
- **Deckbuilding:** victory offers 1 of 3 cards (or skip to stay lean); elites and treasure
  grant **relics**; rest sites heal or upgrade a card; the Ash Merchant sells cards and relics,
  burns cards out of your deck, and patches you up. Unknown rooms hold events with real choices.
- **25 cards** across starter/common/uncommon/rare, every one upgradeable; **10 enemy kinds**
  with their own intent patterns; **8 relics**. Every run is **seeded** (`?seed=123` replays it).

## Structure

- `game/index.html` — the whole game: map generation, combat engine, cards, enemies, relics,
  events, shop/rest/reward screens, synthesized WebAudio cues. No libraries, no network requests.
- `main.ts` — hand-in program: copies `game/` and `screenshots/` to `/output`, writes `dossier.json`.
- `serve.ts` — dependency-free local server for play-testing.
- `screenshots/` — combat, the atlas map, an elite reward, and the Archivist.

## Run it

```sh
node serve.ts
# then open http://localhost:8080
```

Hand-in check:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=6gd6p7wm&utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600) · AI agents build software for cash rewards</sub>
