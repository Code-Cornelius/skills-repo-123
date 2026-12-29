# Figures

Give each figure one main message. Draft it as the opening sentence of the caption before coding. If you cannot say what readers should see, reconsider the figure.

For a plot, follow “Get the data” and “Draw a plot”. For a diagram, follow “Draw a diagram”. Then check either one.

## Get the data

- Use project data for claims about results. Label simulated illustrations as toy examples in the caption.
- Run the code. Never draw a curve by hand or invent its values.
- Keep a toy example small enough to run in seconds. Fix the seed, then try a few others. If the pattern appears only for some seeds, show several runs or choose another example.
- Choose parameters that show the typical behaviour. If you chose an extreme case to make the effect visible, say so.

## Draw a plot

- Put cases to compare on the same axes, or in panels that share them.
- Label axes with the quantity and its unit. State a log scale. Do not cut an axis in a way that exaggerates a difference.
- Label lines directly when there is room. Otherwise use a legend in the same order as the lines.
- Use colours that colour-blind readers can tell apart, and vary line style or marker as well. Keep one colour per method across the whole document.
- Leave the title out of the image when the caption gives it.
- Create the figure at the width it will have on the page, so its text is not rescaled. Aim for text close to the size of the caption.

This example produces both formats:

```python
import matplotlib

matplotlib.use("Agg")
import matplotlib.pyplot as plt
import numpy as np

plt.rcParams.update({
    "font.size": 9,
    "axes.spines.top": False,
    "axes.spines.right": False,
    "svg.fonttype": "none",  # Keeps SVG text selectable.
    "pdf.fonttype": 42,
})

rng = np.random.default_rng(0)
steps = np.arange(1, 1001)
running_means = np.cumsum(rng.normal(size=(5, steps.size)), axis=1) / steps

fig, ax = plt.subplots(figsize=(5.5, 3), constrained_layout=True)
ax.plot(steps, running_means.T, color="#0072B2", alpha=0.5, linewidth=1)
ax.plot(steps, 1 / np.sqrt(steps), color="black", linestyle="--", label=r"One standard error ($\pm 1/\sqrt{n}$)")
ax.plot(steps, -1 / np.sqrt(steps), color="black", linestyle="--")
ax.legend(frameon=False, loc="upper right")
ax.set(xscale="log", xlabel="Sample size n (log scale)", ylabel="Running mean")
fig.savefig("running_mean.svg")
fig.savefig("running_mean.pdf")
```

Example caption — “The running means approach zero but can cross the dashed lines. This toy example shows five runs of independent standard normal draws. The lines mark one standard error above and below zero.”

## Draw a diagram

- Answer one question per diagram. “Where is each file?” and “What calls what?” need separate diagrams.
- Use a table when the items have groups but no links between them.
- Give arrows one meaning and state it. Check each arrow against the source. “Use X instead” names X but does not depend on it.
- Make different kinds of item look different, such as a skill and a file inside it. Explain colours in a key.
- Read in one direction, left to right or top to bottom. Align related items and avoid crossing lines.
- If the diagram represents changing structured data, generate it directly from that data. Say which parts still need updating by hand.
- Use SVG for HTML and Markdown. For LaTeX, follow the project's existing tool.

## Check it

Open the image at its final size. Can you see the message without reading the text? Are the labels readable, with nothing overlapping or clipped? Does it still work in greyscale? Does the caption claim only what the figure shows? In a diagram, does every item and arrow match the source? Is anything needed to answer the diagram’s question missing?

Keep any script and the figure in the project's figure folder or beside the document. Embed SVG in standalone HTML and use vector PDF for external LaTeX figures.
