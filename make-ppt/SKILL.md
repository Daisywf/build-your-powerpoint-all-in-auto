---
name: make-ppt
description: >
  Use this skill whenever a user wants to create a PowerPoint presentation (or "slides", "deck", "PPT") from scratch — even if they don't use those exact words. Triggers include: "make a training deck", "I need slides for X", "help me put together a presentation", "做个ppt", "帮我做一个培训材料", "create a deck for my team". This skill guides Claude through a structured 5-step conversation-first process: understand requirements, finalize outline with the user, confirm style, preview 3 designs, then build the full deck. Do NOT skip steps or start building slides before confirming the outline and style with the user — the interaction IS the product here.
---

# PPT Creation Workflow

A conversation-driven process for creating professional PowerPoint presentations. The goal is to produce a deck that precisely matches what the user needs — which requires understanding them first, not just jumping into making slides.

## The 5-Step Process

Work through these steps in order. Don't rush ahead — each step depends on what you learn in the previous one.

---

### Step 1 — Understand the Requirements

Before anything else, use `AskUserQuestion` to gather the essentials. Ask in a single question block (don't fire off separate follow-up questions):

- **Audience**: Who will see this? (e.g., internal team, executives, clients, trainees)
- **Topic / Purpose**: What is the presentation about? What should the audience walk away knowing or doing?
- **Length**: How many slides? (suggest 10–15 if they're unsure)
- **Key messages**: What are the 2–3 most important points to land?

If the user has already shared some of this in their initial message, don't ask again — just confirm it and fill any gaps.

---

### Step 2 — Generate and Refine the Outline

Draft a slide-by-slide outline and share it with the user before doing anything else. Format it clearly:

```
Cover: [Title]
Slide 2: [Section name] — [What this slide establishes]
Slide 3: [Section name] — [What this slide covers]
...
Closing slide: [Call to action or takeaway]
```

Then explicitly invite feedback: *"Does this structure work? Anything you'd add, remove, or reorder?"*

Iterate on the outline until the user confirms it. This is the most important alignment step — a wrong outline means rebuilding the whole deck. Don't move forward until you have a green light.

---

### Step 3 — Confirm Language and Style Preferences

Once the outline is set, ask two quick things:

1. **Language**: What language should all slide text be in? (It may differ from the conversation language — e.g., a user writing in Chinese may want an English deck)
2. **Style direction**: What feel do they want? Give them anchors to react to:
   - Dark background (premium, tech) vs. light (clean, corporate)
   - Energetic / bold vs. calm / minimal
   - Any specific colors, brand palette, or "don't use X" preferences?

You don't need to nail the final style here — you're getting enough signal to create three meaningfully different options in Step 4.

---

### Step 4 — Create 3 Style Previews (First 3 Slides Only)

Build the **first 3 slides** of the deck in **three distinct visual styles** using pptxgenjs. This is a preview round — the content comes from the confirmed outline. The goal is to show genuinely different aesthetics, not minor color tweaks.

**What makes a style "distinct":**
- Different background treatment (dark vs. light vs. gradient)
- Different typographic weight and hierarchy
- Different use of accent color (bold & neon vs. muted & professional vs. warm & friendly)
- Different layout logic (centered hero vs. left-anchored vs. card-grid)

Generate 3 separate `.pptx` files and deliver all three to the user. Then ask: *"Which style do you prefer? Or is there something you like from one that you'd want combined with another?"*

Wait for their answer before building anything else.

**Implementation note**: Use Node.js + pptxgenjs for generation. Packages are at `/home/claude/.npm-global/lib/node_modules/` and must be required with absolute paths. For icons, use react-icons/fa with sharp to render SVGs to PNG. See the pptx-tiktok-dark skill for a complete working implementation to reference or adapt.

---

### Step 5 — Build the Full Deck

With the confirmed outline (Step 2) and confirmed style (Step 4), build the complete presentation.

**Build guidelines:**
- Apply the chosen design language consistently across every slide — don't let later slides look like a different deck
- Every slide needs a visual element (icon, chart, callout, or shape) — text-only slides are forgettable
- Match content depth to what was promised in the outline
- Keep text tight: titles 36–44pt bold, body 12–16pt, plenty of breathing room

**After generating:**
1. Convert to PDF with LibreOffice, then to images with pdftoppm
2. Spawn a subagent to visually QA the slides — look for overflow, overlaps, contrast issues
3. Fix any real defects found, re-render, then deliver the final `.pptx` to the user

**QA command sequence:**
```bash
python /root/.claude/skills/pptx/scripts/office/soffice.py --headless --convert-to pdf output.pptx
rm -f slide-*.jpg
pdftoppm -jpeg -r 150 output.pdf slide
ls -1 "$PWD"/slide-*.jpg
```

---

## Common Mistakes to Avoid

- **Skipping the outline confirmation** — building the wrong deck wastes everyone's time; always get a green light before Step 4
- **Three styles that look the same** — if you can swap the colors and they're identical, they're not distinct styles
- **Starting full build before style is chosen** — Step 4 is a pivot point; don't proceed until the user picks
- **Delivering without QA** — always visually check slides before sending; text overflow and overlaps are embarrassing
- **Ignoring the conversation language** — the user may be writing in Chinese but want an English deck; always confirm

## Technical Reference

See `/root/.claude/skills/pptx-tiktok-dark/SKILL.md` for a complete working pptxgenjs implementation (dark/neon theme) that can serve as Style A in your three-option preview. For the other two styles, create genuinely different aesthetics — bright/corporate and minimal/clean are good contrasts.

pptxgenjs rules that matter:
- NEVER prefix hex colors with `#` — causes file corruption
- Shadow objects MUST be factory functions `() => ({...})` — pptxgenjs mutates them
- Never use emoji in text strings — LibreOffice renders them incorrectly
- Canvas is 10" × 5.625"; keep content within x: 0.5–9.5, y: 0.9–5.3 (below header)
