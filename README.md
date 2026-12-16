# When the Mountain Calls — ASCII Roguelike

An original browser roguelike with animated pixel-art sprites (canvas-drawn in code, no assets) over an ASCII soul — toggle 🎮 Pixel / ASCII anytime — where every foe telegraphs
its next move and the decisions come from the gear you carry. One
adventurer (`@`) crosses a seeded mountain pass of **nine connected
regions** across **three acts** (The Ascent → The Old Shrine → The
Summit), one keyboard turn at a time. Each seed sets a single quest —
recover a relic, break a curse, or drive out a beast — with a true clue
pointing the way. Settle it, then walk back through a pass the storm has
changed. Death ends the run.

**Play:** open `index.html` in Chrome, or visit the GitHub Pages site.
No network, no build step, no libraries — one self-contained HTML file.
Add `?seed=N` to fix the pass.

## What's inside

- **Animated pixel world** — tweened movement, attack lunges, hit flash, damage numbers, death particles, pulsing telegraph tiles, animated streams, snow/leaves/storm ambience, lantern glow, miniboss banners, HP bars. Mobile touch D-pad + camera included.
- **Telegraphed tactics** — wolves lunge in a line, goats charge with
  knockback into hazards, crows steal from your pack, bandits guard their
  front, wraiths drift through rock. Red tiles show exactly where a blow
  will land; your answers are positional: step off the line, brace,
  shove a foe into the stream, throw stones, take pine cover, flare the
  lantern, ring the bell.
- **Gear is the decision** — seven pieces (lantern, rope, crampons, wind
  cloak, shrine bell, pick, trail axe), pack holds four. Each opens a
  shortcut or answers a danger; the long way always exists but costs
  food and blood.
- **Optional minibosses** — Bram the Elder Goat, Captain Rook, and
  Mother Vesper guard the acts (~3× normal HP, never required). Kill one
  and choose 1 of 3 rewards: weapon, survival, or relic upgrades that
  stack into a build.
- **Endless Storm** — after the story, press `X` for scaling waves
  (+25% foe HP per wave), a miniboss every 3rd wave, score = wave +
  kills, until death.
- **Resources bite** — hunger, finite lantern oil, stones as ammunition,
  and a storm-changed return trip.

Controls: WASD/arrows/numpad move & bump-attack · `.` brace · `F`+dir
shove · `T`+dir throw · `L` lantern · `R` bell · `H` herb · `E` eat ·
`G` pick up · Space wait · `?` help · `N` new seed · `X` endless.

All art is original ASCII glyphs drawn in code; no external assets.
Built with AI assistance for a make.fun game bounty. MIT licensed.
