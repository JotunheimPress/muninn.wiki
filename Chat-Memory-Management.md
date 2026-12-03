# Chat Memory Management: a Developer Abstract

**Who this is for:** developers who have built, or worked on, an LLM chat with the usual two kinds of memory, a session history and a "summarize the old turns" fold, and who now have to add memory that lasts across sessions. It explains what a memory system adds, how short-, medium- and long-term memory divide the work, and how they share a fixed context window. Muninn is the worked example throughout. The ideas apply to any assistant: support agents, research or coding assistants, internal knowledge tools.

> **In one sentence:** a memory system decides, every turn, which past information earns a place in a context window that never grows, and, after every turn, how new information is written down so that it can be found again without losing or inventing anything.

---

## 1. The starting point: session history plus a summary fold

Most chats start here:

```mermaid
flowchart LR
    U["User message"] --> H["Append to session history"]
    H --> Q{"History over the limit?"}
    Q -- no --> P["Prompt = system + history"]
    Q -- yes --> S["Summarize the oldest turns<br/>into one block, replace them"]
    S --> P
    P --> L["LLM"] --> R["Reply"]
    R --> H
    E(["Session ends"]) -.-> X["History and summary<br/>are discarded"]
```

It works for one session. It breaks in predictable ways as conversations grow longer and users return:

| Problem | What actually happens |
|---|---|
| **Nothing survives the session** | The user explains their setup, preferences or constraints again every time. |
| **Silent prompt truncation** | Many backends don't refuse an over-long prompt. They cut it **from the front**, and the front is your system prompt. The model answers with no instructions and no memory, and nothing reports an error. |
| **The summary rewrites itself to death** | "Old summary + new turns → new summary" means every pass re-copies the old text. Once the summary reaches its size cap, each pass spends that space on old material and drops the **new** events. |
| **One bad pass replaces everything** | If the model misreads the fold prompt once (continues the conversation, echoes the instructions, pastes the transcript), that output *becomes* the memory. |
| **Specifics are averaged away** | A summary keeps the gist. "The deploy key is in the ops vault, not the team one" becomes "discussed deploy keys". |
| **Truncated folds lose turns** | A backlog bigger than one model call gets cut to fit, and the cut turns are gone without anyone noticing. |

A memory system fixes these with **tiers that each have one job, a budget for every part of the prompt, and write paths that cannot destroy what's already stored**.

---

## 2. Three tiers of memory

| Tier | Holds | Lifetime | Written | Read | Muninn modules |
|---|---|---|---|---|---|
| **Short-term** | The newest turns, verbatim | This session, until they're folded | Every turn | Every turn, as much as fits | `context` |
| **Medium-term** | A rolling summary of this session's older turns, plus a "Where things stand" line | This session (or one long thread) | In the background, in passes | Every turn, as one block | `fold`, `rolling`, `summary`, `checks`, `text` |
| **Long-term** | Facts and notes that should outlive the session; an index of past turns for search | Across sessions, capped and decayed | After folds, and when a session ends | Every turn: a short pinned block, plus search hits when relevant | `facts`, `consolidate`, `reinforce`, `recall`, `embeddings`, `choice` |

```mermaid
flowchart TB
    subgraph ST["Short-term: verbatim turns"]
        T1["turn n-3"] --- T2["turn n-2"] --- T3["turn n-1"] --- T4["turn n"]
    end
    subgraph MT["Medium-term: rolling session summary"]
        N["notes, oldest first<br/>(oldest condensed past a budget)"]
        W["Where things stand: ..."]
        N --- W
    end
    subgraph LT["Long-term: across sessions"]
        F["Facts and notes<br/>deduped, reinforced, capped"]
        I[("Recall index<br/>embedded past turns and facts")]
    end

    ST -- "fold: older turns leave the window" --> MT
    MT -- "extract: what outlives the session" --> F
    ST -- "index each user turn" --> I
    F -- "re-index on save" --> I
```

Think of it like a person's working memory, their recollection of today, and what they know about you. Each tier is **cheaper and coarser** than the one before it, and each is **written so that the tier below can be rebuilt or extended without loss**.

### Short-term: verbatim turns

This is the session history you already have, with one difference: **it is fitted to the window before the request is sent**, oldest turns first, never by the backend cutting the front.

- `context.effective(setting, backend)` gives the window size to plan against: the configured size, but never more than the backend actually serves.
- `context.fit_history(fixed, history, limit, reserve)` drops the oldest history until *fixed blocks + history + reply reserve* fits. The newest message, the one being answered, is always kept.
- Token counts are **estimates on the safe side** (Muninn uses 4.0 characters per token where real text measured closer to 5). Underestimating costs you a turn of history. Overestimating costs you your system prompt.

### Medium-term: a session summary that can't lose the story

Turns that have dropped out of the window still matter for the rest of the session. The medium tier folds them into a summary **in the background, never on the reply path**, and differs from the naive fold in four ways:

1. **Append, don't rewrite.** Each pass writes notes for the *new* turns only, with the existing notes shown as context. Old notes are never re-copied, so the cap can't push new events out (`rolling.fold`).
2. **Condense the oldest, keep the newest.** Past the budget, only the oldest notes are rewritten shorter. The newest half is never touched (`KEEP_SHARE = 0.5`).
3. **Gate every pass.** A pass that is empty, reads like story or transcript, echoes the prompt, or names people nobody mentioned is **refused**. A refused pass changes nothing, and those turns are tried again later (`rolling.check`, `checks.clean_memory`).
4. **End with "Where things stand:".** One closing line tells the model where the verbatim turns pick up. Without it, long chats drift back to topics that are already settled. Muninn keeps exactly one such line, last, and repairs it with one short call if a pass leaves it out (`summary.finish`, `summary.repair_stand`).

### Long-term: facts and recall

What should outlive the session splits into two shapes, because they're used differently:

- **Pinned facts and notes.** Short, durable statements ("Prefers answers in metric units", "Account is on the enterprise plan; renewal in March"). They go into **every** prompt in a small, fixed-size block, so they have to be few, deduplicated and ranked.
- **A recall index.** Past turns and facts, embedded once. The current message retrieves the few that relate to it, **only when they clearly do**. This brings back the specifics the summaries averaged away.

The long tier is where most of the engineering goes, because errors here **compound across sessions**: an invented fact or a duplicate gets read back into every future prompt.

---

## 3. Budgeting the context window

The window is fixed and everything competes for it. Give every block a budget, decide in advance **who yields to whom**, and let only the verbatim history float.

```mermaid
flowchart LR
    W["Context window<br/>(effective size)"] --> R["Reply reserve<br/>max_tokens + continuation + safety"]
    W --> SYS["System prompt and instructions<br/>fixed, never dropped"]
    W --> LTB["Long-term block<br/>fixed budget"]
    W --> REC["Recall hits<br/>borrowed from the long-term budget,<br/>only on turns with a hit"]
    W --> MS["Medium-term summary<br/>fixed budget, condensed past it"]
    W --> TR["Trailing notes<br/>short reminders after the history"]
    W --> HIS["Verbatim history<br/>whatever is left,<br/>oldest dropped first"]
```

**A worked example** with an 8,192-token window and a 400-token reply cap. The block sizes are illustrative; the reserve formula and the recall share are Muninn's.

| Block | Budget | Source |
|---|---|---|
| Reply reserve | 544 tokens | `reply_reserve(400)` = 400 + 80 (one continuation round) + 64 safety |
| System prompt | ~600 tokens | your instructions |
| Long-term block | 2,400 chars ≈ 600 tokens | an app budget. On a turn where recall finds something, 600 of those characters go to recall hits (`RECALL_RESERVE_CHARS`) |
| Medium-term summary | ≤ 1,600 tokens | `rolling.fold(budget_tokens=1600)`; the oldest notes are condensed past it |
| Trailing notes | ~100 tokens | e.g. a current constraint, restated after the history so it's fresh |
| **Verbatim history** | **≈ 4,750 tokens** | the rest; `fit_history` drops the oldest turns past it |

Rules that keep the budget honest:

- **Reserve the reply first.** If you forget it, the model has no room to answer, and the backend trims the front of the prompt to make room.
- **Fixed blocks have fixed caps, enforced when they're written.** A long-term store that grows without limit will eventually take the whole window. Cap the store (Section 4) *and* render it within a character budget.
- **Recall borrows, it doesn't add.** Without that rule, a mature user with many stored facts gets a full long-term block and **no** room for recall, which is exactly when recall matters most. And because recall only fires when it's confident, most turns lend nothing.
- **Don't show anything twice.** `recall.recall_block(hits, budget, already_shown=long_term_block)` skips hits that are already in the pinned block.
- **Folds have their own budget.** A fold pass is a separate model call with its own window: `fold.fold_budget(window)` leaves 3,000 tokens for the fold instructions, the existing memory and the reply, and gives the rest to transcript, about 20,000 characters per pass in an 8K window.

These numbers assume an 8K window. For what changes at 32K or 128K, and what it costs in memory, see [[Context Window and Model Choice]].

---

## 4. Two paths: reading and writing

A memory system has a **read path** that runs on every turn, must be fast and must never fail, and a **write path** that runs after the reply, in the background, and may take several model calls.

### The read path (every turn, before the request)

```mermaid
sequenceDiagram
    participant U as User
    participant A as Your app
    participant M as Memory (Muninn)
    participant L as LLM

    U->>A: message
    A->>A: load session history, session summary, long-term facts
    A->>M: recall.index_search(index, message)
    Note right of M: gate: short query, tiny index,<br/>or best hit not clearly above the median → []
    M-->>A: 0 to 4 hits
    A->>M: recall_block(hits, budget, already_shown=facts block)
    A->>M: context.fit_history(fixed blocks, history, window, reply reserve)
    M-->>A: history trimmed oldest-first
    A->>L: system + facts + recall + summary + history + trailing notes
    L-->>U: reply (streamed)
    A-->>A: save the turn, then start the write path in the background
```

**Recall's relevance gate is the most important detail on this path.** Embedding similarity scores aren't calibrated: in Muninn's measurements, "hello" scored *higher* against stored memories than a genuinely relevant question did. A fixed score cutoff either lets small talk pull in noise or drops real hits. What does separate them is how far the **best hit stands above the median hit** (`RECALL_MIN_MARGIN = 0.10`). Muninn also returns nothing for queries under three words or indexes with fewer than three entries. When unsure, inject nothing: an irrelevant memory in the prompt makes the answer worse than no memory.

```mermaid
flowchart TD
    Q["User message"] --> A{"3 or more words?"}
    A -- no --> N["No recall this turn"]
    A -- yes --> B{"Index has 3 or more entries?"}
    B -- no --> N
    B -- yes --> C["Score every entry against the message"]
    C --> D{"best − median ≥ margin<br/>and best ≥ loose floor?"}
    D -- no --> N
    D -- yes --> E["Top hits → recall block<br/>(skip what the facts block shows)"]
```

### The write path (after the reply, in the background)

```mermaid
flowchart TD
    T["Turns that have left the window<br/>[start, upto)"] --> C["fold_chunks: split into passes<br/>that fit the fold budget"]
    C --> P["One pass: prompt + notes so far + transcript"]
    P --> G{"Gate the output:<br/>empty? transcript-shaped?<br/>echoed prompt? invented names?"}
    G -- refused --> S["Stop. Keep what was committed.<br/>Those turns stay verbatim for the next try"]
    G -- accepted --> K{"Last piece of this turn?"}
    K -- no --> P
    K -- yes --> CM["Commit: summary + high-water mark"]
    CM --> X["Per-turn work, once per turn:<br/>extract candidate facts"]
    X --> MORE{"More passes?"}
    MORE -- yes --> P
    MORE -- no --> LT["Long-term write (Section 5)"]
```

Three ideas carry this path:

1. **Passes, never truncation.** A backlog bigger than one call becomes several passes, and a single turn bigger than a whole pass is split across passes at whitespace (`fold.fold_chunks`). Nothing is dropped to make it fit.
2. **Commit whole turns.** Store the summary *and* a high-water mark ("folded up to turn N") together, and advance them only when a turn is completely folded. If the summary is saved per piece but the mark only per turn, a crash leaves half a turn in memory that still counts as unfolded, and it gets folded twice. `fold.drive` runs the passes on a copy and commits only after a turn's last piece. It never raises: a failure reports `run.stopped` and keeps what was committed.
3. **Refusal is a normal outcome.** A refused pass leaves the old summary untouched and the turns unfolded. The cost of a bad pass is one retry, not a corrupted memory.

---

## 5. The long-term lifecycle

Writing to long-term memory is a pipeline. Each stage removes one kind of error before it can compound.

```mermaid
flowchart TD
    A["Turns just folded"] --> B{"Gate: worth reading?<br/>(optional choice backend)"}
    B -- "surely nothing" --> Z["Skip: no extraction call"]
    B -- "maybe / yes" --> C["Extract candidate facts<br/>(your prompt)"]
    C --> D["Clean: drop task talk,<br/>echoed rules, pasted transcript"]
    D --> E{"Duplicate of a stored fact?<br/>(embedding similarity + veto)"}
    E -- yes --> R["Reinforce the stored one:<br/>add today to its 'seen' dates"]
    E -- no --> F["Lifetime: lasting, or ends on a date?"]
    F --> G["Append to the store"]
    G --> H{"Store over its cap?"}
    H -- yes --> I["Evict the weakest<br/>(auto-extracted before curated,<br/>newest quarter protected)"]
    H -- no --> J["Re-index for recall"]
    I --> J
    J -. "session ends" .-> K["Review pass: the model may<br/>only DELETE, at most half"]
```

| Stage | Why it exists | Muninn |
|---|---|---|
| **Gate** | A generating model asked "any facts here?" invents some. Asking a *classifier* first, and skipping turns it is confident hold nothing, removes most invented memories. In Muninn's measurement on 48 labelled turns: 0 invented with a choice backend, 21 without. | `facts.worth_reading`, `choice.ask` |
| **Clean** | Models write things into memory that aren't memory: "Here is the updated memory:", the prompt's own rules, the transcript pasted back in. | `checks.keep_facts`, `checks.clean_memory` |
| **Dedupe, with a veto** | The same fact restated in every session would otherwise fill the store. But embeddings rate "sister is Nadia" and "sister is Mara" as near-duplicates, so facts that differ in a name, place or number are always kept apart. | `facts.dedupe_facts`, `facts.match_facts`, `facts.veto` |
| **Reinforce** | Dedupe throws the repeat away, and with it the signal that this fact *matters*. Instead, each stored item records the days it was restated, and its strength follows ACT-R memory decay: repeated, recent items are strong. | `reinforce.seen_add`, `reinforce.strength` |
| **Lifetime** | "Travelling to Lisbon on Thursday" shouldn't still be in the prompt next month. Time-bound facts get an end date read from their wording. | `facts.lifetime`, `facts.expires_from` |
| **Evict** | The store has a cap. When it is over, the **weakest** item goes, not the oldest: auto-extracted before curated, and never the newest quarter, which hasn't had time to be restated. Decay never deletes on its own; it only decides the order. | `reinforce.evict` |
| **Review** | Once a session ends, the model sees the numbered list and may answer only `DELETE: 3, 5`. It cannot rewrite, so it cannot lose a detail by paraphrasing it. An answer that deletes more than half the list is treated as broken and ignored. | `consolidate.review_prompt`, `consolidate.parse_drops` |

The pattern across all of these: **the model proposes, code decides.** The model writes candidates and answers narrow questions. Deterministic code does the merging, deduplication, capping and deleting, where it can be tested.

---

## 6. Design principles to carry into your own system

1. **Memory never fails a turn.** Every memory call is best-effort: no embedding model means no recall; a corrupt index reads as empty; a failed fold leaves the old summary. The user still gets an answer.
2. **Budget before you send.** Fit the prompt yourself, oldest history first. Never let the backend truncate.
3. **Append, then condense, then review, but never rewrite.** Rewriting is where memories are lost. Every write path in Muninn either adds lines, shortens the oldest, or deletes by number.
4. **Gate every model output that becomes memory.** Treat a fold or extraction output as untrusted input. Refuse it rather than store something wrong.
5. **Commit atomically.** Content and progress marker move together, a whole turn at a time.
6. **Ask a classifier when the answer is a choice.** "Is there anything here?", "Does this fact expire?" are multiple-choice questions. A label with a confidence beats parsing free text, and every such step should work without the classifier too (`choice`: `None` means "fall back").
7. **When unsure, inject nothing.** A missing memory costs one detail. An irrelevant or invented one misleads every future answer.
8. **The app owns policy; the library owns mechanics.** What counts as a fact for *your* domain, and how notes are worded, is your prompt. Window maths, pass splitting, dedupe, decay and gating don't depend on your domain. Muninn keeps that split: it never calls your model or touches your storage, it takes them as arguments.
9. **Measure prompt changes.** A change that reaches a memory prompt changes every future memory. Keep a small labelled set of conversations and compare rates before and after (invented facts, lost facts, duplicates), not a few hand-picked examples.

---

## 7. Where to go next

- [[Adding Memory to a Basic Chat]]: a basic chat with a summary fold, then the same chat with Muninn, side by side
- [[Getting Started]]: install Muninn and a minimal integration that runs as a test
- [[Architecture]]: what the host app provides, and one chat turn end to end
- [[Context and Folding]]: `fit_history`, `fold_chunks`, `drive`
- [[Summaries and Long-Term Memory]]: `rolling`, `summary`, `checks`, `consolidate`
- [[Recall]]: indexes, stores and the relevance gate
- [[Facts and Reinforcement]]: dedupe, the veto, ACT-R strength and eviction
- [[Optional Memory Systems]]: embedding vectors, hybrid recall, the choice backend, and what an app can add beyond Muninn
- [[Memory Lanes]]: memory across many conversations: lanes, bridges, forks, the commons, and characters' perspectives (design)
- [[Context Window and Model Choice]]: the KV cache, model and hardware choice, and how a larger window changes these budgets
