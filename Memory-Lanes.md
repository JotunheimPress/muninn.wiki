# Memory Lanes

A design model for memory across many conversations: which past information may reach a prompt, and which boundaries it may cross. It describes the model first in neutral terms, as a task-centric chat tool, and then for character role-play, where the same model gains perspective and rules.

> **Status:** Muninn's mechanics are in `main` since #23 (unreleased; next alpha): the `lanes` module, `facts.across_lanes` and `facts.about_user`. Storage, bridges and the confirmation UI belong to the apps.

## Why not "session"

"Session" means too many things: a connection, a chat thread, an idle gap, a scene, or whatever still fits in the context window. These boundaries don't coincide, and none of them says what memory may cross. A memory lane is a path back through history, and the rules here say how lanes relate.

---

## The neutral model

### Lanes

**Each conversation history is a memory lane.** In a task-centric tool, one conversation is one task.

- **Every turn has exactly one home lane**: the conversation it was said in. Lanes partition turns; they never share them.
- **A lane has its own memory:**
  - the **verbatim tail** of recent turns;
  - the **lane summary**, folded from older turns;
  - the **lane state**, the "Where things stand" line, which in a task tool is the task's status;
  - **lane facts**, extracted from its turns.
- **Lifecycle:** open → active → dormant → done.
  - Resuming a dormant lane means reading its state. No session boundary is needed inside a lane, because its summary is continuous.
  - **Done** means a final fold, a **sealed** summary (no longer appended to), and suggestions for anything worth promoting.

### The commons

Facts about **the user**, as opposed to any one task, form the **commons**: preferences, setup, standing instructions. Every lane reads it.

- **Promotion is suggested, never automatic.** A lane fact that looks like it's about the user is queued for the user to confirm.
- The strongest evidence is a fact found **independently in several lanes**. This is reinforcement counted across lanes instead of over time.
- **Demotion** is allowed: a commons fact that turns out to be task-specific can be moved back into a lane, or removed.

### Bridges

**Lanes are walled by default.** Nothing from lane A reaches lane B's prompt unless the two are bridged.

| | Declared bridge | Inferred bridge |
|---|---|---|
| Comes from | the user: same project, "continue from that chat", an explicit link | overlap the tool notices |
| Affects prompts | yes | **no**, until the user accepts it |
| Shown as | a link, visible and removable | a suggestion with evidence; a rejection is remembered |

- **What a bridge carries:** the other lane's **summary and state, always**, plus **recall** over its turns **when the relevance gate passes**. Both use a borrowed budget, never an added one.
- **Two-way by default**, and one-way is allowed (B reads A, A doesn't read B), for reference lanes.
- **One hop.** A lane reads only the lanes it's bridged to directly. If A–B and B–C are bridged, A doesn't see C unless A–C is bridged too. Otherwise a few links would quietly connect everything.
- **When a suggestion is made:** at calm moments (a lane is opened or resumed, goes dormant, or is done), or when recall finds a confident hit behind a wall. That hit is not used in the prompt; it only produces the suggestion. The bar for a suggestion is higher than recall's: repeated evidence, or strong similarity between lane summaries.

### Forks

**A fork is a new lane plus a declared bridge to its parent.** It starts from the parent's summary and state at the fork point; no turns are copied. Because the bridge is two-way, the parent reads the fork's progress, and a finished fork's sealed summary is how a side task reports back.

### The read path

A turn in lane L gets, in this order of priority:

1. L's own memory: the tail, summary, state and facts;
2. the commons, kept small;
3. each bridged lane's summary and state;
4. recall over L and its bridged lanes, gated, within the recall budget;
5. **nothing** from walled lanes.

**Browsing is unwalled.** The user can see every lane, bridge, suggestion and the commons. Walls govern only what goes into a prompt.

### The principle

> **Memory moves freely inside a lane. Crossing a boundary (lane to lane, or lane to commons) needs a yes.**

```mermaid
flowchart LR
    subgraph C["Commons: facts about the user"]
        F["confirmed facts"]
    end
    subgraph A["Lane A: task"]
        A1["tail · summary · state · facts"]
    end
    subgraph B["Lane B: related task"]
        B1["tail · summary · state · facts"]
    end
    subgraph X["Lane X: unrelated"]
        X1["tail · summary · state · facts"]
    end
    subgraph K["Lane K: fork of B"]
        K1["starts from B's summary and state"]
    end
    F --> A1
    F --> B1
    F --> X1
    A1 <-- "declared bridge:<br/>summary + state, gated recall" --> B1
    B1 <-- "fork bridge" --> K1
    A1 -. "promotion: suggested, confirmed" .-> F
    X1 ~~~ A1
```

Lane X reads the commons and nothing else; the wall between X and A is the absence of a bridge.

---

## Role-play: characters, scenes and campaigns

The same model, with one difference: memory has a **perspective**. Each character remembers from its own point of view, and characters can't be asked to confirm anything.

### Lanes and campaigns

- **A scene is a lane**, and so is a free-form chat.
- **A campaign is a walled group of lanes.** Its scenes are bridged to one another, and it has a world commons. Nothing crosses a campaign wall by rule.

### Three layers instead of one commons

| Layer | Holds | Filled by |
|---|---|---|
| **User commons** | facts about the real person, read by every character: content limits, style preferences | promotion confirmed by the user |
| **Campaign commons** | what is true in this story's world: events, places, the cast | **rule**: what happens on screen in a scene becomes true in the world |
| **Character perspective** | what this character knows and feels: their memory of others, the relationship | **rule**: a character learns what happened in scenes they **witnessed** |

A bridge between scenes is necessary but not enough. Perspective filters what crosses it: a character reads a bridged scene only if they were there.

### Rules, with the user as director

In a task tool every crossing waits for the user. In fiction, **rules give the yes where they can**: witnessing, on-screen events, campaign walls. **The user, as director, decides the rest.** The suggestion queue in the browsing view holds what rules can't settle, for example:

- a character who seems to know something they didn't witness;
- a fact proposed for the user commons;
- anything that would cross a campaign wall.

### The same character in two campaigns

A character card supplies **identity**, not memory. Whether one character's memory spans campaigns is **chosen per campaign when it is created**:

- **Fresh**: this campaign's character starts with no memory of others. This is the default.
- **Knows me**: a thin layer crosses the wall. It holds the character's sense of the **real user**, not of the user's in-story persona. Everything else stays walled.

---

## Where Muninn stands

| Concept | Muninn |
|---|---|
| Lane summary and state | `rolling.fold`, `summary`, `fold.drive` over a lane's turns |
| Walls in recall | recall entries carry `lane` (and `witnesses`, a list of names); `lanes.where` / `lanes.search` read a lane and its bridged lanes only, own-lane hits first. An untagged entry is never read |
| Bridges and forks | `lanes.Bridge` (two-way unless `two_way=False`), `lanes.reach` (one hop). A fork is a new lane plus a `Bridge` |
| What a bridge carries | `lanes.bridge_block(lanes, budget)`: each bridged lane's state first, then its newest notes, within a budget borrowed from the long-term block; recall over bridged lanes via `lanes.search` |
| Bridge suggestions | `lanes.related(index, lane, exclude=..., names=...)`: lanes whose turns and this lane's turns vote for each other (each turn's best gated hit, at least 40% both ways), with evidence and shared names. Never links |
| Promotion candidates | `facts.across_lanes` (which lanes a fact appeared in, rewordings grouped) and `facts.about_user` (choice backend: about the user, or the task?). Never promotes |
| Perspective (witnessing) | `lanes.where(..., witness=...)`, `episodic.PersonMemory` |
| Sealing a done lane | app policy, as described above |
| Storage, bridges, rejections, the confirmation UI | **the app's** |

**Calibration.** `related` was tuned on 10 hand-built lanes (4 related pairs, 2 unrelated, task and role-play topics) with BGE-small: it finds exactly the 4 pairs. Counting every hit rather than each turn's best one couldn't tell related lanes from unrelated ones, and requiring the votes both ways is what removes one-sided matches. `facts.ABOUT_MIN` (0.7) is not measured yet. Retune both on your own data.

See also: [[Chat Memory Management]] for the memory tiers inside a lane, [[Recall]] for `where=` filtering, and [[Facts and Reinforcement]] for dedupe and strength.
