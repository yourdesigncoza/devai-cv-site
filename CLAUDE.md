# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Personal knowledge wiki for **John Montgomery**, founder of **EdenFintech** ([edenfintech.com](https://edenfintech.com)). The site at `devai.co.za` (title: **DevAi**) is being narrowed to EdenFintech and the quant work; see the Identity rule below, which changed on 2026-09-20. Built on Astro 6 with MDX and Tailwind, deployed to Vercel via `@astrojs/vercel`. (`cv.yourdesign.co.za` is deprecated and no longer resolves: it has no DNS record as of 2026-09-20.)

## Identity rule

**Changed 2026-09-20. The previous version of this rule said the opposite and is no longer
true.** It read: "YourDesign is the legacy brand from 20+ years of WordPress freelance work;
reference it only when describing past engagements, never as current positioning."

**John Montgomery** is the person, and he has two current identities, not one current and
one legacy.

- **YourDesign** (yourdesign.co.za) is the **current commercial positioning**: custom
  business systems, API and systems integration, and custom web applications, sold direct to
  South African businesses. It is the inbound acquisition asset and it is where the client
  work is marketed. It is not legacy and it is not WordPress-only.
- **EdenFintech** (edenfintech.com) is the quant business, and **DevAi** (devai.co.za) is its
  working surface. Both stay.

**devai.co.za is being narrowed to the quant and EdenFintech material.** Of 67 content pages,
about 57 move to yourdesign.co.za and roughly 10 stay. The development, client, method,
decisions and playbook material is going; the trading, scanner, backtesting, investor and
quant-engineering material is staying. The full page-by-page mapping, the duplicates that
301 rather than move, and the reasoning are in
`../yourdesigncoza-marketing/seo-content/03-devai-split.md`.

**Do not write new development, client-work or general-method content into this repo.** It
belongs on yourdesign.co.za now. Quant and EdenFintech material still belongs here.

Why it changed: two weeks of outbound produced no traction, an old client's return bought
about two months of runway, and the work moved to inbound content and SEO on
yourdesign.co.za. `../yourdesigncoza-marketing/AGENCY-GOAL.md` records the decision and
`seo-content/01-audit.md` records the evidence.

Brand spelling (canonical): domain form `edenfintech.com`, prose form `EdenFintech` (capital E only; not "EdenFinTech" or "Eden Fintech").

The directory name `ydcoza`, the shell user `laudes`, and the email alias are NOT the public identity. Do not conflate.

## Voice discipline (hard rules)

- **Em-dashes: zero, anywhere, anytime.** Hard ban (clarified 2026-04-27). Applies to wiki content, LinkedIn drafts, this file, commit messages, frontmatter, code comments, all of it. Replace with period (sentence break), comma (continuation), colon (elaboration), or parentheses (aside). If none fit, restructure. The em-dash is the strongest single "this was AI-drafted" tell on the public web.
- Wiki voice rules: `~/.claude/projects/-home-laudes-zoot-projects-ydcoza-cv/memory/feedback_voice.md`. LinkedIn-specific voice rules: `feedback_voice_linkedin.md`. Read both before drafting copy.
- Claude does not write reflective content in John's voice. The "What I learned" section of project pages, the position/reflective sections of decision pages, and any first-person stance content must be drafted by John or with explicit prompts where he supplies the substance. Leave flagged TODO placeholders rather than invent.

## Two-stage architecture

- `raw/`: source material (defuddled web captures, per-project evidence dives, PDF extracts). Re-runnable. Do not edit by hand except to capture manual notes.
- `content/`: the hand-written wiki vault (Obsidian-edited, rendered by Astro through a symlink at `site/src/content`). Derived from `raw/` but written by hand. **Hard rule: never auto-stitch `content/` pages from `raw/`. Voice must stay authentic.**

## Content folders

- `content/index.md`: homepage
- `content/skills/`: quant-engineering only since 2026-12-01 (the other five moved to yourdesign or folded into it)
- `content/projects/`: one page per project
- `content/decisions/`: cross-cutting architecture stories and positions held
- `content/playbooks/`: repeatable workflows (adversarial AI review, file-driven planning, etc.)
- `content/influences/`: medium-neutral influences (video/audio/written)
- `content/notes/`, `content/open-questions/`: evolving capture
- `content/about/`: bio, contact, trading background, how this site works
- `docs/plans/`: design docs and implementation plans
- `docs/marketing/`: cold outreach batches, demo/wiki assets, research-prompt drafts (e.g. `cold-batch-01-commercial-solar.md`). See also `docs/marketing.md`.
- `docs/linkedin*`: LinkedIn engagement workflow (see below)
- `scripts/outreach-drafts/`: the reference implementation of the global outreach-drafts template (`create-drafts.sh`, `submit-form.sh`, per-recipient `bodies/*.txt`). Used to bulk-create Gmail drafts via `gog`. Drafts only, never sends (see global email rules).

## Commands

All site commands run from `site/`.

```bash
cd site
npm install
npm run dev        # local Astro dev server with HMR
npm run build      # production build into site/dist/ and .vercel/output/
npm run preview    # serve the production build locally
```

Node 22+. Vercel project **Root Directory** is set to `site`; framework preset auto-detects as Astro and the `@astrojs/vercel` adapter handles output.

## Astro configuration

- `site/astro.config.mjs`: Astro config. MDX integration, Tailwind via Vite plugin, Shiki `github-light` theme for code, custom remark plugins for wikilinks and external links, `@astrojs/vercel` adapter. Also wires `@astrojs/sitemap` with a custom `serialize` that sets per-URL `lastmod` from a `buildLastmodMap()` helper (reads each page's frontmatter `date`, falls back to file mtime, and rolls the newest child date up to its section index).
- `site/src/content.config.ts`: content collections (skills, projects, decisions, playbooks, influences, notes, open-questions, about). Each collection uses `glob('**/*.md', './src/content/<folder>')` with a shared `wikiSchema` (`title` required; `description`, `tags`, `draft`, `status`, `date` optional).
- `site/src/lib/remark-wikilinks.mjs`, `site/src/lib/remark-external-links.mjs`: markdown transforms.
- `site/src/layouts/` (`BaseLayout.astro`, `ContentPage.astro`), `site/src/components/` (`ContactPills.astro`), `site/src/styles/`: Astro/Tailwind UI.

## Site rendering layer

`site/src/pages/` mixes static routes, collection indexes, and generated endpoints:

- `[collection]/[...slug].astro`: dynamic renderer for every collection entry; `getStaticPaths` enumerates all eight collections and renders through `ContentPage.astro`.
- `{skills,projects,decisions,about}/index.astro` + root `index.astro`, `404.astro`: hand-built section landing pages.
- `og.png.ts`: per-page Open Graph image generation via `@vercel/og` (`prerender = false`, runs on Vercel; loads Inter fonts from jsDelivr).
- `rss.xml.ts`: feed via `@astrojs/rss`. `graph.json.ts`: emits the wiki link graph (parses `[[wikilinks]]` across all collections) consumed by the D3 force-graph in the UI (`d3-force`/`d3-drag`/`d3-zoom`/`d3-selection`).
- `@vercel/speed-insights` is enabled for RUM.

`site/src/content` is a symlink to `../../content`. The root `content/` directory remains the canonical edit surface (Obsidian vault), and Astro reads through the symlink. Do not break the symlink by replacing it with a copy.

## Project page convention

Substantive pages in `content/projects/` follow a four-question frame:

1. `## What it is`: plain English, what the thing does and doesn't do.
2. `## Why this approach`: trade-offs, alternatives. Link to relevant `content/decisions/` pages inline.
3. `## What will break`: fragile points, known issues, blast radius.
4. `## What I learned`: genuine reflection. **Must be in John's voice.** Never draft this section without his input. Leave a flagged placeholder.

Followed by `## Proof points` (bullets) and `## What this proves` (skill links).

Rules:
- Short entries (under ~30 lines, e.g. `yourdesign-co-za.md`) stay as narrative. Don't force the frame on thin pages.
- Apply voice rules on any rewrite: cut "far", "really", "surprisingly", "very", "huge", "simply", "The takeaway:", "Used correctly" and similar intensifiers/aphorisms.
- See `content/projects/wecoza-development.md` for the canonical shape and `docs/takeaways-proof-of-work.md` for rationale.

## Decision page convention

Pages in `content/decisions/` are first-person positions on architectural or methodological choices, with a factual frame and a stance. They typically cover:

- The position (one-paragraph stance, first-person)
- What changed (factual)
- Why this approach (trade-offs and the reasoning)
- What will break (known fragility)
- Where this shows up (links to related projects/skills/playbooks)

Reflective sections (the position, the why, ToS-style judgment calls) need John's voice. Factual sections (what changed, where it shows up, resilience guards, maintenance notes) can be drafted by Claude. See `content/decisions/llms-behind-typed-adapters.md` and `content/decisions/linkedin-engagement-tooling.md` for canonical shape.

## LinkedIn engagement workflow

Topical engagement on LinkedIn runs through the `ydcoza-linkedin-engagement` skill (Modes A1 / A2 / B / C). Mode A1 uses Brave Search; Mode A2 uses [Interceptor](https://github.com/Hacker-Valley-Media/Interceptor), an Apache-2.0 browser-control CLI driving John's live Brave session. Backend is selected via `docs/linkedin-topics.md` frontmatter `backend: phase1|phase2`.

All Mode A2 calls go through the rate-limited audit-logged wrapper at `~/.claude/skills/ydcoza-linkedin-engagement/scripts/interceptor-guarded.sh`. Never invoke the `interceptor` binary directly. Wrapper enforces 6 calls / 60s and 30 calls / 600s rate caps. It detects HTTP 999, `/uas/login`, `/checkpoint/challenge`, "security check", and "sign in to view" as block signals. On any block signal: STOP, surface to John, do not retry.

Key files:
- `docs/linkedin.md`: engagement workflow, post log, "Comments left" log
- `docs/linkedin-topics.md`: topics config + backend selector
- `docs/linkedin-topic-tests.md`: A/B ledger for search-term experiments
- `docs/linkedin-interceptor-audit.log`: per-call audit trail (tab-separated)
- `content/decisions/linkedin-engagement-tooling.md`: full decision context, ToS judgment, Linux daemon source patch

The skill is **draft only**. Posting is manual. Never use action verbs ("Post?", "Send?", "Ship?") at the handoff. Wait for explicit "logged" / "I posted variant N" before running Mode C.

## Git workflow

Git operations are user-triggered only. Never run git commands unless explicitly asked. No AI attribution in commit messages or anywhere in the repo.

`docs/` and `scripts/outreach-drafts/` are private working notes: git-ignored, untracked since 2026-11-06, and held only on this machine. Never `git add -f` them.
