# Chapter patterns

## Anatomy (flexible — vary rhythm between chapters)

1. **Cold open** (150–500 words). A concrete moment — in the context system if there is one, otherwise a realistic labelled scene: a panel, a page, a log line, a restart timestamp. One character with a goal and a constraint. Ends on a question.
2. **The question, stated plainly.** Searchable technical terms in the heading or subtitle.
2a. **The big picture** — the chapter's labelled cutaway, explained in simple words before any jargon (`plain-words.md`). Introduce real names in bold once the reader knows what they name.
3. **Prediction prompt.** "Before reading on: which line on this graph will hit the limit first, and why?"
4. **First explanation** that is plausible and partly wrong, or incomplete — then evidence that refines it (`E###`).
5. **Mechanism traced** through this codebase and runtime: starting state → input → steps → state changes → result. Cite `path:line`.
6. **"The OS underneath" box** (optional, ≤ 300 words): what the kernel/JVM/libc does at that moment — pages, RSS, cgroups, mmap, malloc arenas, safepoints. Paraphrase sources; cite in notes.
7. **Principle** stated in one or two sentences.
8. **Transfer**: the same idea in a second setting (another service, another runtime, another signal) and where it fails.
9. **Decision point** (where relevant): table of options with cost, risk, evidence needed, reverse condition.
10. **Consequence** back in the story: what the team now does differently; what new question opens.
11. **Exercises.**
12. **TL;DR page** (`templates/tldr-template.md`), on its own page.

## Boxes and devices
- **The OS underneath** — mechanism below the application.
- **What this signal can't tell you** — limits of a metric or log.
- **Safe to run / ask first / don't** — when a command appears, mark its tier from `evidence-safety.md` and its cost. Never present a Tier 3 command as something to run; present it as "what the owning team might run in a planned window, and what it costs".
- **In our code** — a short excerpt (≤ 25 lines) with `path:line`, trimmed with `// …` and the omission stated.

## Evidence packets
A bounded set of real (sanitized) evidence the reader reasons through:
```
Evidence packet 7.1 — "The Tuesday restarts"
Timeline (IST): …
Panel excerpt: … (E014)
Log lines: … (E021)
Config: limits.memory=…, -Xmx=… (E003)
Questions:
1. What do we know? (observations only)
2. What are we assuming?
3. Which two explanations fit? What single piece of evidence would separate them?
4. Which Tier 1 read would you do next, and why that one?
```
Label packet data `synthetic` if you had to invent or rescale anything.

## Exercises (no execution required)
Mix types; fade assistance across the book:
- **Retrieval**: explain from memory (answers in solutions).
- **Predict the panel**: given a code change or flag, sketch what container memory / heap / RSS would do.
- **Code reading**: find where a resource is acquired and every path that releases it; spot the error path that doesn't.
- **Evidence packet diagnosis**: observation vs hypothesis vs next step.
- **Decision justification**: choose a limit/alert/rollout and defend it with evidence and a reverse condition.
- **Transfer**: same principle, different service or runtime.
- **Spot the unsafe command**: classify commands into Tier 1/2/3 and say why.
Every exercise has a reasoned solution in `exercises/solutions.md`, not just an answer.

## Rubric for the representative chapter (score 1–5 each, revise anything < 4)
- Opening creates a specific, wanted question.
- Every key idea climbs the ladder: picture → simple words → real name → mechanism → precise version.
- The cutaway alone lets a reader explain the chapter to a friend.
- Stakes are real and proportional, in this system.
- Mechanism is traced, not asserted; cites code and evidence.
- Hidden prerequisites addressed or routed.
- At least one confirmed/complicated prediction.
- Figure explains something prose would struggle with.
- Exercises require reasoning, have solutions, need no execution.
- Every claim tagged; no invented measurements.
- Prose rhythm varied; no filler; one natural moment of humour or recognition.
- Ends with a reward and a forward pull.

## Voice
Simple words first, precise words second. Second person for guidance, third person for the story, present tense in scenes. Calm, precise, kind; treats the reader as capable. Short sentences for punches, longer for mechanisms. Concrete numbers from the context system (or clearly illustrative ones), units always (MiB vs MB — be consistent, note the difference once).
