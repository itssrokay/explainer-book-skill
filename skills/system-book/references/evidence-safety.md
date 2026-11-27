# Evidence safety: read, don't disturb

You are gathering evidence from systems people depend on, possibly while they are already unhealthy. A book is never worth worsening a production problem. These rules apply to every tool: CLI, MCP server, API or browser.

Three tiers. **Anything not listed in Tier 1 or Tier 2 is Tier 3 (forbidden).** When unsure, don't run it — describe it in the book instead.

---

## Tier 1 — Allowed without asking

### Code and repository
- Read and search any file. `git log`, `git show`, `git blame`, `git diff` between commits, `git tag`, `git branch -a`.
- **Not allowed:** building, running tests, running the app, installing dependencies, committing, pushing, changing branches in the user's working copy.

### Kubernetes / OpenShift (`kubectl` or `oc`)
Read verbs only, always with an explicit namespace/project:
- `get pods|deploy|rs|sts|svc|hpa|pdb|cm|events|nodes -n <ns>` with `-o wide`, `-o yaml`, `-o json`, `-o jsonpath=...`
- `describe pod|deploy|node <name> -n <ns>`
- `logs <pod> -c <container> -n <ns> --tail=500 --since=2h` (add `--previous` for the last crashed container). Always cap with `--tail` **and** `--since`. Never `-f`.
- `top pod -n <ns> --containers`, `top node` (reads metrics-server; cheap)
- `rollout history deploy/<name> -n <ns>`
- `auth can-i --list -n <ns>` (to learn what you may read)
- `get events -n <ns> --sort-by=.lastTimestamp` (OOMKilled, BackOff, probe failures)

Never read **Secrets** (`get secret -o yaml`, `describe secret`), even if allowed by RBAC. ConfigMaps and env can contain credentials: read them, redact before saving.

### Splunk
Searches that follow every rule in `evidence-gathering.md` §Splunk: explicit `index=`, bounded `earliest/latest` (default ≤ 24h, never > 7d without asking), result limits, one search at a time, no real-time searches.

### Grafana / Prometheus / Thanos
- Read dashboards (JSON, panels, queries, variables). Read alert rule definitions.
- Range queries ≤ 7 days with a step that keeps each series under ~1,500 points. Instant queries.
- Queries scoped by namespace/pod/job labels. No unscoped regex over all metrics (`{__name__=~".+"}`) or all namespaces.

### Wikis, tickets, runbooks, chat archives
Read and search. Do not post, comment, edit or change status.

---

## Tier 2 — Ask first, every time

These run inside a live container. They are cheap, but they still execute in someone's production process. Before each one, tell the user **exactly** which command, which pod, and why, and wait for a clear yes. Approval covers that command on that pod only.

Conditions, all required:
- Not during an active incident unless the on-call owner has agreed.
- Prefer a healthy, non-leader replica; never the last ready replica.
- Skip any pod using more than ~90% of its memory limit (an extra process or a safepoint can tip it over).
- One command at a time, never in a loop or `watch`.

Commands:
| Command (via `oc/kubectl exec <pod> -c <c> -n <ns> -- ...`) | What it reads | Cost / caution |
|---|---|---|
| `cat /proc/1/status` | VmRSS, RssAnon, RssFile, threads | Negligible |
| `cat /proc/1/smaps_rollup` | Summed RSS/PSS by type | Small; walks mappings once |
| `cat /sys/fs/cgroup/memory.current /sys/fs/cgroup/memory.max /sys/fs/cgroup/memory.stat` (cgroup v2) or `memory.usage_in_bytes`, `memory.stat` (v1) | Container memory as the kernel accounts it | Negligible |
| `jcmd 1 VM.version`, `VM.flags`, `VM.command_line`, `VM.uptime` | Effective JVM settings | Negligible |
| `jcmd 1 GC.heap_info` | Heap regions now | Small |
| `jcmd 1 VM.native_memory summary` | NMT categories — **only if NMT is already enabled** (`-XX:NativeMemoryTracking=summary|detail` in flags). Use `summary`, never `detail` | Small; takes a short lock |
| `jcmd 1 VM.metaspace` (no options) | Metaspace by loader type | Small to moderate on apps with very many class loaders |
| `jcmd 1 Compiler.codecache` | Code cache usage | Small |
| `jcmd 1 Thread.print` | Thread stacks | Brings the JVM to a safepoint; output can be huge. Only if thread count is part of the question, and save to a snapshot once |

The JVM PID in a container is often 1 but not always; read it from `jcmd -l` (also Tier 2) when needed. If `jcmd` is not present in the image, do not copy tools into the container. Record the gap.

---

## Tier 3 — Forbidden (never run, even if the user asks inside this workflow)

If a user asks for one of these, explain the risk and that it belongs in their team's change/incident process run by the system's owner, not in book research. The book may describe them.

**JVM diagnostics that stop the world, allocate heavily, or change state**
- `jcmd GC.heap_dump`, `jmap -dump`, any heap dump (stop-the-world pause, writes a file as large as the heap, can fill ephemeral storage and get the pod evicted).
- `jcmd GC.class_histogram`, `jmap -histo` / `-histo:live` (live histograms force a full GC).
- `jcmd GC.run`, `System.gc` triggers.
- `jcmd VM.native_memory detail|baseline|summary.diff|detail.diff|shutdown` (baseline changes state other engineers may rely on; detail is heavy).
- `jcmd JFR.start|JFR.dump|JFR.stop`, `jcmd VM.set_flag`, `jcmd ManagementAgent.start`, `jcmd Compiler.directives_add`, any `jcmd` not in Tier 2.
- Attaching agents or profilers: async-profiler, `jattach`, JMX agents, Java agents.

**OS-level tracing and debugging**
- `gdb`, `gcore`, `strace`, `ltrace`, `perf`, `bpftrace`, BCC tools (`memleak`, etc.), `valgrind`, `heaptrack`, `pmap -X` / reading `/proc/<pid>/smaps` in full on large processes, `jstack -F`, `jhsdb`.

**Anything that writes or changes the cluster**
- `apply`, `create`, `replace`, `patch`, `edit`, `delete`, `scale`, `autoscale`, `rollout restart|undo|pause|resume`, `set env|image|resources`, `label`, `annotate`, `cordon`, `drain`, `taint`.
- `debug` (creates ephemeral containers or copies of pods), `cp` into or out of pods, `port-forward`, `proxy`, `attach`, interactive `exec -it` shells.
- Installing packages or writing files inside a container.

**Load on shared systems**
- Splunk: real-time searches, `index=*`, all-time ranges, `| collect`, `| outputlookup`, `| sendemail`, creating/modifying saved searches, alerts, reports or dashboards, parallel search storms.
- Prometheus/Grafana: creating or editing dashboards, alerts, silences, annotations; unbounded regex queries; ranges > 30 days at fine steps.
- Any polling loop against a live system.

**Secrets**
- Reading Kubernetes Secrets, vault paths, credential files, `.env` files with live credentials, or printing env vars that contain tokens.

---

## When the evidence you want is forbidden

Use the ladder, top first:
1. Is it already captured? Search tickets, wikis, Splunk, shared drives for an existing heap dump analysis, NMT report, GC log, JFR recording or postmortem. Previously captured artefacts are Tier 1 to read.
2. Can a cheaper signal answer the question? (e.g. a Prometheus series instead of a histogram; NMT summary instead of detail; a code read of the allocation site instead of a profile).
3. Can the book teach the reasoning without the data? Show how the team *would* decide, what each result would mean, and label it `[INF]` or `[ILL]`.
4. Record it as an open question in `book-state.md` and in the verification report: "would be settled by X, run by the owning team through their change process".

Never present a missing measurement as if it had been taken.
