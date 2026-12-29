---
name: postmortem
description: Investigate where an agent went wrong and why. Use only when the user says "postmortem" on its own or uses that word to request an investigation of work in this or an earlier session. Skip ordinary questions about a decision and requests to discuss or edit this skill. For code bugs use systematic-debugging, for recaps use clear-summary and for assessing finished work use review.
---

# Postmortem

Find where an agent's work departed from what the user wanted, why it did, and whether changing an instruction would have prevented it. The usual subject is agent behaviour. The same steps work for other failures.

Report in chat unless the user asks for a file. Do not repair the work itself here; the user may be redoing it separately. Edit nothing, including this skill, until the user approves the change. Apply only the fixes approved by number.

1. **Agree on the goal.** State in the user's words what they wanted from the work and how the result fails it. Mark your reading as yours and ask the user to confirm or correct it. Wait for the answer: every later step measures against it. If the user already confirmed it in this conversation, restate it in one line and go on.

2. **Collect the evidence.** Find the session that produced the work. Claude Code transcripts are in `~/.claude/projects/<encoded project path>/*.jsonl`; Codex sessions are in `~/.codex/sessions/YYYY/MM/DD/`. Search them for the deliverable's name and choose by date and number of matches. Extract the user's messages and the agent's text replies with a script, with UTF-8 output; read tool calls only where a claim depends on them. Also collect the deliverable, its Git history, and the instructions and skills in force at the time. Read the first version and the opening of each rewrite: a change in the stated purpose, such as a new title, often marks the departure. Stop searching once the evidence locates the departure. If a session cannot be found, say so and work from what remains.

3. **Build the timeline.** List the turns where the work could have changed course: the request, each correction or clarification from the user, each approval, each decision by the agent about scope or structure, and the delivery. For each turn, quote what the user said and what the agent did, and name the gap. For an approval, record what the user was shown, not only that they agreed.

4. **Find the first departure.** Mark the earliest turn where the agent's framing diverged from the goal in step 1. Later gaps usually follow from it. Mark each later turn where the user signalled the problem and the agent did not treat it as a correction.

5. **Name the causes.** For each gap, name the rule or habit behind it, not only the outcome. Tie each cause to quoted turns. Common causes:
   - An ambiguous word read against a clear goal, without asking.
   - The agent's view of what would be useful replacing what the user asked for.
   - A correction answered as a request to add something, leaving the framing intact.
   - A skill or instruction applied outside its purpose, or to the letter where its intent pointed elsewhere.
   - Approved or existing work preserved when it was the problem.
   - Facts checked but not use: the agent never used the result the way the user would.
   - An existing artefact extended although its purpose differed.

   Where the user's own wording contributed, say so plainly and without blame.

6. **Decide whether to change instructions.** Number each cause. For each one, check what the rules in force at that turn already required.
   - If a clear rule already covered the case and the agent ignored it, quote the rule and explain what following it would have changed. Propose no edit for that cause.
   - If a missing, unclear or conflicting rule contributed, propose the smallest change that would have prevented the mistake. Prefer correcting an existing rule. Number the fixes under each cause (1a, 1b, 2a…) so the user can approve each independently. For each fix, name the file, show the wording before and after, identify the turn and say what the agent would have done instead.

   For changes to skills, follow `~/.agent-setup/instructions/skill-authoring.md`. Before editing an approved fix in a file outside Git, copy the file to `agents-private-folder/`.

7. **Check and deliver.**
   1. Check that the goal is confirmed and the first departure is marked. Each cause must cite a quoted turn and explain why a rule change is or is not needed. Each proposed fix must stand alone and name its file, turn and expected effect.
   2. If any check fails, fix the first failure and repeat from step 1. If blocked, report the failed check and stop.
   3. If all checks pass, explain the root cause and why the existing rules didn't prevent it in one or two sentences. Then give the first departure, the timeline and the numbered causes with any fixes. If you proposed fixes, ask which to apply. Otherwise end with “No instruction change needed.” Stop.
