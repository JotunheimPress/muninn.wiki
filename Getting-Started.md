# Getting Started

## Install

Muninn is not on PyPI. Install a release tag from GitHub:

```bash
pip install "muninn @ git+https://github.com/JotunheimPress/muninn@v0.1.0a5"           # numpy + pydantic only
pip install "muninn[embed] @ git+https://github.com/JotunheimPress/muninn@v0.1.0a5"    # + semantic recall and dedupe
```

Requires **Python 3.12+**. Always pin a tag: memory behaviour ends up in your prompts, so take new versions on purpose.

For development:

```bash
git clone https://github.com/JotunheimPress/muninn && cd muninn
python -m venv .venv && .venv/bin/pip install -e '.[test]'
.venv/bin/python -m pytest -q
```

## The embedding model (optional)

Semantic recall ([[Recall]]) and semantic fact dedupe ([[Facts and Reinforcement]]) use [BGE-small-en-v1.5](https://huggingface.co/BAAI/bge-small-en-v1.5) (MIT), run as ONNX on the CPU with no VRAM. It is not bundled.

1. Install the `embed` extra (`onnxruntime`, `tokenizers`).
2. Get an ONNX export of BGE-small-en-v1.5 and its `tokenizer.json`. Muninn was tuned on the int8-quantized model (~33 MB), but fp32 works too.
3. Point Muninn at the files:

| Variable | Default | What |
|---|---|---|
| `EMBED_MODEL` | `/app/models/embed/model.onnx` | the ONNX model |
| `EMBED_TOKENIZER` | `/app/models/embed/tokenizer.json` | its tokenizer |
| `EMBED_THREADS` | `2` | onnxruntime CPU threads |

`muninn.embeddings.available()` tells you whether it loaded. Without it, recall returns nothing and dedupe compares strings. Nothing else changes.

## What your app provides

1. **An LLM client** with `async generate_answer(prompt, params) -> str` that returns `text.strip_reasoning(raw)`. Optionally it also has `async generate_answer_full(prompt, params) -> (str, bool)`, whose second value means "the reply used its whole `max_length`". With KoboldCPP, read that from `completion_tokens`, not `finish_reason`.
2. **A transcript renderer**, `render(messages) -> str`, with one `Name: text` line per turn. The pasted-transcript check reads speaker names from those labels.
3. **Its own storage.** Muninn returns values and your app decides where they live. `Relationship` is a pydantic model, so `model_dump_json()` is its on-disk format.
4. **Its own prompts.** Pass the fold and fact prompts to `checks.clean_memory` / `checks.keep_facts` so that echoed rules can be recognised.

Optionally, **a choice backend** (since 0.1.0a4): `async choose(text, question, {label: description}) -> (label, confidence) | None`, answered from a model's label probabilities rather than generated text. See [[Facts and Reinforcement]]. Every step that takes one works without it.

## A minimal integration

The README runs this exact block as a test, so it stays correct:

```python
from muninn import checks, context, fold, recall, relationship, summary

FOLD_PROMPT = ("Write the memory of this conversation as compact notes in the past tense. "
               "End with ONE line that starts \"Where things stand:\".")


def build_prompt(system, history, rel, user_text, index_path, window, max_tokens):
    """Prompt time: memory and relationship into the system block, then fit the window."""
    hits = recall.index_search(index_path, user_text)            # [] without the embedder
    parts = [system, relationship.descriptor(rel, "Mira", "Eli"), recall.recall_block(hits, 600)]
    fixed = [{"role": "system", "content": "\n\n".join(p for p in parts if p)}]
    kept, dropped = context.fit_history(fixed, history, window, context.reply_reserve(max_tokens))
    return fixed + kept, dropped


async def fold_memory(llm, turns, start, upto, render, window, previous=""):
    """Write time: fold turns [start, upto) into the rolling summary, pass by pass."""
    async def step(memory, p):                      # one pass: fold p.transcript into memory
        text, cut = await llm.generate_answer_full(
            f"{FOLD_PROMPT}\n\nExisting memory:\n{memory}\n\nNew events:\n{p.transcript}",
            {"max_length": 400})
        notes, stand = summary.finish(text, cut)
        notes, _junk = checks.clean_memory(notes, transcript=p.transcript, prompt=FOLD_PROMPT)
        if stand is None:
            stand = await summary.repair_stand(llm.generate_answer, p.transcript, "Mira and Eli")
        return summary.join(notes, stand) if (notes or stand) else None   # None: refused

    # drive() commits only whole turns: a refused pass keeps what landed before it, and a
    # turn too long for one pass is never half in the memory and half "not folded yet".
    run = await fold.drive(turns, start, upto, render, step, previous,
                           budget=fold.fold_budget(window))
    return run.state, run.end                       # store both; `end` is the high-water mark
```

After each reply, move the relationship by the reply's emotion with `relationship.update(rel, emotion)`, and index the user's own turns for recall with `recall.index_add(index_path, [{"text": ..., "kind": "turn"}])`.

For long campaigns, `muninn.rolling.fold` is a fuller version of `fold_memory` that appends notes, condenses the oldest and refuses bad passes. See [[Summaries and Long-Term Memory]].
