# Relationships and Characters

## `muninn.relationship`: multi-axis relationship state

A `Relationship` (from `muninn.models`) is the state between one character and one persona, as four axes from 0 to 100: **affection, trust, attraction, tension**. It is a pydantic model, and its JSON is an on-disk format, so field names and defaults stay stable.

| Function | What |
|---|---|
| `update(rel, emotion, power=0.0, social=50.0, valence=None)` | Applies one reply's emotional read to the axes (mutates and returns `rel`). Driven by the classified emotion and its valence. The axes grow and can drop through interactions; there is no idle decay. |
| `stage_of(rel)` | Stranger → Acquaintance → Friend → Close → Romantic → Intimate |
| `emotional_level(rel)` | guarded, reserved, open, vulnerable, deeply bonded |
| `physical_tier(rel)`, `escalate(rel, act_tier, social)`, `classify_activity(client, reply, choose=None)` | A consent ladder for physical intimacy. Willingness gates each rung and high tension caps it down. With a choice backend (since 0.1.0a4), `classify_activity` asks "any affectionate or intimate touch?" first (none is rung 0), then the rung; without both answers it uses the prompt as before. |
| `descriptor(rel, char, user, ...)` | Relationship summary plus behaviour and consent guidance, for the system prompt |
| `boundary_note(rel, char, user, ...)` | A compact restatement of the current boundary, injected *after* the chat history so it is fresh |
| `newly_reached(rel)`, `MILESTONES` | Milestones whose condition is newly met (e.g. becoming friends), for your app to announce |
| `from_preset(preset, character_id, persona_id)` | A relationship seeded from a `RelationshipPreset` scenario |
| `Pronouns` | the character's pronouns (she/her, he/him, they/them, …) for the generated text |

## `muninn.emotion`: the shared vocabulary

Classifying a reply's emotion is a model call, so it stays in your app. Muninn provides the vocabulary:

- `CORE_EMOTIONS` (8 labels) and `FULL_EMOTIONS` (28 labels, the GoEmotions set)
- `EMOTION_VALENCE` and `valence_of(label)`: how a label moves mood and relationships
- `normalize(answer, labels, default="neutral")`: maps a classifier's free-text answer to a label, via aliases ("contempt" → "disgust")

## `muninn.names`: finding characters in text

`mentioned(text, [(key, name), ...])` matches whole words only, so "Al" is not found in "also", and it skips titles, so "Gareth" finds "Sir Gareth". Role titles count as the name: "the captain" is Captain Imra. `lines_about(text, name)` returns the first sentence that names someone.

## `muninn.episodic`: what one character remembers about another

A relationship is numbers. Without a record of what moved them, a character "trusts you" without remembering anything that earned it. A `PersonMemory` (one per character pair, stored by your app) holds two layers:

- **Moments**, recorded by `record_moment(...)` when a single turn moves the relationship sharply (`MOMENT_MIN`) or a milestone fires. They need no model call: what the other person said, and the line of the reply about this character. Each has a stable id.
- **Notes**, written at fold time by your app's extraction prompt and added with `add_notes(mem, candidates, origin="auto")`. They are cleaned, deduped against what is stored, reinforced on repeats and capped (`MAX_NOTES`). Extracted notes are evicted before curated ones.

`render(mem, name, other)` returns one compact line for a prompt: the newest notes, then the most recent moments, within `RENDER_BUDGET` characters.
