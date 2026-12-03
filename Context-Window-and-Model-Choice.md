# Context Window and Model Choice

Every memory budget in Muninn is a share of one number: the **context window**, the most tokens the model can attend to in one request. This page explains:

- what sets that number;
- what it costs to raise it;
- how the model and the hardware you choose decide what's affordable;
- what a larger window does, and doesn't do, to the memory budgets.

For how the window is divided on a single turn, see [[Chat Memory Management]] §3. For the functions that enforce the division, see [[Context and Folding]].

## What sets the window

The **backend** sets it, not the app. KoboldCPP reserves the window when it loads the model (`--contextsize`) and reports it at `/api/extra/true_max_context_length`. `context.effective(setting, backend)` budgets against the smaller of that and the user's setting. Three limits stack:

1. **The model's trained length.** Each model was trained on sequences up to some length: 8K for many older models, 32K–128K for most current ones. Past it, RoPE scaling can stretch the window, but quality drops. Budget within the trained length.
2. **The KV cache that fits in memory** (next section). This is usually the binding limit on a 12 GB card.
3. **The window the backend was started with.** This is a launch setting, so changing it means a restart.

If the backend can't be asked, Muninn assumes `DEFAULT_CONTEXT` = 8192. When you run a larger window, make sure the app can actually ask the backend. Otherwise every budget stays sized for 8K and the extra room is wasted.

## The KV cache: what a token of window costs

While generating, the model keeps a key and a value vector for every token in the window, in every layer. That store is the **KV cache**, and it is allocated for the whole window up front, whether or not the prompt fills it:

```
bytes per token = 2 (K and V) × layers × KV heads × head dim × bytes per element
```

At f16 (2 bytes per element), for models with grouped-query attention (8 KV heads, head dim 128):

| Model (example) | Layers | Per token | 8K | 16K | 32K | 64K | 128K |
|---|---|---|---|---|---|---|---|
| Llama 3.1 8B | 32 | 128 KiB | 1 GiB | 2 GiB | 4 GiB | 8 GiB | 16 GiB |
| Mistral Nemo 12B (and fine-tunes such as Rocinante) | 40 | 160 KiB | 1.25 GiB | 2.5 GiB | 5 GiB | 10 GiB | 20 GiB |
| Llama 3.x 70B | 80 | 320 KiB | 2.5 GiB | 5 GiB | 10 GiB | 20 GiB | 40 GiB |

This is **on top of the weights**: a 12B model at Q4_K_M is about 7 GB before any context.

**Quantizing the cache** shrinks it. An 8-bit cache (`--quantkv 1`, which needs flash attention) is roughly half of f16, and 4-bit is roughly a quarter. Measured on the Halo box with Rocinante 12B at 16K context, the cache was 2.6 GB at f16 and 1.4 GB at q8, and q8 was no slower (465–471 vs 453 tokens per second on a 14K prompt). q8 is the Halo's default (`KOBOLDCPP_QUANTKV`); the 4070 runs f16 unless told otherwise. q4 is a last resort, because errors in the cache affect every token the model reads.

### Model choice is a trade between weights and window

On a fixed amount of memory, a bigger model and a longer window compete for the same bytes:

| Hardware | Fits comfortably | Window it leaves |
|---|---|---|
| RTX 4070, 12 GB (this workstation) | 12B at Q4 (~7 GB) | 8K–16K at f16. 32K needs a q8 cache and a full GPU, with ComfyUI unloaded |
| RTX 4070, 12 GB | 8B at Q4–Q5 (~5–6 GB) | 32K at q8 with room to spare |
| Halo box, ~105 GB unified for the GPU | 12B to 70B dense, or large MoE models | 64K–128K, even for a 70B at q8 (≈ 20 GiB) |

Choosing a model is therefore also choosing a memory design. A small window means Muninn's tiers do most of the work: the summary and long-term facts carry the relationship, and the verbatim history is a few dozen turns. A large window lets the verbatim tier hold whole sessions, so the summary and recall matter less *within* a session but just as much *across* sessions.

### In this ecosystem

- **One window for every app.** KoboldCPP is shared over `ai-net`, so its `KOBOLDCPP_CONTEXT` applies to Whimsy, Rhapsode, Cantinero and the team apps alike. Raising it for one app spends memory for all of them, and on the 4070 that memory comes out of what ComfyUI can use. Set it in AI Ecosystem → Language models → Context window, which shows each size's KV cost. Allowed sizes run from 4096 to 131072, and the sizes from 48K up are meant for the Halo box.
- **Apps follow automatically.** Apps budget against the live value, so after a restart with a larger window, history and fold budgets grow with no app change (next section).
- **The backend router** decides which machine serves `koboldcpp:5001`. When it routes to the Halo box, the reported window is the Halo's. Budget against what is reported, never against a number written into the app.

## What a larger window does to memory budgets

### What scales by itself

| Budget | Formula | 8K | 32K | 128K |
|---|---|---|---|---|
| Verbatim history (`fit_history`) | window − reply reserve − fixed blocks | ≈ 4,750 tokens | ≈ 29,300 tokens | ≈ 127,600 tokens |
| One fold pass (`fold.fold_budget`) | (window − 3,000) × 4 chars | 20,768 chars | 119,072 chars | 512,288 chars |

The history row uses the 8K example in [[Chat Memory Management]] §3, with the fixed blocks unchanged. **The history gets all of the new room.** A bigger fold pass means a long backlog folds in fewer passes. At 128K, most sessions fold in one pass, so fewer turns are split (see [[Context and Folding]]).

Budget a fold against the window **of the backend that runs the fold**. If folds are routed to a smaller or busier model than chat, pass that model's window to `fold_budget`.

### What doesn't scale, on purpose

The summary budget (`rolling.fold(budget_tokens=...)`), the long-term block's character budget, `RECALL_RESERVE_CHARS`, `RECALL_TOP_K` and the store caps are **app constants**. They don't grow with the window, and mostly they shouldn't:

- **A memory block is a digest, not a container.** A 2,400-character long-term block exists to put the most important facts where the model reads them first. Making it 20,000 characters dilutes it, and the model attends less to each fact.
- **Bigger blocks invite inventions.** A summary allowed 10,000 tokens keeps "facts" that a tighter budget would have condensed away. Errors in memory compound across sessions; a larger budget gives them more room.
- **Store caps protect quality, not memory.** Reinforcement and eviction decide which facts survive. A cap raised because the window is large keeps more trivia, not more truth.

What is worth raising with a larger window:

| Window | Reasonable changes |
|---|---|
| 8K | the defaults; history holds roughly the last 30–60 turns |
| 16K–32K | the summary budget toward ~2,500 tokens; `RECALL_TOP_K` 4 → 6 |
| 64K+ | history holds whole sessions, and the session summary mainly bridges *between* sessions. Keep the long-term and recall budgets roughly as they are; spend the room on history, lore and world state |

### Costs a larger window brings back

- **Prompt processing time.** Before the first reply token, every new prompt token has to be processed. On the Halo box with a 12B model, that ran at about 465 tokens per second at 14K tokens. A full 32K prompt processed from scratch would take over a minute before the first word.
- **Cache reuse depends on prompt order.** KoboldCPP reuses the part of the cache whose prefix matches the last request and processes only what changed. That cuts the per-turn cost to the new turn, but only if the front of the prompt stays the same. So put **stable blocks first** (persona, rules, long-term memory) and **volatile ones late** (recall hits, trailing notes, the newest turns). A recall block at the top of the system prompt makes every turn reprocess everything after it.
- **Side calls evict the chat's cache.** A shared backend has one live cache. An emotion read or a fold pass between two chat turns replaces it, and the next turn re-reads the whole conversation. Measured on a 4K-token chat, that took about 12 s to the first token instead of about 2 s. KoboldCPP's smart cache (`--smartcache`, on in the stack) keeps snapshots of recent caches in system RAM and restores the one that matches. Each snapshot grows with the prompt (about 0.4 GB for 5K tokens at q8), so a long window also costs RAM here.
- **Trimming history from the front breaks the prefix.** Once the history is full, dropping one old turn per turn changes the front every turn, so the whole history is reprocessed each time. Drop in larger steps: when trimming, drop extra turns (say 10% of the history budget), so the prefix stays the same for the next several turns. You'd do this in the app, around `fit_history`; Muninn doesn't do it for you.
- **Lost in the middle.** Models attend most reliably to the start and the end of a long prompt. A fact 40K tokens back in the history is technically in context but is often not used. That is why the long-term block and recall still earn their place in a 128K window: they move the facts that matter to where the model looks.
- **Memory is shared.** The KV cache is reserved even when the prompt is short. On the 4070, a 32K window that each chat rarely fills still takes gigabytes that ComfyUI could have used. Size the window for the longest prompt you expect, not the largest one that loads.

## Summary

- The window is set by the backend at launch, limited by the model's trained length and by KV-cache memory.
- The KV cache costs `2 × layers × KV heads × head dim × bytes` per token, for the whole window. Quantize it to q8.
- Model choice trades weight memory against window memory. The Halo box removes most of that pressure; the 4070 does not.
- Muninn's history and fold budgets grow with the window by themselves. Memory-block budgets are digests and should grow little, if at all.
- A larger window replaces neither memory tier. It shifts work from the summary to verbatim history within a session, while long-term memory and recall still carry everything across sessions.
