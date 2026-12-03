# Optional Memory Systems

Muninn's core needs only numpy and pydantic, and it works with nothing but your chat model. That core is the context budget, folding, the rolling summary, the long-term bullets, reinforcement and relationships. Everything on this page sits on top of it and can be left out. **Leaving one out never breaks a chat turn**: each system degrades to what the core already does.

Add them in roughly this order. Each one fixes a failure you can see in the core alone, and the first two cost no VRAM at all.

| System | Ships in Muninn | Needs | Fixes | Without it |
|---|---|---|---|---|
| [Embedding vectors](#embedding-vectors-semantic-recall) | yes, `[embed]` extra | BGE-small ONNX (33 MB), CPU | specifics the summary dropped | no recall block |
| [Semantic fact dedupe](#semantic-fact-dedupe) | yes, same model | the same | the same fact stored in five wordings | string comparison |
| [SQLite store + keyword index](#sqlite-store-and-keyword-index-hybrid-recall) | yes, a `.db` path | nothing (stdlib `sqlite3`) | names and invented words, several writers | `.npz`, vectors only |
| [Choice backend](#choice-backend) | yes, since 0.1.0a4 | a model you can read label probabilities from | invented memories, unparseable yes/no answers | the generating prompt decides |
| [Beyond Muninn](#beyond-muninn-what-an-app-can-add) | no | your code | specific larger-scale needs | the above is enough for most apps |

---

## Embedding vectors (semantic recall)

**What it is.** Every turn and fact worth keeping is turned into a 384-number vector by [BGE-small-en-v1.5](https://huggingface.co/BAAI/bge-small-en-v1.5). Texts that mean similar things get vectors that point the same way. On each turn, the user's message is embedded too, and the closest stored entries come back as a short recall block. See [[Recall]] for the API.

**Why include it.** The summary and the long-term block are **lossy on purpose**: they keep what matters in general and drop the specifics. That is how the window survives a long relationship, but it means "what was the name of the dog I told you about in March?" gets a confident invention. Recall brings that one specific back on the one turn that needs it, without spending budget on every other turn.

- **It matches meaning, not words.** "What can't I eat?" finds "I'm allergic to shellfish" with no shared word between them.
- **It's cheap where it counts.** The int8 ONNX model is 33 MB and runs on the CPU in milliseconds, with **zero VRAM**: the GPU stays the LLM's. A brute-force numpy scan of a few thousand vectors takes under a millisecond, so there's no vector database to run.
- **It's gated.** BGE's raw scores aren't calibrated, so recall only fires when the best hit clearly beats the median. When it's unsure, it injects nothing; most turns inject nothing.
- **It borrows its budget.** On a turn with a hit, the long-term block yields `RECALL_RESERVE_CHARS` (600) to recall. The prompt never grows because recall is on.

**Costs and limits.**

- You ship the model files (`EMBED_MODEL`, `EMBED_TOKENIZER`).
- Changing the embedding model means re-indexing. An index refuses vectors of another length rather than mixing them.
- BGE-small is English-first. For other languages, swap the model and re-tune the gate.
- Exact names and rare invented words embed weakly. For those, use the keyword index below.

**Turn it on:** `pip install "muninn[embed] @ ..."` and the model files ([[Getting Started]]).

## Semantic fact dedupe

**What it is.** `facts.dedupe_facts` compares each new candidate fact with the stored ones by embedding cosine, and drops one above `DEDUPE_SIM` (0.86) as a restatement. A **veto** keeps a pair that differs in a name, place or number: "Sam's sister lives in Leeds" and "Sam's sister lives in York" embed very closely but are different facts.

**Why include it.** An extractor that reads every session restates what it already knows in new words. String matching misses rewordings, so without this the long-term store fills with five versions of one fact, crowds out everything else, and reinforces nothing. With it, a restatement counts as the fact being *seen again* (see [[Facts and Reinforcement]]), which is what makes the facts that keep coming up last.

**Cost:** none beyond the embedding model. Without it, dedupe compares strings, with an opt-in lexical reword check.

## SQLite store and keyword index (hybrid recall)

**What it is.** Give the index a `.db` path instead of `.npz` and it becomes SQLite: one row per entry, with an FTS5 keyword index beside the vectors. `index_keyword_search` ranks entries by BM25 over shared words.

**Why include it.**

- **Names and invented words.** Embeddings capture meaning, so "Captain Imra" or "the Vossrin accord" are close to "a captain" or "an agreement". In fantasy and role-play, the proper nouns are often exactly what the user is asking about. Keyword search finds them by spelling. Running both and merging the results (*hybrid recall*) covers both kinds of question.
- **Several writers.** An `.npz` index is rewritten whole on every change, so it is safe only within one process. Use `.db` if a chat worker and a background fold, or two app containers, write the same scope. Each change is its own transaction, and a crash can't tear the file.
- **No extra dependency.** `sqlite3` ships with Python.

**How to merge.** Keyword search has no relevance gate, so don't inject its hits on every turn. A simple rule is to take the gated semantic hits, then add keyword hits only when the query contains a word that looks like a name. Pass everything through `recall_block`, which de-duplicates against what the long-term block already shows.

## Choice backend

**What it is.** Some memory steps are choices, not writing: is this turn worth reading for facts? Does this fact last or end? A choice backend answers such a question from the model's **label probabilities**, giving a label and a confidence, so there's nothing to parse. The app supplies it as `choose(text, question, labels)` ([[Facts and Reinforcement]]).

**Why include it.** A generating model asked "what should be remembered?" rarely says "nothing", even when nothing is right. On 48 labelled user turns run three times each, a generating model invented 21 memories; a choice backend invented none (and missed 6). `facts.worth_reading` uses it to skip turns before extraction runs at all, and `facts.lifetime` to give time-bound facts ("I have an exam on Thursday") an end date, so they expire instead of being remembered as permanent.

**Cost.** You need a backend that exposes token probabilities. It can be a small classifier model or the chat model itself. Each gated decision is one more call. With `choose=None`, every step behaves as it did before 0.1.0a4.

---

## Beyond Muninn: what an app can add

These are **not** in Muninn. They are well-known techniques, listed with the point at which each starts to pay for itself. Each one fits around Muninn's API without changing it.

| Technique | What it adds | Worth it when | Cost |
|---|---|---|---|
| **Cross-encoder reranking** | A second model scores each (query, candidate) pair together and reorders the top ~20 vector hits. | Recall returns related-but-wrong entries, because the scopes are large and full of similar turns (long campaigns). | One more small model and a few ms per turn on the CPU. Rerank only on turns where the gate already fired. |
| **Reciprocal rank fusion** | Merges the semantic and keyword rankings by rank instead of by raw score, which the two don't share. | You run hybrid recall on every turn rather than only for names. | A few lines of code. |
| **Entity or graph memory** | Facts stored as (subject, relation, object), so "who is Imra's brother?" is a lookup, not a similarity search. | A world with many characters whose relationships change: Mythwarden-scale campaigns, the world builder. | A schema, an extraction prompt that fills it, and contradiction handling. The fact veto is a small step in this direction. |
| **Reflection** | Periodically ask the model what the facts imply ("Sam avoids talking about his father"), and store the answer as a higher-level memory. | Characters should *understand* the user over months, not just recall them. | Background model calls, and the risk of compounding inventions. Gate the results with `checks.keep_facts` and the choice backend. |
| **Importance scoring at write time** | Rate each memory 1–10 when it's stored, and let eviction weigh importance alongside recency and reinforcement. | Caps are reached and good memories are evicted with trivia. | One choice-backend question per stored fact. |
| **A vector database** | ANN indexes (HNSW), filtering, replication. | Hundreds of thousands of vectors in one scope, or one index shared across hosts. Below that, the numpy scan is faster than the network round trip. | A service to run, back up and version. |

**Rule of thumb.** Each optional system must be invisible when it's off and must not grow the prompt when it's on. Muninn's own options follow that rule. If something you add can't, it belongs in a different budget line (see [[Context Window and Model Choice]]), not squeezed into the existing one.
