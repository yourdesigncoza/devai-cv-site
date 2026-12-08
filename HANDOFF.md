# Handoff

## Date

2026-12-08. Project `/home/laudes/zoot/projects/devai-co-za`, branch `main`. The Playbooks removal is pushed as `f64f421`; this file was committed after it.

This repo is **public** and `HANDOFF.md` is tracked, so keep client identifiers and secrets out of it.

## Goal

John: "Continue work on devai", starting with the check that the first scheduled SpendSilo demo reset ran, with YOU-197 also open (kick off and run). At EOD, for the four leftover items: "a-d Do Now".

## Done

- **SpendSilo reset check:** the scheduled reset logged `[demo-reset] ok` on each night from 3 to 7 Dec. The first run removed the test upload.
- **Reset speed:** spendsilo `f01c55a` (`"regions": ["dub1"]` in `vercel.json`, committed, pushed, deployed) moved the functions next to the database. A reset run by hand on the live demo took 15.2 s, down from 39 to 49 s, against `maxDuration = 60`.
- **YOU-197:** checked, commented, due date moved to 2026-12-17.
- **Split plan:** `../yourdesigncoza-marketing/seo-content/03-devai-split.md` now records SpendSilo as done. Edited from this session because the marketing session had closed. Uncommitted there. Undo: `git -C ../yourdesigncoza-marketing restore seo-content/03-devai-split.md`.
- **Playbooks links removed** from the homepage, the side nav, the 404 page and the Obsidian homepage copy (`f64f421`, committed and pushed). `/playbooks` itself still exists, so old links work.
- **Old SpendSilo OpenAI key:** nothing to do. The OpenAI dashboard already shows it as revoked (last used 16 July 2026).

## State

- **Verified:** `npm run build` in `site/` exits 0 with the Playbooks change, and no built page links to `/playbooks`.
- **Verified live:** after the `dub1` deploy, demo sign-in, dashboard and invoices work. 62 invoices, 64 uploads.
- **Verified live:** devai.co.za has no `/playbooks` link on the homepage, 404 page, `/decisions` or `/playbooks`. `/playbooks` returns 200.
- **Not checked:** the Supabase dashboard (the database was confirmed active through its API).
- **Stale line in the split plan:** its "Still open" section still lists the three service pages, though YOU-183 "Build the three yourdesign service pages" is Done.
- **SpendSilo lint (carried over):** `npm run lint` failed on 5 errors that predate the demo work (InvoiceModal, `Sidebar.tsx:145`, UploadNotifications, SitesManager, `seal.mjs`). Not re-run today.
- **K53 de-restriction signs (carried over):** K53's 2026-08-03 audit said its seven `-600` signs drew an EU slash and withdrew them. On 2026-12-03 all seven were served, and `R101-600.svg` renders the correct SA red cross. The K53 project hasn't been told.

## Servers

Nothing of ours was running at EOD, so nothing needed stopping: the local SpendSilo Supabase stack and the SpendSilo dev server were already down.

- To start them again: `cd ~/zoot/projects/spendsilo && supabase start`, then `npm run dev`.
- Port 3000 is held by the `gitea` system service, which is not part of this work and was left alone.

## Decisions

- **Reset run by hand:** done on John's "Do Now", to measure the time today instead of waiting for the 23:00 UTC cron.
- **Playbooks:** only the links went. The index page stays because it points old visitors to the new homes.
- **Linear:** no new issues. John chose to do the four items now.

## Gotchas

- **Which region a Vercel function runs in:** read the `x-vercel-id` response header (`edge::function::id`).
- **Reset history:** in `../spendsilo`, `vercel logs --environment production --since 7d --query demo-reset`, written to a file and read with `tail`.
- **Vercel CLI:** never pipe `vercel` into `head`. A `NEXT_PUBLIC_` variable whose value looks like a credential needs `vercel env add NAME --environment production --type config --yes`; secrets use `--type secret`.
- **New Supabase projects grant the API roles nothing on new public tables.** Projects built from older migrations need explicit grants, as SpendSilo's `0013` does.
- **yourdesign.co.za DNS is at Xneelo konsoleH**, not Vercel. A CNAME needs John by hand.
- **SpendSilo's demo email** must stay an address nobody receives mail at.
- **devai:**
  - `site/node_modules` uses a borrowed `sharp` (see Open questions).
  - `site/src/pages/index.astro` is the rendered homepage; `content/index.md` is only the Obsidian copy.
  - Clear `site/.astro` before trusting a build after removing pages.
  - Deploy yourdesign before devai.
- A Bash `cd` into a subfolder moves the session's working directory.
- Never `pkill -f` a pattern that appears in your own command line.

## Next steps

1. YOU-197 "Weekly SpendSilo Supabase check" (due 2026-12-17).
2. Commit the split plan edit in `../yourdesigncoza-marketing`, and drop its stale service pages line (YOU-183).
3. Optional: the yourdesign harness note says the planning skill is "around 853 lines"; it was 845 on 2026-12-03.

## Open questions

- K53 de-restriction discrepancy (see State):
  - a) Raise it in the K53 project so its records match the live signs
  - b) Leave it
- Local devai installs:
  - a) Add `sharp` (and `esbuild`) to `allowScripts` in `site/package.json`, so `npm ci` works on this machine
  - b) Leave it; the borrowed `sharp` lasts until the next `npm ci`

## Key references

- Live demo: https://spendsilo.yourdesign.co.za. Case study: https://yourdesign.co.za/work/spendsilo/
- SpendSilo repo: `~/zoot/projects/spendsilo`. `demo/README.md` covers the nightly reset and monthly re-date. Secrets: `.env.demo-production.local` (gitignored).
- Supabase pausing rules: https://supabase.com/docs/guides/platform/free-project-pausing
- Redirects: `site/astro.config.mjs`. Split plan: `../yourdesigncoza-marketing/seo-content/03-devai-split.md`.
- Linear (ops, project `devai`): YOU-197 is the only open issue.
- Memory: `repositioning-content-effort.md`, `decisions-in-artifact.md`, `cross-session-repo-handoff.md`.
