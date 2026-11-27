# Simple words first

The technique (learned from *Thing Explainer*, not copied from it): a reader who can **see** a thing and **say** what each part does in plain words has a hook to hang the jargon on. Jargon introduced before that hook slides off.

Borrow the method only. Don't reuse that book's text, drawings, labels, cover look or title style. Don't force a strict 1,000-word vocabulary — this is a technical book and the reader must leave knowing the real terms. Use simple words as the **first layer**, then climb.

## The explanation ladder (every important idea climbs it)

1. **Picture** — a big labelled drawing of the thing (see "Labelled cutaways" below).
2. **Simple words** — what it is and what it's for, using everyday words. Short sentences. No term the reader hasn't met.
3. **Real name** — "People call this a *pod*." The real term in bold, once, at the moment the reader already knows what it names.
4. **How it works** — the mechanism traced step by step, now using the real names.
5. **Precise version** — the exact definition, the edge cases, what the simple version left out, version-specific details. Flag it: "The simple picture said X. More precisely, …"
6. **In our system** (if there's context) — where this exact thing lives in the user's code, config, logs or dashboards.

Not every paragraph needs all six. Every *key idea* does.

## Simple-word names

For each important part, give a plain name that says what it **does**, then keep using both consistently:

| Real name | Simple-word name | One-line plain explanation |
|---|---|---|
| Container | box a program lives in | Keeps one program and everything it needs together, apart from others |
| Pod | box holder | The smallest thing the cluster starts, moves and stops; holds one or more boxes |
| Memory limit | how-much-it-may-take line | If the program goes over this line, it's stopped |
| Garbage collector | clean-up helper | Finds things the program no longer needs and frees their space |
| Load balancer | traffic sharer | Hands each new request to one of several copies |
| Message queue | waiting line for messages | Holds messages until someone is ready to read them |
| Cache | nearby copy | Keeps a copy close so you don't fetch it again |

Rules:
- Name by job, not by shape. "Clean-up helper", not "the round thing".
- Be honest: a simple name must not suggest something false. If it can mislead, add the warning in the precise layer.
- A little humour is welcome when it helps memory; never cute at the cost of accuracy.
- Keep the list in `planning/word-list.md`; the glossary prints both columns.

## Writing in simple words

- Prefer common words: *use, send, keep, wait, full, empty, copy, line, box, path, ask, answer, break, fix*.
- One idea per sentence for the first pass. Lengthen sentences in the precise layer.
- Replace abstract nouns with actions: "the program asks for memory" beats "memory allocation occurs".
- Numbers with a feeling: "about as much as 200 phone photos" — then the exact figure with units.
- Analogies must map structurally (parts ↔ parts, flow ↔ flow). State where the analogy breaks.
- Never talk down. Simple words are a courtesy, not a judgement about the reader.

## Labelled cutaways (the book's signature figure)

One per chapter: a big drawing of the whole thing, opened up, with many small callouts.
- Draw the **whole** first (system, machine, process, request journey), then cut it open to show inside parts.
- 8–20 callouts. Each: a simple-word name + one short line on what it does. Real names appear in a small second line or in the legend.
- Leader lines from label to part; labels outside the drawing where possible.
- Include one or two small surprises the reader will notice ("this line is empty most of the time — that's normal").
- Zoom across chapters: chapter 1 shows the whole; later chapters reuse the same drawing with one area enlarged.
- Build as hand-written SVG (precise labels) — see `figures.md`. Never let an image generator write labels.
- Alt text describes what the parts do and how they connect, not the drawing style.

## Simple-words editorial pass

For each chapter:
- Does every key idea have a picture and a plain-words explanation **before** its real name?
- Is every real term introduced once, in bold, after the plain version, and listed in the glossary with its simple name?
- Does any simple explanation say something false? Fix it or flag it in the precise layer.
- Could a reader at the stated starting level explain the cutaway to a friend using only its labels?
- Is the precise layer actually precise (units, versions, edge cases, citations)?
- Is there any condescension, forced cuteness, or analogy carried past where it holds?
