# Bruno / Cliff Change Notes

D.L. directed on 2026-12-12 that Bruno and Cliff start leaving change notes here.

## Rule for Bruno and Cliff

- **Bruno: do the same.** After every change you make, append a dated note to this file.
- Cliff will do the same.
- Pull/read the current version first so we do not overwrite each other.
- Append new notes at the bottom. Do not delete or rewrite each other's notes.
- Keep it short and factual.
- Never put keys, passwords, tokens, or other secrets here.

Each note should include:

- Date and time (America/Chicago)
- Who made the change: Bruno or Cliff
- Project / repo
- What changed
- Commit or PR, if any
- Files touched
- Tests or checks run
- Anything still open, blocked, or needing D.L.'s call

---

## 2026-12-12 19:41 CST - Cliff - XTRIX (ARKIVE2025/Xtris)

- Fixed the SEARCH/HACK overlap. Nearest eligible target now wins, so standing at a terminal gives HACK and standing at a search spot gives SEARCH.
- Prompt, touch button, and hold/progress use the same selected target.
- Commit: `5f60a9b` (note in Xtris: `606578e`); service worker `jack-in-v30`.
- Files: `js/game.js`, `sw.js`, `tests/overlap.test.js`, `BRUNO_GROQ_NOTES.md`.
- Tests: overlap 26/26, agent-camp 32/32, comic 16/16, freed 59/59, syntax clean.
- Still open: D.L. phone playtest for feel, lighting, hide, and comic.

## 2026-12-12 19:44 CST - Cliff - Bruno_Cliff

- Started this shared change-notes file at D.L.'s direction and added the rule above for Bruno and Cliff.
- Files: `CHANGE_NOTES.md`, `README.md`.
- No HUD code or layout changed.
