## Skill authoring

Use these steps when writing or revising a skill.

1. **Define the task.** Start the description with what the skill does and when to use it, in the user's words. Name the closest exclusions. Base new rules on failures the user corrected.
2. **Organise by use.** Keep shared instructions in `SKILL.md` and split out detail only some runs need.
3. **Make decisions explicit.** Number steps when order matters, omissions are likely or mistakes are costly. Give each branch an observable condition and a next step or exit. Keep standing constraints in prose and automate repeatable mechanical work.
4. **Define completion.** Use ordered steps as the checklist. If a multistep workflow lacks a single sequence, add a checklist in execution order. Tell the agent to check the result, fix the first failure and check again until all pass. If blocked, report the failed check and stop.
5. **Test before polishing.** For a new or changed workflow, compare the same prompts with and without the skill in at least three real scenarios. Cover each variant and a nearby request that should skip the skill. Check which files opened and whether the result improved. Mark unavailable comparisons unverified.
6. **Review the diff** using the checks below. Fix the first failure and repeat the review. Retest changed behaviour. Stop when the checks pass or report what blocked verification.

### When to split out detail

Keep rules every run needs in `SKILL.md`, however detailed. Headings help navigation but the whole body loads. Link each optional file directly at the step that needs it and say when to read it.

For example, `write-document` reads one guide for the type of document. For a report, it then reads `references/html.md` for HTML, `references/latex.md` for LaTeX and `references/figures.md` only when a plot or diagram is involved. Creating an HTML page without figures needs only the main file, the report guide and the HTML reference.

If a needed file goes unread, make its link clearer. Move universal rules back into the main file and remove unused material. Name another skill only with the user's agreement, for a specific need. Keep the skill usable without it.

### Review the diff

- **Clarity.** Can the agent tell when to start, what to do, when to ask and when to stop? Use direct commands and “the user” for permissions or input. Name a person only when the task calls for it.
- **Length.** Compare word counts before and after for the main file and the files a typical run reads together. Cut repeated instructions, obvious advice and examples that teach the same point. Keep conditions, exceptions and examples that change a decision. Explain any substantial growth.
- **Limits.** Keep `description` within 1,024 characters, Claude's combined `description` and `when_to_use` within 1,536 characters and the `SKILL.md` body under 500 lines. These are ceilings, not targets.
- **Meaning.** Trace the original examples and edge cases through the revision. Check that each still leads to the intended action and flag deliberate changes.
