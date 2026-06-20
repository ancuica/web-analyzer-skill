# Output Template

Use this exact structure. The YAML frontmatter at the top is **mandatory** — it's what lets a vault index and cross-query many analyses with Dataview. Adjust headings if a section truly has nothing to report (rare — most "nothing" sections are just under-investigated).

---

```markdown
---
type: website-analysis
url: https://lttt.life/collections/all
domain: lttt.life
brand: Little Tokyo Table Tennis
analyzed: 2026-06-16
platform: Shopify           # Shopify | Squarespace | Webflow | Framer | WordPress | custom | unknown
mode: full                  # full | napkin
verdict: "One-line gist of the brand."
one-move: "The single architectural or copy decision that defines the site."
texture: "Three-word texture phrase"
visual-confirmed: true       # true if you saw screenshots; false if all claims are from text only
tags: [website-analysis, shopify, community-brand, physical-room]
---

# [Brand name] — Website Analysis

**URL:** <https://...>
**Read on:** YYYY-MM-DD
**Pages read:** home, about, [URL given], collections, one product page, footer, /cart, /404, robots.txt
**Method:** Read-only fetch + Jina Reader fallback + OG meta extraction + [user-supplied screenshot | Wayback snapshot | text-only].

---

## TL;DR

Three to five sentences. What is this site, what is the one move that defines it, and what does it believe.

---

## 1. The site in one paragraph

What it sells, who it's for, where it lives, what platform it's on, what it looks like at first glance. Plain prose. No analysis yet.

---

## 2. Artistic decisions

For each subsection: **Evidence → Decision → Alternative.**

### 2.1 Typography
### 2.2 Color
### 2.3 Layout & grid
### 2.4 Imagery & art direction
### 2.5 Motion & interaction
### 2.6 Iconography & recurring marks
### 2.7 Naming systems
### 2.8 Texture, in one phrase
### 2.9 Reference lineage
### 2.10 Technical envelope

---

## 3. Philosophical decisions

### 3.1 Stated mission
> Verbatim quote here.

### 3.2 Revealed values (what the pixels actually spend themselves on)
### 3.3 Assumed reader
### 3.4 Voice & tone
### 3.5 Theory of commerce
### 3.6 Posture toward imperfection, time, and place
### 3.7 Community vs. customer
### 3.8 Posture toward the broader internet

---

## 4. Tensions and negative space

The most important section. Where do the artistic and philosophical sides disagree? What is the site *not* doing that a comparable site would? What does it refuse?

---

## 5. The one move

One paragraph. Name the single decision that, if removed, would dissolve the brand into something generic.

---

## 6. What a competitor could learn

Two or three lifts a different brand could borrow without being a copycat. Be specific.

---

## 7. What I'd push back on (if asked)

Two or three honest critiques. No flattery. If the answer is "nothing," explain why with the same rigor.

---

*Pages read, in order:*
- `https://...` — note
- `https://...` — note
```
