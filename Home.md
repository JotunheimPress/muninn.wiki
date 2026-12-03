# Muninn

**Character memory for LLM chat and story apps**: companions, role-play, interactive fiction, voice assistants. Named for Odin's raven of memory.

Muninn is a Python library, not a service. It has no server, no database and no model of its own. Your app keeps its LLM client, its prompts and its storage, and passes Muninn what each call needs. Muninn handles the parts of memory that don't depend on what your app is about:

- **Fitting the context window**, so an over-long prompt never silently loses its system block ([[Context and Folding]])
- **Folding long conversations** into memory in context-sized passes, never truncating them ([[Context and Folding]])
- **Summaries that can't lose the story**: append-only notes, a "Where things stand" line, and checks that reject a bad pass ([[Summaries and Long-Term Memory]])
- **Semantic recall** of past turns and facts, with a conservative relevance gate and an optional keyword index ([[Recall]])
- **Fact dedupe and reinforcement**, so a detail that keeps coming up outlasts one mentioned once ([[Facts and Reinforcement]])
- **An optional choice backend** for memory's yes/no decisions (is a turn worth reading, does a fact expire), so the model picks a label instead of inventing an answer ([[Facts and Reinforcement]])
- **Relationships and per-character memory**: multi-axis relationship state, emotion valence, and what one character remembers about another ([[Relationships and Characters]])

Most of it needs nothing but your chat model. [[Optional Memory Systems]] covers what you can add (embedding vectors, a keyword index, a choice backend) and why, and [[Context Window and Model Choice]] covers how a bigger window, a different model or more memory changes the budgets.

> **Alpha.** Muninn is at `0.1.0a5`. Any release may change the API, and behaviour changes are always called out in the [changelog](https://github.com/JotunheimPress/muninn/blob/main/CHANGELOG.md). See [[Versioning and Releases]].

## Start here

New to long-term chat memory? Read [[Chat Memory Management]] first: what a memory system adds over session history and a summary fold, the three memory tiers, and how they share the context window. Then [[Adding Memory to a Basic Chat]] shows that change in code: a plain chat with a summary fold, and the same chat with Muninn.

1. [[Getting Started]]: install, the optional embedding model, and a minimal integration
2. [[Architecture]]: what your app provides, what Muninn does, and one chat turn end to end
3. The topic pages in the sidebar, for each part in depth

## Principles

- **Best effort.** Nothing in memory may fail a chat turn. With no embedding model there is no recall and dedupe compares strings. A corrupt index reads as empty.
- **Nothing is lost silently.** Folds are split into passes rather than truncated, summaries are appended to rather than rewritten, and unreadable data is set aside rather than deleted.
- **Measured, not guessed.** The constants come from measurements on real conversations, and the reasons are in the comments next to them.
- **Your app owns policy.** What a memory *says* (the prompts, what counts as a fact) stays in your app. Muninn provides the mechanics.

Source, issues and releases: <https://github.com/JotunheimPress/muninn>. MIT licensed.
