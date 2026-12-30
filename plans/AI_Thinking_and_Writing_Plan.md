# AI-Assisted Thinking & Writing — Living Plan

**Version:** 0.3 (public edition)  
**Purpose:** Build a personal system for thinking originally, developing defensible points of view, and communicating them efficiently with AI — without outsourcing the abilities that make the author an independent thinker.

This is the master plan and index for the initiative. It records our decisions, existing skills, proposed skills, experiments, and open questions. It is intended to be updated across chats, not rewritten from scratch each time.

## 1. Our current philosophy

A readable article is not necessarily a good article. Polished expression cannot substitute for a substantive idea. A good analytical article should deliver something the intended reader did not already know, understand differently, or have a reason to act on.

Four dimensions are related but should be evaluated separately:

| Dimension | Question |
| --- | --- |
| Readability | Can the intended reader understand it with little unnecessary effort? |
| Information density | Does each part earn the reader's time? |
| Intellectual value | Does it offer a useful claim, distinction, explanation, synthesis, or decision implication? |
| Intellectual ownership | Does the author actually understand, endorse, and have the ability to defend the central claim? |

Originality is relative to a benchmark: a generic AI answer, the intended reader's existing knowledge, or the relevant literature. A claim can be new to us or useful in a particular business context without being new to the world. Novelty is not evidence of correctness.

**Do not confuse smoothness with clarity.** Use a table, diagram, bullets, formulas, or prose according to the structure of the idea. A table may communicate a comparison better than paragraphs. Avoid unnecessary transitions, long narrative, exhaustive lists, and overly compressed language that removes essential reasoning. Optimize for the reader's understanding per unit of effort, not word count or a human-sounding appearance.

## 2. Skill portfolio and status

| Skill | Status | Purpose | Deliverable |
| --- | --- | --- | --- |
| Analytical Writing | Existing, evolving | Express an author's actual argument clearly, concisely, and precisely | [Full skill](../skills/analytical-writing/SKILL.md) |
| Analytical Writing Lite | Available, first edition | Turn rough notes into clear prose while preserving the author’s voice | [Lite skill](../skills/analytical-writing-lite/SKILL.md) |
| Thinking & Discovery | Planned | Develop and challenge ideas through purposeful human–AI back-and-forth | Draft skill, then test on real problems |
| Intellectual Review | Planned | Check contribution, correctness, usefulness, ownership, and readiness to write | Draft skill, with baseline experiment and review rubric |
| Deliberate Writing & Thinking Practice | Proposed optional practice module | Protect independent retrieval, synthesis, argument formation, and expression | Training protocol; decide later whether a standalone skill is useful |

### 2.1 Analytical Writing — existing

Current reference: [Analytical Writing (full)](../skills/analytical-writing/SKILL.md). Consult the current repository version before changing either skill. This plan does not replace the operational skill instructions.

What it already covers:

- Start from the author's thinking, not a generic draft. Identify the question, judgment, assumptions, evidence, and intended decision.
- Argument mapping and logic audit where complexity warrants it; connective test and parent–child consistency; distinguish causation, description, forecasts and facts.
- Follow each material implication, especially uncertainty, and distinguish provisional checkpoints from fixed commitments.
- Point first; simple language without losing technical precision; preserve concrete examples, author voice, relevant qualifications and the reasoning that changed the author's judgment.
- Minimize readers' cognitive effort: bullets for distinct reasons, tables for comparisons, prose for a genuinely sequential argument. Remove irrelevant details rather than blindly forcing coherence.
- Optional cold-reader test: can a separate reader reconstruct the claim, reasoning, and requested decision?
- Global argument progression: for narrative, organize around the reader's successive questions and changing understanding; structure before polishing; start with a substantive point and end at the concrete implication. Do not force narrative sequencing onto valid independent sections or tables.

Worked example: a fictional guided-learning experiment. It documents why ITT effect dilution, cannibalization, shifted short-term metrics, and uncertain sizing assumptions change expectations and planning. It distinguishes learning objectives, superiority/non-inferiority, exposure management, and revisiting the plan when data arrive. All example details are illustrative; no real results are asserted.

**Further improvement (not yet implemented):** explicitly distinguish readability from intellectual contribution; make format choice and reader-effort tradeoffs explicit; do not require every document to present a novel idea (e.g., operational notes, status reports and summaries have different jobs). Avoid repeating the logic audit in the main document. Do not optimize for AI detector scores.

#### Analytical Writing Lite

Use `analytical-writing-lite` for a compact drafting or editing pass. The full version above remains available with its original examples and detailed review methods.

The author wants the writing to keep its 神韵. Look for what the author noticed, where they pushed back, and how sure they are. Keep a phrase when it feels right in this piece. A favorite passage sets no quota for questions, asides, or short sentences. Give the reader a small concrete example when it makes a distinction easier to see.

Next, compare both versions on fresh notes and ask which lines the author would keep. Test a substantive decision memo, an experiment update, and a small edit, rather than treating one example as conclusive.

### 2.2 Thinking & Discovery — to build

Goal: use AI as an intellectual partner, not merely an answer generator. A long exchange is not inherently deep. It matters where the human's questions, constraints, experience, counterexamples and judgments redirect thinking.

Proposed workflow:
1. Capture the user's initial question, intuition, tentative claim, known constraints and what they find unsatisfactory about the default answer.
2. Make the default explanation explicit. Ask what it misses, where it fails, and which assumptions are load-bearing.
3. Explore competing explanations and counterexamples; connect to related domains where the analogy clarifies something concrete. Use calculations, simulations, literature, or evidence when necessary, not as decoration.
4. Follow implications beyond the first conclusion. What observation would change our mind? What decision would actually change?
5. Ask the user to form or revise a judgment. Distinguish discovered insights, existing knowledge, unverified hypotheses and outstanding questions.
6. Preserve a compact idea record, not an exhaustive transcript: claim, origin/contribution, why it matters, mechanism/reason, evidence or test, boundary, and open question.

Example: sequence decomposition can exhaustively account for an aggregate delta by paths, but path differences do not themselves identify causal drivers of path changes. This distinction suggests using decomposition for mechanism hypotheses and designing subsequent causal tests. It is an example of a useful reframing; novelty against industry practice has not been established.

Another example: an unsteady-state chemical engineering balance suggests a model of product stocks, inflows, outflows, rate equations, and sensitivities. The analogy is potentially useful when it changes how we diagnose growth; it does not by itself establish a novel theory.

Acceptance criteria: no forced novelty; no invented evidence; no generic lists of frameworks; identify precisely what changed in the thinking and why; retain user contribution and unresolved uncertainty.

### 2.3 Intellectual Review — to build

Goal: decide whether a discussion produced an article-worthy point of view before investing in prose. Useful knowledge summaries and learning notes are allowed even when no new claim emerged.

#### Claim-level review
- What is the central claim, in one sentence? Can a reasonable expert disagree with it?
- What is already known? What is new to the intended reader or in this particular context?
- What changes: a belief, an explanation, an assumption, a method, or an actual decision?
- Is it true or adequately supported? What are the competing explanations, counterexamples, assumptions and limitations?
- Did the user originate, develop, or knowingly endorse the claim? Do not attribute an assistant-generated claim to the user without confirmation.
- Does the contribution justify an article, a short memo, a private learning note, or further research?

#### Counterfactual AI Baseline Test (proposed diagnostic experiment, not a validated metric)

Compare *substantive claims*, not wording, across independently generated versions:

| Group | Input |
| --- | --- |
| A | Topic/question alone |
| B | Same question + available factual/business context, explicitly excluding the resulting conclusions |
| C | B + comparable AI-only exploration and challenge budget |
| D | Actual human–AI discussion |

Proposed sample: start with 5 independent outputs per baseline if the cost is reasonable. Use separate contexts, same model/version and comparable prompts; predefine claim categories, blind and randomize review where feasible. Compare recurrence of specific claims, their validity, usefulness and decision implications; preserve important qualitative differences rather than forcing a numerical index.

B versus A explores the role of context; C versus B explores additional AI-only reasoning; D versus C explores potentially useful human contributions. This is **not** a clean causal decomposition or a measure of how rare a claim is globally. Inputs, hidden context, stochasticity, interaction, and reasoning budgets differ; the human's context and reasoning may not be cleanly separable. Avoid including the target claim in a supposedly independent baseline. A rare claim may simply be wrong; an ordinary claim may nevertheless be essential. Literature/industry searches are a separate test of external novelty and support.

#### Intellectual Delta — working concept

Human–AI output versus a realistic AI-only baseline, judged on substantive differences. Look for changed assumptions, useful distinctions, boundary conditions, testable hypotheses, cross-domain connections or different decisions. Do not confuse a more polished description or extra words with a meaningful intellectual advance. Do not report a numerical delta unless measurement and reliability have been established.

#### Ownership test

A claim may be human-originated, jointly developed, AI-suggested and human-endorsed, or still unendorsed. These are distinct; internalization is not the same as original authorship. Ask the author to reconstruct without notes, justify, respond to a counterargument, specify the boundary, and transfer the idea to a new problem. Keep provenance if externally asserting originality. AI may diagnose gaps but may not supply the user's answer to the ownership test.

### 2.4 Deliberate Writing & Thinking Practice — proposed optional module

AI-assisted performance and independent competence are different outcomes. Our hypothesis is that the user's frequent discussion may train exploration, critical evaluation, framing and analogy while relying on AI for some retrieval, independent synthesis, information compression and articulation. This is not evidence that the user's skills have already deteriorated.

A 10–20 minute daily routine:
1. Close the chat and recall one useful concept or insight without assistance.
2. Independently write a brief point of view: what I discovered; why it isn't obvious; what prior understanding missed; my evidence/reason; what changes if I'm right.
3. Compress the text without dropping the claim or necessary qualifications.
4. Ask AI for critique only; revise personally before seeing an alternative draft.

Optional monthly no-AI benchmark: independently explain comparable analytical problems, record timed writing, assess argument clarity, validity, recall, compression, and transfer. Save original drafts; use blinded review where feasible. Treat scores as noisy feedback rather than clinical evidence of cognitive decline.

Example topics: variance reduction explained to a PM; when a short-term metric misleads; sequence decomposition versus causal identification; enrollment versus observation time in long-running tests.

Coach instruction: "Act as my writing coach, not my ghostwriter. Identify unclear or unsupported reasoning and excessive wording. Ask focused questions. Do not rewrite before I revise."

## 3. Integrated workflow

For a substantive analytical article:

1. Human frames a real question and offers initial thinking.
2. Thinking & Discovery: human and AI challenge assumptions, generate hypotheses, examine evidence and explore consequences.
3. Human independently records the main point and its basis (particularly for learning or an opinion article).
4. Intellectual Review: inspect validity, intellectual contribution, ownership and intended audience; use counterfactual baselines only if useful.
5. Decide whether to write, research more, keep a learning note, or stop.
6. Analytical Writing: choose the right format; organize for readers, preserve the argument, evidence and uncertainty; perform appropriate logical and editorial checks.
7. Human endorses and owns the final judgment; capture feedback and lessons in this plan.

For routine editing, factual summaries, status updates, or urgent work, scale down or skip the discovery/review steps. Do not force an elaborate framework onto a simple task.

## 4. Implementation roadmap

| Priority | Next work | Completion criterion |
| --- | --- | --- |
| P0 | Maintain this plan and reference the existing writing skill | One durable master document; accurate status and links |
| P1 | Draft Thinking & Discovery skill | Test on a real analytical question; show a meaningful change or honestly report none |
| P1 | Draft Intellectual Review skill | Review claims from the same case, assess evidence/ownership, test a simple AI-only baseline when feasible |
| P2 | Refine Analytical Writing based on review feedback | Clear output with no loss of author reasoning; format fits content |
| P2 | Pilot daily practice for two weeks (optional) | A small set of independent drafts and qualitative lessons |
| P3 | Compare cases and simplify the system | Retain useful steps; remove ceremony; refine criteria and skill boundaries |

Suggested initial case studies: Guided-learning experiment decision under uncertainty; sequence decomposition vs causal mechanism; product growth as a dynamic system. These are candidates, not assignments or scheduled commitments.

## 5. Open questions and research backlog

- How much of a meaningful idea can be attributed to human interaction rather than additional context or model reasoning? How can we get a fair baseline without contaminating it with the final insight?
- How to measure the usefulness and originality of non-fiction analytical writing beyond lexical variation or AI detection?
- Which types of AI collaboration genuinely improve independent reasoning, retention and writing? Which risks have long-term evidence in experienced adult knowledge workers?
- When do a concise table, diagram or narrative best communicate a particular argument?
- How can ownership tests be lightweight enough for daily practice?
- Which parts of argument auditing should be in Thinking & Discovery versus Analytical Writing versus Intellectual Review, to avoid overlapping skills?

Research leads for later verification: workslop/cognitive offloading; Paul Graham's *Writes and Write-Nots* and *Putting Ideas into Words*; Doshi & Hauser on generative AI and creative diversity; CHI 2025 work on AI and knowledge workers' self-reported critical thinking; research on active recall and writing-to-learn. These are research leads, not a literature review or proof of individual skill loss.

## 6. Cross-chat maintenance protocol

This document is the source of truth for the *plan*; individual skill files contain their operational instructions. In a future chat, open this repository's latest **plans/AI_Thinking_and_Writing_Plan.md** before proposing updates. Use the linked current skill files if details are needed. Update this same master file rather than generating a duplicate. If a skill is actually created or revised, update its status, version/reference, key changes, and remaining work here; preserve earlier decisions unless superseded. Log meaningful changes below. Ask before treating a speculative insight as a settled user opinion.

Suggested cross-chat prompt: "Continue the AI thinking and writing plan. Read the latest plan and relevant skills from the repository, then propose updates based on what we learned."

## 7. Change log

| Version | Change |
| --- | --- |
| 0.1 | Established the master plan, planned Thinking & Discovery and Intellectual Review, and recorded the counterfactual baseline and ownership tests. |
| 0.2 | Added the Global Argument Progression Test and format-choice guidance to the full writing skill. |
| 0.3 (public edition) | Added Analytical Writing Lite as a separate option and included a fictional worked example for the public repository. |
