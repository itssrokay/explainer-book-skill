# Book architecture

## Folder layout

```
book/
├── book-state.md              # status, decisions, next steps — update after every chapter
├── verification-report.md     # written in Stage 7
├── planning/
│   ├── brief.md               # audience, promise, scope, exclusions, sharing scope
│   ├── blueprint.md           # concept, narrative approach, length, research plan
│   ├── toc.md                 # annotated table of contents (fields below)
│   ├── question-map.md        # questions at book/part/chapter scale and where answered
│   ├── capability-map.md      # what the reader can do after each part
│   ├── dependency-map.md      # concept prerequisites (Mermaid graph)
│   ├── bible.md               # characters, system facts, names, versions, numbering
│   ├── word-list.md           # real name ↔ simple-word name ↔ plain explanation
│   └── figure-plan.md
├── evidence/
│   ├── sources-available.md   # which tools/data were reachable, and which weren't
│   ├── system-facts.md        # code/config facts with path:line
│   ├── evidence-log.md        # E### index
│   ├── source-ledger.md       # S## external sources
│   ├── redaction-map.md       # PRIVATE — never shared
│   └── snapshots/E###-*.md
├── manuscript/
│   ├── 00-front-matter.md     # title, subtitle, description, how to read, prerequisites
│   ├── 01-<slug>.md … NN-<slug>.md
│   ├── A-<slug>.md …          # appendices (reference material, field guides)
│   ├── glossary.md            # real term · simple-word name · precise definition
│   ├── notes.md               # chapter notes resolving [DOC]/[OBS]/[CODE] tags
│   └── bibliography.md
├── figures/                   # F<chapter>.<n>-<slug>.mmd | .svg
└── exercises/
    └── solutions.md
```

`book-state.md` must always let a fresh session continue: status, decisions, continuity anchors, open questions, what was not verified, exact next steps.

## Chapter record (one per chapter in `toc.md`)
- Reader question
- Why it matters (human consequence in this system)
- Prior knowledge required (chapter numbers)
- Change in understanding: before → after
- Practical outcome (what the reader can now do — read a panel, trace a request, justify a limit)
- Main example (context system: evidence IDs, code paths; otherwise the labelled illustrative system)
- Sources needed (S##)
- Big labelled picture (cutaway) + other figures
- Simple-word names introduced
- Exercise type
- Transfer question
- Plants / returns (what it sets up later, what it pays off)

## Shapes by book type (adapt to topic and evidence)

**How it works** (Thing Explainer-like spine — zoom in one big picture at a time)
| Part | Purpose |
|---|---|
| 0. The whole thing | One big cutaway of the entire system/technology in simple words; the question that makes the reader want to open it up |
| I. The big parts | One chapter per major part: what it does, what it talks to, what happens when it's missing |
| II. Following one journey | A single request/message/job traced end to end through every part |
| III. When things go wrong | How each part fails, how you'd notice, what the signals mean |
| IV. Choices people make | Settings, sizes, tradeoffs; when the usual advice is wrong |
| V. Putting it together | A new situation the reader explains alone, then a worked answer; the whole map again, now fully labelled with real names |

**Investigation** (one problem carried across the book)
| Part | Purpose |
|---|---|
| 0. The page | The real symptom on a real day; the central question |
| I. Know the system | What runs, how a request flows, how it's built and deployed |
| II. Read the signals | What each dashboard/log measures and can't measure |
| III. Follow the evidence | Hypotheses, elimination by reading, mechanisms traced |
| IV. Decide and recover | Mitigation vs fix, limits, rollout, alerts, runbooks |
| V. Learn and improve | Blameless review, follow-through, what changed |
| VI. Independence | Unfamiliar case + worked analysis; whole-system map |

**How to operate / decide**: organise parts around decisions (prepare → change → watch → respond → improve), each with a big picture of the situation, options and tradeoffs.

All types end with appendices: field guide to the relevant dashboards/tools, safe command reference (tiers), word list + glossary, a primer on the layer underneath (OS, network, runtime) if the topic needs it.

Length guide (default; shorter for narrow topics): 12–20 chapters plus appendices; 60k–120k words; each chapter 3k–7k words plus a one-page TL;DR. Smaller is fine if the evidence is thin — never pad.

## Instalments
Write one chapter (or a few short ones) per working session step. After each: update `book-state.md` (done, next), the bible (any new name/number), the question map (answered/opened), and the glossary.

## Deliverables (final)
1. Complete manuscript. 2. Title, subtitle, description. 3. ToC and reading guide. 4. Prerequisite guide. 5. Figures with captions and alt text. 6. Editable figure sources. 7. Evidence packets used by exercises (sanitized snapshots). 8. Safe command reference (Tier 1/2 only, with costs). 9. Exercises with reasoned solutions. 10. Glossary. 11. Notes and bibliography. 12. Verification report. 13. Remaining limitations.

There are no "labs to run" in this skill. Where the original approach had labs, use evidence-packet exercises, code-reading exercises and dashboard-reading exercises.
