---
name: handover-prompt
description: >-
  Use when the user wants this conversation's work carried into a prompt for
  another chat or agent: "give me a prompt", "write a handover", "brief a new
  session on X". Not for image prompts, unrelated prompts, or editing a prompt.
---

# Handover prompt

Write one new prompt that stands on its own. Use the whole conversation as the source.

## Choose the scope

1. If the user named a question or topic, use it and go to Quick checks.
2. If they have not picked a scope, list every thread as a numbered one-line summary. Add a last item, "General: a broad handover; you add tasks below". Ask them to reply with one or more numbers and any tasks or notes. Stop and wait.
3. On their reply, use every topic they picked. If they picked General, end the prompt with an empty Tasks: line.

## Quick checks

1. Check facts that affect the next action when they can be confirmed directly and cheaply. Examples include whether a file or repo exists, the installed version, and whether a remote is ahead after a fetch the user allows.
2. If a check would take real investigation, needs access you lack, or fails, skip it. Put the claim and what remains to verify under Unverified. Continue with the next fact.
3. If the reader will work on the same machine, give exact paths for files they can open there. If the reader has no file access, include only the excerpts they need. State what is missing and replace secrets with placeholders.

## Draft and return the prompt

1. Put the task first. Add the goal, current facts and results, decisions and reasons, failed approaches, and open work. Use the latest decision if the user changed their mind. Distinguish proposals, claims you could not check, and conflicts from agreed facts.
2. Check the draft against this list.
   - [ ] Covers the selected topics and preserves the user's constraints.
   - [ ] Names the next task, records skipped checks, and uses paths for accessible files.
   - [ ] Omits secrets and gives a reader enough context to act.
3. If a check fails, fix the draft and repeat step 2. If a missing fact cannot be checked quickly, use Unverified and repeat step 2. When all checks pass, continue.
4. If the user named an output file, write the prompt there, give the path in chat, and stop. Otherwise return the prompt as one fenced block and stop.

```
<Task and desired result>

Context: <minimum background>
What matters to me: <intent, standards, constraints>
Known: <facts, decisions, reasons>
Ruled out: <approach and reason>
Unverified: <claims to check before acting>
Source material: <paths or essential excerpts>
Open: <questions and next steps>
```
