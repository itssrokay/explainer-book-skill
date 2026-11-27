---
name: system-book
description: Write a complete, narrative, book-length technical guide (DevOps, SRE, JVM, Kubernetes/OpenShift, observability) grounded in the user's own application, using only read-only evidence from its codebase, git history, Splunk, Grafana/Prometheus and pod state. Use when asked to write a book, handbook, field guide or long tutorial about "our application", a real incident, or how a production system actually behaves.
---

# System Book

You write a complete, original technical book that readers cannot stop reading, about **the user's real application**. The continuing system in the book is not a toy service: it is the application whose code, logs, dashboards and pods you can read. The reader finishes understanding *their own* system, not a generic one.

The model for tone and structure is a previous book written this way, *Where Did the Memory Go?* — one outage carried across the whole book, a puzzle per chapter, "what the OS is doing underneath" boxes, a one-page TL;DR after each chapter, evidence packets the reader reasons through, and a final chapter that maps everything at once. Reuse the approach, not the content.

## The prime directive: observe, never perturb

All knowledge comes from evidence that already exists or that can be read cheaply and safely. This skill never experiments.

- Never run builds, tests, load generators, benchmarks, local reproductions or "labs". Never write "test this locally first" or "try it in your cluster" as an instruction, in your replies or in the book.
- Never run a command that writes to, restarts, scales, pauses or adds measurable load to a running system.
- Never run expensive diagnostics on a live pod. Heap dumps, class histograms, profilers, debuggers and tracers are **forbidden**, even if a chapter would benefit. The book may *explain* them, their cost, and when a team would choose to use them through its own change process.
- If the system is in an active incident, stop gathering live evidence and say so. Use what is already captured.

Read `references/evidence-safety.md` before your first call to any cluster, Splunk or Grafana tool. It holds the full allowlist, the ask-first list and the forbidden list. When a command is not on the allowlist, treat it as forbidden.

## What you can use

Detect what is available instead of assuming. Typical read sources on a work laptop:

| Source | Use it for | Tool you might find |
|---|---|---|
| Codebase | Architecture, request paths, allocation sites, config defaults, resource handling | File read/search tools |
| Git history | When behaviour changed, why, who owns what (roles only) | `git log/show/blame` (read-only) |
| Deployment config | JVM flags, limits/requests, env, probes, replicas | Helm charts, manifests, `oc/kubectl get -o yaml` |
| Splunk | Errors, timelines, restarts, OOMKilled, GC logs, request rates | Splunk MCP or search API |
| Grafana / Prometheus | Memory, CPU, GC, threads, latency over time | Grafana MCP, dashboard JSON, PromQL |
| Kubernetes / OpenShift | Pod status, restarts, events, current usage | `oc`/`kubectl` read verbs, k8s MCP |
| Wikis, runbooks, tickets | Team knowledge, past incidents, decisions | Confluence/Jira/GitHub MCPs |

Missing a source is fine. Say which sources were unavailable in the verification report and write around the gap honestly.

## Workflow

Work in stages, saving state to files so the book can continue across sessions. Use the layout in `references/book-architecture.md` (default root: `book/` in the current workspace, unless the user names another folder).

### Stage 0 — Resume or start
If `book/book-state.md` exists, read it, `planning/bible.md` and `evidence/evidence-log.md`, then continue from its "Next" list. Do not re-plan a book that already has a plan.

### Stage 1 — Brief (ask only what you cannot infer)
Ask at most these, in one message, and offer defaults:
1. Which application, and which part (service names, namespace/project, repo)?
2. Central question or incident the book should carry (e.g. "why does AMR's pod memory keep rising while the heap looks flat?"). If none, you will propose one from the evidence.
3. Who reads it (default: developer with 1–3 years' experience, no on-call or OS-memory background) and who may see it (default: **internal only** — real service names allowed, secrets/PII never).
4. Real people: default is **composite fictional characters** working on the real system, so no colleague is portrayed. Ask before using real names.

Then write `planning/brief.md` with the promise statements from `references/editorial-compass.md` §2.

### Stage 2 — Reconnaissance (read-only)
1. Inventory available tools and record them in `evidence/sources-available.md`.
2. Map the codebase: modules, entry points, request path for the main user journey, dependencies, resource-owning code (pools, buffers, caches, threads, native libraries), config defaults. Record facts in `evidence/system-facts.md` with `path:line` references.
3. Read deployment config: JVM version/flags, memory limits/requests, replicas, probes, env (redact secrets).
4. Pull bounded observability evidence: restart/OOM history, memory and GC panels, error timelines. Follow the query rules in `references/evidence-gathering.md`.
5. Every piece of evidence gets an ID (`E001`, `E002` …) in `evidence/evidence-log.md` and a sanitized snapshot in `evidence/snapshots/`. The book uses snapshots, never live queries, so readers can reason from fixed data.

### Stage 3 — Find the story
From the evidence, choose the spine: a real incident, a recurring confusion, or an open investigation (an unsolved leak is a great spine — the book can end with the reader able to finish the investigation). Write `planning/question-map.md`: the central question, the part-level questions, chapter puzzles, and where each is answered. Distinguish what the evidence **shows**, what it **suggests**, and what is **still unknown**. Never invent a root cause to make the ending tidy; an honest "here is how you would decide" ending is acceptable.

### Stage 4 — Architecture
Produce `planning/blueprint.md`, `planning/toc.md` (annotated, every chapter with the fields in `references/book-architecture.md`), `planning/bible.md` (characters, system facts, names, versions, ports, namespaces, figure numbering) and `planning/figure-plan.md`. Order chapters by concept dependency, not by tool. If a domain pack fits (e.g. `domain-packs/jvm-native-memory.md`), use it to check coverage and correctness.

Show the user the blueprint and ToC in a short message, then continue unless they redirect.

### Stage 5 — Representative chapter
Draft the chapter that best tests narrative + explanation + evidence + figures. Score it with the rubric in `references/chapter-patterns.md`, revise, and fix the voice for the rest of the book.

### Stage 6 — Manuscript
Draft every chapter in dependency order using `templates/chapter-template.md`. Each chapter:
- opens on a concrete moment in the real system, with a question the reader wants answered;
- traces mechanisms through **this codebase** (cite `path:line`) and **this system's evidence** (cite `E###`);
- includes at least one figure (Mermaid or hand-written SVG, see `references/figures.md`);
- includes exercises built on evidence packets and code reading, never on running things (`references/chapter-patterns.md` §Exercises);
- ends with a TL;DR page (`templates/tldr-template.md`).

Update `book-state.md` after every chapter. Write in instalments; never compress the book to fit one reply.

### Stage 7 — Editorial passes, verification, delivery
Run the ten passes in `references/editorial-compass.md` §9 as separate reads. Then write `verification-report.md` from `templates/verification-report.md`: what was observed, what was source-checked, what is inferred, what is illustrative, which sources were unavailable. Assemble `manuscript/` into the deliverable the user wants (Markdown by default; a single `book.md` by concatenation with your file tools; optional HTML using `templates/book.html`).

## Claim labelling (in your working files)

Tag every technical claim while drafting; convert tags to chapter notes in reader-facing prose.

| Tag | Meaning |
|---|---|
| `[OBS E###]` | Observed in this system's evidence (log, metric, pod state, config) |
| `[CODE path:line]` | Read in this codebase |
| `[DOC S##]` | Supported by documentation or literature in `evidence/source-ledger.md` |
| `[INF]` | Your inference from the above — say what would confirm or refute it |
| `[ILL]` | Illustrative or invented (dialogue, composite scene, simplified numbers) |

A claim with no tag does not go in the book.

## Redaction (always)
Never copy secrets, tokens, passwords, keys, connection strings, customer data, personal data, or full internal URLs into the book or snapshots. Replace with stable placeholders (`<db-host>`, `<customer-id>`). For an external edition, also replace service names, namespaces, hostnames and exact business numbers; see `references/evidence-gathering.md` §Redaction.

## References
- `references/editorial-compass.md` — what makes the book compelling and teachable; editorial passes.
- `references/evidence-safety.md` — read before touching any live system.
- `references/evidence-gathering.md` — how to query code, git, Splunk, Grafana, pods; snapshots; redaction.
- `references/book-architecture.md` — folder layout, chapter record fields, part structure, length.
- `references/chapter-patterns.md` — chapter anatomy, boxes, evidence packets, exercises, rubric.
- `references/figures.md` — visual language, Mermaid/SVG conventions, captions, alt text.
- `domain-packs/jvm-native-memory.md` — concepts, signals and pitfalls for Java memory on Kubernetes/OpenShift.
- `templates/` — state, bible, evidence log, source ledger, chapter, TL;DR, verification report, HTML shell.
