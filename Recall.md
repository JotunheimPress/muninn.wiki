# Recall

The rolling summary is lossy by design: it keeps what matters in general and drops specifics. Recall recovers the specifics. Past turns and facts are embedded once, and the turn the user just typed retrieves the few that relate to it.

Recall needs the embedding model ([[Getting Started]]). Without it, every call returns nothing and the chat goes on unchanged.

## Indexes and stores

An index is **one file per scope** (a character pairing, a campaign, a player), at a path you choose. Its suffix picks the store:

| Suffix | Store | Concurrency |
|---|---|---|
| `.npz` (e.g. `x.vec.npz`) | vectors plus JSON metadata in one numpy file, rewritten whole on each change | safe across threads of one process |
| `.db` (e.g. `x.vec.db`) | SQLite, one row per entry, plus an FTS5 keyword index | safe across processes; a crash can't tear it |

Search is a brute-force numpy scan in both cases. At a few thousand vectors per scope it takes well under a millisecond, so there is no vector database.

**Switching to `.db`.** Pass the `.db` path. The first open imports an `.npz` sibling once and removes it. An `.npz` that can't be read is kept as `x.vec.npz.unreadable`; one with vectors of another length is kept as `.unimported`. Neither is ever deleted unread.

**A `.db` is never deleted**, even when empty, because another process may be writing to it. Use `index_count()` rather than `path.exists()`.

**Swapping the embedding model needs a rebuild.** Adding vectors of another length than the index's is refused (`index_add` returns `False`), so one add with a new model can't hide the older entries.

## API

| Function | What |
|---|---|
| `index_add(path, entries, replace_kind=None, max_chars=240, max_vectors=2000, evict_kinds=("turn",))` | Embed and append `[{text, kind, ...}]`. Extra keys are kept and come back on a hit. `replace_kind` re-indexes one kind wholesale (e.g. facts on every save). Past `max_vectors`, the oldest entries of `evict_kinds` go first; other kinds never do, so curated facts aren't pushed out by chat volume. `max_vectors=None` keeps everything. |
| `index_search(path, query, top_k=4, where=None, min_margin=None)` | Top-k related entries, or `[]` when recall doesn't apply (see the gate below). `where(meta)` limits the candidates, e.g. to what one campaign member witnessed. |
| `index_keyword_search(path, query, top_k=4, where=None)` | `.db` only: BM25 matches on shared words, which suit names and invented words ("Captain Imra"). It has no gate, so merge it with `index_search` yourself. |
| `recall_block(hits, budget_chars, already_shown="")` | Renders hits as a system-prompt block. Anything already in `already_shown` (your long-term block) is skipped rather than repeated. |
| `index_meta(path)`, `index_count(path)` | What is indexed. |
| `index_trim(path, max_vectors, evict_kinds)`, `index_drop(path, where)` | Evict or remove entries. |

All of these return an empty result on any problem rather than raising.

## The relevance gate

A block of loosely related memories injected into every turn makes replies worse, so when it's unsure, recall injects nothing.

BGE's absolute cosine scores are **not calibrated**. In one measurement "hello" scored 0.541 while the genuinely relevant "what can't I eat?" scored 0.523, so any fixed floor either lets greetings through or drops real hits. What does separate them is the **margin between the best hit and the median hit**. Relevant queries scored ≥ 0.114 above the median, and irrelevant ones ≤ 0.094.

| Constant | Value | Meaning |
|---|---|---|
| `RECALL_MIN_MARGIN` | 0.10 | best hit must beat the median by this much |
| `RECALL_MIN_SCORE` | 0.45 | loose sanity floor |
| `RECALL_MIN_INDEX` | 3 | below this the median is too noisy; return nothing |
| `RECALL_MIN_QUERY_WORDS` | 3 | "hello", "ok", "thanks" retrieve nothing |
| `RECALL_MIN_TEXT` | 20 | trivially short turns aren't worth indexing |
| `RECALL_RESERVE_CHARS` | 600 | budget long-term memory yields to recall, only on turns where recall found something |

These were calibrated on a small corpus (8 documents, 13 queries). They are a heuristic, not a validated threshold: retune them if recall starts surfacing noise.
