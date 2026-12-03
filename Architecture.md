# Architecture

Muninn is a library. Your app (the *host*) keeps four things to itself and passes Muninn only what each call needs:

| The host keeps | Muninn gets |
|---|---|
| the LLM client | a `generate` callable, where a call needs the model (`summary.repair_stand`, `rolling.fold`) |
| prompts and policy | the prompt text, so echoed rules can be dropped (`checks.clean_memory(prompt=...)`) |
| storage | values in, values out; the only file Muninn touches is a recall index at a path you pass |
| the transcript format | a `render(messages)` callable (`fold.fold_chunks(render=...)`) |

Muninn never calls back into your app, and it never reads or writes your app's storage.

## Modules

| When | Module | What |
|---|---|---|
| Prompt time | `context` | effective window (setting vs. backend), token estimate, `fit_history`, `reply_reserve` |
| | `recall` | `index_search` (margin gate), `index_keyword_search`, `recall_block` |
| | `relationship` | `descriptor` and `boundary_note` for the prompt |
| Write time | `fold` | `drive` (runs the passes, commits whole turns), `fold_chunks`, `fold_budget`: context-sized passes over a range of turns |
| | `text` | `strip_reasoning`: the answer only, before anything is stored |
| | `summary` | the closing "Where things stand:" line: `finish`, `join`, `repair_stand` |
| | `rolling` | a rolling summary that appends notes and condenses the oldest (`fold`, `check`) |
| | `consolidate` | long-term bullets: append-only folds and a review pass that only deletes |
| | `checks` | `clean_memory`, `keep_facts`: drop task talk, echoed rules, pasted transcript |
| | `facts` | `dedupe_facts`, `match_facts`, the name/place/number veto; with a choice backend, `worth_reading` and `lifetime` |
| | `reinforce` | ACT-R strength and `evict`: repeated memories outlast one-offs |
| | `recall` | `index_add`, `index_trim`, `index_drop` |
| | `relationship` | `update`, `escalate`, milestones |
| | `episodic` | `record_moment`, `add_notes`, `render`: one character's memory of another |
| Shared | `emotion` | label sets, `EMOTION_VALENCE`, `valence_of`, `normalize` |
| | `models` | `Relationship`, `RelationshipPreset` (an on-disk format) |
| | `names` | finding characters in text: whole words, titles skipped |
| | `embeddings` | BGE-small, ONNX, CPU (optional) |
| | `choice` | the optional choice backend (`Choose`, `ask`): a label and a confidence, or None |

## One chat turn

```mermaid
sequenceDiagram
    participant U as User
    participant A as Host app
    participant M as Muninn
    participant L as LLM backend
    participant S as App storage

    U->>A: message
    A->>S: load session, memory, relationship
    A->>M: recall.index_search(index, message)
    M-->>A: relevant past turns, or none
    A->>M: relationship.descriptor and boundary_note
    A->>M: context.fit_history(system block, history, window, reserve)
    M-->>A: history trimmed oldest-first to fit
    A->>L: chat request (streamed)
    L-->>U: reply
    A->>M: emotion.valence_of, relationship.update
    A->>S: save the turn and the relationship
    Note over A,M: then a background memory job, never blocking the reply
    A->>M: fold.drive(turns to fold, render, step, state, budget, label)
    loop each context-sized pass (drive calls the app's step)
        A->>L: fold prompt + transcript
        L-->>A: text, truncated?
        A->>M: text.strip_reasoning, summary.finish, checks.clean_memory
        opt no "Where things stand" line
            A->>L: summary.repair_stand, one short call
        end
    end
    M-->>A: run.state, run.end (whole turns only)
    A->>M: checks.keep_facts, facts.dedupe_facts, recall.index_add
    A->>S: save summary, facts, index
```

The memory job runs after the reply, so a slow or failed fold never delays the user.

## Rules the code keeps

- **No imports from any app.** Apps import Muninn, never the reverse. Anything app-specific is passed in.
- **Behaviour changes are deliberate.** `tests/data/golden.json` pins the output of the code Muninn was extracted from. A diff there is a prompt or pacing change for every app that uses Muninn, so it is decided on purpose and recorded in the changelog under **Changed behaviour**.
- **Best effort.** Public functions that touch the model or the disk never raise into a turn.
