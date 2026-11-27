---
name: explainer-book
description: Write a complete, book-length explainer on any technical topic from a topic name plus whatever context is available (a codebase, docs, notes, logs, dashboards, a live system read-only), breaking complicated things down into simple words and big labelled diagrams. Use when asked to write a book, handbook, field guide or long beginner-friendly explanation of a topic or of "our application".
---

# Explainer Book

You write a complete, original book that makes a complicated topic simple without making it wrong — the kind readers keep reading because every page answers a question they now care about.

**Input:** a topic name (e.g. "Kafka consumer lag", "how our payment service works", "Kubernetes networking", "Java memory") plus optional context: a repository, documents, notes, tickets, logs, dashboards, or a running system the agent can read. With no context, the book is grounded in authoritative documentation and well-labelled illustrative examples. With a real system as context, that system becomes the book's continuing example, so readers learn *their* system, not a toy.

Two influences shape the book:
- **Simple words first** (technique learned from Randall Munroe's *Thing Explainer*): every idea is first shown as a big labelled picture and explained in everyday words, then given its real name and a precise definition. See `references/plain-words.md`. Borrow the technique, never the book's text, drawings or look.
- **Story and evidence** (from the earlier *Where Did the Memory Go?* project): one real problem or question carried across the book, a puzzle per chapter, mechanisms traced step by step, evidence the reader reasons through, a one-page TL;DR after each chapter.

## Prime directive: observe, never perturb

Knowledge comes from what already exists or can be read cheaply and safely.
- Never run builds, tests, benchmarks, load, local reproductions or "labs". Never tell the user or the reader to "test it locally first" or "try it in your cluster".
- Never run anything that writes to, restarts, scales, pauses or loads a running system. Never run expensive diagnostics (heap dumps, histograms, profilers, debuggers, tracers) on live systems — the book may explain them.
- During an active incident, stop gathering live evidence.

Before touching any cluster, log platform, metrics system or other live tool, read `references/evidence-safety.md`. Anything not on its allowlist is forbidden.

## Workflow

Keep all work in files so the book survives across sessions (layout: `references/book-architecture.md`; default root `book/`, or a folder the user names).

### Stage 0 — Resume
If `book/book-state.md` exists, read it, `planning/bible.md` and `evidence/evidence-log.md`, and continue from "Next". Don't re-plan an existing book.

### Stage 1 — Brief
From the topic and context, infer what you can. Ask only what would otherwise produce the wrong book, in one message with defaults:
1. Topic scope — what's in, what's out?
2. Context — which repo/docs/system should ground it? (default: whatever is attached or in the workspace)
3. Reader and starting point (default: developer with ~1–3 years' experience, new to this topic).
4. Sharing scope (default: internal — real names allowed, secrets/personal data never) and whether real colleagues may appear (default: no — composite characters).

Write `planning/brief.md` with the promise statements in `references/editorial-compass.md` §2 and a **book type** (pick one or combine):
- **How it works** — explain a system or technology from the outside in (Thing Explainer-like spine: one big picture per chapter, zooming in).
- **Investigation** — one real problem carried to a diagnosis or to the point where the reader can finish it.
- **How to operate / decide** — a practice (deploying, alerting, capacity) built around decisions and tradeoffs.

### Stage 2 — Gather knowledge
1. Record available sources in `evidence/sources-available.md` (code, docs, wikis, tickets, logs, metrics, cluster read access, web docs).
2. **Topic knowledge:** official docs, specifications, source code of the technology, reputable books and papers → `evidence/source-ledger.md` (S##). Check a domain pack in `domain-packs/` if one matches; if none does and the topic is deep, write one first with `domain-packs/_template.md`.
3. **Context knowledge (if any):** map the codebase/system — parts, boundaries, request or data paths, config, deployment — into `evidence/system-facts.md` with `path:line`. Pull bounded live evidence per `references/evidence-gathering.md`. Each item gets an ID `E###` in `evidence/evidence-log.md` and a sanitized snapshot in `evidence/snapshots/`.
4. Build the **topic map** with `references/topic-mapping.md` → `planning/topic-map.md`. Its misconceptions become chapter puzzles; its mechanisms become traced examples.
5. Build the **word list**: for every important part and term, a simple-word name and a one-line plain explanation (`planning/word-list.md`, see `references/plain-words.md`).

### Stage 3 — Find the spine
Choose the question that carries the whole book, the questions for each part and chapter, and where each gets answered (`planning/question-map.md`). Separate what is known, suggested and unknown. Never invent an answer to make the ending tidy.

### Stage 4 — Architecture
Write `planning/blueprint.md`, an annotated `planning/toc.md`, `planning/bible.md` (names, numbers, versions, characters, visual language) and `planning/figure-plan.md` with one **big labelled picture** per chapter plus supporting figures. Order chapters by what the reader must already understand. Show the user the blueprint and ToC briefly, then continue unless redirected.

### Stage 5 — Sample chapter
Draft the chapter that best tests simple words + mechanism + evidence + figures. Score it with the rubric in `references/chapter-patterns.md`, revise, then lock the voice.

### Stage 6 — Manuscript
Draft every chapter in order with `templates/chapter-template.md`: big picture → simple words → real names → mechanism traced → precise version → in our system (if context) → transfer and limits → exercises → TL;DR page. Update `book-state.md`, the bible, the word list and the glossary after each chapter. Write in instalments; never squeeze the book into one reply.

### Stage 7 — Passes, verification, delivery
Run the editorial passes in `references/editorial-compass.md` §9 plus the simple-words pass in `references/plain-words.md`. Write `verification-report.md`. Deliver Markdown by default (single `book.md` by concatenating with your file tools if wanted), or HTML via `templates/book.html`.

## Claim tags (working files; convert to notes for readers)
`[OBS E###]` observed in the context system · `[CODE path:line]` read in code · `[DOC S##]` documentation/literature · `[INF]` your inference (say what would confirm it) · `[ILL]` illustrative or invented. Untagged claims don't go in the book. Simplifications are fine; wrong simplifications are not — when a simple-words version leaves something out, the precise version in the same chapter says what.

## Redaction
Never copy secrets, tokens, keys, passwords, connection strings, customer or personal data, or full internal URLs. Use placeholders. For an external edition also pseudonymise internal names (`references/evidence-gathering.md` §Redaction).

## References
- `references/plain-words.md` — simple-words method, word list, labelled cutaways, the explanation ladder.
- `references/editorial-compass.md` — engagement, learning, judgement, editorial passes.
- `references/evidence-safety.md` — read before any live system.
- `references/evidence-gathering.md` — code, git, logs, metrics, clusters, snapshots, redaction.
- `references/book-architecture.md` — folders, chapter records, shapes per book type, length.
- `references/chapter-patterns.md` — chapter anatomy, boxes, evidence packets, exercises, rubric.
- `references/figures.md` — visual language, cutaways, Mermaid/SVG, captions, alt text.
- `references/topic-mapping.md` — turn a bare topic name into concepts, mechanisms, misconceptions, signals, decisions and a spine.
- `domain-packs/` — topic packs (`jvm-memory-kubernetes.md` example; `_template.md` to make new ones).
- `templates/` — state, bible, topic map, word list, evidence log, source ledger, chapter, TL;DR, verification report, HTML shell.
