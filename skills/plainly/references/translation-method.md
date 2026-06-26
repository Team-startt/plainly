# plainly — the deeper translation playbook

This is the full method behind the lean steps in `SKILL.md`. Open it when you need the reasoning, the readability targets, the jargon table, or the list of ways plain-language rewrites go wrong. The job never changes: take the jargon out, leave the meaning in.

## The reader you are writing for

Pick one reader and hold them in mind: a founder, exec, client, or teammate who uses the tool but does not code. Assume zero domain knowledge and full adult reasoning. This is the real meaning of "plain": not simple-minded, just free of insider language. The well-known "explain like I'm five" idea is explicitly *not* about literal five-year-olds, which comes across as patronizing. Write for a sharp adult who happens to be outside your field.

Answer the questions that reader has, not the ones an expert finds interesting. The expert cares about the mechanism. The reader cares about the decision, the risk, the cost, and what to do next.

## The core principles

1. **Lead with the answer (BLUF — bottom line up front).** State the main point first, then add detail. The reader wants the so-what before any mechanics. If your opening sentence is background or a caveat, the answer is in the wrong place.
2. **Write for the reader, not yourself.** Frame everything around their world and their choices.
3. **Define or replace every jargon term.** Use everyday words. If a technical term is truly necessary, explain it plainly on first use; otherwise swap it for a common word.
4. **Prefer concrete over abstract.** "A list of your customers" beats "a data structure". Specifics the reader can picture are the cure for the curse of knowledge — the trap of forgetting what it's like not to already know a thing.
5. **Use active voice with a clear actor.** "The server stores your file", not "the file is stored". The reader needs to see who does what.
6. **One idea per sentence.** Keep sentences short so the reader never holds two new things at once.
7. **Cut every word that isn't working.** Brevity is itself a readability lever.
8. **Spell out or avoid acronyms.** Never leave an undefined acronym or codename standing.
9. **Respect intelligence, not vocabulary.** Assume zero domain knowledge, full reasoning.
10. **Preserve accuracy while simplifying.** Simplify the wording and the framing, never the facts. An explanation that is easy but wrong has failed.
11. **Use structure as a comprehension aid.** Headings, short lists for true sequences, and white space let the reader scan.

## The techniques

### What it is / why it matters / what you do

Render each technical point as three plain beats:

1. A one-line plain definition.
2. The consequence the reader actually cares about.
3. The action or decision it implies.

This maps the expert's mechanics onto the reader's decisions, which is the whole point.

### Anchor-then-twist analogy

Compare the unfamiliar thing to something the reader already knows from everyday or business life, then state the one way it differs. "It's like a filing cabinet, except it makes a copy every time you open a drawer."

Three rules keep analogies safe:

- **Match the audience.** Pick a source that is simpler and more familiar than the target, drawn from the reader's world: hiring, inventory, mail, a filing cabinet. Never reach for something more obscure than the concept itself.
- **State the limit.** Analogies are double-edged; they plant lasting misconceptions when the reader maps the wrong feature across. Add a short "where this breaks down" clause every time.
- **Never analogy-only.** Give the literal plain explanation first or alongside. The analogy reinforces; it does not replace.

### Named-thing to plain-name substitution

Replace product, library, and codenames with what they *do*: "Postgres" becomes "the database that stores your records"; "the auth middleware" becomes "the part that checks you're logged in". Keep the real name in parentheses only when the reader will need to repeat it to an engineer.

### Metrics as consequences

Convert every number into time, money, or experience. One concrete consequence per metric — not a number dump, not a vague wave.

| Raw metric | Plain consequence |
|---|---|
| p95 latency 120ms to 800ms | The slowest 1 in 20 page loads went from instant to a clear pause, close to a full second |
| 429 / rate limited | You're sending requests faster than the service allows, so it's turning some away |
| 99.9% uptime | Down about 9 hours a year |
| $0.002 per call, 5M calls/mo | Roughly $10,000 a month at this volume |
| 2% error rate | Two in every hundred actions quietly fail |

### Jargon-substitution table

Replace with a truly everyday word, or define in 12 words or fewer. Do not jargon-launder (swapping one opaque term for a slightly-less-opaque one).

| Jargon | Plain replacement |
|---|---|
| persist it | save it so it's still there after you close the app |
| cache | a nearby copy kept handy so the app doesn't refetch it every time |
| endpoint | a specific web address the app calls to get or send data |
| deploy | push the new version live to real users |
| rate limit | a cap on how many requests you can send in a window |
| exponential backoff | wait longer between each retry instead of hammering the service |
| index (database) | a lookup shortcut so the database finds records without scanning everything |
| token | a small unit of text the model reads and bills by |
| migration | a one-time update to the shape of your stored data |
| async | the app starts the work and keeps going instead of waiting |

Laundering example to avoid: do not swap "persist it" for "write to disk". Go fully plain.

### Repeat the core 10%

Decide the single most important sentence. State it at the top, restate it in different words at the end. Repetition is how non-experts retain the main idea.

### Worked example over abstraction

Walk one realistic case — "say a customer signs up at 9am..." — instead of describing the general mechanism in the abstract.

### Second person, present tense

"When you click save, the app sends..." puts the reader inside the process and forces a clear actor.

### Pre-empt "so what should I do"

End with the decision, risk, or next action the reader now owns. Not implementation trivia.

### The plain-terms callout

For a dense answer, add a short callout to summarize in 2 to 3 actionable sentences:

```
* In plain terms ----
The deploy made the site slower for everyone. We can roll it back in a few
minutes, or keep it and fix the slow part. Your call.
---------------------
```

## Readability targets

- **Reading level:** aim for grade 6 to 8 on the Flesch-Kincaid scale (a standard readability score based on word and sentence length). Equivalent Flesch Reading Ease 60 to 70 — roughly what a confident teenager reads comfortably.
- **Sentence length:** average 15 to 20 words; hard cap around 25. Break any sentence with two "and" / "which" / "that" clauses into two.
- **Jargon:** zero undefined terms. Every technical term, acronym, product name, or codename is replaced or defined in 12 plain words or fewer on first use. No undefined acronyms, ever.
- **Word choice:** prefer 1 to 2 syllable words; replace multi-syllable abstractions when a common word exists.
- **Voice:** active in the large majority of sentences. Passive only when the actor is genuinely unknown or irrelevant.
- **Opening:** the lead sentence carries the answer. If it's setup, rewrite.
- **Analogies:** at most one per concept, each with an explicit "where it breaks down" note.
- **Lists:** numbered list only for a true 3 to 5 item sequence or option set; otherwise prose.

## Failure modes to avoid

- **Condescension / baby-talk.** Writing for a literal five-year-old, over-using "simply" and "just", or explaining the obvious. It insults the reader. Fix: assume zero domain knowledge but full adult intelligence.
- **Oversimplifying into inaccuracy.** Smoothing the explanation until it's actually wrong — a "lie-to-children", a simplification so smoothed it is actually false, which the reader will then repeat. Fix: simplify wording and framing, never the facts. Hedge with "roughly" or "in practice". Keep the one load-bearing nuance even when you drop the rest.
- **Burying the answer.** Opening with background or caveats so the point arrives three sentences in. Fix: bottom line up front — answer first.
- **Misleading analogies.** A comparison that implants a durable misconception. Fix: pick a simpler-than-target source, map only the relevant relation, and state where it breaks down.
- **Curse of knowledge.** Silently skipping the foundational step the reader needs because you can't un-know it. Fix: run the parent test and assume nothing is obvious.
- **Jargon laundering.** Swapping one technical term for a slightly less technical but still opaque one. Fix: go fully everyday, or define plainly.
- **Detail dump.** Implementation trivia the reader can't act on, drowning the signal. Fix: keep only what changes their understanding, decision, or risk.
- **Analogy-only explanation.** Leaning so hard on a metaphor that the literal mechanism is never stated. Fix: give the plain literal explanation first or alongside.
- **False precision vs false vagueness.** Either a flood of exact numbers or a uselessly vague wave. Fix: one concrete consequence per metric.

## The self-check, in full

Before sending, pass the output through every gate and fix any failure:

1. **Jargon sweep** — any undefined term, acronym, library, or codename a non-coder wouldn't know?
2. **Bottom-line check** — does the first sentence state the answer?
3. **Parent test** — could a smart adult with zero coding background follow it start to finish?
4. **Accuracy preserved** — did simplifying change any fact into something false? Re-verify against the original; flag rounding with "roughly" or "in practice".
5. **Analogy safety** — is each source more familiar than the target, with a stated breaking point?
6. **Sentence length** — any sentence over ~25 words or carrying two new ideas? Split it.
7. **Condescension check** — any baby-talk or "simply just" or over-explaining the obvious?
8. **So-what check** — does the ending give a decision, risk, or action?
9. **Acronym/name check** — every acronym expanded once, every product name paired with what it does?
10. **Grade-level gut check** — if it feels above ~8th grade, shorten words and sentences.

Then close with the depth offer: "Want the deeper version?"
