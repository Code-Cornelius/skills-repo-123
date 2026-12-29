# LaTeX documents

Keep the project's class, preamble, macros and style. Add a package only when the document needs it. A venue's template and page limit override the advice here.

## Figures

- Include plots as vector PDF. Create them at the width they will have on the page, then include them without a `width` option so their text is not rescaled. Use the template's column or text width (72.27 TeX points per inch).
- Introduce each figure in the text with `\cref` or the project's own reference command, before or near where it appears. Put `\label` after `\caption`.
- Let figures float with `[tbp]`. Use `[H]` only when the position carries meaning.
- Start the caption with what the figure shows, then say how it was made.
- Draw simple diagrams in TikZ if the project already uses it, so that their fonts and notation match the text.

## Tables

- Use `booktabs` rules and no vertical lines. Align decimals, put units in the column heading and keep only the digits the evidence supports.
- Shorten or split a table that is too wide. Do not shrink it with `\resizebox`, which makes its text smaller than the rest.

## Page

- Give the main result a displayed equation or a theorem environment, and leave routine steps in the text. Number only the equations you refer to.
- Use the `\section` hierarchy and the class's own spacing. Avoid manual `\vspace`, `\\` and `\newpage`; they break when the text changes.

## Check

Without an explicit request to compile, check the source and individual figures and report page layout as unchecked. If asked to compile, check both the log and the rendered pages.

- Is each figure near its first mention, with readable text?
- Does anything run into the margin? Check each overfull box warning.
- Are there undefined references or citations?
