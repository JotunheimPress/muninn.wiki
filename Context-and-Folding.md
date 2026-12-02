# Context and Folding

## Why the window matters

An over-long prompt is not refused. KoboldCPP (like many backends) cuts it **from the front** with no error, and the front is your system block: persona, relationship, memory. The model then answers with none of it. So Muninn trims the history *before* the prompt is sent, oldest turns first.

## `muninn.context`

| Function | What |
|---|---|
| `effective(setting, backend)` | The window to budget against: the user's choice, never above what the backend reports (KoboldCPP: `/api/extra/true_max_context_length`). |
| `tokens(text)`, `message_tokens(m)` | Token estimates at `CHARS_PER_TOKEN = 4.0`, plus `MESSAGE_OVERHEAD` per message. |
| `reply_reserve(max_tokens, continue_rounds=1)` | Room the reply needs. Each continuation round re-sends the reply so far and may add `CONTINUE_TOKENS` more, plus `SAFETY_TOKENS`. |
| `fit_history(fixed, history, limit, reserve)` | Drops the oldest history messages until `fixed + history + reserve` fits. Returns `(kept, dropped)`. |
| `fold_transcript_chars(limit, reserve_tokens)` | How much transcript one fold pass may carry. |

**Why 4.0 characters per token:** ~5.0 was measured on real content, but that is an average and these are limits. A low estimate costs one dropped turn; a high one costs the system prompt.

## `muninn.fold`

Every memory fold (a session summary, long-term memory, an assistant's notes) renders a stretch of turns as a transcript and asks the model to fold it into what it already has. `fold_chunks` decides how much transcript one pass may carry and where the passes break; `drive` runs the passes and decides what is kept.

```python
async def step(memory, p):            # your prompt and model call, one pass
    answer = await llm(f"{PROMPT}\n\nMemory:\n{memory}\n\nNew:\n{p.transcript}")
    return merge(memory, answer) or None          # None: refuse, which stops the run

run = await fold.drive(turns, start, upto, render, step, memory,
                       budget=fold.fold_budget(window), label=lambda m: m.speaker)
save(run.state, run.end)              # what was committed, and how far it got
```

- `fold_budget(context_tokens)`: transcript characters one pass may carry in that window, leaving `FOLD_RESERVE_TOKENS = 3000` for the instructions, the existing memory and the reply.
- `fold_chunks(messages, start, upto, render, budget, *, label=None, continued=...)`: splits `[start, upto)` into `(end_index, transcript)` passes that each fit `budget`. Turns `render` returns `""` for (system-only stretches) are skipped.

**Never truncation.** A long backlog can exceed the whole window. Cutting the transcript would drop events without saying so, and the fold is the only thing standing between those turns and being forgotten. So a long range becomes several passes, and **a single turn longer than the whole budget is split across passes too**, at whitespace where possible.

**End indices may repeat.** Every piece of a split turn except the last ends at the turn's own index, so a caller that records progress after each pass never marks the turn folded before all of it is. End indices never go backwards.

**Only a single turn is ever cut.** A span of several turns that renders longer than the budget (a `render` that joins turns with blank lines, say) gives turns back until it fits, so no piece mixes speakers (since 0.1.0a3).

### `drive`: run the passes, commit whole turns

Writing the fold loop by hand is where apps went wrong: saving a pass's result as it lands while the progress mark waits leaves half a turn in a memory that still counts it as unfolded, and per-turn work (fact extraction, episode notes) ran once per fragment. `drive` (since 0.1.0a2) owns that rule; the app keeps the prompt, the model call and the storage.

- `step(state, p)` (sync or async) is called once per piece. It returns the new state, or `None` to refuse, which stops the run.
- **Turns commit whole.** A *unit* is an ordinary chunk, or every piece of one turn too long for a pass. It runs on a copy of the committed state (`clone=copy.deepcopy`, or your own) and is committed after its last piece. A refusal or an exception part-way drops the copy, so `run.state` and `run.end` never hold part of a turn.
- The `Pass` `p` carries `transcript` (this piece, for the prompt), `start`/`end` (the unit's span), `piece`/`pieces`/`final`, `messages` (the unit's turns, **on the final piece only**, so per-turn work runs once per turn) and `text` (the whole unit as rendered).
- **It never raises.** An exception from `step`, `render` or `clone` stops the run like a refusal: `run.stopped` is `"refused"` or `"failed: …"`, and what was committed is kept. Log `run.stopped`; a deterministic bug otherwise just stops every sweep at the same turn.
- `run.end` reaches `upto` when everything is committed or nothing is left that renders (a system-only tail), so it isn't rescanned. `upto` is clamped to `len(messages)`.
- Work that can't be undone (index writes, saves) belongs after `drive` returns, from `run.state`.

### Naming the speaker on a split turn

`render` labels a turn once, so only the first piece of a split turn starts `Brian: …`. Pass `label=` (to `drive` or `fold_chunks`), a callable naming a turn's speaker, and the later pieces begin `Brian (continued): …` (since 0.1.0a3). `continued=` formats the prefix (default `fold.continued_label`).

- The prefix counts against the budget, so every piece still fits. One longer than half the budget is left off, so cap long names (60 characters is plenty).
- Without `label`, pieces are bare. Muninn doesn't guess the speaker from the text, which would invent one for a turn that merely starts `Note: …`.

**Budget everything else in the prompt too.** `fold_budget` reserves `FOLD_RESERVE_TOKENS` for the instructions, the existing memory and the reply. A prompt block that grows with memory (a list of known facts, the cast) can outgrow that, and KoboldCPP then cuts the prompt's front, rules first, with no error. Take such a block out of the transcript's share: `budget - len(block)`, with a floor.
