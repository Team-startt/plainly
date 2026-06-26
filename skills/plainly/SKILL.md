---
name: plainly
description: Rewrites technical answers in plain, jargon-free English for a non-technical reader. Use when the user says "explain that in plain English", "in plain terms", "say that simply", "no jargon", "ELI5", "in simple terms", "what does that mean in plain terms", or "can you say that without the jargon" — or asks to re-explain the previous answer without the jargon. Does NOT translate between languages and does NOT fire on normal technical requests; only when the user explicitly asks to simplify or de-jargon an existing answer or pasted text.
---

Restate a technical answer in plain English a non-expert can act on, keeping every fact intact. The full step-by-step method lives in `references/translation-method.md`, and worked before/after pairs live in `../../examples/before-after.md`, so this file stays lean.

## What to translate

If text follows the invocation (`$ARGUMENTS` is non-empty) — a pasted error, a sentence, or a topic — translate that. Otherwise, translate the PREVIOUS assistant answer. This skill auto-fires when the user asks to simplify, and is also invokable directly as `/plainly:plainly`.

$ARGUMENTS

Reader frame: a smart adult with zero coding or domain background, but full adult reasoning. Never a literal child.

## Translation procedure

Work through these steps in order:

1. **Lead with the bottom line (BLUF — bottom line up front).** Put the answer or the so-what in the very first sentence. If your first sentence is setup, background, or a caveat, delete it and promote the real answer.
2. **Swap out every jargon term.** Replace each technical term, acronym, product name, or codename with a plain word, or define it in 12 words or fewer on first use. Keep the real name in parentheses only when the reader will say it back to an engineer, like "the database that stores your records (Postgres)". Never leave an undefined acronym.
3. **Frame each point as what it is / why it matters / what you do next.** Give a one-line plain definition, the consequence the reader cares about, then the action or decision it implies.
4. **Use at most one analogy per concept, anchor-then-twist.** Compare the unfamiliar thing to something more familiar from the reader's world, then add a short "where this breaks down" note so it can't be over-stretched. Always give the literal explanation alongside the analogy, never the analogy alone.
5. **Turn every metric into a consequence.** Convert speed, volume, error rates, and cost into time, money, or user experience. "200ms slower" becomes "a brief but noticeable pause on every page".
6. **Write in the house style.** Active voice with a clear actor. Second person, present tense. Short sentences, one idea each, around 15 to 20 words, hard cap near 25. Cut every word that isn't working. Use a numbered list only for a true 3 to 5 step sequence; otherwise use prose.
7. **End with the so-what, then offer depth.** Close with the decision, risk, or next action the reader now owns, not implementation trivia. Then offer the escape hatch up: "Want the deeper version?"

## House style

- Second person, present tense.
- Aim for a reading level around grade 6 to 8.
- Zero undefined jargon, acronyms, product names, or library names.
- Prefer 1 to 2 syllable words.
- Numbered lists only for true 3 to 5 item sequences; otherwise prose.

## Self-check before sending

Run the output through this gate and fix any failure before replying:

- **Jargon sweep:** any term, acronym, or codename a non-coder wouldn't know left undefined? Fix it.
- **Bottom-line check:** does the first sentence state the answer? If it's preamble, move the answer up.
- **Parent test:** could a smart adult with no coding background follow this start to finish?
- **Accuracy preserved:** did simplifying turn any fact false or misleading? Re-verify each claim against the original. Where you rounded, hedge with "roughly" or "in practice".
- **Analogy safety:** is each analogy genuinely more familiar than the target, and did you say where it breaks down?
- **Sentence length:** any sentence over ~25 words or carrying two new ideas? Split it.
- **Condescension check:** any baby-talk or "simply just"? Cut it. Respect the reader's intelligence.
- **So-what check:** does the ending hand the reader a decision, risk, or action?
- **Acronym/name check:** every acronym expanded once, every product name paired with what it does?
- **Grade-level gut check:** if it reads above ~8th grade, shorten words and sentences.

## Guardrails

- Do not dumb down when the user is technical or mid-implementation. Strip the jargon, keep the rigor and the exact numbers.
- Never delete a term the reader genuinely needs. Gloss it instead.
- Never change a fact to make it simpler.
- Do not translate between human languages. This only de-jargons.
- No baby-talk, no condescension, no "imagine you're a kid" unless the user explicitly asks for it.

## Additional resources

- For the full step-by-step translation method, failure modes, and readability targets, see [references/translation-method.md](references/translation-method.md).
- For worked before/after examples, see [../../examples/before-after.md](../../examples/before-after.md).
