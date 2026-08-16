# pi-plain-english

A [pi](https://github.com/earendil-works/pi-coding-agent) extension that makes the AI talk like a human, not a developer manual.

Most AI coding assistants answer questions like they're talking to a senior engineer who knows the codebase inside out. This extension injects instructions every turn so the AI:

- **Uses no jargon** — or explains it instantly in plain words
- **Explains with real-life analogies** — cars, parking, water pipes, plugging in wires, cooking, mail delivery
- **Asks simple questions** — plain words with easy (a/b/c) choices instead of "SSR or CSR?"
- **Walks you through steps like a recipe** — what it's doing, then what happened, then what it means for you

## Install

```bash
pi install git:github.com/dejay2/pi-plain-english
```

Then restart pi or run `/reload`.

## Usage

It's **on by default**. You'll see `🗣 plain english` in the footer when active.

- `/plain-english` — toggle on/off
- `/plain-english on` / `/plain-english off` — set explicitly

Tool calls and code stay technical under the hood — only what the AI *says to you* changes.
