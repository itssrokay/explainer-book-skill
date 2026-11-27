# explainer-book

An agent skill that turns **a topic name plus whatever context you have** into a complete, book-length explainer that breaks complicated things down into simple words and big labelled pictures.

> "Write a book on Kafka consumer lag for new joiners. Use our `order-events` repo and the Grafana dashboards."
> "Explain Kubernetes networking as a book. No context — just make it clear."
> "Book about how our payment service works, internal only."

## How it explains

Every key idea climbs the same ladder:

1. **Picture** — a big labelled cutaway of the whole thing, opened up.
2. **Simple words** — what it is and what it's for, in everyday language ("the box a program lives in").
3. **Real name** — introduced once the reader already knows what it names ("people call this a *container*").
4. **How it works** — the mechanism, step by step.
5. **More precisely** — exact definitions, edge cases, versions, what the simple version left out.
6. **In our system** — where it lives in your code, config, logs and dashboards (when you give context).

The simple-words technique is borrowed from Randall Munroe's *Thing Explainer*; the skill uses the method only, not its text or art. Story structure comes from an earlier book, *Where Did the Memory Go?*: one question carried across the book, a puzzle in each chapter, evidence the reader reasons through, and a one-page TL;DR after every chapter.

Book types: **how it works**, **investigation** (one real problem carried to a diagnosis) and **how to operate or decide**.

## Context it can use (read-only)

Codebase and git history, docs, wikis, tickets, Splunk, Grafana/Prometheus, and Kubernetes/OpenShift pod state. If a source is missing, the verification report says so; nothing is faked.

It never experiments: no builds, tests, local labs or load. It never runs expensive or state-changing commands on live systems.

| Tier | Examples | Rule |
|---|---|---|
| 1 — allowed | read code, `git log`, `oc get/describe/logs --tail --since`, `oc top`, Splunk searches with a set index and time range, Grafana panel queries | runs without asking |
| 2 — ask first | `exec cat /proc/1/status`, cgroup files, `jcmd VM.flags`, NMT summary (only if NMT is already enabled) | you approve each command; never on a pod near its memory limit or during an incident |
| 3 — forbidden | heap dumps, class histograms, profilers, `gdb/strace/perf`, any write/restart/scale/debug, reading Secrets, real-time or `index=*` searches | never runs; the book explains these instead |

Full rules: [`skills/explainer-book/references/evidence-safety.md`](skills/explainer-book/references/evidence-safety.md).

## What it produces

```
book/
├── book-state.md            # resume point across sessions
├── planning/                # brief, blueprint, ToC, question map, word list, bible, figure plan
├── evidence/                # sources, evidence log (E###), sanitized snapshots, source ledger
├── manuscript/              # chapters + TL;DRs, appendices, glossary (simple ↔ real names), notes
├── figures/                 # labelled cutaways (SVG) and Mermaid diagrams
├── exercises/solutions.md
└── verification-report.md   # observed vs read in code vs documented vs inferred vs illustrative
```

## Install

**Claude Code: plugin marketplace**
```
/plugin marketplace add itssrokay/explainer-book-skill
/plugin install explainer-book@explainer-book
```

**Claude Code: copy the folder**
```
git clone https://github.com/itssrokay/explainer-book-skill.git
mkdir -p ~/.claude/skills
cp -R explainer-book-skill/skills/explainer-book ~/.claude/skills/
```
To share it with a team, copy it into `<repo>/.claude/skills/` instead.

**Other agents that read `SKILL.md`** (for example GitHub Copilot in `.github/skills/`, Codex in `~/.codex/skills/`): copy `skills/explainer-book/` into that agent's skills folder. Check the agent's docs for the exact path.

## Layout

```
.claude-plugin/              plugin + marketplace manifests
skills/explainer-book/
├── SKILL.md
├── references/              plain-words, topic mapping, editorial compass, safety, evidence playbooks,
│                            architecture, chapter patterns, figures
├── domain-packs/            _template.md + jvm-memory-kubernetes.md (add packs per topic)
└── templates/               book-state, bible, topic map, word list, evidence log, source ledger,
                             chapter, TL;DR, verification report, HTML shell
```

Generated books are git-ignored (`book/`) because they may contain internal evidence.

## License
MIT
