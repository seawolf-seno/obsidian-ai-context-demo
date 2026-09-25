---
title: How This Works
type: lesson
updated: 2026-09-25
---

# How This Works: Obsidian as Context for AI

Everything else in this folder is a **fictional example vault** — a fake person named Jordan Rivera with a fake family. Nothing here is real. It exists so you can open it, click around, and see a *pattern* you can copy for yourself.

## The core idea

An AI assistant is only as good as what it knows about you. Ask a generic chatbot "what should I get my brother for his birthday?" and it can only guess. Give it a folder of notes that say who your brother is, what he's into, and what you got him last year — and suddenly it can actually help.

**Context is king.** More relevant, well-organized context = better, more specific, more useful answers. This vault is one way of building that context once, so you never have to retype it.

## Why this structure specifically

1. **Folders by life area, numbered** (`00-Identity`, `01-Faith`, `02-Family`, ...) — so both you and an AI reading the file tree get a sense of priority order just from the numbers.
2. **One note per person or topic** ("atomic notes") instead of one giant journal. Small, focused notes are easier to update and easier for an AI to pull just the relevant piece from.
3. **`[[Wikilinks]]`** connect related notes. Click one in Obsidian and it jumps there; in Graph View you can see your whole life as a network. For an AI, links are a hint: "if you need more on this, here's where to look."
4. **Frontmatter** (the `---` block at the top of each note) is structured metadata — title, type, tags, last-updated date. Small, but it lets you (or a script, or an AI) filter and sort notes reliably.
5. **A dedicated `99-AI-Context/AI-Agent-Guide.md`** — a note written *specifically* to an AI reader, not to yourself. It states your priority order and how to interpret the rest of the vault. This is the single highest-leverage file in the whole vault.
6. **Placeholder "To fill in" sections** — notes don't have to be complete to be useful. Starting a note with the *shape* of what belongs there (even empty) makes it much faster to fill in later, and shows an AI what kind of information you consider worth tracking even before you've tracked it.

## How to actually use it with an AI

- **Claude Code / any AI tool with file access**: point it at this folder and ask a question that depends on the context (e.g. "what should I plan for Mia's birthday?"). Compare that answer to asking the same question with no files attached.
- **Claude Projects / ChatGPT Custom GPTs**: upload the relevant notes as "knowledge" and set custom instructions referencing `AI-Agent-Guide.md`'s priority order.
- **Google NotebookLM**: drop the markdown files in as sources — great for *seeing* how an AI grounds its answers in specific notes, with citations back to the source file.

## Build your own — suggested steps

1. Copy this folder structure, but swap in a fake name at first if you're nervous about privacy (just like this demo does).
2. Write your own `Priorities.md` — your actual top 3–5 things, in your actual order. This is the hardest and most valuable file to write honestly.
3. Add one real note under Family/Friends and one under a hobby you actually have. Don't do the whole vault at once.
4. Ask an AI a question that depends on what you just wrote, and see if the answer feels *like you* or generic.
5. Keep adding notes over time — the vault gets more useful the more accurate context it holds, not the more files it has.

## A privacy note (important)

Once you start writing real things about real people, be thoughtful:
- Don't put passwords, SSNs, or financial account numbers in any note.
- Categories like a family member's health notes are sensitive — think about whether that file should ever leave your own device (no cloud sync, no sharing) even if the rest of your vault is fine to share.
- If you ever want to show someone else your vault (a classmate, a teacher, an AI you don't fully trust), make a sanitized copy the way this demo is a sanitized copy of a real one — don't hand over the real thing by default.
