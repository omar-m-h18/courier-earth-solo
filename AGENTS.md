# AGENTS.md — Courier Earth Solo

Generated distribution repo: `index.html` is the entire game (code, CSS, map data inlined). Never hand-edit it.

- Source of truth: `../courier-earth`.
- Play: double-click `index.html` (`file://`), or serve it statically. No server or network needed at runtime.
- Rebuild after any source change: `cd ../courier-earth && node tools/build-standalone.mjs` (this overwrites `index.html`, `README.md` and `knowledge.md` here). Edit `knowledge.md` in the source repo, not here.
- Do not add build tooling, dependencies, or a `src/` tree here; those belong in the source repo.
