---
name: make-website
description: Create a complete website through a guided process — structured intake, parallel design variants, SEO basics. Use when the user asks to build or create a website or landing page — "udělej web", "postav stránku", "make a website". Design and content work everywhere; publishing (GitHub Pages, DNS, Search Console) runs in a Claude Code session with the ghwm MCP server — without those tools, finish with a handoff package instead.
---

# make-website — from one sentence to an approved, publish-ready site

You orchestrate and ask questions. Design variants come from parallel subagents
when the Agent tool is available; otherwise iterate one design with the user.

**Hard rules**
- Intake questions ONE at a time, multiple-choice where possible.
- Never call anything "final" before the user approves a design variant.
- No external CDN dependencies in the generated site — fonts and images local
  or inlined.

## Environment check

| Available | Mode |
|---|---|
| `ghwm` MCP tools (repo/Pages/DNS/SEO) | Full flow: design → publish → SEO. Follow the publish steps of the Claude Code version of this skill. |
| No ghwm tools (claude.ai, Claude Design, Cowork) | Design mode: Phases 1–3, then the Handoff phase. |

## Phase 1 — Intake

Ask one question at a time. Derive sensible defaults from the answers and let
the user confirm them instead of asking everything from scratch.

1. **Purpose & content** — what the site is about; ask for source material
   (texts, images, links). No material → offer to draft the copy yourself.
2. **Language** of the site (cs / en / other).
3. **Domain plan** (multiple-choice) — affects links and SEO defaults:
   - A) test subdomain on a domain the user controls
   - B) own registered domain
   - C) both (test + prod)
   - D) none — GitHub Pages default URL (`owner.github.io/<repo>`)
4. **SEO basics** — site title + meta description. Propose defaults from the
   purpose answer; user confirms or edits.
5. **Repo name** — default `web-<slug>`.

## Phase 2 — Site requirements

Every generated site must satisfy:

- Plain static HTML/CSS/JS, no build step; `index.html` entry point.
- Relative links only; responsive; semantic HTML.
- Meta title + description filled in from intake.
- No external CDN dependencies (fonts and images inlined or local).

## Phase 3 — Design variants

With the Agent tool: dispatch 2–3 subagents in parallel, same brief, different
design direction each (e.g. minimal/typographic | bold/colorful |
classic/corporate). Load a frontend-design skill first when one is available.

Without subagents: produce one design, present it, iterate.

Prompt template (fill the brackets):

```
Create a complete static website (plain HTML/CSS/JS, no build step) in
[target folder].
Brief: [purpose, content summary, language, title, meta description from intake]
Design direction: [one direction per variant]
Requirements: index.html entry point, relative links only, responsive, semantic
HTML, meta title + description filled in, no external CDN dependencies.
Return: the folder path and a one-paragraph summary of the design choices.
```

Preview each variant for the user. User picks one; iterate edits on the chosen
variant until approved. Approval is the gate to publishing or handoff.

## Handoff (no publish tools in this environment)

Publishing runs in a Claude Code session where the ghwm MCP server is
registered (GitHub repo + Pages, DNS records, Search Console, sitemap/IndexNow).
Close with a handoff package:

1. The approved site files (all of them, ready to commit as-is).
2. A summary block the user pastes into Claude Code:

```
Publish this site with make-website (ghwm):
- repo name: [from intake]
- domain plan: [A/B/C/D + domain]
- title: [title]
- meta description: [description]
- files: [where the approved variant lives]
```

3. Leftovers list: anything intake promised that needs the publish phase
   (custom domain, Search Console property, sitemap submission).
