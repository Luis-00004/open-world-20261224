# Gravity Isles

[![make.fun](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/c/best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/Luis-00004/open-world-20261224/rank.svg)](https://make.fun/c/best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/Luis-00004/open-world-20261224/reward.svg)](https://make.fun/c/best-open-world-game-20261224-0000)

Entry for the make.fun bounty: https://make.fun/c/best-open-world-game-20261224-0000

An open-world sky archipelago in one static HTML file. Six named floating
islands — Mossmarket, Emberfall, Tidegarden, Clockspire, Windmill Reach and
the Starfall Observatory — hang over an endless sky, and gravity itself is
the road-building tool: rotate each island zone's gravity through the four
cardinal directions and plank bridges rise, floating blocks slide, banners
and treetops lean, and routes that did not exist a moment ago open between
the isles. No keys, no doors — new areas open by turning the sky sideways.
Or ignore the bridges entirely, board the sky-skiff, and sail the open air.

## How to play

You are the red-scarfed courier of the Isles. A five-leg quest chain links
the islanders: deliver the forge bell to Bram in Emberfall, carry tide-glass
to Sela in Tidegarden, bring the winding key to Otto in Clockspire, take
mill canvas to June in Windmill Reach, and finally report to Professor Vale
at the Starfall Observatory with at least 8 of the 12 gravity shards
charted. The gold dashed route and the sky-map always point at your next
quest. Storm sprites drift toward you and zap hearts away; lose all three
and the storm blows you home to Mossmarket (progress kept).

## Controls

- **WASD / arrow keys** — walk (or sail, aboard the skiff)
- **Q / E** — rotate the current island zone's gravity 90°
- **1–4** — set gravity directly (North / East / South / West)
- **F** — board or step off the sky-skiff (anchored at Mossmarket's gold dock)
- **Mouse click** — drop a marker; click an islander to talk
- **Mouse wheel / + / −** — zoom
- **P** — pause · **R** — restart

## Features

- Six hand-drawn island biomes with landmarks: market stalls and bunting, a
  smoking sky-forge, upward-falling tide pools, a working clock tower, a
  turning windmill over wheat, and a telescope observatory.
- Per-zone four-direction gravity: big colored arrows on every island, a HUD
  compass, bridges that rise only under the right pull, sliding gravity
  blocks, leaning trees and a scarf that streams against the pull.
- A sail-able sky-skiff with balloon floats for crossing open sky.
- Five-quest delivery chain with named NPCs and dialog bubbles, a gold route
  line, quest tracker panel and a live minimap with island labels.
- 12 collectible gravity shards, 5 hunting storm sprites, hearts, timer and
  score, plus a win screen with time bonus.
- Living world: drifting clouds, distant isles, birds, waterfalls off island
  rims, sky color that changes per zone, procedural WebAudio sound effects.
- Pure canvas 2D in a single `game/index.html` — no libraries, no network
  requests, fully offline. `?shot=1..4` stages deterministic scenes used for
  the entry screenshots (real renders of the game code).

Run the entry with `node main.ts` (Node 22); outside the grader set
`MAKEFUN_OUTPUT_DIR` to a folder to receive `game/`, `screenshots/` and
`dossier.json`.
