# Dawn Post: Coral Coast

[![make.fun bounty](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/dxiao0438-prog/flight-game-20261220/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/dxiao0438-prog/flight-game-20261220/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)

The islands wake up hungry for letters, and you fly the dawn mail run. Take off from
the beach airstrip in a little red-and-cream monoplane, thread eight golden post rings
over turquoise water, palm islands, a pastel village and a striped lighthouse, mind
the shifting sea breeze and your fuel gauge — then bring her home and land on the
strip. Centre a ring for bonus points; finish fast with fuel to spare for more. Each
completed round the breeze stiffens and the rings shrink.

A complete, original flight game in a single offline HTML file: hand-written
pseudo-3D chase camera, clipped-polygon terrain, depth-sorted scenery, a detailed
vector aircraft with spinning propeller and nav lights, a lit glass-cockpit HUD
(compass, speed and altitude gauges, attitude indicator, throttle and fuel), banked
turns, stall behaviour, gusts, synthesized engine and chime audio, and no network
requests of any kind.

## How to play

Open `game/index.html` in a desktop browser — no build step, no server needed
(a static server works too). Press **Enter** or click to start the run.

| Key | Action |
| --- | --- |
| W / S | Throttle up / down |
| ↑ / ↓ (or I / K) | Nose up / nose down |
| A / D (or ← / →) | Bank left / right — bank to turn |
| Mouse | Steer pitch and bank |
| Space | Brake (ground and air) |
| R | Restart the run |
| P | Pause |
| M | Mute / unmute |

Touch drag steers and adds throttle on mobile browsers.

## The loop

1. **Take off** north from the beach airstrip (full throttle, gentle nose-up past 60 kt).
2. **Deliver** through the eight golden post rings in order — the lit ring, its beacon
   column and the HUD arrow always show the next stop and its distance.
3. **Survive the systems**: fuel burns faster at full throttle, the sea breeze veers
   and gusts harder each round, and flying too slowly stalls the wing (nose drops,
   warning sounds — dive and add power to recover).
4. **Land home** on the strip, heading north, slow and level; roll out and stop to
   bank the time and fuel bonuses. Ditching, hillsides and hard arrivals end the run —
   press R and fly it again.

Scoring: 300 per ring plus up to 150 for threading the centre, plus end-of-round
time and remaining-fuel bonuses. Rounds repeat with stronger wind and smaller rings.

## Demo scenes

Deterministic scenes used for the screenshots, handy for a quick look:

- `game/index.html?demo=cover` — sunrise departure toward Harbour Gate
- `game/index.html?demo=rings` — banking over the lagoon toward Palm Sisters
- `game/index.html?demo=village` — low over the village rooftops
- `game/index.html?demo=landing` — final approach to the beach airstrip

## Handing in

`node main.ts` copies `game/` and `screenshots/` to `/output` (or
`$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` with the vendored make.fun library.

## License

MIT — see [LICENSE](LICENSE). All art, names and sounds are original and generated
in code; there are no external assets.
