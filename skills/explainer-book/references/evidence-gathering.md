# Evidence gathering playbooks

Goal: collect a small, sharp body of knowledge and evidence that can carry a whole book. Prefer ten decisive pieces over a thousand log lines. All playbooks obey `evidence-safety.md`. The examples below lean on JVM services on Kubernetes/OpenShift with Splunk and Grafana; adapt names and queries to the topic and the tools actually present.

## Topic knowledge (always)
- Official documentation for the exact versions in scope; specifications/RFCs; the technology's own source code when docs are vague.
- Reputable books, papers, engineering blogs of the project maintainers. Log each in `source-ledger.md` with section and access date.
- For each important part: what it is, what it's for, how it works, limits, common misconceptions → seeds `planning/word-list.md` and any domain pack.
- With no context system, build examples as clearly labelled illustrations, consistent across the book (one invented service, kept in the bible).

## The evidence loop

For every question you want the book to answer:
1. Write the question in `evidence/evidence-log.md` (status `open`).
2. Decide which source answers it most cheaply (code read < existing dashboard < bounded Splunk search < Tier 1 cluster read < Tier 2 ask-first).
3. Run the smallest query that could answer it.
4. Save a sanitized snapshot `evidence/snapshots/E###-short-name.md` with the exact query, source, time range (absolute, with timezone), when it was run, the trimmed result, and one paragraph: what it shows / does not show.
5. Update the log: observation, interpretation, confidence, follow-up.

## Context: codebase

Read in this order:
1. Build files (`pom.xml`, `build.gradle`): Java release level, frameworks, native-bearing dependencies (Netty, gRPC, compression, JNI, image/PDF libraries, database drivers, Kafka clients, RocksDB, etc.).
2. Entry points and the main user journey: controller → service → repository/client. Draw the request path; this becomes the book's recurring diagram.
3. Resource owners: thread pools and executors, connection pools, caches (size bounds, eviction), `ByteBuffer.allocateDirect`, `Inflater/Deflater/GZIP*` streams, `ZipFile`, `MappedByteBuffer`, `ThreadLocal`, custom class loaders, scripting engines, JNI `System.loadLibrary`, `try-with-resources` vs manual close, error paths that skip `close()`.
4. Configuration: `application*.yml|properties`, defaults in code, feature flags.
5. Deployment: Dockerfile/base image (JDK vendor and version, glibc vs musl), entrypoint script, `JAVA_TOOL_OPTIONS`/`JAVA_OPTS`, Helm values, OpenShift templates, resource limits, probes, HPA.

Useful searches (adapt names):
```
allocateDirect|MappedByteBuffer|Unsafe|Inflater|Deflater|GZIPInputStream|ZipFile|loadLibrary|newFixedThreadPool|newCachedThreadPool|ThreadLocal|ClassLoader|ScriptEngine
```
Cite `path:line` and the commit you read (`git rev-parse --short HEAD`).

## Git history
- `git log --since=<date> --oneline -- <path>` around the start of a symptom.
- `git log -S'<string>'` to find when a call appeared.
- `git blame -L <a>,<b> <file>` for why a line exists; read the linked ticket if any.
- In the book, refer to authors by role ("a developer on the payments team"), not by name, unless the user approved names.

## Kubernetes / OpenShift (Tier 1 reads)

A first pass for one workload:
```
oc get deploy <app> -n <ns> -o yaml
oc get pods -n <ns> -l app=<app> -o wide
oc get events -n <ns> --sort-by=.lastTimestamp
oc describe pod <pod> -n <ns>
oc top pod -n <ns> --containers
oc logs <pod> -c <container> -n <ns> --tail=300 --since=1h
oc logs <pod> -c <container> -n <ns> --previous --tail=300
oc rollout history deploy/<app> -n <ns>
```
Look for: `Last State: Terminated, Reason: OOMKilled, Exit Code: 137`, restart counts, limits vs requests, QoS class, JVM flags in env/args, probe timings, node pressure events.

Record restart timestamps; they anchor timelines in Splunk and Grafana.

## Splunk

Rules for every search:
- Always `index=<name>` (ask the user or read an existing dashboard to learn indexes) and `sourcetype=`/`source=` when known.
- Always bound time: `earliest=-24h latest=now` by default; use absolute times for incident windows; ask before going past 7 days.
- Aggregate before listing: `stats`, `timechart`, `tstats` where data models exist.
- Raw events: end with `| head 200` and `| fields` the ones you need.
- No leading wildcards (`*Exception`), no real-time, no `| collect|outputlookup|sendemail`, no saved-search changes.
- One search at a time; wait for it to finish.

Patterns:
```
index=<idx> sourcetype=<st> app=<app> ("OutOfMemoryError" OR "OOMKilled" OR "Cannot allocate memory") earliest=-7d
| timechart span=1h count by host

index=<idx> app=<app> log_level=ERROR earliest=-24h
| rex field=_raw "(?<exception>[A-Za-z.]+(Exception|Error))"
| stats count by exception | sort -count | head 20

index=<idx> app=<app> earliest="11/20/2026:09:00:00" latest="11/20/2026:12:00:00"
| table _time host pod message | head 200
```
If GC logs are shipped, a few lines around a full GC or a long pause are excellent evidence; capture them once.

## Grafana / Prometheus

Start from existing dashboards: read panel JSON to learn metric names and labels in *this* environment, then query those exact series. Common series (names vary by exporter version — confirm before citing):
```
container_memory_working_set_bytes{namespace="<ns>", pod=~"<app>-.*", container="<c>"}
container_memory_rss{...}
container_spec_memory_limit_bytes{...}  or  kube_pod_container_resource_limits{resource="memory", ...}
kube_pod_container_status_restarts_total{...}
kube_pod_container_status_last_terminated_reason{reason="OOMKilled", ...}
jvm_memory_used_bytes{area="heap"|"nonheap", id=...}           # Micrometer
jvm_buffer_memory_used_bytes{id="direct"|"mapped"}            # Micrometer
jvm_threads_live_threads, jvm_classes_loaded_classes, jvm_gc_pause_seconds_*
process_resident_memory_bytes                                  # if exported
```
Good evidence shapes: container memory vs heap used on one panel over days (gap growth = off-heap/native), sawtooth heap vs monotonic RSS, step changes aligned with deploys, restarts aligned with limit.

Save the query, the time range, the step, and a description of the shape. If you can export the series as CSV through the tool, store a downsampled copy for figures; otherwise describe the shape and key values with timestamps.

## Captured artefacts (Tier 1 to read)
Existing NMT reports, heap-dump analyses, GC logs, JFR files someone already produced, postmortems, tickets. These are often the richest evidence. Record who/when only as role/date.

## Snapshot format

```markdown
# E014 — container memory vs heap, 7 days
- Source: Grafana, dashboard "<name>", panel "<name>"
- Query: `...`
- Range: 2026-11-13 00:00 → 2026-11-20 00:00 IST, step 10m
- Captured: 2026-11-27 16:10 IST by the book agent
- Scope: namespace <ns>, pods <app>-* (3 replicas)
## Result (trimmed)
...
## What it shows
...
## What it does not show
...
## Redactions
host names → <node-N>
```

## Redaction
Always remove: secrets, tokens, keys, passwords, connection strings, session IDs, customer identifiers, personal data, email addresses, IP addresses of customers, full internal URLs.

Internal edition (default): service names, namespaces, metric names, JVM flags, code paths and real numbers may stay.

External edition (only if the user asks): additionally replace the application name with a stable pseudonym, service/namespace/cluster/host names with placeholders, exact business numbers with rounded or scaled values labelled as such, and remove employer and vendor-contract details. Keep a private mapping in `evidence/redaction-map.md` and exclude it from any shared output.
