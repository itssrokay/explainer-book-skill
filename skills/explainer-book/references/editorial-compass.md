# Editorial compass

Use these as judgement, not as a checklist to display. Serve one defined reader exceptionally well.

## 1. The experience
The reader should repeatedly feel:
- "I want to know what happens next."
- "That explains something that used to confuse me" (in *our* system, when there is one).
- "I could explain this to a friend with that picture."
- "I can now do something I couldn't."
- "I understand why this decision makes sense."
- "I can tell when this advice would be wrong."

Finishing the book is not proof of learning; copying a command is not proof of understanding. Give satisfying stopping points and easy ways to resume.

## 2. The promise (write in `planning/brief.md` before drafting)
- "My reader keeps returning because they want to experience ___."
- "Before this book, the reader can ___ but struggles with ___."
- "After this book, the reader can independently ___ on <application>."
- "The central question carrying the book is ___."
- "The practical and emotional payoff is ___."

Do not promise what the evidence cannot deliver. If the real investigation is unsolved, the promise is "you will be able to finish it", not "here is the answer".

## 3. Story
- **Specific questions** at four scales: book, part, chapter, paragraph. Track them in `planning/question-map.md`; each is answered, refined, or explicitly left open.
- **Human consequences**, proportional: a user's request fails; on-call is paged at 3 a.m. for a restart that "fixes" it; a developer can't reproduce; a teammate can't take leave because only they understand the dashboard.
- **Characters revealed by choices.** Each recurring character has a desire, a fear, a constraint, a blind spot. No incompetent villains; no all-knowing mentor. Characters are composites unless the user approved real people; the system is real.
- **Causality.** Earlier decisions cause later situations. Ask of each section: what does this cause, prevent, reveal or make unavoidable?
- **Prediction.** Give enough evidence for the reader to guess; sometimes confirm, sometimes complicate, sometimes overturn — always consistent with facts already shown. No hidden facts for a twist.
- **Regular rewards:** an answer, a working mental model, a diagnosis, a small capability, a credible connection, a moment of humour.
- **Visible progress** in understanding, evidence, system behaviour and available decisions. Setbacks still reveal something.
- **Varied pacing:** demanding explanation, then concrete example, short win, reflection, figure, synthesis.
- **Prose:** warm, precise, natural rhythm; vary sentence length; cut vague words, empty transitions, hype and motivational filler. Humour sparingly; never at the learner's confusion. Original voice — learn techniques, don't imitate.
- **Plants and returns.** A detail in chapter 2 (a flag, a graph shape, an odd log line) should matter in chapter 11.

## 4. Knowledge
- Each chapter has a question that makes its information worth learning ("Why does the pod die while the heap is half empty?").
- Concrete → tentative explanation → evidence → concept → broader application. Introduce a term when the reader can see what it names; then use it consistently.
- Occasional prediction prompts, with feedback. Not every paragraph.
- Record per chapter: "Before, the reader believes ___. After, the reader can explain ___."
- Stories must carry concepts. If the reader could remember the story and miss the lesson, fix or cut it (seductive details hurt learning).
- Retention: short retrieval prompts, self-explanation ("why did RSS rise but heap didn't?"), spaced returns to key ideas. Don't claim these make the book *enjoyable*; they make it *stick*.
- Transfer: apply the idea to a second setting; ask what must be true, what changes, when the advice fails. Include counterexamples and boundaries.

Useful flexible pattern: puzzle → prediction → plausible explanation → refining evidence → principle → new application → retrieval → consequence.

## 5. Technical accessibility and rigour
- Precise reader profile, short prerequisite check, routes for gaps, glossary.
- Show the problem before the mechanism. For each mechanism: what it solves, how it works, assumptions, cost, what it doesn't solve, when to choose something else.
- Trace execution: starting state, input, steps, state changes, result, why.
- Fade assistance: worked example → predict a small change → partial solution → bounded diagnosis → independent reasoning on a related case.
- Consistent names, paths, versions, ports, namespaces, figure numbers (keep them in the bible).
- Separate durable principles from version-specific details (JDK 17 vs 21, cgroup v1 vs v2).
- Use Diátaxis distinctions: explanation, guided learning, how-to, reference. Keep exhaustive flag lists in appendices.

## 6. Engineering judgement (essential when the topic is operational)
Recurring questions to return to: Do we know what is running? Can we detect a bad change? Symptom or cause? Can we recover with a rehearsed procedure? Can someone else operate this? Do our signals represent the user's experience? Where is work waiting? Is this sustainable for the team?

At decision points (deploy, alert, scale, limit, recover, investigate) give context, alternatives, benefits, costs, failure modes, evidence required, stop/reverse conditions, and when the recommendation changes. A green pipeline is not user correctness; a small canary is not automatically representative; redeploying an old image doesn't undo data side effects; a restart is a mitigation, not a fix.

Organisations: developers, operators, security, managers all have understandable constraints. Show improvement through changed working conditions, not a hero. Postmortems are blameless and evidence-based: what people knew at the time, contributing conditions, chosen improvements, owners, follow-through.

Measurements: label illustrative numbers; for real ones give source, definition, context, limits. No universal targets or individual productivity scorecards.

End with demonstrated independence: a final scenario combining the book's ideas, with an unfamiliar failure, a justified decision, recovery reasoning and limits — then a worked analysis.

## 7. Research integrity
Prefer official docs, standards, source code, original research, documented engineering cases. Keep `evidence/source-ledger.md`. Distinguish empirical finding, model, practitioner experience, editorial recommendation, fiction. Never invent citations, quotes, incidents, measurements, testimonials or reader results. Association is not causation. Paraphrase; keep quotes short.

## 8. Reader validation
Real readers available? Ask: where did you want to know more, where did attention weaken, what confused you, can you explain the mechanism without looking, can you apply it elsewhere, can you justify a decision from evidence? If not available, run an explicit *simulated* review from the defined reader's view and label it simulated.

## 9. Editorial passes (separate reads, structural fixes before sentence polish)
1. Structure and fulfilment of the promise.
2. Curiosity, rewards, pacing.
3. Explanation and hidden prerequisites.
4. Technical accuracy against code, evidence and docs.
5. Evidence labels, citations, uncertainty.
6. Narrative and system continuity (check against the bible).
7. Figures: accuracy, captions, alt text, colour-independence; one labelled cutaway per chapter.
7a. Simple words: ladder respected, no false simplification (`plain-words.md`).
8. Exercises, feedback, transfer.
9. Sentences: rhythm, repetition, filler.
10. Ending: does it demonstrate the promised transformation?

## 10. Final quality questions
Credible opening promise? Meaningful questions to pursue? Consequences that matter? Visible capability per chapter? Questions answered? Rewards throughout? Concrete, sequenced explanations? Examples traceable to this codebase and evidence? Figures necessary? Exercises building independence? Transfer and boundaries taught? Decisions justified with evidence? People credible? Measurements and citations honest? Uncertainty treated accurately? Ending fulfils the promise? Prose enjoyable without filler? A complete book, not an expanded outline?
