# system-book

An agent skill that writes a **complete, narrative technical book about your own application** — the kind people keep reading — using only evidence that already exists: the codebase, git history, Splunk, Grafana/Prometheus dashboards and Kubernetes/OpenShift pod state.

It never experiments. No builds, no tests, no local labs, no load, no heap dumps or profilers on live pods, no cluster changes. Cheap in-container reads (`/proc/1/status`, `jcmd VM.flags`, NMT summary if already enabled) happen only after you say yes, one at a time.

Built from the approach behind *Where Did the Memory Go?*: one real problem carried across the book, a puzzle per chapter, mechanisms traced through your code, evidence packets to reason through, "the OS underneath" boxes, a one-page TL;DR after each chapter, and an ending where the reader can finish the investigation alone.

## What you get

```
book/
├── book-state.md            # resume point across sessions
├── planning/                # brief, blueprint, annotated ToC, question map, bible, figures
├── evidence/                # evidence log (E###), sanitized snapshots, source ledger
├── manuscript/              # chapters, appendices, glossary, notes, bibliography
├── figures/                 # Mermaid / SVG sources
├── exercises/solutions.md
└── verification-report.md   # what was observed vs inferred vs illustrative
```

## Install

The skill lives in `skills/system-book/` and follows the Agent Skills `SKILL.md` format.

**Claude Code — plugin marketplace**
```
/plugin marketplace add itssrokay/system-book-skill
/plugin install system-book@system-book
```

**Claude Code — copy the folder**
```
git clone https://github.com/itssrokay/system-book-skill.git
mkdir -p ~/.claude/skills
cp -R system-book-skill/skills/system-book ~/.claude/skills/
```
(or into `<your-repo>/.claude/skills/` to share it with a team)

**Other agents that read `SKILL.md`** (e.g. GitHub Copilot agent skills in `.github/skills/`, Codex in `~/.codex/skills/`): copy `skills/system-book/` into that agent's skills folder. Check your agent's docs for the exact path.

## Use

> Write a book about AMR's native memory growth for new joiners on our team. Namespace `amr-prod`, repo is this one. Internal only.

The agent asks at most four questions (application scope, central question, reader, sharing scope), then reads code, config and dashboards, logs every piece of evidence, proposes the blueprint and ToC, writes a sample chapter, and continues chapter by chapter, saving `book-state.md` so you can stop and resume.

Connect whatever read-only tools your environment has (Splunk, Grafana, Kubernetes/OpenShift CLI or MCP, wiki, tickets). Missing sources are reported, not faked.

## Safety model

See [`skills/system-book/references/evidence-safety.md`](skills/system-book/references/evidence-safety.md).

| Tier | Examples | Rule |
|---|---|---|
| 1 — allowed | read code, `git log`, `oc get/describe/logs --tail --since`, `oc top`, bounded Splunk searches, Grafana panel queries | run |
| 2 — ask first | `exec cat /proc/1/status`, cgroup files, `jcmd VM.flags`, `jcmd VM.native_memory summary` (only if NMT already on) | user approves each, never on a pod near its limit or during an incident |
| 3 — forbidden | heap dumps, class histograms, `GC.run`, profilers, `gdb/strace/perf`, any write/restart/scale/debug, reading Secrets, real-time or `index=*` Splunk | never run; the book explains them |

Generated books stay out of this repo (`book/` is git-ignored) because they contain internal evidence.

## Layout

```
.claude-plugin/          plugin + marketplace manifests
skills/system-book/
├── SKILL.md
├── references/          editorial compass, safety, evidence playbooks, architecture, chapter patterns, figures
├── domain-packs/        jvm-native-memory.md (add your own)
└── templates/           book-state, bible, evidence log, source ledger, chapter, TL;DR, verification report, HTML shell
```

## License
MIT
