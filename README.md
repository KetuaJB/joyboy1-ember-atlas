# joyboy1-ember-atlas

[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/KetuaJB/joyboy1-ember-atlas/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/KetuaJB/joyboy1-ember-atlas/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

**Ember Atlas** — *every room you leave burns behind you: draft a deck, fight, and outrun the ash.*
A roguelike deckbuilder about the last cartographer of a burning atlas.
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
- **34 cards** across starter/common/uncommon/rare, every one upgradeable; **12 enemy kinds**
  with their own intent patterns and named traits; **13 relics**; **7 events**; a **combo**
  system (every 3rd card played in a turn draws a card); the Archivist **enrages** below half HP. Every run is **seeded** (`?seed=123` replays it).

## Round-2 revision

Brighter, higher-contrast presentation that fits one 1280×800 screen with no cropped cards
or map rows; a hook banner in combat (and a FINAL BOSS banner against the Archivist);
named relic chips in the HUD; hero HP bar in the arena; a run-summary strip on the reward
screen; gentler balance (90 HP, +6 HP after each victory, Archivist at 115 HP) verified by
automated autoplay across seeds with zero errors.

## Round-3 revision

Readable full card names with rarity frames (gold rare, teal uncommon); build and objective
panels in combat (deck composition, named relics, combo counter, floors to the boss); enemy
trait labels under every foe; labelled map rooms; +6 cards (Wildfire Atlas, Storm Quill,
Glass Map, Ash Veil, Ember Rain, Second Wind), +2 foes (Lantern Moth, Hollow Librarian),
+4 relics (Quill Case, Sunstone, Iron Spine, Gold Leaf), +2 events; combo system and boss
enrage. Verified by automated autoplay across 30 seeds with zero errors.

## Final revision

Sunlit parchment atlas: the dark purple library is now a bright cream-and-gold page —
filled arena (book shelves, candles, a giant open atlas and compass rose behind the fight,
plank floor and warm rug), bigger hero/enemy sprites and cards with clear names, light
build/objective panels, and a readable hook banner, all fitting one 1280×800 screen with
nothing cropped. New named content: +3 cards (Sunlit Folio, Atlas Slam, Paper Crane),
+1 relic (Dawn Bookmark), +1 event (The Sunlit Conservatory). Friendlier balance
(95 HP, +8 HP after each victory, Archivist at 110 HP) and relic starting Block now
actually applies on turn 1. Verified by automated autoplay across 40 seeds: zero errors,
27 wins, average floor reached 9.8.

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
