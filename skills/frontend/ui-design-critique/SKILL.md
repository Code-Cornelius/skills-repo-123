---
name: ui-design-critique
description: Use when asked to critique, review, audit or "roast" the visual design of a screen, page or screenshot, or to judge whether it looks AI-generated, including against a DESIGN.md or brand guide. Produces a ranked report. Does not fix the UI.
metadata:
  category: Frontend, UI & Design
---

# UI Design Critique

Critique against intent, not taste.

To build or polish UI, use `design-engineering`; for task flow and usability, use `ux-critique`.

Accept a live URL, a dev server, screenshots or page code. If you have none, ask for one and wait. If you cannot render a page or code, say so. Use any screenshots provided, or ask for screenshots and wait.

## Process

1. **Establish intent.** Use `DESIGN.md` as the source of truth. Otherwise use the brand guide. If neither is available, ask once. Follow `references/design-md-spec.md` for both cases. If the user has neither, flag "no design spec" as a Gap. Use `USERS.md` for the audience and each `resonance_cue` when available. Infer missing context from the product.
2. **Capture the interface.** Live UI: follow `references/visual-capture.md` to capture key states (default, hover/focus, empty, loading, error) at mobile and desktop widths. Screenshots only: note the states and viewports you could not check.
3. **Run the broken-UI smoke test (live UI only).** Run every detector in `references/broken-ui-detectors.md` at each viewport. Check hits against element screenshots. Note dismissed hits and why. Rank defects with the detector file's table and report measured values.
4. **Run AI slop detection.** Check every fingerprint in `references/ai-slop-detection.md`. Use its Risk Levels table to score the result.
5. **Review dimensions 2-10** in `references/critique-dimensions.md`. Steps 4 and 6 cover dimensions 1 and 11.
6. **Run the precision audit.** Live UI: derive selectors from the DOM, then measure spacing, alignment, sizing, rhythm and containment with `references/precision-audit.md`. Screenshots only: estimate from the image and flag clear misalignment, overflow and uneven gaps. Label estimates approximate throughout the report, including Execution and Spec Conformance.
7. **Check spec conformance** if a spec or guide exists. Compare the UI with its tokens and rules. Classify deviations as Inconsistencies. If a deliberate change improves on the spec, suggest updating the spec instead.
8. **Classify, rank and write the report** using the tables and template below. Check that steps 1–7 ran or the report says why not, estimates are marked approximate, each issue has one classification, a priority and evidence, and the verdict counts match the issues. If a check fails, fix the first failure and repeat from the first check. If blocked, report the failed check and stop. When all pass, stop.

## Classification Taxonomy

Every finding gets exactly one classification.

| Classification | Meaning |
|----------------|---------|
| **Gap** | Something required is missing — an unhandled state (empty/loading/error), a missing focus style, no clear primary action, no design spec, absent hierarchy. |
| **Inconsistency** | Something contradicts the spec or itself — off-token colour, mismatched spacing, two buttons styled differently for the same role, drifting type scale. |
| **Suggestion** | The design works but could be stronger — an opportunity, an optional refinement, or a taste-based preference. Label taste-based ones as such. |
| **Strength** | Something done well. Name it specifically so it is preserved. |

## Priority Scale (by impact)

Rank by how much the issue harms the user's ability to understand and use the interface, and how much it damages perceived quality.

| Priority | Bar | Examples |
|----------|-----|----------|
| **P0 — Critical** | Breaks usability, trust, or accessibility; visibly broken layout; or screams AI slop | No discernible primary action; unreadable contrast; content overflow/clipping; elements overlapping or touching edges; interface indistinguishable from generic AI output; broken/absent core states |
| **P1 — High** | Meaningfully hurts comprehension, flow, or brand fit; or reads as sloppy | Weak/competing hierarchy; off-brand palette; confusing IA; illegible body text; visible misalignment (>3px); mismatched control heights on the primary action |
| **P2 — Medium** | Noticeable friction or polish gap | Inconsistent padding across like elements; off-scale spacing; uneven rhythm; weak affordances; inconsistent component styling; flat empty states |
| **P3 — Low** | Minor refinement or preference | 1–2px optical alignment nits; microcopy tightening; optional delight |

Layout breakage and measurable inconsistency are objective findings, in scope with or without a spec.

Rank and count issues only. Sort from P0 to P3, then by Gap, Inconsistency and Suggestion within each priority. List Strengths separately.

## Report Template

ALWAYS output this exact structure.

```markdown
# Design Critique: [Screen / Page / Component]

## Verdict
[2–4 sentences: overall quality, biggest risk, and the single most important thing to fix.]

- **Smoke Test:** Clean / X defects / Not run (screenshots only) — [viewports checked, e.g. "clean at 1280, 3 hits at 375"]
- **AI-Slop Risk:** None / Low / Moderate / High / Severe — [one-line reason]
- **Execution:** Clean / Minor issues / Sloppy / Broken — [one-line reason from the measured precision audit]
- **Spec Conformance:** N/A (no spec) / Strong / Partial / Poor — [one-line reason]
- **Findings:** X total — P0: _ · P1: _ · P2: _ · P3: _
- **Verified:** [states/viewports checked; note whether the smoke test and spacing/alignment were measured or only eyeballed]

## Findings

### P0 — Critical
#### [F-01] [Short title] · [Gap | Inconsistency | Suggestion]
- **Dimension:** [e.g. AI Slop / Visual Hierarchy / Colour]
- **Location:** [element, region, or token — be specific]
- **Issue:** [what is wrong]
- **Impact:** [why it matters to the user or brand]
- **Evidence:** [screenshot region, token value vs. spec, code ref, or measured values — e.g. "padding 14/16/13px"]
- **Recommendation:** [concrete, actionable fix — for precision findings, state the exact target value, e.g. "set all three to 16px (`spacing.md`)"]

[repeat for each finding, continuing F-02, F-03, ... across all priority sections]

### P1 — High
...

### P2 — Medium
...

### P3 — Low
...

## What Looks Good (Strengths)
- **[Dimension]:** [specific thing done well and why it works — preserve this]
- ...

## Spec Conformance (if a DESIGN.md/brand doc was provided)
| Token / Rule | Spec | Observed | Status |
|--------------|------|----------|--------|
| colors.primary | #1A1C1E | #6366F1 | ✗ off-token |
| body-md size | 1rem | 0.875rem | ✗ drift |
| ... | | | ✓ / ✗ |

## Top 3 Actions
1. [highest-leverage fix]
2. [next]
3. [next]
```

If a priority has no findings, write "None." If the interface is strong, say so; don't invent problems to fill sections.
