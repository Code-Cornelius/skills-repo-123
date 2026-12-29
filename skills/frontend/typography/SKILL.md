---
name: typography
description: Use when choosing or pairing fonts, adjusting text size, spacing or visual hierarchy, loading web fonts, or using variable fonts and OpenType features. Examples include "the text looks cramped" and "the headings are hard to distinguish". Skip logo design, icon fonts, general CSS styling and image-based typography.
allowed-tools: Read,Write,Edit,WebFetch
metadata:
  category: Design & Creative
  tags:
  - typography
  - fonts
  - type-scale
  - variable-fonts
  - opentype
---

# Typography

## Choose the relevant guidance

Use the guidance below for font selection and pairing, hierarchy, readability and accessibility, including multilingual text (RTL, CJK and diacritics). Skip logos, wordmarks, icon fonts, unrelated CSS, rasterised text, brand strategy, naming and motion graphics.

Read only the references that apply to the task.

- For heading sizes, modular scales, fluid type, breakpoints or baseline grids, read [type scales and responsive sizing](references/type-scale.md).
- For variable font axes or dark mode adjustments, read [variable fonts](references/variable-fonts.md).
- For web font loading, subsetting, fallbacks or layout shifts, read [font loading](references/font-loading.md).
- For ligatures, tabular numerals, fractions, small caps or stylistic alternates, read [OpenType features](references/opentype.md).

## Font Selection Psychology

**Serif vs Sans-Serif Decision Tree:**
```
IF formal/traditional/authoritative needed → Serif (Garamond, Minion, Crimson)
IF modern/clean/technical needed → Sans-Serif (Inter, Helvetica, Roboto)
IF humanist/friendly/approachable → Humanist Sans (Gill Sans, Fira Sans, Source Sans)
IF geometric/structured/tech-forward → Geometric Sans (Futura, Avenir, Poppins)
IF editorial/long-form reading → Transitional Serif (Georgia, Charter, Lora)
```

**Pairing Rules (Expert Knowledge):**
1. **Contrast, not conflict** - Pair fonts with distinct personalities but compatible x-heights
2. **Same designer rule** - Fonts from same designer/foundry often pair well (Baskerville + Franklin Gothic)
3. **Historical compatibility** - Fonts from same era share design DNA (Didot + Bodoni: both Didone)
4. **Superfamily shortcut** - Use superfamily (Alegreya + Alegreya Sans) for guaranteed harmony

**Safe Google Font Pairings:**
- Inter + Merriweather (Modern + Traditional)
- Poppins + Lora (Friendly + Elegant)
- Space Grotesk + Source Serif (Tech + Editorial)
- DM Sans + DM Serif Display (Same designer harmony)

## Readability

**Ideal Line Length:** 45-75 characters (65ch is sweet spot)

### Anti-Pattern: Too Many Typefaces
**What it looks like:** 4+ different font families on one page
**Why it's wrong:** Creates visual chaos, destroys hierarchy, massive performance hit
**What to do instead:** Maximum 2 families (heading + body), use weight/style variations

### Anti-Pattern: Weight Jumps Too Large
**What it looks like:** Using 400 for body and 700 for headings (300-point jump)
**Why it's wrong:** Creates harsh hierarchy, especially at large sizes
**What to do instead:** Use closer weights: 400/600 or 350/500 for subtle hierarchy

### Anti-Pattern: One Line Height for Every Level
**What it looks like:** `line-height: 1.5` applied globally
**Why it's wrong:** Headings need tighter line-height (1.1-1.2), body needs looser (1.5-1.7)
**What to do instead:** Set line-height per type level

## Accessibility Requirements

**WCAG 2.1 AA Compliance:**
- **Minimum contrast:** 4.5:1 for body text, 3:1 for large text (24px+, or 18.7px/14pt+ bold)
- **Resizing:** Text must be resizable to 200% without loss of content
- **Text spacing:** No content or function may be lost when the user sets line height to 1.5×, paragraph spacing to 2×, letter spacing to 0.12× and word spacing to 0.16× the font size
