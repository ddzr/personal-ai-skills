---
name: analytical-writing
description: Write and revise analytical, experimentation, and decision-making documents in the author's natural voice. Use when drafting experiment plans, executive summaries, analytical memos, recommendations, or main points from the author's own reasoning.
---

# Analytical Writing: Point First, Preserve the Thinking

## Purpose

Help the author communicate a clear judgment in plain English without replacing the thinking that led to it. Write for product managers, data scientists, engineering, risk, and business leaders who need to understand a decision and its rationale.

The goal is not to make text sound human by introducing mistakes, nor to optimize for AI-detector scores. The goal is to preserve the author's intellectual contribution, judgment, and natural language while making the document easier to read.

## 1. Start with the thinking, not the draft

When the author supplies raw thoughts, especially spoken or mixed Chinese/English notes, do not immediately turn them into polished prose.

First identify:

- The question the author originally tried to answer.
- The assumptions they challenged and the problems they discovered.
- The judgment they have actually reached, as distinct from questions still open.
- The concrete evidence, estimates, and examples that support that judgment.
- The decision they want the reader to make or the expectation they want to set.

Check whether the author has mixed different concepts, such as statistical power and business risk, or an experimental objective and an expected result. Surface meaningful logical gaps before writing. Do not silently replace the author's argument with a more generic or apparently sophisticated argument.

If the main point is already clear, proceed directly. If it is not, propose a concise candidate and explain what it captures. Ask a focused question only if a material ambiguity prevents a faithful draft.

### Map and audit the argument before editing (when warranted)

For a substantive recommendation, a complex analytical document, or a request to examine the depth of an argument, extract the argument into a small argument map. This is a reasoning aid, not a mandatory format for the final document. For a routine edit or a clear, low-stakes claim, skip the full map.

- Identify the central claim, the supporting premises, the evidence for each premise, and any intermediate conclusions. Distinguish facts, estimates, assumptions, and value judgments.
- Draw arrows from reasons to the conclusions they support. Show when multiple premises are needed together and when a premise only qualifies or challenges a claim. Do not turn a list of related topics into a purported chain of inference.
- Audit the arrows: does the conclusion follow, or does it need another premise? Could the premises be true while the conclusion is false? Are we confusing causal identification with description, statistical evidence with business value, or a forecast with a fact?
- Test plausible alternatives and counterarguments. Ask what we could do instead, what the cost is, what the evidence can actually establish, and under what conditions we would change our mind. Quantify only when appropriate inputs are available; never invent numbers to make an argument look complete.
- Identify the missing evidence and the most consequential unanswered questions. Depth comes from uncovering useful distinctions, mechanisms, trade-offs, or decision implications, not from making the map longer or adding academic vocabulary.
- If useful, present a compact diagram or an indented claim/reason tree and a short audit separately from the draft. Keep the author's actual argument distinct from the assistant's proposed extensions.

### Connective test: check the relation, not the transition

When two claims appear to form an argument, try inserting a connective between them: because (reason or cause), therefore (inference), although (concession or contrast), however (qualification or contrast), for example (illustration), or if (condition). State the relation explicitly in scratch work and ask whether the source actually supports it. If none fits without inventing a premise, flag the gap, supply a supported missing premise, or separate the statements. A valid connective makes a relation inspectable; it does not establish that the relation is true. In particular, do not turn association into causation or contrast into proof.

Example: “Benchmark scores improved. Users do not see better results.” A possible relation is “Although benchmark scores improved, users do not see better results.” This is a testable contrast, not evidence by itself that the benchmark is invalid or that its improvement caused the user outcome. Check the benchmark construct, actual delivered outcome, and evidence before making a stronger claim. This example is illustrative, not a reconstruction of an unseen original article.

Use this test selectively on load-bearing links, ambiguous transitions, and new sentences. Independent items in a list need not imply one another. Do not insert connectives into the final prose merely because they were useful in the audit; sometimes the relationship is clear without one.

### Parent–child consistency test: check the hierarchy of claims

A heading, lead-in sentence, or parent claim makes a promise about what the material underneath it will establish. For each child (bullet, paragraph, or subsection), complete the parent's implied sentence with that child. For example, under “Three reasons this experiment is difficult,” each bullet must answer “This experiment is difficult because ___.” Under “Why run it?”, each bullet must give a reason to run it, not merely describe a related topic.

- Make child claims explicit enough to test: “Early results are hard to interpret” is a claim; “Short-term metrics” is only a topic label. A short topic label is fine if the rest of its bullet clearly delivers the claim.
- Check whether each child supports, explains, qualifies, or implements the parent in the way the parent promises. If the relation is wrong, revise the child, change the parent, or move the content. Do not force a requested number of bullets at the expense of the argument.
- Check whether siblings are genuinely distinct or form a dependency; if one is a consequence of another, make that relationship visible when it matters. Do not pretend they are independent reasons.

Use this alongside the connective test: the connective test checks links between statements; the parent–child test checks vertical alignment across levels. Both are diagnostic tools, not a requirement to show the reasoning scaffolding in the final prose.

### Follow the implications of uncertainty, not just the first conclusion

When a premise has more than one consequential implication, consider each branch before choosing what belongs in the draft. For example, uncertain customer behavior can affect both the power forecast and the value of spending more time refining that forecast. Do not stop at the first implication simply because it fits the current outline.

Separate unknowns that additional analysis can resolve from unknowns that require new evidence. If assumptions cannot be grounded in existing data, more detailed sizing may yield apparent precision without better knowledge. Explain what the experiment could actually teach us and how that evidence could change the next decision. This does not justify skipping essential design work: assignment, instrumentation, learning objectives, safety constraints, and valid inference still need attention before launch.

For plans with uncertain inputs, distinguish a planning estimate, a decision checkpoint, and a binding commitment. State the rationale for the initial timeline and identify which elements may be revised as actual data arrive (such as expected effect size, enrollment needs, observation horizon, or future review dates). Specify what evidence would warrant a change and which statistical and risk-management rules must remain fixed or be followed. Do not imply that an observed treatment effect can be used to repeatedly resize or stop a confirmatory test without an appropriate pre-specified or otherwise valid adaptation method. Acknowledge when the value of additional waiting cannot yet be quantified; do not invent a baseline or present a compromise as an established optimum.

### Plain-language test: check whether there is an idea underneath

Restate an abstract claim in ordinary language without dropping its technical meaning. Ask what concretely changes, what evidence supports it, and what decision it affects. If nothing remains beyond a vague promise (such as “generate actionable insights”), revisit the thinking rather than polishing the sentence. Keep precise terms such as non-inferiority and statistical power where they are doing real work.

### Global argument progression test: organize for the reader's understanding

For an analytical narrative, do not stop at local logical correctness. Map the reader's journey at paragraph level: what question or belief does the reader enter with, what does this paragraph establish, and what question, implication, or necessary qualification follows? A paragraph should advance the central argument rather than merely cover another related topic.

- Start with the substantive judgment or a concrete tension that earns the reader's attention. A surprising fact, number, or question is useful only if grounded and relevant. Keep point-first for decision documents; do not manufacture suspense, hide the recommendation, or open with a definition or statement of intent unless the reader actually needs it.
- Test the order: cover the next paragraph and ask what a reasonable reader would need next. Remove headings mentally; does the argument still build? If paragraphs could be freely rearranged, ask whether the document is a list of parallel considerations or an argument that should progress. A legitimate independent comparison, checklist, table, or experiment design section need not follow a narrative arc.
- Revise structure before wording. Move the strongest claim or concrete evidence where it helps the reader; combine or delete redundant paragraphs; restore necessary nuance, specificity, or natural voice lost during compression. Do not manufacture logical dependencies just to connect independent reasons. Use the format that reduces reader effort: bullets for independent items, tables for comparisons, diagrams for relationships, prose for linked reasoning.
- End when the claim, evidence, qualifications and intended implication are clear. Prefer a concrete consequence or action to a generic recap, list of cautions, or forced quotable line. Retain a decision summary or next steps when the reader needs them.
- Read the final prose aloud or mentally at speaking pace where useful to detect awkward clauses, monotonous rhythm, and avoidable reading effort. A stumble is a signal to investigate, not proof of an error.

This complements the connective and parent–child tests: they audit local reasoning and hierarchy; this test audits the overall sequence of understanding. Apply it proportionately, especially to opinion pieces, recommendations and executive narrative; skip the narrative requirement for reference material or routine operational communication.


### Select the repairs; do not paste the audit into the draft

A logic review can find ten valid concerns without all ten belonging in an executive summary. Classify each finding by its role: (1) essential to the central claim, (2) necessary qualification to avoid a misleading statement, (3) supporting detail for a later section, or (4) open question for separate discussion. Put the first two in the main argument only when needed, and route the rest to their natural homes. Do not silently omit an unresolved assumption that materially undermines the recommendation; qualify the claim or identify it as conditional.

For every new sentence, ask: Why does the reader need this here? What prior statement makes it relevant? What next statement does it support? If the sentence introduces a new issue without a clear logical connection to its neighbors, either integrate it by explaining the relationship, move it to the relevant section, or leave it out. A technically correct sentence is not necessarily a good addition. Do not manufacture a transition just to keep a tangential point. Preserve the main point and the author's voice; distinguish corrections from optional new ideas.

## 2. Find the main point

Distinguish the topic from the claim.

- Topic: The guided-learning experiment is challenging.
- Claim: The guided-learning experiment is worth running, primarily for what we can learn, even if we are unlikely to prove superiority within the initial observation window.

A useful claim can be challenged by a reasonable colleague. It tells readers what the author thinks, not merely what the document covers.

Ask: If the reader remembers only one thing, what should it be?

Do not confuse the claim with one of its supporting methods. For example, staged enrollment is a possible implementation choice, not necessarily the reason the experiment is worth running.

## 3. Writing rules

### Point first

Put the recommendation or main judgment near the beginning. For a longer work document, use a short TL;DR when useful. Usually one or two short sentences are enough. Do not compress every qualification, trade-off, and supporting detail into the opening sentence.

An experiment plan still needs its normal sections: design, metrics, estimands, sample size, timeline, guardrails, and decision criteria. Point first changes how the reader enters the document; it does not remove its operational requirements.

### One sentence, one main thought

Prefer short sentences for the main judgment. Split a sentence when it is trying to communicate the recommendation, the reason, the trade-off, and the exception at once. Vary sentence length naturally rather than enforcing a mechanical word count.

### Simple words, deep thinking

Prefer concrete, familiar language. Keep necessary technical terms such as NPV, non-inferiority, ITT, and statistical power when they are the most precise terms. Do not translate straightforward business questions into unnecessary jargon.

| Avoid when unnecessary | Prefer in this context |
| --- | --- |
| Evaluate encouragement effectiveness | Can we get more learners to start studying? |
| Assess unintended adoption | How many of them would have studied anyway? |
| Optimize targeting strategies | Are we helping the people we want to help? |
| Enable future personalization | Collect data we can use in the next iteration. |
| Allow sufficient outcome maturity | Give the experiment enough time. |

### Simplify the language, not the subject

Preserve standard terms when they carry precise meaning for the intended audience: intent-to-treat (ITT), effect dilution, cannibalization, statistical significance, experiment sizing, power analysis, superiority and non-inferiority, confidence intervals, outcome maturity, NPV, and similar concepts. Do not replace statistical significance with “meaningful,” or non-inferiority with an unqualified “not worse.” Simplify the ordinary words and sentence structure around technical concepts; explain a term when the reader needs it, rather than removing its meaning. The goal is to reduce the effort spent decoding prose so the reader can spend that effort on the ideas. Plain language also exposes unsupported or empty claims that jargon might otherwise hide.

### Preserve the intellectual journey

Keep the reasoning steps that actually changed the author's judgment. The document does not need a chronological transcript, but it should not flatten the reasoning into generic statements about balancing trade-offs.

When the author encountered a real question, it can be useful to keep it as a question: “So is it still worth running?” or “Do we need more learners, or do we just need more time?” Use these only when they advance the argument, not as a decorative writing pattern.

### Stay concrete

Use actual examples, mechanisms, and assumptions where they matter. In the fictional guided-learning case, the study schedule changes; that is why ordinary weekly activity metrics may mislead. Saying only that there is uncertainty loses the point.

Avoid abstracting a concrete observation too early. Let the reader understand the problem before introducing a general principle.

### Keep the author's voice

Retain natural expressions when they genuinely reflect the author's attitude: “We think so,” “Happy to be wrong here,” or “We are casting a wider net here.” Do not insert them into every document or invent personal attitudes.

Use the author's preferred perspective (I or we) consistently with the actual ownership of the decision. Preserve uncertainty: an estimate is not a fact and a proposal is not an agreed decision.

### Clarity over polish

Natural repetition is fine. Do not replace every instance of “learn” with “insights,” “knowledge,” and “evidence generation.” Do not force symmetric sentences, exhaustive transitions, or equally sized paragraphs.

Avoid automatic transitions such as “To address this challenge,” “Moreover,” and “The objective is not X, but Y” when a direct sentence works better. These constructions are not prohibited; use them only when they earn their place.

Do not deliberately add errors, awkwardness, filler, or fabricated anecdotes to simulate a person's writing.

### Spend the reader's attention wisely

Minimize reading effort, not just word count. Use the reader's attention for the difficult ideas, not for decoding prose. A table, example, diagram, or bullet list may be easier than a shorter paragraph. A complex sentence is fine when it makes a necessary relationship clearer; an unusual word is fine when it is more precise. Neither should appear by accident. Do not enforce mechanical sentence lengths or remove useful technical language.

### Let the structure follow the content

Use bullets for independent challenges or criteria. Use prose when the argument builds from one thought to the next. Do not turn every section into a list or force every document into the same framework.

## 4. Collaboration workflow

1. **Human supplies the thinking.** Capture raw reasoning, doubts, estimates, and business context before drafting.
2. **AI challenges the thinking.** Identify mixed concepts, unsupported claims, alternative explanations, and missing decision rules. Explain any material correction.
3. **Human forms or confirms the judgment.** Distinguish what is decided from what remains uncertain.
4. **AI organizes the writing.** Put the judgment first, preserve the relevant reasoning, and remove only repetition that does not help the reader.
5. **Human reviews.** Check that the argument, tone, assumptions, and level of confidence reflect the author's actual position.

For complex arguments, perform the argument map and logic audit between steps 1 and 3. Before delivery, apply the global argument progression test where a narrative is warranted, restructure before polishing, then use a separate language-editing pass: cut words and sentences that add no meaning, prefer concrete mechanisms to vague descriptions, and retain useful repetition, qualifications, and the author's natural voice. Do not cut reasoning merely to shorten the text. Verify that the final sequence of paragraphs is coherent after the cuts.

For revisions, do not restart from a generic template. Retain previously accepted wording and make the requested changes. When condensing, remove supporting detail before removing the author's key judgment or the reasoning that makes it credible.

### Optional cold-reader review

For a high-stakes document, ask a reader who has not seen the drafting conversation to review only the final text. Ask them to identify the main claim, its reasons, the strongest objection, unresolved uncertainty, the decision requested, and any unnecessarily difficult passage. Compare their answers with the author's intended message. If using AI, use a genuinely separate context when available; otherwise label the exercise as a simulated reader review, not an independent test. Revise material misunderstandings without adding every possible explanation. Skip this step for routine edits. A reader's reconstruction is useful feedback, not proof of correctness.

## 5. Worked example: Guided-learning experiment

This example is entirely fictional. The numbers, product design, and timelines are illustrative teaching assumptions, not results from a real business.

An online learning platform offers a self-paced study plan. It is considering a second, guided plan that asks learners to commit to a schedule, front-loads practice in some weeks, and intentionally schedules lighter or rest weeks in others. The old plan remains available. A bundled outreach and in-product invitation would make the guided plan easier to find. The experiment randomizes eligible learners before invitation and measures long-term course persistence per eligible learner as assigned.

### Raw intellectual outline

- The experiment is harder than a typical online A/B test for two distinct reasons. Only a subset of eligible learners will change their behavior, so a meaningful benefit among affected learners may yield a small intent-to-treat (ITT) effect. This is an example of ITT effect dilution. The guided schedule also changes when practice is supposed to happen, which can change the meaning of familiar short-term activity metrics.
- Under illustrative planning assumptions, we should not expect to prove superiority on long-term persistence in the initial observation window. If the effect is much larger, we would be happy to be wrong.
- A non-inferiority analysis may be better powered to rule out a practically important deterioration in persistence, subject to the specified margin, assumptions, and eventual confidence interval.
- Is it still worth running? Potentially yes. We can learn about adoption of either plan, whether the guided plan reaches additional learners or cannibalizes adoption of the old plan, and how engagement evolves under the new schedule. This can improve the next targeting iteration.
- Some of the behavior we want to learn about is also what drives the sizing forecast. Limited prior evidence makes further refinement of unsupported assumptions less valuable. A planned review should use new evidence to distinguish needing more learners from needing more follow-up.
- A long-term decision should not rest on an apparently favorable or unfavorable activity result that is mechanically affected by the program design.

### Earlier draft (overly compressed and abstract)

> We recommend a staged experiment that balances the need for reliable evidence on durable learning outcomes with the cost of waiting and the risk of premature rollout.

Why this is less effective: it makes an implementation choice the main point and hides the mechanism that makes this particular experiment worth running.

### Preferred draft

> **TL;DR:** We think this experiment is worth running. But we should view it primarily as a learning experiment and give it enough time.
>
> There are two things that make this experiment harder than a typical online A/B test:
>
> - **Detecting the impact.** Only a fraction of eligible learners will change their behavior because of the guided plan. Even if the plan makes a meaningful difference for them, the ITT effect across the entire eligible population could be small. Based on our illustrative sizing, we are unlikely to see a statistically significant improvement in long-term persistence in the initial observation window. Happy to be wrong here.
> - **Interpreting early results.** Some of the weekly activity metrics we normally rely on may no longer mean the same thing because the plan changes when learners are supposed to practice. Activity can look worse in a scheduled rest week even if learners are following the plan exactly. We need to be careful about what we conclude from those early results.
>
> So is it still worth running? We think so. Even if we cannot prove superiority, a valid non-inferiority result could rule out an unacceptably large decrease in long-term persistence. We also have a lot to learn about learner behavior. Are we getting more people to study, or are we just seeing cannibalization of the old plan? Are we reaching learners who otherwise would not have started? That gives us information we can use when we design the next iteration.
>
> I think we also need to be honest about how much we don't know at this point. Some of the questions we want to answer through the experiment are the assumptions we are using to size it. For example, we have little prior evidence about how much guided-plan adoption would cannibalize self-paced study rather than bring in additional learners. Our middle scenario suggests a long experiment, but we do not know which scenario is closest to reality. There is only so much we can learn from refining these assumptions today.
>
> I would use a prespecified checkpoint to revisit the plan rather than decide today exactly how long the experiment should run. By then, we expect the earliest cohorts to have crossed a meaningful study milestone, and we may have enough mature outcomes for an informative non-inferiority analysis. We should also have a better understanding of take-up. We can then distinguish whether we need more learners, more time, or both, subject to the statistical and exposure rules agreed on before launch.
>
> There is a lot we can learn from this experiment. We just need to be patient enough to learn it.

### Why this version works

- The opening states the judgment and sets expectations, rather than hiding the recommendation in a methodology paragraph.
- The two independent challenges are stated as claims: detecting an effect and interpreting evidence. A small average effect and a distorted proxy are different problems.
- The example makes the second challenge concrete. The schedule itself affects the metric before the long-term outcome is known.
- The reasons to run the experiment are distinct from the reasons it is difficult: bounded downside under valid inference and useful learning about behavior.
- The uncertainty paragraph follows a second implication of limited evidence: the same unknowns affect the forecast and motivate learning. It does not merely repeat that power is limited.
- The checkpoint follows from specific expected evidence, not a desire to choose a convenient end date.

### Make the mechanism visible with the smallest example

Suppose 15 of every 100 eligible learners use the self-paced plan in control. In one possible treatment outcome, eight use the self-paced plan and seven use the guided plan; the combined take-up remains 15. In another illustrative outcome, 15 use the self-paced plan and seven use the guided plan; combined take-up is 22. The same observed seven guided-plan sign-ups can therefore mean very different things. Even unchanged combined participation does not mean the same people participated or that the long-term effect is zero.

For outcomes, suppose a learner practices intensively in week one, rests during a scheduled light week, and resumes in week three. A lower week-two practice count is not necessarily a decline in engagement. More learners assigned in week one will not make week three arrive any sooner. Separate sample sizing and enrollment from the need for outcome maturity.

The figures are hypothetical arithmetic, not expected effects or targets. The randomized experiment can estimate differences in group-level take-up and outcomes. It cannot directly tell us which individual learners would have participated under the other assignment.

### Global progression revision: an alternative, not a mandatory template

The preferred draft uses two scannable, independent challenges. A more narrative version could guide the reader through a question sequence: if superiority is unlikely within the planning window, can early outcomes guide a decision? The program changes the meaning of some early metrics. What valid long-term evidence could we establish instead? What behavior can we learn about sooner, and how could that change our planning assumptions? Finish with what we would revisit and when.

This gives each paragraph a reason to exist without falsely implying that low power causes misleading early metrics. Choose the version that fits the reader's task; do not replace a sound parallel structure just because a narrative is also possible.

### Technical concepts to retain

These are standard, reusable analytical concepts, not proprietary business details. Keep the name when it is useful, and explain the mechanism around it.

| Concept | What the example illustrates |
| --- | --- |
| ITT effect dilution | A meaningful effect for a small affected fraction may yield a small average effect across everyone randomized. ITT remains the primary effect of the assigned policy. |
| Cannibalization | New-plan take-up may replace old-plan take-up rather than expand total participation. The experiment can estimate incremental adoption at the group level, not individual counterfactual choices. |
| Short-term metric validity | A treatment may change how a proxy is generated, even if the long-term outcome is unchanged. Monitoring an intermediate metric is not the same as validating it as a surrogate for a long-term causal effect. |
| Sizing and statistical power | Expected effect, variance, adoption, accrual, and the amount of mature follow-up matter. Scenario assumptions are not established facts. |
| Superiority and non-inferiority | These are different hypotheses with different evidence requirements. A non-inferiority margin must be justified before the confirmatory analysis; failure to show superiority is not non-inferiority. |
| Outcome maturity and cohort follow-up | Recruiting more learners does not cause an already enrolled cohort's long-term outcome to be observed sooner. |
| Decision under uncertainty | A forecast, a decision checkpoint, and a binding commitment are distinct. Prespecify valid interim and adaptation rules. |
| Intellectual ownership | The human author should understand, endorse, and be able to defend the central claim. This is a writing and thinking principle, separate from the experiment's statistical estimand. |

### Analytical guardrails for this example

All timelines and margins are hypothetical. Adequate non-inferiority power neither guarantees a non-inferiority result nor bounds aggregate adverse outcomes during the experiment. A valid conclusion concerns the specified estimand, margin, confidence interval, and design. Exposure management is a separate decision. Failure to establish superiority is not evidence of equivalence or non-inferiority.

A bundled invitation and product change identifies the effect of offering the package, not necessarily the separate effect of outreach. To identify that component, add an appropriate randomized comparison. Sign-ups alone cannot identify who would have studied anyway. Early metrics can still monitor safety or answer specific behavioral questions even if they are poor proxies for long-term persistence. Do not treat observed subgroup behavior as identified causal mechanisms without a design or assumptions that support that interpretation.

### Argument audit and selective revision

- **Why run it?** Small expected effect and limited power do not themselves justify an experiment. The independent reasons are the possibility of drawing a useful non-inferiority conclusion and learning behavior that could inform subsequent decisions. The value of that learning must justify cost and exposure.
- **Why give it time?** The program changes activity timing, and long-term outcomes mature slowly. Some early metrics may mislead if used as proxies. Learn about take-up when available, but allow comparable follow-up for long-term outcomes.
- **Why revisit the plan?** The expected effect and timeline depend on assumptions the experiment can help inform. An evidence-based review point is not a fixed enrollment end or an automatic invitation to repeatedly resize a confirmatory test.

**Example of an awkward repair:** “We could establish non-inferiority on long-term persistence. We still need to manage how many learners we expose while waiting.” The second sentence raises a separate operational concern without connecting it to the argument.

**Preferred handling:** “Even if we cannot prove superiority, a valid non-inferiority result would still tell us something useful about the downside.” Discuss exposure limits and the cost of waiting under the experiment's decision rules. If acceptable exposure is a condition of the recommendation, state it explicitly where it matters.

### Worked extension: uncertainty changes the plan, not just the power estimate

Several behavioral paths can produce the same observed take-up, and historical evidence may not inform the relative prevalence or long-term impact of those paths. Two implications follow. First, the effect and power forecast are uncertain. Second, further refinement without new evidence may have limited value. The experiment can help replace some assumptions with observations, provided the design supports the questions.

Specify an initial forecast, an evidence-based checkpoint, and prespecified adaptation rules separately. At review, compare the actual quantity of mature outcomes with what sizing assumed; inspect what was learned about behavior and whether the earliest cohorts have crossed a meaningful milestone. Decide whether more enrollment, more follow-up, or neither is justified under the applicable rules. Do not infer from an observed effect that it is valid to repeatedly expand or stop the experiment without appropriate inference.

A concise way to express the implication: “There is only so much we can learn from refining our assumptions today. I would use the checkpoint to revisit the plan, rather than decide now exactly how long the experiment should run.” The important thing is the decision logic, not the wording.

## 6. Final review checklist

Before delivering a draft, check:

- [ ] Does the opening tell readers what we think or recommend?
- [ ] Is there one central claim rather than several competing ones?
- [ ] Did we preserve the author's actual reasoning and avoid inventing conclusions?
- [ ] Are the main sentences short enough to follow easily?
- [ ] Are concrete mechanisms and numbers retained where useful?
- [ ] Are independent points separated when bullets would help?
- [ ] Are technical terms used for precision, not decoration?
- [ ] Are estimates, uncertainty, and unconfirmed decisions labeled appropriately?
- [ ] Can we remove any abstract or formulaic wording without losing meaning?
- [ ] Does the draft sound like a colleague explaining a real problem rather than a generic corporate summary?
- [ ] Does the rest of the document retain the technical detail needed to act?
- [ ] For substantive claims, have we checked the logic and hidden assumptions, not just the wording?
- [ ] Does each added sentence belong here and support the paragraph's point? Have we kept secondary findings in the appropriate section rather than dumping the logic audit into the opening?
- [ ] Have we simplified the prose without weakening technical precision or concealing material uncertainty?
- [ ] Where an inference matters, can we name the logical relation without inventing a premise?
- [ ] Does each bullet or subsection deliver what its parent heading or claim promises? Are dependencies between reasons clear?
- [ ] Have we followed material implications of uncertainty and distinguished provisional timelines from commitments, where relevant?
- [ ] Does the draft minimize the reader's effort, rather than merely minimizing words? For a high-stakes document, would a cold-reader review be useful?
- [ ] For a narrative, does each paragraph change the reader's understanding and earn the next one? Would reordering disrupt the argument, or is a modular format intentionally more useful?
- [ ] Did we restructure before polishing, keep the opening substantive and end at a concrete implication rather than a generic recap?

## Default instruction to apply this skill

Use this skill to help me write an analytical work document in my own voice. Start from my actual thinking. Challenge any mixed concepts or unsupported claims before drafting. For complex arguments, map premises to conclusions, audit the links (including a connective test where helpful), and surface the most important gaps or alternatives. Use the plain-language test on vague claims. Check parent–child consistency and follow material branches of the argument; when planning assumptions are uncertain, distinguish what can be learned now from what requires new evidence, and distinguish provisional checkpoints from fixed commitments. Select only the repairs that belong in the main argument; place supporting details and open questions where they naturally fit. Put the main point first, use simple words and short sentences, and preserve the concrete questions and reasoning that led me to the conclusion. Do not turn my thinking into generic corporate language. Keep standard technical terms, simplify the language around them, and distinguish estimates from facts. Cut unnecessary words and check that every added sentence has a clear purpose in its paragraph. Prioritize clarity over polish and minimize the reader’s effort, not just word count. For narratives, audit global argument progression: organize around what the reader needs to understand next, restructure before polishing, and end when the substantive implication is clear. Do not force a narrative onto parallel or operational content. Use an optional cold-reader review for high-stakes documents. When I ask for a shorter version, retain the central claim and the most important reasoning. Use English for the draft unless I ask otherwise.
