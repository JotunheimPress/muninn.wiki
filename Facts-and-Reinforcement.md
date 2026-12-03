# Facts and Reinforcement

## `muninn.facts`: dropping restated facts

`dedupe_facts(candidates, existing, threshold=0.86, lexical=None)` drops candidate facts that restate something already stored. With the embedder it compares cosine similarity against `DEDUPE_SIM = 0.86`; without it, it falls back to string comparison. `lexical=` turns on an IDF-weighted word-overlap check (`lexical_sim`) that catches rewordings without the embedder.

`match_facts(...)` is the same comparison, but it returns a `Match` per candidate saying **which** stored item it repeats. The caller can then reinforce that item instead of losing the signal.

**The veto.** Embeddings rate "Eli's sister is Nadia" and "Eli's sister is Mara" as near-duplicates. `veto(a, b, corpus)` keeps two facts apart when they name different people, places or numbers. Names are learned from the store itself (`known_names`: words seen capitalised mid-sentence and never in lowercase), and numbers clash only with numbers.

## The choice backend: decisions, not writing (since 0.1.0a4)

Some memory steps are a choice between a few labels: is this turn worth reading for facts, does this fact last or end. A generating model handles those badly. Asked "any facts here?", it invents some. A **choice backend** answers a multiple-choice question from the model's label probabilities instead: a label and a confidence, nothing to parse.

```python
async def choose(text, question, labels) -> tuple[str, float] | None   # labels: {label: description}
```

Your app passes one in, as it passes `generate`. `muninn.choice.ask(choose, text, question, labels)` never raises: no backend, an exception, an unknown label or a confidence outside 0..1 all read as `None`, and every step then does what it did without a backend.

| Function | What |
|---|---|
| `worth_reading(choose, items, text=..., *, question=, labels=, nothing=, min_conf=)` | The items an extractor should read: every item, less those the backend says hold `nothing` with at least `GATE_MIN` (0.9) confidence. Default labels: instruction, fact, event, nothing. On 48 labelled user turns × 3, a generating model invented 21 memories and a choice backend none (6 missed). |
| `lifetime(text, choose=None, now=None)` | `("", "")` for a lasting fact, or `("timebound", "YYYY-MM-DD")`. The backend decides the kind at `LIFETIME_MIN` (0.6); without an answer, `TIME_WORDS` do. |
| `expires_from(text, now)` | The end date read from the words: "tomorrow", "on Thursday", "next weekend", "in three weeks", "until the 3rd", "in March". Vague ("for a while") falls back to `DEFAULT_TIMEBOUND_DAYS` (30). |

## `muninn.reinforce`: memories that keep coming up

Without reinforcement, every capped store evicts by age. A detail the user raises in every chat goes exactly when one raised once would, because the repeat is dropped by dedupe and leaves no trace.

So each item keeps the days it was re-confirmed (`seen`), and a dedupe hit adds today. Strength is ACT-R base-level activation with power-law decay (Anderson & Schooler), where creation counts as the first sighting:

```
strength = ln(1 + age_created^-d + ALPHA * sum(age_seen^-d))      ages in days, >= 1
```

| Function | What |
|---|---|
| `day(when=None)` | `YYYY-MM-DD` for a date, datetime or string (default today) |
| `seen_add(seen, today=None, created="")` | adds today, at most once per day, so one long chat can't inflate an item |
| `strength(created, seen=(), today=None, alpha=ALPHA)` | the activation above |
| `evict(items, cap, created=, seen=, curated=, today=None)` | `(kept, evicted)` for a store ordered oldest first, in kept order |

`evict` drops the weakest auto-extracted item first. The newest quarter (`HEAD_SHARE`) is never evicted for being weak, since it hasn't had time to be seen again, and curated items go last. **Decay never deletes anything**: strength only decides which item goes first once a store is over its cap.

Constants: `DECAY = 0.5` (the canonical ACT-R exponent), `ALPHA = 2.0` (a repeat outweighs age), `MAX_SEEN = 10`.

`episodic.add_notes` and `consolidate.append_items` use this already. For your own stores, call `evict` with accessors for the dates.

Ported in spirit from [claude-mem](https://github.com/thedotmack/claude-mem) (Apache-2.0).
