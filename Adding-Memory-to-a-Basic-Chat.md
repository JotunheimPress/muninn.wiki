# Adding Memory to a Basic Chat

This page takes one ordinary chat and adds a memory system to it. First comes the chat as most apps start: session history plus a "summarize the old turns" fold. Then comes the same chat with Muninn underneath it. Both are generic assistant chats, not tied to any app, so the pattern carries over to companions, story apps, support bots or coding assistants.

The "after" code was run against Muninn 0.1.0a4 with a stub model, as shown at the end. For the ideas behind each change, read [[Chat Memory Management]].

Both versions assume an `llm` object your app already has:

| Method | Used by | What |
|---|---|---|
| `await llm.chat(messages, max_tokens)` | both | the chat completion, returns the reply text |
| `await llm.generate(prompt, params)` | both | a plain completion, returns text (pass it through `muninn.text.strip_reasoning`) |
| `await llm.generate_full(prompt, params)` | after | the same, returning `(text, truncated)`. `truncated` means the reply used all of `max_length` |
| `llm.max_context()` | after | the backend's real window, e.g. KoboldCPP's `/api/extra/true_max_context_length` |

---

## 1. Before: a basic chat with a summary fold

```python
SYSTEM = "You are a helpful assistant."
MAX_HISTORY_CHARS = 12000     # about 3,000 tokens
KEEP_TURNS = 6


def render(msgs):
    return "\n".join(f"{m['role'].title()}: {m['content']}" for m in msgs)


class Chat:
    def __init__(self, llm):
        self.llm = llm
        self.history = []          # this session's turns
        self.summary = ""          # this session's summary

    async def send(self, user_text):
        self.history.append({"role": "user", "content": user_text})
        if len(render(self.history)) > MAX_HISTORY_CHARS:
            await self.fold()
        system = SYSTEM
        if self.summary:
            system += f"\n\nSummary of the conversation so far:\n{self.summary}"
        reply = await self.llm.chat([{"role": "system", "content": system}, *self.history],
                                    max_tokens=400)
        self.history.append({"role": "assistant", "content": reply})
        return reply

    async def fold(self):
        old, self.history = self.history[:-KEEP_TURNS], self.history[-KEEP_TURNS:]
        transcript = render(old)[-MAX_HISTORY_CHARS:]
        self.summary = await self.llm.generate(
            "Summarize the conversation in under 300 words.\n\n"
            f"Previous summary:\n{self.summary}\n\nConversation:\n{transcript}",
            {"max_length": 400})
```

It works, and for a short single session it's fine. Here is where it goes wrong as conversations get longer and users come back:

| Line | What goes wrong |
|---|---|
| `self.history = []`, `self.summary = ""` | **Nothing survives the session.** A returning user starts from zero and explains their setup again. |
| `MAX_HISTORY_CHARS = 12000` | **A guess, not the window.** It never looks at the backend's real context size, the system prompt or the reply's room. If the prompt is over, the backend silently cuts it **from the front**, starting with `SYSTEM` and the summary. |
| `render(old)[-MAX_HISTORY_CHARS:]` | **Truncated folds lose turns.** A backlog bigger than the cap is cut, and the cut turns are gone without anyone noticing. |
| `"Previous summary: ... Conversation: ..."` | **The summary rewrites itself.** Each pass re-copies the old summary under a word limit, so once it's full, new events push out old ones, or the other way round. |
| `self.summary = await ...` | **One bad pass replaces everything.** If the model continues the chat, echoes the instructions or pastes the transcript, that output *becomes* the memory. |
| the summary, generally | **Specifics are averaged away.** "The deploy key lives in the ops vault" becomes "discussed deploy keys", and nothing can bring it back. |

---

## 2. After: the same chat with Muninn

The shape stays the same: `send()` builds a prompt, calls the model, and does the bookkeeping afterwards. What changes is what the prompt holds, how the window is shared, and how the write after each reply works.

```python
import json
import logging
from pathlib import Path

from muninn import checks, consolidate, context, fold, recall, rolling

log = logging.getLogger("chat")

SYSTEM = "You are a helpful assistant."
FACTS_PROMPT = ("List facts about the user that will still be true next week: preferences, "
                "their setup, standing instructions. One per line, starting \"- \". "
                "If there are none, answer \"None\".")
KEEP_TURNS = 12          # the newest turns stay verbatim and are never folded yet
FACTS_CAP = 60           # long-term store: the oldest facts go past this
FACTS_CHARS = 2400       # long-term block in the prompt


def speaker(m):
    return "User" if m["role"] == "user" else "Assistant"


def render(msgs):
    return "\n".join(f"{speaker(m)}: {m['content']}" for m in msgs)


def newest_that_fit(items, chars):
    out, used = [], 0
    for item in reversed(items):
        used += len(item) + 3
        if used > chars:
            break
        out.append(item)
    return consolidate.render(out[::-1])


class Store:
    """One JSON file per user, plus that user's recall index. Swap for your database."""

    def __init__(self, root):
        self.root = Path(root)
        self.root.mkdir(parents=True, exist_ok=True)

    def load(self, user):
        p = self.root / f"{user}.json"
        if p.exists():
            return json.loads(p.read_text())
        return {"history": [], "summary": "", "folded": 0, "facts": []}

    def save(self, user, mem):
        (self.root / f"{user}.json").write_text(json.dumps(mem))

    def index(self, user):
        return self.root / f"{user}.vec.db"


class MemoryChat:
    def __init__(self, llm, store, user):
        self.llm, self.store, self.user = llm, store, user
        self.mem = store.load(user)              # survives the session
        self.index = store.index(user)
        self.window = context.effective(0, llm.max_context())

    # -- read path: every turn, before the request -----------------------------------
    def build_prompt(self, user_text, max_tokens=400):
        facts = newest_that_fit(self.mem["facts"], FACTS_CHARS)
        hits = recall.index_search(self.index, user_text)          # [] when unsure
        found = recall.recall_block(hits, recall.RECALL_RESERVE_CHARS, already_shown=facts)
        if found:                                                  # recall borrows, never adds
            facts = newest_that_fit(self.mem["facts"], FACTS_CHARS - recall.RECALL_RESERVE_CHARS)
        parts = [SYSTEM,
                 facts and f"What you know about the user:\n{facts}",
                 self.mem["summary"] and f"Earlier conversations:\n{self.mem['summary']}",
                 found]
        fixed = [{"role": "system", "content": "\n\n".join(p for p in parts if p)}]
        unfolded = self.mem["history"][self.mem["folded"]:]
        unfolded = unfolded + [{"role": "user", "content": user_text}]
        kept, _dropped = context.fit_history(fixed, unfolded, self.window,
                                             context.reply_reserve(max_tokens))
        return fixed + kept

    async def send(self, user_text):
        reply = await self.llm.chat(self.build_prompt(user_text), max_tokens=400)
        await self.after_reply(user_text, reply)       # in production: a background task
        return reply

    # -- write path: after the reply ---------------------------------------------------
    async def after_reply(self, user_text, reply):
        self.mem["history"] += [{"role": "user", "content": user_text},
                                {"role": "assistant", "content": reply}]
        recall.index_add(self.index, [{"text": user_text, "kind": "turn"}])
        upto = len(self.mem["history"]) - KEEP_TURNS
        if upto > self.mem["folded"]:
            await self.fold(upto)
        self.store.save(self.user, self.mem)

    async def fold(self, upto):
        async def step(state, p):
            r = await rolling.fold(self.llm.generate_full, state["summary"], p.transcript,
                                   what="these conversations", who="the user",
                                   speakers=["User", "Assistant"], repair=self.llm.generate)
            if r.summary is None:
                return None                                # refused: nothing of this turn lands
            facts = await self.extract(p.transcript, state["facts"])
            return {"summary": r.summary, "facts": facts}

        start = {"summary": self.mem["summary"], "facts": self.mem["facts"]}
        run = await fold.drive(self.mem["history"], self.mem["folded"], upto, render, step,
                               start, budget=fold.fold_budget(self.window), label=speaker)
        if run.stopped:
            log.warning("fold stopped at turn %d: %s", run.end, run.stopped)
        self.mem.update(summary=run.state["summary"], facts=run.state["facts"], folded=run.end)
        recall.index_add(self.index, [{"text": f, "kind": "fact"} for f in self.mem["facts"]],
                         replace_kind="fact")

    async def extract(self, transcript, known):
        answer = await self.llm.generate(
            f"{FACTS_PROMPT}\n\nAlready known:\n{consolidate.render(known)}\n\n"
            f"Conversation:\n{transcript}", {"max_length": 200})
        if consolidate.says_none(answer):
            return known
        new = checks.keep_facts(consolidate.bullets(answer), prompt=FACTS_PROMPT)
        kept, _added, _evicted = consolidate.append(known, new, FACTS_CAP)
        return kept
```

## 3. What changed, and which problem each change fixes

| Change | Muninn call | Fixes |
|---|---|---|
| History, summary, facts and the fold mark are stored per user and reloaded | your `Store` | nothing survives the session |
| Budget against the backend's real window, with room reserved for the reply | `context.effective`, `context.reply_reserve`, `context.fit_history` | silent front truncation |
| Folding runs in passes sized to the window; a long backlog becomes several passes and a turn too long for one is split, never cut | `fold.drive`, `fold.fold_budget`, `label=` | truncated folds lose turns |
| Turns are committed whole, and `folded` moves only with them | `fold.drive` (`run.state`, `run.end`) | a half-folded turn counted as done |
| Each pass **appends** notes; the oldest notes are condensed past a budget, and the newest never are | `rolling.fold` | the summary rewriting itself |
| Every pass goes through a gate (empty, story-shaped, echoed prompt) and a refused pass changes nothing; notes naming people found nowhere in the transcript are dropped | `rolling.fold` → `None` from `step` | one bad pass replacing everything |
| Facts about the user that outlast the session go in a capped long-term list, deduped and filtered | `consolidate`, `checks.keep_facts`, `facts.dedupe_facts` | memory lost between sessions |
| The user's turns and the facts are indexed, and the relevant few come back when asked about | `recall.index_add`, `index_search`, `recall_block` | specifics averaged away |
| Recall takes its room from the facts block, and only on a turn where it found something | `RECALL_RESERVE_CHARS`, `already_shown=` | prompt growth, repeated lines |

The newest `KEEP_TURNS` turns are never folded, so a returning user's last exchanges are still in the prompt word for word, and the summary bridges what's older.

## 4. What a returning user's prompt looks like

With a stub model, after ten exchanges in one session (twenty messages: eight folded, the newest twelve kept verbatim), a **new** `MemoryChat` for the same user builds this system block before anything is said:

```text
You are a helpful assistant.

What you know about the user:
- The user deploys with Ansible.
- The user prefers short answers.

Earlier conversations:
- The user asked about deploy keys.
- The assistant explained the ops vault.
Where things stand: the user is setting up deploys.
```

The basic chat would have sent `You are a helpful assistant.` and nothing else. The second extraction pass repeated both facts, and they were stored once: with the embedding model, rewordings are caught as well (see [[Facts and Reinforcement]]).

## 5. Adopting it in steps

You don't have to switch everything at once. Each step works without the ones after it:

1. **Fit the window.** Replace `MAX_HISTORY_CHARS` with `context.effective` and `fit_history`. This alone ends silent prompt truncation.
2. **Persist the summary and the fold mark**, and fold with `fold.drive` and `rolling.fold`. Memory now survives sessions, and a bad pass can't destroy it.
3. **Add the facts list** with your own extraction prompt, filtered by `checks.keep_facts` and capped by `consolidate.append`.
4. **Install the embedding model** (`muninn[embed]` plus the model files, see [[Getting Started]]). Recall and semantic dedupe switch on, with no code change, because every recall call above already returns nothing without the model.
5. **Optional extras** ([[Optional Memory Systems]]): use a `.db` index if more than one process writes, keyword search for names, and a choice backend (`facts.worth_reading`) so small talk is never mined for facts.

## 6. What the example leaves out

It is kept short on purpose. A real app should also:

- **Run the write path in the background.** `after_reply` makes one or two model calls per fold pass. Run it after the reply has gone out, and make sure two writes for the same user can't overlap: use a per-user lock or queue.
- **Fold only when worthwhile.** Here a fold runs whenever a turn moves past `KEEP_TURNS`. Batching it (say, every 10 turns, or when the session goes idle) saves model calls and gives each pass more context.
- **Reinforce and expire facts.** `muninn.reinforce` lets facts that keep coming up outlast those mentioned once, and `facts.lifetime` gives "I have an exam on Thursday" an end date ([[Facts and Reinforcement]]).
- **Let users see and edit what's remembered.** `consolidate.bullets` reads a user-edited list back.
- **Size the blocks for your window.** The numbers here suit an 8K window. See [[Context Window and Model Choice]] for what to change at 32K and beyond.
