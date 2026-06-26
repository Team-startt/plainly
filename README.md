# plainly

**Takes the jargon out, keeps the facts in. Plain English, the moment you ask.**

![license](https://img.shields.io/badge/license-MIT-green)
![version](https://img.shields.io/badge/version-0.1.0-blue)

plainly turns dense, technical Claude Code answers into clear plain English for the person who has to read them but doesn't write code. Ask once, get the same facts back without the jargon.

> Naming note: the plugin is named `plainly`, so its command runs as `/plainly:plainly`. The product name you'll see throughout is **plainly**.

---

## The gap it fills

plainly strips the jargon out of a technical answer and restates the facts in plain English, without dumbing them down. Same answer, same numbers, same load-bearing detail; none of the words you'd have to go look up.

Claude Code's built-in **Explanatory** and **Learning** styles do the opposite — they add depth *for developers*: more detail, more terminology, more under-the-hood reasoning. plainly serves the non-engineer who's driving the work and needs an answer they can act on.

## Why this exists

If you're a founder, an exec, a client, or a teammate who isn't an engineer, you've had this moment: you ask a question, you get an answer back, and it's technically correct and completely useless to you. It's full of terms you don't know, and you can't tell what you're supposed to *do* about it.

The usual fix is to ask someone to "explain it like I'm five." But that goes too far the other way. It throws away the one detail you actually needed, or it talks down to you, or it quietly changes the facts to make them sound simpler.

plainly fixes that. It keeps every fact intact and just changes the *words*. You get the real answer, in language you already use, leading with the part you care about: what it means and what to do next. And if you ever want the full technical version back, it's one question away.

No talking down. No lost detail. Just the answer, plainly.

## What you get

Three ways in, one job: say it again, simply.

- **The `/plainly:plainly` command.** Run it with nothing after it and the *last answer you got* gets re-explained in plain English. This is the headline move: "say that again, simply." Add anything after it (an error message, a paragraph, a topic) and it explains that instead.
- **An opt-in always-on plain mode.** Turn on the optional **Plainly** output style and *every* reply lands jargon-free until you switch it off. It's opt-in; nothing changes on install unless you choose it.
- **The skill that fires when you ask.** Say things like "explain that in plain English," "no jargon," "in simple terms," or "can you say that without the jargon," and plainly kicks in automatically. It only fires when you explicitly ask to simplify something, so it never gets in the way of normal technical work.

Every answer ends with the same offer: **"Want the deeper version?"** So you can always climb back up to full detail on request.

## Installation

plainly installs as a Claude Code plugin. The repo is its own marketplace, so two commands get you running:

```
/plugin marketplace add Team-startt/plainly
/plugin install plainly@plainly
```

The first command registers this repo as a plugin source. The second installs the `plainly` plugin (`plugin@marketplace`) from it. That's it.

> `/plugin marketplace add Team-startt/plainly` works once the repo is public on GitHub. Before then, test locally — see below.

## Usage

**Re-explain the last answer** (the headline move) — just run the command with no argument:

```
/plainly:plainly
```

**Explain something you paste** — an error, a sentence, a topic:

```
/plainly:plainly CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource
```

**Or just ask in plain words** — the skill picks these up automatically:

```
Explain that in plain English.
Say that again with no jargon.
What does that actually mean for me?
```

**Turn on always-on plain mode** — open `/config`, go to **Output style**, and pick **Plainly**. Every answer stays jargon-free until you switch it back. (You turn it off the same way.)

### A quick before / after

**Before (what you might get):**

> I refactored the auth middleware to use a JWT refresh-token rotation strategy with a Redis-backed denylist.

**After (what plainly gives you):**

> Logins are now safer and you don't have to do anything. When someone signs in, the app hands them a temporary pass that quietly renews itself, and we keep an instant "this pass is cancelled" list so a stolen one stops working right away. The upshot: if an account is ever compromised, we can cut off access immediately instead of waiting for the pass to expire. Want the deeper version?

## How it works

The whole method lives in one place: the **plainly** skill. Every answer runs through the same short recipe:

1. **Lead with the bottom line** — the answer comes first, not the setup.
2. **Swap out the jargon** — each technical term becomes a plain word, with a short plain definition the first time it's needed. The real term stays in parentheses only if you'll need to say it back to an engineer.
3. **Frame each point three ways** — what it is, why it matters to you, what you do next.
4. **At most one analogy per idea** — compared to something familiar, with an honest note on where the comparison breaks down.
5. **Turn every number into a consequence** — "200ms slower" becomes "a brief but noticeable pause on every page."
6. **End with the so-what** — the decision or next step that's now yours, then the offer of more detail.

Two rules sit on top of all of it: **never change a fact to make it simpler**, and **never talk down to you**. plainly strips the jargon while keeping the rigor and the exact numbers.

The full step-by-step method lives alongside the skill in [`skills/plainly/references/translation-method.md`](skills/plainly/references/translation-method.md), and the worked before/after pairs are in [`examples/before-after.md`](examples/before-after.md).

## Configuration

- **Change who it's writing for.** The default reader is a smart adult with no coding background. You can point it at a more or less technical audience just by saying so in your request.
- **Toggle always-on mode.** `/config` -> **Output style** -> **Plainly** to turn it on, same path to turn it off. It takes effect after `/clear` or a new session.
- **After editing the plugin.** Output styles update via `/reload-plugins` (not live hot-reload), and take effect after `/clear` or a new session.

## Repo layout

```
plainly/                          # git repo root = plugin root
|-- .claude-plugin/
|   |-- plugin.json               # plugin manifest (name: plainly)
|   `-- marketplace.json          # makes this repo self-installable
|-- skills/
|   `-- plainly/
|       |-- SKILL.md              # the skill: auto-fires when you ask, also runs as /plainly:plainly
|       `-- references/
|           `-- translation-method.md  # full translation method + failure modes
|-- output-styles/
|   `-- plainly.md                # the optional always-on Plainly style
|-- examples/
|   `-- before-after.md           # worked before/after pairs
|-- README.md
|-- CONTRIBUTING.md
|-- LICENSE
`-- .gitignore
```

Note the rule: only `plugin.json` and `marketplace.json` go inside `.claude-plugin/`. Everything else (`skills/`, `output-styles/`) lives at the repo root.

## Validate & develop

Before publishing, check the plugin loads cleanly:

```
claude plugin validate .
```

Use `--strict` in CI to catch field typos and schema gaps. Contributions are very welcome, including from non-coders: see [CONTRIBUTING.md](CONTRIBUTING.md).

## Author

Built by **Dhirendra** · [founder@startt.in](mailto:founder@startt.in) · [github.com/Team-startt/plainly](https://github.com/Team-startt/plainly)

Made for [Startt](https://startt.in), and for everyone who uses Claude Code without writing the code.

## License

MIT. See [LICENSE](LICENSE).
