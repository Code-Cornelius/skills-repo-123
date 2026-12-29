# HTML proposals

Make one page that helps its reader decide. Follow these steps in order. They are also the checklist.

To review a finished proposal, check it against these steps, report the problems by consequence and stop. Leave the file unchanged unless the user requests edits. Do not count a different visual style as a problem.

1. **Settle the decision and the reader.** Find what is being decided, who decides and what the sources support. Infer the reader from the request. If that is unclear, write for a senior reader outside the project. If the sources do not support a recommendation, say what is missing and ask the user before writing one.

2. **Write the text.** Use short, direct sentences. Give the page a short, memorable title that conveys the decision or its consequence. Put the author and proposal date together directly below it. State the recommendation first, then the reason, the evidence and the limits. Keep any caveat that changes a conclusion beside it. When refining an agreed document, keep its summary at the top and preserve its reasoning, evidence, qualifications and original date.

3. **Choose the layout.** Start from the [layout example](../assets/proposal-example.html). Reuse its CSS and the parts that suit the decision, and replace all of its content, which is invented.
   - Make each heading in the evidence a full claim, and put the table, chart or source that supports it beside it. On a phone, put it below.
   - Use a comparison table when the reader must weigh options on the same criteria. Give each option its own colour and repeat it on that option's results. Keep the text labels, and reserve status colours for statuses. Say in the text what any other colour that carries meaning stands for.
   - Use a timeline when the order explains the recommendation.
   - Keep the section links in a bar that stays at the top while the page scrolls. Do not add a side menu.
   - Keep the dark header with its white title, the pale evidence boxes and the bright option colours, unless the user or project specifies another style.

4. **Build one file.** Embed the CSS, any script and any SVG. Load no external fonts, scripts, stylesheets or images. Write the content in the HTML itself, so that it still appears if a script fails. Add a small plain JavaScript handler only where an interaction helps the reader compare or inspect something. Make each panel's controls affect only that panel, and set what it shows first. Edit an existing page in place. Put an earlier document that the user wants included in an appendix in the same style, with its own IDs so that its controls do not affect the main page.

5. **Check the rendered page.**
   - Every number, name, label and diagram matches its source, and nothing from the example remains.
   - Each fact appears once. Compare the title, byline, headings, tables, summaries and footer, including paraphrases. Cut repetition and filler, but keep evidence, qualifications and limits. Remove an optional element that has nothing new to say.
   - The reader can find the recommendation, the reason and the evidence at laptop width, at phone width and in print. Print includes any essential content held in a closed panel.
   - Small text and links are readable against the header, on screen and in print.
   - The page makes no network requests.

If a check fails, fix the first failure and repeat step 5. If you are blocked or cannot render the page, report the check that failed or was not made and stop. When all checks pass, deliver the file and stop.
