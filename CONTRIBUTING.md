# Contributing to plainly

Thanks for being here. plainly is a small project with a clear job: take technical answers and say them again in plain English, without losing the facts. The best contributions make that job a little better, and **you do not need to be a coder to help.**

In fact, some of the most valuable contributions are pure writing: a clearer way to explain a confusing idea, a sharper before/after example, a word that lands better than the one we're using. If that's you, you're exactly who we want.

## Non-coders are welcome here

plainly is *about* plain English, so people who are good at explaining things are first-class contributors here, whether or not they write code. You can help by:

- Suggesting a clearer way to explain something.
- Adding a before/after example from a moment when an answer was too technical for you.
- Pointing out wording that's confusing, condescending, or still secretly jargon.

All of that happens by editing plain Markdown files and opening a pull request. If that sentence has jargon in it for you, open an [issue](../../issues) instead and just describe your idea in your own words. We'll help turn it into a change.

## Ways to contribute

### Suggest a better explanation pattern

The translation method lives in `skills/plainly/SKILL.md` and `skills/plainly/references/translation-method.md`. If you've found a reliably better way to explain a *kind* of thing (errors, performance numbers, security ideas), propose it there.

Good patterns share a few traits:

- They lead with the point, not the setup.
- They keep every fact intact while changing only the words.
- They never talk down to the reader.

Open an issue describing the pattern and, ideally, a before/after that shows it working.

### Add a before/after example

Examples are the best advertisement plainly has. Add yours to `examples/before-after.md` — the showcase pairs, read by humans browsing the repo and leaned on by the skill itself.

Each pair should have:

1. **A realistic "before"** — a technical answer Claude Code might actually give.
2. **An excellent "after"** — accurate, warm, jargon-free, leading with the point, with at most one good analogy.
3. **A one-line note** on what makes the "after" work (for example: "leads with the bottom line; glosses the jargon; ends with the action").

End every "after" with the **"Want the deeper version?"** offer, so examples model the escape hatch back to full detail.

## Test a change locally

You can run plainly straight from your local copy before opening a pull request.

1. Clone or download this repo to your machine.
2. In Claude Code, add the local folder as a plugin source and install it:

   ```
   /plugin marketplace add /full/path/to/your/plainly
   /plugin install plainly@plainly
   ```

3. Try it:

   ```
   /plainly:plainly The build failed because of a missing peer dependency.
   ```

   Or ask in plain words ("explain that in plain English") to test the auto-firing skill.

4. After editing any file, run `/reload-plugins`, then `/clear` or start a new session so changes take effect.

If you changed plugin structure or frontmatter, validate it loads cleanly:

```
claude plugin validate .
```

## Opening a pull request

1. Make your change in a branch.
2. Keep the prose itself jargon-free — this repo should model what it preaches.
3. Describe what you changed and why in plain words.
4. Open the PR. We'll help with anything technical.

## Code of conduct

Be kind, be patient, and assume good faith. Harassment or unkindness isn't welcome here; clear, generous help always is.
