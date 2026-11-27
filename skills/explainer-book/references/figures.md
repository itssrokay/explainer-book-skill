# Figures

Figures are part of the explanation. Every substantial figure answers a named question.

## Choose by question
| Question | Figure |
|---|---|
| What is this whole thing and what does each part do? | **Labelled cutaway** — one per chapter, simple-word callouts (see `plain-words.md`) |
| What are the parts and boundaries? | Architecture diagram (the recurring system map) |
| Who calls whom, in what order? | Sequence diagram |
| What happened when? | Timeline (restarts, deploys, alerts, panel shapes) |
| How does state change? | State diagram (pod lifecycle, connection states) |
| Where does memory live? | Stacked/nested box map (container limit ⊃ RSS ⊃ heap, metaspace, threads, code cache, direct buffers, malloc) |
| What does the data look like? | Chart from a snapshot (label "measured, E###" or "illustrative") |
| Which option? | Decision table |
| What changed? | Before/after pair of the recurring diagram |

## Formats (prefer editable, text-based)
- **Mermaid** (`.mmd`, also inline in Markdown with a ```mermaid fence) for flow, sequence, state, timeline, dependency graphs.
- **Hand-written SVG** for memory maps and annotated panels where layout matters. Use `viewBox`, system fonts, ≥ 11 px labels at A4 width.
- **Excalidraw** JSON if the environment has it and the user likes sketches.
- Charts: write the downsampled data from a snapshot into the figure source; never draw a "measured" chart from memory.
- Never trust an image generator for exact labels, code, or terminal output.

## Visual language (keep constant, record in the bible)
- One colour per memory area / component across the whole book, plus a pattern or label so meaning never depends on colour alone.
- Solid arrow = request/call; dashed = async/event; dotted = "reads metric from".
- Callout style: simple-word name in regular weight, real name smaller beneath or in the legend; leader lines thin and straight.
- Real-system names in monospace; fictional scene elements never in figures of the system.
- The recurring system diagram evolves: same layout, highlighted changes per chapter.

## Every figure has
- ID `Figure <chapter>.<n>`, title, and a caption that says what to notice.
- Alt text (1–3 sentences describing the meaning, not the pixels).
- Source note: "measured — E014", "from code — path", or "illustrative".
- Placement right after the paragraph that needs it.

If a figure cannot be rendered in the environment, keep the complete source in `figures/`, reference it in the manuscript, and record the limitation. Never claim to have inspected an image that doesn't exist.
