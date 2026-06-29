# build-your-powerpoint-all-in-auto

A Claude skill (`make-ppt`) that turns a request like *"make me a training deck"* into a
finished, professionally designed PowerPoint — through a structured, conversation-first
workflow rather than blindly generating slides.

## What it does

The skill guides Claude through a 5-step process:

1. **Understand the requirements** — audience, topic/purpose, length, and key messages.
2. **Generate & refine the outline** — a slide-by-slide outline confirmed with you before any building.
3. **Confirm language & style** — deck language plus a style direction (dark/light, bold/minimal, palette).
4. **Preview 3 distinct styles** — the first 3 slides built in three genuinely different aesthetics, so you pick a direction.
5. **Build the full deck** — consistent design across every slide, then a visual QA pass before delivery.

The interaction *is* the product: the skill deliberately refuses to skip outline and style
confirmation, because building the wrong deck wastes everyone's time.

## Tech

- **pptxgenjs** (Node.js) for slide generation
- **LibreOffice + pdftoppm** for rendering and visual QA
- **react-icons/fa + sharp** for icon assets

## Installation

Drop the `make-ppt` skill into your Claude skills directory:

```
skills/
  make-ppt/
    SKILL.md
```

Claude will trigger it automatically whenever you ask to create slides, a deck, or a "PPT"
(including in Chinese — "做个ppt", "帮我做一个培训材料").

## License

MIT
