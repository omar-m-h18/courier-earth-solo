# Courier Earth — Project Instructions & Knowledge

A one-page brief for anyone (human or agent) building on Courier Earth. It states
what the project is, what must stay true, and how the pieces fit. Exact commands
and traps live in `AGENTS.md`; the authoritative visual spec is
`docs/design.md`. When this file and the code disagree, the code wins — then fix
this file.

## What we're building

A 2D, real-world delivery game that runs entirely in the browser: fly a small
cargo plane over real country geometry, carry cargo between real cities, and
manage fuel and range. Inspired by Sebastian Lague's *Geographical Adventures*.
Playable locally, on GitHub Pages, and as a single-file offline edition.

**Shipped today:** title/continue with **Classic** and **Warzone Courier** modes,
three-offer contract board, real-time flight, landing and delivery, fuel and
economy (payout + fuel bonus + time bonus), four upgrade tracks (plus `chaff`
flare pods in Warzone Courier), localStorage saves with JSON export/import, DOM
HUD, minimap (with warzone/threat overlays), procedural audio, pause/hangar,
touch input (including `FLARE`), and a single-file offline build.

## Non-negotiables

- Zero build step and zero dependencies: native ES modules, Canvas2D, DOM.
- No bundler, framework, npm runtime package, CDN, web font, image file, or
  icon library.
- No runtime network. Map data is vendored and loaded locally, or inlined for
  the offline edition.
- No server-side code. Everything must work on GitHub Pages; the offline
  edition must work from `file://`.
- Keep palette tokens in `src/ui/palette.js` and `styles.css` in sync.
- Keep the existing module boundaries: `core/`, `world/`, `game/`, `ui/`.

## Architecture

- `src/main.js` owns the only state machine and the loop:
  boot → title → briefing → flight ⇄ paused/shop → success/failure.
- Canvas draws map, route, cities and plane. HUD and menus are DOM, built by
  `src/ui/hud.js` and `src/ui/screens.js` into mounts in `index.html`.
- The world is a fixed 4096×2048 Web Mercator texture, clamped at
  ±85.05112878°. Camera zoom is `Z`, with `screenScale = 2^(Z - 1)`
  (flight default 3.4). Do not reintroduce pixels-per-pixel zoom.
- Dateline correctness needs two halves: ring unwrap/recentre in `geo.js`, and
  the three-copy draw in `renderer.js`. Distances are great-circle
  (`distanceKmTo`), never raw pixel distance.
- Simulation is a fixed 60 Hz step in world pixels per second. All tuning lives
  in `src/game/config.js`.

## Gameplay rules

- The board always offers three contracts; each must be reachable within 1.2×
  the current fuel range.
- Landing requires slow, low and close: 120 km/h, 600 m, 60 km radius (gear
  upgrades raise all three). Keep the takeoff/landing hysteresis in
  `checkLanding()`.
- Running out of fuel or failing an approach never hard-ends the run: retry for
  a fee, or return to the hub.
- Deliveries pay payout + fuel bonus + time bonus and increment the streak.
- Persist under `courier-earth:v1` (Classic) and `courier-earth:warzone:v1`
  (Warzone Courier), with JSON export/import; saves must survive refresh and
  degrade gracefully when storage is unavailable.
- Upgrades: `tank`, `engine`, `speed`, `gear` (plus `chaff` flare pods in Warzone Courier).
- **Warzone Courier rules:** starts at 45% fuel (`36` units) and persists fuel
  across deliveries and upgrades; `WARZONE` countries spawn SAM radar sites and
  interceptors (`F` / touch `FLARE` to decoy); `HIGH_TAX` countries charge
  overflight and landing tariffs; stopover terminals compare nearby city fuel
  prices (`$/u`); `CONTRABAND` / locally `RESTRICTED` cargo triggers customs
  inspections on landing.

## Data

Vendored Natural Earth geometry via world-atlas 110m: 177 countries, 126 land
rings, and 243 cities sorted by population. Attribution and hashes live in
`data/README.md`. Rebuild the city list only from a Natural Earth GeoJSON with
`node tools/build-cities.mjs <file>`.

## Quality bar

- The browser console must stay clean: no uncaught errors.
- Verify gameplay changes in a real browser: boot, accept → fly → deliver,
  pause, save/continue, mobile viewport.
- `node --test` must stay green; add a unit test for any new pure rule.
- Rebuild the offline artifact after source changes and re-run its self-checks.
- Respect reduced-motion and mute settings; keep UI text in accessible DOM.

## Deliberate deviations (do not regress)

DOM HUD instead of canvas instruments · city labels only, no country labels ·
no permanent game-over · forgiving 60 km landing radius.

## Touch input

The HUD stays DOM, but phones get a `#touch` control bar (throttle ▲/▼, BRAKE,
steer ◀/▶) shown only under `(pointer: coarse)` and only while `mode ===
'flight'`. It drives the same `input.down` action set as the keyboard, so
gameplay logic has no touch-specific branch. Drag-on-canvas remains as a
fallback: left half accumulates throttle relative to the drag start, right half
steers. Below 760 px wide, toasts and the hint line are suppressed because they
cover the aircraft; the control bar's own THROTTLE/STEER labels are the only
on-screen guidance.

## Offline edition and deploy

`tools/build-standalone.mjs` inlines CSS and data and concatenates modules in a
hard-coded order, writing `../courier-earth-solo/`. That folder is a generated
distribution repo: never hand-edit its `index.html`. For the served build,
pushing `main` deploys `index.html`, `styles.css`, `src/` and `data/` through
`.github/workflows/deploy.yml`.

## Sources of truth

1. Code and tests.
2. `docs/design.md` for visuals.
3. `docs/contracts.md` for interfaces — partly stale; code wins.
4. `AGENTS.md` for commands, architecture traps and workflow rules.
5. `docs/technical-report.md` for how the systems fit together; the build
   publishes it as `TECHNICAL-REPORT.md` in the distribution repo.
