---
name: html
description: Write or review semantic, accessible HTML and template markup, including Svelte. Use to clean up div soup, choose elements, fix forms, headings or landmarks, or replace custom controls with native HTML. Skip document layout, visual polish, proposal writing, CSS architecture and JavaScript behaviour.
metadata:
  category: Frontend & Accessibility
  tags:
    - html
    - semantics
    - accessibility
    - forms
    - markup
---

# HTML

Write semantic, accessible markup with as few wrappers as possible. Pick the element that matches what the content is or does. Do not apply rules mechanically: a simple structure with a few plain containers beats wrong semantics.

Use for raw HTML or template markup, wrapper-heavy refactors, semantics, landmarks, headings, form labels and control choice, choosing between `div`, `section`, `article` and `ul`, swapping custom interactions for native HTML, and cleaning Svelte markup without changing behaviour.

Not for CSS architecture, JavaScript behaviour design (unless the HTML choice is the root issue), marketing copy or content strategy, or framework state and reactivity changes unrelated to markup.

## Decision order

When writing or reviewing markup:

1. Choose the element that best matches the content or interaction.
2. Prefer native HTML behaviour to custom behaviour.
3. Remove wrappers that add no structural value.
4. Check labels, headings, landmarks and images.
5. Add ARIA only when native HTML cannot express the behaviour.
6. When writing or revising page copy, give Humanizer only the prose and keep the facts from the draft. If Humanizer is unavailable, do a plain-language pass yourself.
7. Run the Final check.

## Template safety

When the markup lives in Svelte or another HTML-like template language:

- Treat the file as template markup, not a standalone HTML document.
- Preserve framework syntax: `{#if}`, `{#each}`, `{:else}`, `{@html}`, `bind:`, `class`, `style:`, event attributes, and special elements like `<svelte:head>`.
- Do not replace components or capitalised tags with native elements unless the task asks for it.
- Improve the HTML around directives and blocks without breaking bindings, keys, control flow or component boundaries.
- Add `<!doctype html>`, `html`, `head` and `body` only when the file is a document shell; never inside a component.
- Treat Svelte's accessibility warnings as guardrails; do not add `svelte-ignore` casually.

## Rules

### Elements and structure

- Choose elements by what the content is, not by default browser styles.
- Use `header`, `main`, `section`, `article`, `nav`, `aside`, `footer`, `button`, `form` and `label` when they match the content. A plain `div` is fine when nothing stronger fits.
- Keep nesting shallow. Every wrapper needs a structural, behavioural or styling job. If wrappers pile up, rethink the structure before adding more.
- Start with the smallest correct structure. Add elements, labels or semantics only when they improve meaning, accessibility or maintainability, never just in case.

### Headings and landmarks

- Use one clear `h1` for the page or main view, then `h2`, `h3` in order. Skip levels only with a reason.
- Never use a heading just for large text.
- Use `main`, `nav`, `header`, `footer` and `aside` where they help users find their way. Do not wrap every small subsection in a landmark.

### Lists, articles and sections

Repetition alone is not list semantics.

- `ul` / `ol` / `li`: the content is a real list, such as steps, menu items, bullet points, or items where list membership matters.
- `article`: each repeated item stands on its own, with its own heading, metadata or actions, such as cards, posts, results or entries.
- `section`: content grouped by theme or purpose that benefits from its own heading.
- Plain container: the markup is mainly layout, or list or landmark semantics would be artificial.

Do not wrap card grids in `ul` / `li` by default.

### Links, buttons and native controls

- Use `a` to go somewhere and `button` to do something.
- Never make a `div` or `span` clickable in place of a button. Use a button for navigation only with a real app-style reason.
- Prefer native `button`, `details`, `summary`, `dialog`, `input`, `select`, `fieldset` and `table` to rebuilt controls. Never use tables for layout. Never use `confirm`, `alert` or `prompt`; use `dialog`.

### Forms

- Give every input an associated label; placeholder text is not a label.
- Use the correct `type`, and `name` on submitted fields.
- Group related inputs with `fieldset` and `legend`.
- Mark required fields with the `required` attribute, not only text.

### Accessibility and images

- Use ARIA only when native HTML cannot solve the problem; remove ARIA that native HTML already covers.
- Use `alt=""` on decorative images and descriptive `alt` on informative ones.
- Set `width` and `height` on images when possible to reduce layout shift.
- Use `figure` and `figcaption` when the caption is part of the content.

### Classes, styles and behaviour

- Add classes only for styling or scripting, not to every element. Name them by meaning, not appearance (avoid `box1`, `red_text`, `left_side`).
- Keep presentation in CSS and behaviour in JavaScript: no inline styles and no `onclick="..."` strings. Framework event attributes are not inline JS.

### Source formatting

Format consistently with clear indentation. Keep attributes readable and break lines when markup gets hard to scan.

### Document metadata

- Full documents include `<!doctype html>`, `lang` on `html`, `meta charset="utf-8"`, `meta name="viewport" content="width=device-width, initial-scale=1"`, and a meaningful `title`.
- In components and fragments, add metadata only through the framework's mechanism, such as `<svelte:head>`.
- Add other metadata only when it serves a clear purpose.

## Final check

1. Can each element justify why it exists?
2. Would the structure still make sense without CSS, and to a screen reader?
3. Are actions buttons and destinations links?
4. Is the heading order logical?
5. Are forms fully labelled and grouped?
6. Is every ARIA attribute necessary?
7. Is each list a real list, and does each `article` stand on its own?
8. If this is a component or template fragment, are directives, bindings, blocks, keys and component boundaries intact?
9. Did you choose each element because it is accurate, not because a rule says so?
10. If you replaced a control or changed a form, does it still work when rendered?

If the user asked only for a review, report each failure with its line and a correction, change nothing, and stop. Otherwise, if an answer is no, fix the first failure and check again from item 1. If you are blocked, report the failed item and stop. When all pass, stop.
