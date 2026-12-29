---
name: present-for-review
description: Present substantial proposals, changes or revisions for the user to assess. Use for "reexplain the changes so I can approve", "what did you change?" or a deliverable "for review". For "review it" use review to assess the work yourself. Skip routine updates and conversation recaps.
---

# Present work for review

Use these steps to prepare the reply. Keep the user's requested format. A single paragraph can be enough.

1. **Account for the whole request.** Compare the proposal or result with the request and the last version the user reviewed. Group changes by purpose, even across files. Distinguish what you did, what you suggest and what remains undone. On revision, lead with what changed since that review. Reopen an approved choice only if something affects it, and explain why.

2. **Rank by consequence.** Lead with the outcome or decision that most affects the user's goal. A change is required only if the user asked for it or a specific constraint would otherwise fail. If only the outcome is required, explain why you chose this approach. Identify matters of taste. An optional change to the meaning of a claim deserves more attention than a dozen required spelling corrections.

3. **Show enough to judge the change.** Give a concrete before and after where it helps. Group routine edits together and point to the complete result. Keep changes to meaning, behaviour, cost or risk visible. State what the checks establish and where uncertainty still matters. Choose the most useful view for each group.

   - For prose, quote the affected wording beside its replacement and explain any shift in meaning. For a rewrite, show the passage in context.
   - For a local code change, link to the relevant lines and show the effect on a caller if its behaviour changes. For a refactor, link to the resulting files in reading order and give evidence for any claim of unchanged behaviour.
   - For a bug fix, first say what the user or system was trying to do, what should have happened and what happened instead.
   - For plans and research, show which assumption drives the recommendation and how a different answer would change it.

4. **Isolate any decision.** If the user needs to decide, ask the smallest question that resolves it. Give your recommendation when the evidence favours one, the main trade-off and what happens if they decline. Say which parts can go ahead independently. If nothing needs a decision, omit the approval request.

5. **Check against steps 1–4.** Can the user spot every consequential change and reject one choice without guessing what else it affects? Fix the first gap and repeat the check. If blocked, report the gap and stop. Otherwise stop when all checks pass.

## Examples

**Refactor.** “Both scripts reproduced the saved outputs with the shared loader. There’s a separate issue. Two runs use the same seed. I recommend rerunning one with a fresh seed. That costs one GPU hour. If you decline, we can keep the refactor but count only one independent run. Should I rerun it?”

**Manuscript.** “I corrected the sample size from 120 to 102 to match Table 1. I also suggest changing ‘caused’ to ‘was associated with’. The study shows a link but cannot establish causation. The remaining edits fix punctuation.”

**Revision.** “Since your last review, I’ve changed only the exclusion rule. It now keeps incomplete runs in the denominator, so the reported success rate falls from 90% to 81%. The approved scoring formula is unchanged.”
