---
name: website-analysis
description: Analyze a website's artistic and philosophical decisions — typography, color, layout, imagery, motion, voice, values, audience, and what the site refuses to do. Use when the user asks to analyze, critique, deconstruct, teardown, or describe a brand/website beyond surface-level UX. Produces a structured markdown report.
---

# Website Analysis

A read-only skill for deconstructing a website along two axes: **artistic** (how it looks, moves, feels) and **philosophical** (what it believes, who it speaks to, what it refuses).

Output is always a single markdown file. No code is run on the target site. No screenshots are required, but visual evidence helps.

---

## When to use

Trigger this skill when the user asks to:

- "Analyze this website / brand / store"
- "Do a teardown / deconstruction of [URL]"
- "Describe the artistic / aesthetic / philosophical choices on this site"
- "What is this brand actually doing?"

Do **not** use this skill for:

- Pure UX audits, accessibility audits, performance audits (those are conformance checks against a standard — different job)
- SEO / marketing funnel analysis
- Security analysis

---

## Reference example

A completed full-length analysis lives at [`examples/lttt-life.md`](examples/lttt-life.md). Read it before writing your own to calibrate length, depth, evidence style, and the frontmatter shape.

---

## Workflow

### 1. Gather text

Fetch a deliberate cross-section of the site, not just the URL the user gave you. Aim for 7–10 URLs so you can triangulate. Run as one parallel batch where possible:

| URL | Why |
|---|---|
| Home / root URL | The thesis statement of the brand |
| About / story / mission (try `/pages/about`, `/about`, `/story`, footer link) | Stated philosophy |
| The URL the user gave (if not home) | What they actually want analyzed |
| A collection / catalog page | Product naming, density, scale |
| One sample product / detail page | Voice at close range — copy texture |
| Footer / policies / contact + `/policies/refund-policy` | Legal voice vs. marketing voice |
| Press / journal / blog (if present) | How the brand narrates itself |
| `/cart` | Often the most honest page on a Shopify site |
| `/404` or a deliberate broken slug like `/zzz` | Voice slips in error pages — capture it |
| `/robots.txt` and `/sitemap.xml` | What the site thinks of itself |

If a page 404s, **note it and keep it in the report** — silence is data. The lttt.life analysis treats three intentional 404s as evidence; do the same.

### 1b. See the site (visual ladder)

This skill is partly about artistic decisions. **You cannot make artistic claims you have not visually confirmed.** Walk this ladder until you have a real visual:

1. **Try `web_fetch` on the page.** If the body returns substantive content, good.
2. **If the page is JS-rendered and `web_fetch` returns only chrome or a header,** retry through Jina Reader: `web_fetch` on `https://r.jina.ai/<full-url>`. Jina renders JS server-side and returns clean markdown.
3. **Pull the brand's own self-portrait** — the OG meta tags. Use bash:
   ```bash
   curl -sL "<url>" | grep -iE 'og:(image|title|description|site_name)|twitter:(image|card|title)' | head -20
   ```
   The `og:image` is what the brand thinks the site looks like to outsiders. Fetch that image URL too.
4. **Pull one Wayback Machine snapshot** from ≥12 months earlier: `https://web.archive.org/web/<YYYY>/<url>`. Founder intent reads more nakedly in v1. Note what's gone and what survived.
5. **If you still have no visual** and you are about to make claims about typography, color, layout, imagery, or motion, **use `ask_user_question` to request a screenshot.** Ask once, with one specific URL named, e.g.:
   > "To analyze the visual design honestly, could you share one screenshot of `<url>` on desktop? A full-page screenshot is ideal but a viewport-sized one is fine."
6. **If the user declines or can't,** continue — but every artistic claim made without visual confirmation must be tagged inline `[unobserved]` or `[inferred from copy only]`. Do not bluff.

When you do receive a screenshot, attach it via the user message and reference it in the report as `_Visual confirmation: user-supplied screenshot of <url>._`

### 2. Inspect

Walk the two checklists. Don't write the report yet — take notes.

- **Artistic dimensions:** [`references/artistic-dimensions.md`](references/artistic-dimensions.md)
- **Philosophical dimensions:** [`references/philosophical-dimensions.md`](references/philosophical-dimensions.md)

For each dimension, capture:

1. **Evidence** — a quote, a product name, a page that proves the point
2. **Decision** — what choice the site is making
3. **Alternative** — what they could have done instead (this is where the analysis earns its keep)

A description that doesn't name the rejected alternative is just description, not analysis.

**When naming the rejected alternative, point at a specific entry in [`references/common-defaults.md`](references/common-defaults.md).** Don't improvise ("a hero video"). Name the platform default and which item the site walked away from ("the Shopify default announcement bar + mega-menu").

### 3. Synthesize

Look for **tensions** — places where the artistic and philosophical sides disagree, or where stated values contradict revealed behavior. Tensions are the most interesting paragraph of any teardown.

Look for **negative space** — what the site deliberately doesn't do. (No newsletter popup? No 5-star reviews? No Instagram embed? No price filter? Each absence is a decision.)

Look for **the one move** — pick the single design or copy decision that, if removed, would unmake the brand. Name it.

### 4. Write

Use the template at [`references/output-template.md`](references/output-template.md). The template is **mandatory**, including the YAML frontmatter — the frontmatter is what lets a vault index and cross-query many analyses.

Save to a file named `<brand-or-domain>-analysis.md` in the current working directory unless the user specifies otherwise. If the cwd is an Obsidian vault (look for `.obsidian/`), prefer placing it under a `Δ/ART/` folder if that exists, matching the vault's convention.

Look at [`examples/lttt-life.md`](examples/lttt-life.md) for a completed example at the expected depth (~3,000 words, ~16KB).

### 5. Hand back

In the chat reply: give a 3–5 sentence summary, then point at the file. Do not paste the full report into chat — the file is the deliverable.

---

## Rules

- **Read-only.** Never POST to the site, never sign up for newsletters, never add to cart.
- **Quote, don't paraphrase**, for any sentence you analyze. The site's exact words are evidence.
- **Name the alternative.** Every artistic or philosophical decision implies a rejected one. If you can't name what they could have done instead, you don't yet understand what they did. Cite an entry in [`references/common-defaults.md`](references/common-defaults.md) rather than improvising.
- **No "vibes" without grounding.** Every claim about feeling, mood, or posture must point to a concrete artifact: a typeface, a product name, a sentence, a colorway, a missing element.
- **No artistic claim without visual evidence.** If you couldn't see it, tag it `[unobserved]` or ask the user for a screenshot. Never bluff a design call.
- **Take the site seriously on its own terms first**, then critique. Don't compare a community ping-pong club's site to Saint Laurent's. Compare it to what it's trying to be.
- **One file out.** Markdown only, with YAML frontmatter at the top.
