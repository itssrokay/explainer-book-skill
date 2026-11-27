# Topic mapping: from a topic name to a book

Any topic — "Kafka consumer lag", "TLS for developers", "Terraform drift", "PostgreSQL locking", "CI/CD", "Java memory" — becomes a book through the same map. Write it to `planning/topic-map.md` (template: `templates/topic-map.md`) before designing chapters.

## 1. Pin the topic down
- One-sentence scope: what is in, what is deliberately out.
- The reader's job: in what real situation will they use this? (on-call, design review, debugging, onboarding, migration).
- Versions and platforms that matter; which facts are durable vs version-specific.

## 2. Concept inventory
List 20–60 concepts. For each: one-line definition, prerequisites, and which concept it unlocks. Draw `planning/dependency-map.md` as a Mermaid graph. Chapter order comes from this graph, not from a vendor's product menu.

## 3. Mechanisms
The 5–15 things that actually *happen* in the topic (a request crossing a load balancer; a consumer rebalancing; a GC cycle; a lock wait; a pipeline promoting an artifact). For each: starting state, trigger, steps, state changes, observable result. These become the traced examples.

## 4. Misconceptions
The beliefs a capable newcomer holds that are wrong or incomplete ("a green pipeline means it works", "heap = memory", "retries make things more reliable", "more replicas fix latency"). Each good misconception is a chapter puzzle: show the belief, let the reader predict with it, overturn it with evidence.

## 5. Signals and evidence
How the topic's behaviour becomes visible: metrics, logs, traces, CLI output, config, code. For each signal: what it measures, what it can't tell you, common misreadings. In grounded mode, map each to the real dashboard/log/command in this environment.

## 6. Decisions and tradeoffs
Recurring decisions practitioners make (limits, timeouts, retries, partitioning, rollout strategy, alert thresholds, schema changes). For each: options, costs, failure modes, evidence needed, when the advice flips.

## 7. Failure modes
Realistic ways things go wrong, ordered from common to rare, with symptoms and the evidence that distinguishes look-alikes. These feed evidence packets and the capstone.

## 8. Human and organisational side
Who is affected, who owns what, where handoffs and waiting happen, which knowledge is concentrated in one person, what the team is afraid of. Gives the story its consequences.

## 9. Choose the spine
Pick the narrative device that exercises the most mechanisms and misconceptions in a natural order:
- **One incident** investigated across the book (great for debugging topics).
- **An open investigation** the reader can finish by the end.
- **A first on-call week / first month** of a new teammate.
- **A migration or redesign** with decisions and consequences.
- **A system growing** from one service to a modest platform, each chapter forced by a real need.

The continuing system must be small enough to hold in the head and rich enough for every mechanism. In grounded mode it is the user's system; otherwise design it and record it in the bible.

## 10. Draft the chapter sequence
For each misconception/mechanism cluster, one chapter: puzzle → prediction → explanation → evidence → principle → transfer → decision → consequence. Group chapters into parts by reader capability (know the system → read the signals → reason from evidence → decide and recover → learn and improve → independence). Check every chapter's prerequisites against the dependency map.

## 11. Research list
Every consequential fact the book will state, with where it will be verified (official docs, specs, source code, original research). Put entries in the source ledger as they're checked; mark version.

## Reusing the map
A finished topic map is a domain pack. Offer to save it as `domain-packs/<topic-slug>.md` so the next book on a related topic starts from it.
