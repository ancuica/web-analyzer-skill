# web-analyzer-skill

A skill that turns an AI coding agent into a structured website critic.

Point it at a URL and it produces one markdown file — typography, color, layout, voice, values, audience, **and what the site refuses to do** — with quoted evidence behind every claim and the rejected alternative named behind every decision. Roughly 3,000 words, ~16 KB, YAML frontmatter at the top so a vault can index many of them.

It is not a UX audit, not an accessibility audit, not an SEO report. Those are conformance checks against a standard. This is criticism: what is the site *doing*, what is it *refusing*, and is the bet coherent?

A finished example lives at [`examples/lttt-life.md`](examples/lttt-life.md). Read it before installing — it's the single best description of what this skill outputs.

---

## What it analyzes

Two axes, each broken into checklists the skill walks before writing anything:

**Artistic** — typography, color, layout grid, density, imagery, motion, sound, error pages, navigation behaviour. ([`references/artistic-dimensions.md`](references/artistic-dimensions.md))

**Philosophical** — stated values vs revealed behaviour, who the site speaks to, who it deliberately excludes, what beliefs the copy holds, what the legal/footer voice says when marketing isn't watching. ([`references/philosophical-dimensions.md`](references/philosophical-dimensions.md))

The output is a single markdown file with sections for each axis, a *Tensions* section where the two disagree, a *Negative space* section listing what the site refuses, and a *one move* — the single decision that, if removed, would unmake the brand.

## Installation

### pi (the agent harness this was built for)

[pi](https://github.com/earendil-works/pi-coding-agent) loads skills from `~/.pi/agent/skills/`. Clone and link:

```bash
git clone https://github.com/ancuica/web-analyzer-skill ~/code/web-analyzer-skill
ln -s ~/code/web-analyzer-skill ~/.pi/agent/skills/website-analysis
```

Restart pi. The skill registers itself via the frontmatter `description:` field in `SKILL.md`, and pi loads it when the user's prompt matches the trigger phrases.

### Claude Code, Cursor, or any other agent

The skill is plain markdown — no code, no runtime. Paste `SKILL.md` into your project's instructions file (Claude Code: `CLAUDE.md`; Cursor: `.cursorrules`; OpenAI Assistants: system prompt), then either:

- Inline the `references/` and `examples/` contents into the same file (simplest, ~25 KB total), **or**
- Drop the full repo into your project root and rewrite the relative paths in `SKILL.md` to wherever the references end up.

### Manual / one-shot

If you don't want to install anything, copy-paste `SKILL.md` plus the three reference files into one ChatGPT or Claude message, then ask it to analyze a URL. You'll lose the parallel `web_fetch` workflow (the model will fetch slower) but the output shape and rigour survive.

## Tool dependencies

The skill assumes the agent has these tools or equivalents:

| Tool | What it's used for | Substitute |
|---|---|---|
| `web_fetch` | Pulling 7–10 site pages as markdown | Any fetch-and-extract tool; failing that, paste page text into chat |
| `bash` | Curling OG tags, hitting Wayback | Optional — degrades gracefully |
| `ask_user_question` | Requesting a screenshot when the site is JS-heavy | The skill instructs to ask in chat instead |
| File-write | Saving the final report | Required |

Without `web_fetch`, the skill still works — it just becomes a "paste pages, get analysis" tool instead of a "give URL, get analysis" tool.

## Usage

After installation, prompt your agent with anything like:

```
Analyze https://example.com
Do a teardown of brand.shop
Deconstruct the artistic and philosophical choices on bigsite.co
What is this brand actually doing? <url>
```

The skill triggers, fetches 7–10 pages in parallel (home, about, a product, cart, footer, 404, robots, sitemap, an archived Wayback snapshot), walks both checklists, and writes `<brand-or-domain>-analysis.md` in the current directory.

If the site is JS-rendered and the agent can't see anything visual, it will ask you for one screenshot of one specific URL. If you can't supply one, every visual claim in the output gets tagged `[unobserved]` so you know what's grounded and what isn't. The skill is required not to bluff.

## The methodology, in five steps

The full workflow is in [`SKILL.md`](SKILL.md). The shape:

1. **Gather text.** A deliberate cross-section, not just the URL. Home + about + collection + product + cart + footer + 404 + robots + sitemap + a Wayback snapshot ≥12 months old. 404s are evidence — silence is data.
2. **See the site.** A five-step visual ladder: web_fetch → Jina Reader fallback for JS sites → OG meta tags (the brand's self-portrait) → Wayback snapshot → ask the user for one screenshot. If all five fail, every visual claim gets tagged.
3. **Inspect.** Walk both checklists. For each dimension, capture three things: evidence (a quote, a product name, a page), decision (the choice the site is making), and **alternative** (what they could have done instead). A description that doesn't name the rejected alternative is not analysis.
4. **Synthesize.** Look for tensions between stated values and revealed behaviour. Look for negative space — what the site deliberately doesn't do (no newsletter pop, no five-star reviews, no "as seen in"). Each absence is a decision. Pick the *one move* that defines the brand.
5. **Write.** Use the mandatory template in [`references/output-template.md`](references/output-template.md). YAML frontmatter is required — that's what lets you index dozens of these in a vault.

## Why "name the alternative"

This is the rule that distinguishes the skill from generic LLM commentary.

> *"The typography is clean and modern."*

is useless. Every site claims that. The rejected alternative test forces the analyst to specify:

> *"The site sets all product labels in compact uppercase sans, with the brand prefix `LTTT -` repeated on every line — walking away from the Shopify Dawn theme default of sentence-case lowercase headings and no brand prefix. The repeated prefix turns the catalog into a roster."*

Now you have a sentence that means something. The skill enforces this by pointing every "alternative" claim at a specific entry in [`references/common-defaults.md`](references/common-defaults.md) — a catalog of platform defaults (Shopify Dawn announcement bars, Squarespace 7.1 hero banners, Webflow Slater grids, WordPress block patterns) that sites silently walk away from.

## What's in the repo

```
SKILL.md                              — the skill itself (load this into your agent)
references/
  artistic-dimensions.md              — the artistic checklist
  philosophical-dimensions.md         — the philosophical checklist
  common-defaults.md                  — catalog of platform defaults to point at
  output-template.md                  — the mandatory markdown shape with YAML frontmatter
examples/
  lttt-life.md                        — a full ~3,000-word analysis of lttt.life
```

Total: 7 files, ~25 KB.

## Limitations

- **Read-only by design.** The skill is forbidden from POSTing, signing up for newsletters, adding to cart, or otherwise interacting. It analyzes what the site shows to a polite stranger.
- **One screenshot at most.** If the agent needs visual confirmation, it asks for *one* screenshot of *one* URL. It will not loop on you for more.
- **English-first.** The checklists work on any language site, but the phrasing tells of voice analysis (formal vs casual, in-group vs broad) are calibrated to English copy. Non-English sites work but the voice section gets thinner.
- **No video / motion deep analysis.** Motion is captured at the level of "is there a hero video, does anything scroll-trigger, does the cursor change" — not frame-by-frame.
- **One file out.** If you want a slide deck or a PDF, run the markdown through your own export pipeline.

## License

MIT. See [LICENSE](LICENSE). Do whatever you want with it; if you improve the checklists or the defaults catalog, a PR is welcome but not required.

## Credit

Built as a pi skill by [@ancuica](https://github.com/ancuica). The skill format and loader are from [earendil-works/pi-coding-agent](https://github.com/earendil-works/pi-coding-agent).
