# MeMo and Modular Memory

A research note on **MeMo: Memory as a Model** (Quek, Lee, Leong, Verma, Prakash, Chen, Low, Rus, Solar-Lezama; [arXiv:2605.15156](https://arxiv.org/abs/2605.15156), May 2026; [code](https://github.com/arunv3rma/MeMo), MIT). It covers what the paper does and what modular memory of this kind could mean for Muninn.

> **Status:** reading notes only, as of 2026-12-05. Nothing on this page is in Muninn, planned or promised. Figures are the paper's own and have not been reproduced here.
>
> Not to be confused with *MeMo: Towards Language Models with Associative Memory Mechanisms* (Zanzotto et al., ACL Findings 2025), an unrelated language-model architecture.

## Abstract

An LLM is frozen once it is trained. There are three usual ways to give it new knowledge, and each has a cost. **Retrieval (RAG)** is limited by the context window and is weak at joining facts spread across documents. **Fine-tuning** the model is expensive, causes it to forget what it knew, and has to be redone for every new model. **Latent memory** (compressed caches, "cartridges") is tied to the model that produced it.

MeMo puts the knowledge in **a separate, smaller model trained only to remember a corpus**, and leaves the reasoning model untouched. It has three parts:

| Part | Role | In the paper |
|---|---|---|
| **Generator** (frozen) | Reads the corpus and writes a large *reflection* question-and-answer dataset from it | Qwen2.5-32B-Instruct |
| **Memory model** (trained) | Fine-tuned on that dataset until it can answer questions about the corpus from its weights | Qwen2.5-14B-Instruct, full SFT; ablations at 1–1.5B |
| **Executive** (frozen) | The model that answers the user. It breaks the question into sub-questions, asks the memory model, and reasons over the answers | Qwen2.5-32B-Instruct or Gemini 3 Flash, used as a black box |

**Building a memory.** The generator works in five steps: extract direct and indirect facts from each chunk; consolidate them into multi-fact QA pairs; check that each pair makes sense on its own, and rewrite or drop it if not; add QA pairs that surface entities by name; and synthesize QA across groups of documents, so that connections between documents are learned and not just the documents one at a time. On the three benchmark corpora this came to roughly 0.66 to 1.64 million QA pairs each. Training is ordinary supervised fine-tuning, with loss on answer tokens only. **LoRA was clearly worse than full fine-tuning** at every benchmark.

**Using a memory.** The executive queries in three stages: *grounding* (independent sub-questions), *entity identification* (find the specific people, places and things involved; skipped when there are none), and *answer seeking and synthesis*. Each stage has a fixed budget of memory queries. The memory model only ever sees short questions and returns short answers, so the executive's context stays small however large the corpus is.

**Results.** On three long-document benchmarks, accuracy with Qwen-32B / Gemini 3 Flash as executive:

| Benchmark | Dense RAG (NV-Embed-V2) | HippoRAG2 | **MeMo** | Oracle (gold documents in context) |
|---|---|---|---|---|
| BrowseComp-Plus | 50.67 / 57.00 | 56.11 / 66.33 | **54.22 / 66.67** | 79.67 / 88.33 |
| NarrativeQA | 20.59 / 26.62 | 21.39 / 23.21 | **26.85 / 53.58** | 51.42 / 60.41 |
| MuSiQue | 37.47 / 46.60 | 42.17 / 57.00 | **48.30 / 60.20** | 62.83 / 73.00 |

MeMo leads on NarrativeQA (whole books, where knowledge is spread out) and MuSiQue (multi-hop questions). On BrowseComp-Plus it trails graph RAG with the weaker executive. With distractor documents added to the corpus, the RAG baselines lost about 5 to 6 points, while MeMo changed by under 2. **Swapping in a stronger executive improved results by 12 to 27 points with no retraining**, which is the paper's central practical claim: the memory outlives the reasoning model.

**Costs and limits, as the authors give them.** Building one memory took on the order of 150–240 H200 GPU-hours to generate the data and 90–180 to train. That is a one-off cost for each corpus, and the memory model's size bounds how big that corpus can be. Two memories can be **merged** into one model (tested only for two, on NarrativeQA). Merging is cheaper than retraining on both corpora, but the merged model scored well below a retrained one. The paper has no experiment on **updating or deleting** a single fact. Its evaluation covers three benchmarks and one family of memory models.

---

## What it could mean for Muninn

### The idea Muninn already shares

MeMo's core move is to keep **memory behind a narrow interface, separate from the model that talks**: a question goes in, an answer comes out, and either side can be replaced. Muninn makes the same choice at a smaller scale. It has no model of its own, and your app's chat model sees memory only as prompt blocks Muninn has fitted to the window. If memory is a component and not a property of one model, then changing the chat model (see [[Context Window and Model Choice]]) never costs you what the character remembers. MeMo shows that this holds even when the memory itself is a model.

### Where a trained memory could fit

MeMo is **not a replacement for conversation memory**. A chat's memory changes every turn, has to drop things when asked, and must never lose a detail silently. A memory that costs hundreds of GPU-hours to build, and can't yet change one fact, fails all three. Recall in Muninn also returns **stored text verbatim**, so an app can show where a memory came from. A memory model returns what its weights produce, so its answers can't be traced back to a source and can be invented.

It fits **large, static knowledge that many conversations read**:

- **Setting and lore.** A world bible, a campaign setting, an adventure pack or a long-running world from the world builder. These are written once, read constantly, too big for the window, and full of cross-references, which is where MeMo beats RAG.
- **Sealed lanes.** In [[Memory Lanes]], a lane that is *done* gets a sealed summary and is never appended to again. A large archive of sealed lanes is static, so it could in principle be compiled into a memory model, and a bridge to it would become a query to that model.
- **A shared character canon.** Fixed backstory that every instance of a character reads, kept apart from what each user's chat has taught it.

Each of these would be **one memory module per body of knowledge**, each queried on its own. That is the "modular" part: modules are added, swapped and retired independently, and merging is a later step, not a requirement. In Muninn's terms, a module would be another optional system as [[Optional Memory Systems]] defines one: off by default, invisible when off, and given a **borrowed** budget line when on, never an added one.

### Ideas worth taking without training anything

Two parts of the paper apply to Muninn as it is, with no memory model at all:

1. **Self-contained facts.** MeMo's generator checks that each QA pair makes sense with no surrounding context, and rewrites or drops it if not. A stored fact like "he moved there last year" fails the same test. A self-containment check (a choice-backend question, or a rule in `checks.keep_facts`) could make long-term facts and recall entries readable on their own. See [[Facts and Reinforcement]].
2. **Asking in stages.** The executive's protocol (split the question, identify the entities, then look for the answer) works just as well over a recall index as over a memory model. Decomposing a multi-part user turn before calling recall, or adding a keyword search when the entity stage finds a name, are the kind of change [[Recall]] could test with a memory eval.

### Open questions before any experiment

- **Scale.** The paper's memory model is 14B and its corpora are benchmark-sized. Would a 1–3B memory, trained on one campaign setting on a single consumer GPU, beat Muninn's recall plus the keyword index on questions about that setting? The paper ablates 1–1.5B memory models, but on its own corpora and with its own budget.
- **Updates.** Lore changes. With no fact-level update, every change means retraining or merging, and a merged model loses accuracy. How often a setting changes decides whether this is practical.
- **Provenance.** Could a memory module return the source passage alongside its answer, so the app can check an answer before it reaches the prompt?
- **Failure.** Muninn's rule is that memory never fails a turn. A memory module that times out or answers "unknown" would have to degrade to no module block for that turn, as recall does without its embedding model.

Any of these would be measured the way [[Contributing]] asks: a before-and-after memory eval, not examples.
