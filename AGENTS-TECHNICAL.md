# AGENTS.md — Courier Earth Solo (agent-facing technical report)

This file is for agents working on the `courier-earth-solo` distribution repo. It explains what is here, how it is produced, and how to modify/republish it safely.

## 1. What this repo is

`courier-earth-solo` is the generated single-file distribution of Courier Earth. Its only runtime artifact is `index.html` — a self-contained HTML file containing:

- All game code (vanilla ES modules bundled into one classic inline `<script>`, strict mode)
- All CSS (inlined into one `<style>` block)
- All vendored map data (countries, land rings, cities) embedded as `window.__GEO_DATA__`

There is **no** `src/` tree, **no** build tooling, **no** dependencies, **no** fonts, images, or CDN here. The game runs entirely offline from `file://` or any static host. GitHub Pages deploys from `main` (`/` folder).

## 2. Source of truth

**Everything here is generated from `../courier-earth`.** Never hand-edit `index.html` in this repo; edits will be overwritten on the next build.

Allowed to edit directly in this repo: commit messages, release notes. Everything else comes from the source repo via `tools/build-standalone.mjs`.

## 3. Rebuild workflow (do this after any source change)

```bash
cd /home/omar/programming/courier-earth
node tools/build-standalone.mjs
cd ../courier-earth-solo
git add -A
git commit -m "Rebuild: <short description>"
git push origin main
```

The build writes:
- `index.html` (regenerated)
- `README.md` (regenerated)
- `knowledge.md` (copied from source)
- `TECHNICAL-REPORT.md` (copied from source `docs/`)

After the build, `git -C ../courier-earth-solo status --short` should show only those four files modified. If anything else changed, something hand-edited the distribution — revert it.

## 4. Build self-checks

`tools/build-standalone.mjs` runs 19 self-checks and fails on:

- Any relative `import` not listed in the hard-coded `MODULES` order
- `fetch(`, leftover `import`/`export`, or `type="module"` in the emitted bundle
- `</script>`, `</style>`, or `<!--` inside embedded JS/CSS (inline injection)
- Wrong counts of `<script>`/`</script>`/`<style>` tags in the output
- `$$` corruption from `String.replace` (template literals like `` `$${payout}` ``)
- Bundle not byte-identical to the concatenated source
- Bundle not parseable in strict mode

All checks print `PASS` on exit 0.

## 5. Verification checklist

Before pushing, run:

```bash
cd /home/omar/programming/courier-earth
for f in $(find src tools -type f \( -name '*.js' -o -name '*.mjs' \)); do node --check "$f"; done
node --test              # 10 tests
node tools/build-standalone.mjs   # 19 self-checks
git -C ../courier-earth-solo status --short   # expect only index.html, README.md, knowledge.md, TECHNICAL-REPORT.md
```

Optional browser smoke test (ChromeDriver mobile emulation against the local static server): boot → NEW FLIGHT → ACCEPT CONTRACT → throttle → steer → BRAKE → deliver; zero console errors on 390×844, 360×640, 320×568, 844×390, and desktop.

## 6. Git workflow

This repo tracks `main`. Push to `origin main` to update GitHub Pages (`Settings → Pages → Deploy from a branch → main / /`). Do not force-push unless you are regenerating the entire distribution from a known-good build.

## 7. Constraints summary

| Rule | Reason |
|------|--------|
| No hand-editing `index.html` | Build overwrites it |
| No `src/`, no build tools, no dependencies | Keeps the distribution trivial to audit and host |
| No runtime network | Offline-first, works from `file://` |
| All changes originate in `../courier-earth` | Single source of truth prevents drift |
| Rebuild + test before push | Published artifact must match source |

## 8. When to ask

- "Can I add a new top-level file here?" → Only if it is a generated output of the build. Otherwise edit `../courier-earth` and rebuild.
- "Can I change `index.html` directly?" → No. Edit `index.html`, `styles.css`, or `src/` in the source repo, then rebuild.
- "Why did CI fail?" → Check the 19 build self-checks and `node --test` output first.
