# Pheromone: Mechanics Design (clean-room, v0.1)

Working title: Pheromone. Original design written in our own words. Genre reference only;
no names, art, text or layouts are taken from any existing game.

## 1. Modes
- **Auto**: the whole simulation runs without input. Controls: pause, 1x/2x/4x/8x, step one tick,
  click any ant or tile to inspect it. Doubles as the test bench (deterministic seed).
- **Play**: the player possesses one ant of the Amber colony. Everything else keeps simulating.
  If the possessed ant dies, control passes to the next ant that hatches. No game over until the queen dies.
- One key (Tab) toggles Auto and Play at any time.

## 2. World
- Grid world, fixed tick (10 ticks/s at 1x). Deterministic PRNG from a seed shown in the UI.
- **Surface** layer (top-down, 64x48 tiles): soil, stone (blocking), grass (slow), food patches,
  nest entrances.
- **Nest** layer (side view, 64x32 tiles per colony): solid earth that can be dug, tunnels, chambers.
  Entrances link surface tile to nest tile.
- v1 has one surface map and two colonies: Amber (player) and Slate (rival AI).

## 3. Ant
Fields: colony, role, position, layer, health (0-100), carried item, scent reserve (0-100), state.
- Health drops by 1 every N ticks; eating from carried food or a nest store restores it.
- Roles: **Worker** (forage, dig, nurse), **Guard** (patrol, fight, stronger bite),
  **Founder** (winged, leaves to found a new nest; v2).
- States: Idle, Wander, FollowTrail, Carry, ReturnHome, Dig, Nurse, Fight, Flee, Follow (squad).

## 4. Scent trails
- Two scent kinds per colony: Food trail and Alarm trail. Stored per surface tile as a 0-255 value.
- An ant carrying food lays Food scent on its way home; evaporation lowers every tile by a fixed rate each tick.
- Wandering workers bias their step toward stronger Food scent of their own colony (weighted random).
- The player ant spends scent reserve to lay trails deliberately; reserve refills slowly in the nest.

## 5. Colony
- Queen sits in the deepest chamber and lays one egg every K ticks while the food store > 0.
- Life cycle: egg, larva (must be fed by a nurse), pupa, adult.
- **Role mix**: three sliders (Worker, Guard, Founder) that always sum to 100%; new adults roll their role from it.
- Food store: total food units in storage chambers. Queen starves after a grace period with no food.

## 6. Play-mode actions
- Move (arrow keys/WASD or click to walk), pick up / drop, eat, dig (in nest), bite (attack adjacent).
- Toggle scent laying.
- Rally: call 5, 10 or all nearby own ants to follow you; Release sends them back to normal work.

## 7. Threats
- **Rival colony**: same rules, AI-driven role mix. Ants of different colonies fight when adjacent:
  each tick both deal bite damage; guards deal double.
- **Hunter** (large roaming predator): wanders the surface, kills a lone ant in one hit; takes
  damage only when several ants are adjacent; when killed it becomes a large food patch.
- **Sand trap**: hidden tiles; an ant stepping in is lost unless 3+ allies are adjacent (v2).

## 8. Win/lose (v1)
- Lose: the Amber queen dies. Win: the Slate queen dies, or Amber holds 75% of food patches for 3 minutes.

## 9. UI
- Main view, minimap, layer switch (Surface/Nest), bars for health and scent of the possessed ant,
  colony panel (population by role, food store, eggs/larvae/pupae), role sliders, speed controls,
  build/sha label. F9 writes a JSON debug report (seed, tick, all colonies, all ants, scent stats).

## 10. Out of scope for v1
Multi-map campaign, yard/house macro map, founders and new nests, weather, sound, saving.
