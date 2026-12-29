# HTML documents

Start with a page that reads well as plain prose, then add visuals where they help.

## Layout

- Start with left-aligned prose around `65ch` wide and line height `1.5`. Allow wider figures and tables. Use type and spacing to group ideas. Keep headings closer to the paragraph below than the section above.
- Size a side column to its content, not as a share of the screen, and give the rest to the main text.
- Place comparable values together. Align numbers by place value and put shared units in headers. For example, show competing rules beside their baselines and results without switching tabs. Label the difference that matters. Use accent colours sparingly and explain their meaning in words.
- Make the main point clear before readers interact. Use controls for comparison or inspection. A disclosure labelled “View the seven source observations” can hold detail. If closing it hides the fact that a source was missing, move that fact beside the conclusion.

## File

- Make one file that works offline unless the project does otherwise. Embed the CSS, scripts and SVG, and load nothing from the network. Write maths as MathML so that it needs no script.
- Include `<!doctype html>`, `lang`, `charset`, `viewport` and a meaningful `title`. Use one `h1`, headings in order, and `figure` with `figcaption` for each figure.
- Choose elements by meaning. Use links for navigation, buttons for actions and native controls with accessible labels for inputs.
- Give each inline SVG unique IDs and update all references to them. Matplotlib's `svg.hashsalt` alone cannot prevent collisions in fixed IDs such as `figure_1`.
- Give each informative SVG `role="img"` and an `aria-label` that states what it shows. Provide complex data or relationships in adjacent text or a table. Set `max-width: 100%` and `height: auto` so that it shrinks on a phone.

## Check

Check contrast, zoom and readability at laptop and narrow widths and in print preview. Test links, navigation and interactive states. Flag obvious keyboard problems. Reserve a keyboard walkthrough for keyboard-dependent tasks or explicit keyboard or accessibility checks.

- Can a reader find the main point, the reason, and the supporting evidence?
- Does a narrow table preserve the comparison?
- Do printed pages include essential content from interactive panels?
- Is text inside each figure still readable on a phone? If not, make a narrower version or let the figure scroll sideways.
- If standalone, does the page work offline without network requests?
