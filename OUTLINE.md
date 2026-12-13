# Source outline — EMBERFALL

Single-file game: `game/index.html` (~31 KB, no dependencies, no network).

- **Data tables**: `CARDS` (18 cards: cost, type, art glyph, text,
  effect function, self/AoE/exhaust flags, upgraded values), `RELICS`
  (6), `FOES` (6), `ELITES` (2), `BOSS`. Card text and effects share
  one source of truth, so numbers never drift.
- **Run state `R`**: HP/max HP, gold, deck (card instances with upgrade
  flags), relics, floor, map position, kills. Persists across rooms.
- **Map**: `genMap()` builds 8 rows × 3 rooms (battle/elite/rest/shop/
  chest, seeded RNG) plus a boss row; `showMap()` draws SVG paths and
  glowing reachable nodes; `enterNode()` dispatches room types.
- **Combat state `C`**: enemies (HP, Block, Strength, Poison,
  Vulnerable, Weak, intent cycle), draw/hand/discard/exhaust piles,
  energy, player Block/Strength, turn counter, busy lock against
  double End Turn. `intentOf()` previews exact incoming damage;
  `dmg()` applies Strength, Vulnerable ×1.5 and Block absorption;
  `enemyPhase()` ticks poison then executes intents.
- **Rooms**: `rewardScreen()` (gold, elite relic, pick 1 of 3 cards),
  `restRoom()` (heal 30% or upgrade), `shopRoom()` (cards/relic/heal),
  `chestRoom()` (gold + relic), `endScreen()` (win/lose + run stats).
- **Rendering**: DOM screens (title/map/combat/panel), CSS gradients
  and emoji art, floating damage numbers, hit shake, deck viewer modal.
- **Determinism**: seeded RNG (`?seed=N`); `?shot=` stages real game
  states for screenshots.
- **Hand-in**: `main.ts` (kit starter structure) copies `game/` and
  `screenshots/` to the output dir and writes `dossier.json` via
  `vendor/makefun-game.ts`, unchanged.
