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

Every memory fold (a session summary, long-term memory, an assistant's notes) renders a stretch of turns as a transcript and asks the model to fold it into what it already has. `fold_chunks` decides how much transcript one pass may carry and where the passes break.

```python
for end, transcript in fold.fold_chunks(turns, start, upto, render, fold.fold_budget(window)):
    ...  # one model call per pass; record `end` as your progress once the pass succeeds
```

- `fold_budget(context_tokens)`: transcript characters one pass may carry in that window, leaving `FOLD_RESERVE_TOKENS = 3000` for the instructions, the existing memory and the reply.
- `fold_chunks(messages, start, upto, render, budget)`: splits `[start, upto)` into `(end_index, transcript)` passes that each fit `budget`. Turns `render` returns `""` for (system-only stretches) are skipped.

**Never truncation.** A long backlog can exceed the whole window. Cutting the transcript would drop events without saying so, and the fold is the only thing standing between those turns and being forgotten. So a long range becomes several passes, and **a single turn longer than the whole budget is split across passes too**, at whitespace where possible.

**End indices may repeat.** Every piece of a split turn except the last ends at the turn's own index, so a caller that records progress after each pass never marks the turn folded before all of it is. End indices never go backwards.
