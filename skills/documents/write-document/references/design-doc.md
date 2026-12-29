# Write a design doc

Write for an engineer who knows neither the project nor the conversation. Give them enough context to build the design, verify the result, and make the remaining implementation choices within the agreed scope.

## Work one section at a time

1. Start with Problem. When resuming or revising a doc, carry forward confirmed sections and start with the first section that needs agreement.
2. Present the current section. Show how its conclusions follow from evidence or an earlier agreed point. At Approach, make the technical recommendation and explain its consequences. The user settles intent, scope, and acceptable outcomes. Ask them to decide a trade-off only when it changes those outcomes or depends on a preference only they can supply.
3. Ask one focused confirmation question. For Problem, for example, ask “Does this cover who is affected, what causes the failure, and what happens as a result?” Treat a section as confirmed only when the user explicitly agrees. Wait for that agreement before drafting or discussing the next section.
4. If the user requests a correction, present the revised section and ask for confirmation again. If new evidence changes an agreed premise, return to the earliest affected section and reconfirm the conclusions that depend on it.
5. Continue in document order through Appendix. After the user confirms Appendix, write Summary and present it for confirmation. Once the user agrees, assemble the document with Summary first and run the final checks before handoff.

## Document order

1. **Summary.** Write this last, using three short paragraphs drawn from the body. In the first, say what is wrong, who is affected, and why it happens. In the second, state what will be true when the work is done. In the third, explain how the chosen approach gets there, the main trade-off it entails, and the first build step.
2. **Problem.** Introduce the affected people or systems and enough of today's workflow to follow one concrete case. Describe the trigger, observed behaviour, root cause, and consequence. Identify separate problems as P1, P2, and so on. Support causal claims with evidence. If a cause is uncertain, say what is known and what evidence would distinguish the explanations. Keep proposed fixes out of this section.
3. **Requirements.** Number the outcomes R1, R2, and so on. For each, cite the P number that gives rise to it and state an observable pass condition someone could test. Use the situation, action, and expected result when helpful. Keep the means of implementation open. Name plausible adjacent outcomes the project excludes and give the reason for the boundary.
4. **Clarifying questions and answers.** Group questions by who can answer them. Put questions about users' workflows and expected behaviour under **For users**. Put questions about policy, priorities, and acceptable trade-offs under **For the business**. Use only the groups that apply. Check existing evidence first and resolve engineering questions through investigation. Pair each material question with its answer, the basis for that answer, and what it settles. Ask and wait for any missing user or business decision. If no clarification is needed, say so in one line and confirm that the section can close.
5. **Approach.** Describe the chosen option at system level and walk through how it satisfies the requirements. Compare credible alternatives against the same constraints. Explain what each rejected option does well, why it loses here, and what cost the chosen option accepts. Include the relevant boundaries, interfaces, data flow, or failure behaviour when they change the decision. A small diagram can replace a long description.
6. **Proof of concept.** Include a proof of concept only when a question that affects the approach cannot be settled on paper. If none is needed, say so in one line and give the reason. When one is needed, name the requirement at stake, state the question, describe the test, and specify in advance which result would change the approach.

   When the proof of concept includes UI elements, embed or link a visual, interactive prototype so the reader can try an action and see how the affected views respond. For example, a reader could cancel an order and inspect both the packer's pick list and the supervisor's assignment view.

   For a proof of concept without UI elements, consider which presentation best explains the result. A table can compare expected and observed behaviour across cases. A graph can show where response time crosses a threshold as load increases. Use a visual when it helps the reader judge the outcome. Identify any simulated behaviour in either kind of test.

   Run the test and record the observed result and what it establishes before finalising Build steps. If the result rules out the approach, return to Approach, revise the recommendation, and get explicit agreement before continuing. If the test is inconclusive, resolve the question before proceeding.

7. **Build steps.** Number the steps in dependency order. For each, cite the R numbers it serves, identify what the engineer changes and where, and give the check that shows the step worked. Include prerequisites or migration behaviour when they affect how someone builds or ships the change. Omit time estimates. Add a difficulty estimate only when the reason helps the implementer.
8. **Appendix.** Put supporting evidence, code excerpts, prototype links, or detailed measurements here. Refer to each item where it supports a claim. Keep the conclusion and enough evidence to understand it in the main text. When all evidence already fits next to its claims, keep the appendix to a line.

## Graphs, tables, and diagrams

Start with the question a reader will have at that point in the document. Include a visual only if it makes the answer easier to see. Place it beside the claim or decision it supports and use the caption to point out the finding. If a sentence answers the question just as clearly, use the sentence. Omit visuals that merely decorate a section or repeat the surrounding text.

Let the evidence determine placement. A graph belongs in Problem when it shows where performance falls below a requirement, or in Approach when it explains why one option wins. A table can help readers compare cases in Requirements, weigh trade-offs in Approach, or match build steps to acceptance checks. A diagram can show which component owns a decision when that relationship is hard to follow in prose. Keep detailed measurements in the Appendix when only the finding is needed in the main text.

## Before calling it finished

Run these checks in order. At the first failure, fix it, reconfirm any substantive change with the user, and restart at check 1. Deliver the document once all checks pass on the same version.

1. **Trace each requirement.** Every requirement must come from an agreed problem. Every requirement must have a build step that delivers it and a check that would detect its absence. Every build step must serve a requirement. Read what the linked items actually say. For example, adding a download button leaves the accuracy of the downloaded totals untested.
2. **Check the length.** Keep the whole document, including the appendix, within **5 pages for a short project** or **10 pages for a larger one**. Check the rendered or print layout when available. Cut repeated context and link bulky evidence before cutting decision rationale or acceptance checks.
3. **Test the handoff.** Ask the user before starting a subagent. If they decline, reread the document yourself as that engineer, answer the question below, and say that no fresh agent checked it. If they agree, give a fresh agent only the assembled document, including its appendix. Start it without conversation history and instruct it to use no outside sources. Ask “You are the engineer who will build this. What would you still need to know before you could build it and verify that it works? List each unanswered question and the decision or step it affects.” If a missing answer affects what to build or how to verify it and the doc gives the engineer no basis for deciding, the check fails. Leave routine implementation choices to the engineer. On each pass, use a fresh agent for the current version.
