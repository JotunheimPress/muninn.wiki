# Summaries and Long-Term Memory

Four modules keep what a fold pass produces honest: `text` and `checks` clean a pass, `summary` handles its closing line, and `rolling` and `consolidate` decide how a pass is added to what is already stored.

## `muninn.text`: the answer only

`strip_reasoning(text)` returns only the answer from a model's output. It removes reasoning, whether wrapped in tags (`<think>…</think>`) or written as plain text and closed with a stray tag, and template tags left at the end. Call it in your LLM client, before anything is stored.

## `muninn.checks`: drop what isn't memory

Models write things into memory that aren't memory. `clean_memory(text, transcript=, prompt=, speakers=, first_person_ok=False)` returns `(kept text, dropped lines)` and drops:

- **talk about the task**: "Here is the updated memory:", "*I'll update the memory with…*", "No new durable facts."
- **a whole line in single asterisks**: an aside or a pasted role-play action, never a note
- **the prompt's own rules echoed back**: pass `prompt=` so Muninn can recognise them
- **the transcript pasted in as memory**: lines whose exact words are in the `transcript` being folded

A note is about people and events in the third person. For a story told in the first person, pass `first_person_ok=True`. `keep_facts(candidates, prompt=)` applies the same filter to extracted facts.

## `muninn.summary`: "Where things stand:"

A rolling summary ends in one line starting `Where things stand:`, which tells the model where the verbatim turns pick up. Without it, long chats drift back to earlier scenes: replies returned to earlier places 4 times in 24 without the line, and once with it.

The line comes last, so a token cap cuts it first. Muninn handles it in code:

- `finish(text, truncated)` returns `(notes, stand body or None)`. A pass that hit the cap loses its cut-off last line, and the newest stand line is pulled out of the notes, even when bolded, bulleted or written twice.
- `join(notes, stand)` puts notes first, then exactly one stand line, last.
- `repair_stand(generate, transcript, who)` makes one short call for a missing stand line. It returns `None` on failure, and the summary is still usable.

## `muninn.rolling`: a summary that can't lose the story

Rewriting the whole summary on every fold ("existing memory + new events → updated memory") loses the story in two ways, both measured on a long role-play campaign:

- **The cap.** Once the summary filled the cap, each fold spent it re-copying old notes and dropped the new events.
- **One bad pass replaces everything.** A model that read the prompt as more story stored new narration as the summary.

`rolling.fold(generate_full, summary, transcript, what=, who=, speakers=, known=, budget_tokens=1600)` does this instead:

1. **Append.** A pass writes notes for the *new* events only, with the notes so far shown for context. Its lines are added after the old ones, and the stand line is replaced.
2. **Condense the oldest.** Past the budget, the oldest notes (not the newest) are rewritten shorter in one call.
3. **One gate for every pass.** `check(text, ...)` refuses an empty pass, a story-shaped one (most lines open like a transcript), or an echoed prompt. A refused pass changes nothing: the caller keeps its old summary, and the turns stay verbatim until the next try.
4. **Grounding.** A note that names someone nobody mentioned is dropped (`ungrounded`, `grounded_lines`). Every name-like word must appear in what the pass read or in `known`, your cast list. This catches a model importing names from books it knows.

It returns a `Result`. Notes come out in the past tense.

## `muninn.consolidate`: long-term bullets

For long-term memory across chats, rewriting has the same problem: in one measurement, a detail from the first of three chats was lost in 1 of 3 runs. `consolidate` splits the work so that neither job rewrites existing text:

- **Fold** (`append`, `append_items`): the model writes only the *new* bullets. Near-duplicates are dropped in code, and `notes()` / `is_note()` filter out non-note lines (tags, dialogue, meta talk, lines over `NOTE_MAX_CHARS`). A pass that says there is nothing new (`says_none`) counts as a success.
- **Review** (`review_prompt`, `parse_drops`, `drop`): once a chat is finished, the model sees the numbered list and answers with one `DELETE: 3, 5` line. It can only delete. An answer that would delete more than `MAX_DROP_SHARE` (half) of the list is ignored, because "1-10" is a broken answer, not a review.

`Bullet` and `sync` carry the dates that [[Facts and Reinforcement]] uses, so a bullet that keeps coming up is the last to be evicted.
