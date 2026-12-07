# Courier Earth — technical report

A 2D real-time air-courier game that runs from a single HTML file, on a phone,
with no build step at runtime, no framework, no dependencies, no CDN, no fonts
and no images. This report explains how it is put together, the decisions behind
it, and what verification it has.

Live: <https://omar-m-h18.github.io/courier-earth-solo/>
Source: `courier-earth/` (development) · `courier-earth-solo/` (generated single
file, published)

---

## 1. Constraints, chosen up front

The constraints are the design.

| Constraint | Consequence |
|---|---|
| Zero runtime dependencies, no bundler | Native ES modules in development; one script tag in production |
| No runtime network | Map data vendored and embedded; no fonts, images or CDN |
| Must work offline from `file://` | Everything inlined into one `index.html` |
| 2D canvas, DOM for UI | Canvas draws the world; text is real DOM for crispness and a11y |
| Real-time | Fixed 60 Hz simulation, interpolated rendering |
| Playable on a phone | Touch-first control surface, not a shrunk desktop HUD |

The one place these pull against each other is measurement. A phone wants fewer
draw calls and fewer DOM writes; "no build step" forbids the usual escape hatch
of precomputing assets. The answer was to precompute geometry in memory at
startup and keep the per-frame path allocation-light.

---

## 2. Architecture

```
index.html            canvas + HUD mount + screens mount + touch bar
styles.css            layout, panels, responsive/coarse-pointer rules
src/main.js           the only state machine and the wiring
src/core/math.js      clamp, lerp, damp, wrapped deltas, angle helpers
src/core/loop.js      fixed-timestep loop with backlog clamping
src/core/input.js     action set, keyboard/gamepad/touch axes
src/game/config.js    tuning constants
src/game/plane.js     flight model (speed, altitude, fuel, turn)
src/game/contracts.js contract generation, risk, delivery scoring
src/game/state.js     save/load, money, upgrades, fuel tank
src/game/audio.js     procedural Web Audio engine and blips
src/world/projection.js  Web-Mercator-ish lon/lat → world pixels
src/world/topojson.js    TopoJSON → rings (arc reversal included)
src/world/geo.js         ring unwrap + recentre, Path2D preparation
src/world/camera.js      Z-zoom camera, world↔screen, wrapping
src/world/renderer.js    map, route, cities, aircraft
src/ui/hud.js            DOM instruments, contract card, minimap, toasts
src/ui/screens.js        title, briefing, pause, shop, results
src/ui/palette.js        colours + minimap bake
```

`main.js` owns a single string state machine:

```
boot → title → briefing → flight ⇄ paused ⇄ shop → success/failure → …
```

Every system is a plain module with an explicit interface, which is what makes
the single-file build possible: the build concatenates the same modules in
dependency order, strips `import`/`export`, and the result is the same code.

### The frame

```
requestAnimationFrame
  └─ accumulate elapsed (clamped to 250 ms)
     └─ while (acc >= 1/60 && steps < 5) update(1/60)
        └─ render(acc / fixedDt)
```

Update is always a whole 1/60 s step, so physics is identical at 60, 120 and
144 Hz. Rendering receives the leftover fraction for interpolation. If the tab
was asleep, the backlog is dropped rather than spiralled. A throwing
update/render is logged once and the loop keeps scheduling — a render bug can no
longer freeze the game permanently with no error surface.

---

## 3. The world

**Coordinates.** Longitude/latitude is projected to a world rectangle
(`WORLD_W × WORLD_H`, ~4096 × 2048 world units). Zoom is specified as `Z`, not
pixels, with `screenScale = 2^(Z − 1)` and `Z ∈ [−0.6, 5.0]`; flight defaults to
3.4. Everything that reasons about visibility does so in world units and lets the
camera convert.

**The dateline is the hard part.** Russia, Fiji and Antarctica have rings whose
longitudes straddle ±180°. Naively projecting them produces geometry that wraps
across the entire map and fills the ocean. Two halves are required, and both are
tested by eye and by data checks:

1. `geo.js` unwraps each ring (following the ring's own longitude deltas) and
   recentres it into `[0, WORLD_W)`.
2. `renderer.js` draws the prepared paths three times, at `−WORLD_W`, `0`, and
   `+WORLD_W`, and clips to the viewport. The camera also uses wrapped deltas, so
   a city at world x=4095 is "near" a camera at x=1 – 4 units away, not 4091.

Distance is never measured in pixels: `distanceKmTo` is a great-circle
calculation, because a flat map lies about long routes.

**Data.** Vendored Natural Earth 110m: 177 country outlines, 126 land rings, 243
cities, decoded from TopoJSON at startup into `Path2D` geometry once. The
TopoJSON decoder handles the details people forget: delta-encoded coordinates and
reversed shared arcs (`~index` → `arcs[index].slice().reverse()`). Without the
reversal, polygons self-intersect and fills invert.

---

## 4. Rendering

Canvas draws the world; the DOM draws the UI.

- **Prepared geometry, not per-frame paths.** `geo.js` builds `Path2D` objects
  once. Drawing a country is one `ctx.stroke(path)`, not a rebuild of a 10,000
  point polyline.
- **Levels of detail.** Coastlines, country borders and city labels switch on by
  zoom band, so the phone view is not drowning in detail that is invisible.
- **Three-copy seam draw** with viewport clipping, as above.
- **DPR-aware.** The backing store is `css × devicePixelRatio`; the context is
  transformed once per frame.
- **A baked minimap.** The world thumbnail is rendered once to an offscreen
  canvas; each frame only draws the viewport rectangle and hub dots on top.

Measured on the published artifact: ~1.3 ms per frame for the full render path
on the development machine, zero console errors, and a 294 KB file (of which
~194 KB is the embedded map data).

---

## 5. The game

**Flight model.** Throttle maps to a target speed and the aircraft damps toward
it; altitude follows climb input with a ceiling; turns are rate-limited and
heading-aware. Fuel burns with speed and engine tier, so the interesting
decisions are economic, not aerodynamic.

**Contracts.** A board of three offers chosen for reachability from the current
city, each with cargo weight, distance, payout and a deadline. Payout scales with
distance and risk; delivery requires being slow, low and within the landing
radius. Delivery, fuel-out and crash are the three exits from a flight.

**Landing hysteresis is deliberate.** `landedAt` clears only once the aircraft
exceeds 1.15× the landing envelope. Setting the takeoff threshold equal to the
landing threshold produces instant re-landing, an infinite loop of "delivered"
at the same airport. This was one of the first bugs found and it is documented so
it is not "simplified" back.

**Economy.** Four upgrade tracks (`tank`, `engine`, `speed`, `gear`), each with a
cost ladder; the hangar is reachable from the briefing and from the pause menu.
State lives in `localStorage` under `courier-earth:v1`.

---

## 6. Mobile: making it actually playable

The deployed build rendered on a phone and was not playable. Four independent
causes:

1. The canvas had no `touch-action`, so the browser kept the gesture.
2. HUD panels covered most of the screen and had `pointer-events: auto`.
3. There was **no brake**, so landing — the only way to earn — was impossible.
4. There was no indication that dragging did anything.

The fix was not a smaller desktop HUD; it was a touch surface:

- A `#touch` bar with throttle ▲/▼, a centred BRAKE, and steer ◀/▶. Buttons
  drive the same `input.down` action set as the keyboard, so gameplay logic has
  no touch-specific branch.
- Pointer capture per button, idempotent release on up/cancel/lost-capture, and
  a global release when the mode leaves flight or the window blurs. Without the
  latter, a drag captured during flight could keep feeding throttle after pause.
- The drag fallback stays, but throttle now accumulates from the drag start
  rather than jumping to an absolute value.
- Layout is per-media-query: portrait pins the contract under the top panels so
  the aircraft stays visible in the middle; landscape compacts the card and
  moves the heading; under 760 px the toasts are hidden because they covered the
  plane; under 360 px the clusters shrink so BRAKE does not touch the steering
  buttons.

Touch targets are 44 px minimum, verified at 390×844, 360×640, 320×568 and
844×390 with a real touch-emulating browser, not a stylesheet review.

---

## 7. The offline single-file build

`tools/build-standalone.mjs` produces `courier-earth-solo/index.html`:

1. Read `index.html`, `styles.css`, the vendored JSON and every module.
2. For each module: assert every relative import resolves to a file in the
   hard-coded `MODULES` list, strip `import`/`export`, and neutralize the dead
   `fetch` path in `geo.js`.
3. Inline CSS in `<style>`, data as `window.__GEO_DATA__`, and the concatenated
   modules as one classic `<script>` inside a strict IIFE.
4. Run 19 self-checks, then write the file.

The checks exist because each of them has caught, or would have caught, a real
failure:

- **Import closure.** A module imported but missing from `MODULES` used to be
  silently stripped. The artifact threw at runtime while every syntax check
  passed, because an undefined identifier is valid syntax.
- **Tag balance and escaping.** A literal `</script>` anywhere in the sources
  would terminate the inline script early, leaving a hung boot screen with all
  checks green. The build now rejects `</script>`, `</style>` and `<!--` in
  embedded text and asserts exactly two script tags.
- **Byte identity.** The embedded bundle must equal the concatenated source
  exactly, and every `$${` interpolation must survive.
- **Strict parse.** The emitted script is strict; the build now parses it in
  strict mode, so sloppy-only constructs cannot slip into the artifact.

### The `$` bug worth remembering

Payout toasts are built as `` `$${offer.payout.toLocaleString('en-US')}` ``. The
first version of the build wrote the bundle with `html.replace(tag, replacementString)`.
`String.replace` interprets `$$` in the *replacement* as an escaped `$`, so the
published artifact shipped `$845` as `845`. Source, tests and the dev build were
all correct; only the generated file was wrong. The fix is to pass a function as
the replacement, and the byte-identity check now makes the class of bug
impossible to ship silently.

---

## 8. Verification

**Unit tests** (Node's built-in runner, 10 tests): TopoJSON decoding, dataset
integrity, projection round-trips, contract reachability, flight acceleration and
fuel burn, the landing envelope, corrupt-save rejection, loop survival after a
render exception, and a build test that rebuilds in a temp directory and compares
SHA-256 with the published artifact (skipped when the artifact is absent, as on a
fresh clone).

**Browser verification** with ChromeDriver mobile emulation, against both the
development server and the published single file:

- 390×844, 360×640, 320×568, 844×390 and desktop.
- Accept → throttle → steer → brake → deliver, with zero console errors, on
  every viewport.
- Touch targets, panel collisions and centre-of-play visibility measured from
  layout rectangles, not eyeballed.
- Desktop regression: the touch bar stays hidden and keyboard flight still
  delivers.

**CI gate.** The Pages workflow installs Node 24, runs a `node --check` sweep and
`node --test` before uploading, so a broken source file cannot be published.

---

## 9. Review findings fixed after the mobile work

A staff-level review of the finished code produced 25 findings; the highest-value
ones are now fixed and covered:

| Severity | Finding | Fix |
|---|---|---|
| High | Touch drag axes survived pause/blur → uncommanded throttle | Axes reset and captures released on mode change and window blur |
| High | One render exception killed the game forever | Loop try/catch, logs once, keeps scheduling |
| High | Corrupt save crashed the first render | `loadGame` validates contract and numeric fields |
| High | Build could omit a module silently | Import-closure assertion against `MODULES` |
| High | `</script>` in source truncated the artifact | Escaping assertions + tag balance |
| High | Nothing proved the artifact matched source | Temp-build SHA-256 test |
| Medium | Title settings discarded on NEW FLIGHT/CONTINUE | Settings snapshotted and restored |
| Medium | Escape in a briefing-opened hangar entered empty flight | Returns to briefing |
| Medium | Contract card rebuilt its DOM every frame | Built once per contract, updated in place |
| Medium | Toast layer swallowed touches | Specificity fix |
| Medium | Per-frame vignette gradient allocation | Cached with the sea gradient |
| Medium | Screen-reader flood from `aria-live` on the HUD | Moved to the toast layer |

---

## 10. What is deliberately not done

Honest limits, so the next engineer does not have to rediscover them:

- Country borders are still stroked without viewport culling; at phone zoom the
  visible world is a small fraction of the 177 paths. The `bbox` needed to cull
  is already stored.
- The minimap viewport rectangle is not clamped at minimum zoom, so the three
  seam copies can overlap and double-darken a band.
- No FPS instrumentation ships; performance work was measured with
  `__courier.perfTest()` and layout rectangles.
- `window.__courier` is a deliberate debug surface, not a public API.
- `docs/contracts.md` is partly stale; the code is the source of truth and the
  three documents that matter are `knowledge.md`, `AGENTS.md`, and this report.

The game is small enough to read in an afternoon and covered enough to change
without fear. That was the point.

---

## 11. Warzone Courier systems (`courier-earth-solo`)

`courier-earth-solo/index.html` extends the single-file edition with **Classic**
(`courier-earth:v1`) vs **Warzone Courier** (`courier-earth:warzone:v1`) mode
isolation and JSON save export/import:

- **Geopolitics & Point-in-Polygon (`countryAt`, `generateWorldPolitics`)**:
  Uses the embedded 177-country Natural Earth rings (with `bbox` fast-reject and
  dateline wrapping) to assign each country `OPEN`, `HIGH_TAX`, or `WARZONE`
  status, `fuelPrice` (`$/u`), `landingTax`, and `customsStrictness`.
- **Threats & Countermeasures (`spawnWarzoneThreats`, `updateAirspaceAndThreats`)**:
  Spawns SAM radar sites (`280 km` range, reduced by 35% below `2,500 m` altitude)
  and patrolling interceptors inside `WARZONE` countries. Entering a SAM ring
  builds radar lock (rendered as a shrinking reticle around the aircraft) before
  launching a tracking missile; `F` / touch `FLARE` deploys countermeasures.
- **Minimap & HUD**: `HUD.drawMinimap` renders warzone/high-tax country tints,
  SAM sites, and pursuing interceptors; the HUD adds an airspace status pill,
  hull/flare readout, threat banner, and cargo legality on the contract card.
- **Fuel Economics & Customs (`showStopover`, `showCustoms`)**: Fuel persists
  across deliveries and upgrades (starting at 45% tank). Landing in Warzone
  Courier deducts landing tax, runs customs inspections on `CONTRABAND` or
  locally `RESTRICTED` cargo, and opens a stopover terminal comparing local fuel
  prices against the 3 nearest cities.
