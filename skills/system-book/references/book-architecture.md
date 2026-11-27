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
│   ├── glossary.md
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
- Main example from the real system (evidence IDs, code paths)
- Sources needed (S##)
- Figures
- Exercise type
- Transfer question
- Plants / returns (what it sets up later, what it pays off)

## Default shape (adapt to the subject and evidence)

| Part | Purpose | Typical content |
|---|---|---|
| 0. The page | Hook. The real symptom on a real day; the reader's first question. | Prologue scene, the recurring system diagram, the central question |
| I. Know the system | What is running, how a request flows, how it's built and deployed | Codebase map, request path, image, JVM flags, limits, environments |
| II. Read the signals | What each dashboard/log really measures, and what it can't | Metrics definitions, ledgers that disagree, reading a panel, Splunk timelines |
| III. Follow the evidence | The investigation proper: hypotheses, cheap tests by reading, elimination | Evidence packets, mechanisms traced through code, "the OS underneath" boxes |
| IV. Decide and recover | Mitigation vs fix, limits, rollout, alerts, runbooks | Decision tables, tradeoffs, recovery in terms of real state |
| V. Learn and improve | Postmortem, ownership, toil, flow of work | Blameless review, follow-through, what changed for the team |
| VI. Independence | Final unfamiliar case + worked analysis; whole-system map ("TL;DR chapter") | Capstone scenario, map of every signal and area |
| Appendices | Reference | Field guide to the team's dashboards, command reference (safe tiers), glossary, OS primer |

Length guide: 12–20 chapters plus appendices; 60k–120k words; each chapter 3k–7k words plus a one-page TL;DR. Smaller is fine if the evidence is thin — never pad.

## Instalments
Write one chapter (or a few short ones) per working session step. After each: update `book-state.md` (done, next), the bible (any new name/number), the question map (answered/opened), and the glossary.

## Deliverables (final)
1. Complete manuscript. 2. Title, subtitle, description. 3. ToC and reading guide. 4. Prerequisite guide. 5. Figures with captions and alt text. 6. Editable figure sources. 7. Evidence packets used by exercises (sanitized snapshots). 8. Safe command reference (Tier 1/2 only, with costs). 9. Exercises with reasoned solutions. 10. Glossary. 11. Notes and bibliography. 12. Verification report. 13. Remaining limitations.

There are no "labs to run" in this skill. Where the original approach had labs, use evidence-packet exercises, code-reading exercises and dashboard-reading exercises.
