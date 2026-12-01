# Handoff

## Date

2026-11-11. Project `/home/laudes/zoot/projects/devai-co-za`, branch `main` at `b11e2a2`. The working tree was clean before this rewrite. This file now has uncommitted edits to the committed `HANDOFF.md`.

## Goal

John asked: "Clean up the Proof Of Work section, remove Spend Silo & Magic Camera, you can keep the content, just remove from this section & remove links to 'live' sites as they are now down. Then add this completed project https://k53coach.co.za/ & the demo site https://bakery.yourdesign.co.za/." He also asked for the devai split queue to go into the handoff, and for all `[JOHN: ...]` placeholders to be removed ("I don't have time for this").

## Done

- `60cf287` chore(content): drop unfilled voice placeholders. Removed from `content/audiences/investors.md`, `content/services/quant-platforms.md`, `content/case-studies/signaltrace.md`, `content/case-studies/wecoza.md`, and `content/projects/sa-wills-database.md` (its "What I learned" section).
- `b220d46` feat(projects): add K53 Coach and bakery demo pages. New `content/projects/k53-coach.md` and `content/projects/bakery-ordering-system.md`, with heroes `k53-coach-hero.png` and `bakery-ordering-system-hero.png`, which are 1600x900 headless Chrome screenshots of the live sites. Facts come from `~/zoot/projects/k53coach/CLAUDE.md` plus its docs, and from `~/zoot/projects/cake-order-system/{CLAUDE.md,README.md,src/lib/catalogue}`. Both pages went through the humanizer and have zero em-dashes.
- `ac419ff` feat(home): refresh the proof of work cards. `site/src/pages/index.astro:42` now lists K53 Coach, the bakery demo, jobabroad and SignalTrace. The jobabroad and SignalTrace card text was synced to their case studies. `content/index.md` (the Obsidian copy) was updated to match. SpendSilo and Magic Camera are now `status: archived`, and their dead `**Live:**` links are removed (both URLs returned 404).
- `b11e2a2` docs(handoff): an earlier version of this file, pushed to the public repo at John's request.
- Linear (ops): created project `devai` (P-YOU-8). Added the row `devai` to `/home/laudes/zoot/projects/ops/AGENTS.md`. Backup at `AGENTS.md.bak-20261111`; to undo, restore it. John commits the ops repo himself.
- Memory: deleted `sa-wills-database-what-i-learned-todo.md` and rewrote `repositioning-content-effort.md`. The rule is now: no new placeholders, leave reflective sections out entirely.

## State

- Verified: `npm run build` from a clean `site/.astro` passes. Homepage and K53 page screenshots of a locally served `dist/client` render correctly, and k53coach.co.za and bakery.yourdesign.co.za both return 200.
- Not verified: the K53 figures (334 questions, 380 signs, about 700 coach passages, per-use AI cost) come from K53 project notes measured August to September 2026. They have not been checked against the live database.
- `content/projects/jobabroad-co-za.md` still describes CV upload and manual WhatsApp sales, which is out of date. It is due to 301 anyway (YOU-52).
- Every build prints `The collection "method" does not exist or is empty`. This was already happening before this session and is harmless: `method/` moved to yourdesign.

## Servers

None running. A temporary `python3 -m http.server 4399` on `site/dist/client` is down; port 4399 is free.

## Decisions

- John chose to remove all reflective placeholders rather than fill them. New pages leave "What I learned" out instead of stubbing it.
- John chose to add K53 Coach and the bakery demo to devai, even though the identity rule in `CLAUDE.md` says development work belongs on yourdesign. They are flagged for a yourdesign home in YOU-52.
- The K53 client is not named on the page. The bakery page tells the "owners emigrated, finished as a demo" story without naming the bakery or mentioning money, following `../yourdesigncoza-marketing/bakery/14-harvest-as-proof.md`.
- K53 marketing claims that run ahead of the build, and internal-only matters (hosting plan, single production database), were deliberately left off the public page.

## Gotchas

- `site/src/pages/index.astro` is the rendered homepage. `content/index.md` is only the Obsidian vault copy, and the two drift apart.
- Clear `site/.astro` before trusting a build after deleting pages; the content store caches removed entries.
- The repo is public. `docs/` is git-ignored as private notes, but `HANDOFF.md` is committed.
- Do not `pkill -f` a pattern that appears in your own command line; it kills the shell running it.

## Next steps

1. YOU-52 "Finish the devai split". Start with the duplicates editorial pass. Plan: `../yourdesigncoza-marketing/seo-content/03-devai-split.md`, section "Still queued".
2. YOU-53 "Remove stale devai worktrees". Confirm with John before deleting anything.

## Open questions

- Commit this rewritten `HANDOFF.md`?
  - a) Yes, commit and push it
  - b) No, leave it uncommitted

## Key references

- Split plan: `../yourdesigncoza-marketing/seo-content/03-devai-split.md`
- Bakery portfolio prompt for yourdesign: `../yourdesigncoza-marketing/bakery/15-add-bakery-to-portfolio-prompt.md`
- K53 source facts: `~/zoot/projects/k53coach/CLAUDE.md`, `docs/sign-accuracy-pipeline.md`, `docs/running-costs.md`
- Bakery source facts: `~/zoot/projects/cake-order-system/CLAUDE.md`
- Ops: `/home/laudes/zoot/projects/ops/AGENTS.md`, Linear project `devai` (P-YOU-8)
- Memory: `repositioning-content-effort.md` in this project's memory folder
