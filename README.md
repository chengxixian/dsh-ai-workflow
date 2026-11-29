<div align="center">

<img src="docs/icon.png" width="92" alt="AI workflow icon">

# dsh-ai-workflow

**A ComfyUI-style canvas inside the DeepSeek Harness right sidebar: wire agents, models, chat I/O and ComfyUI workflows into one graph and run it.**

[![License](https://img.shields.io/github/license/chengxixian/dsh-ai-workflow?color=22c55e)](LICENSE)
[![Version](https://img.shields.io/badge/version-0.1.0-3b82f6)](package.json)
[![Tests](https://img.shields.io/badge/tests-24%20passing-22c55e)](test)
[![Platform](https://img.shields.io/badge/platform-DeepSeek%20Harness-111827)](https://github.com/deepseek-ai)

[中文](README.zh.md)

</div>

<img src="docs/canvas.png" alt="The canvas: a leader node, a model member, an input node, an output node and a ComfyUI node, each with its own color and ports, links drawn above the cards">

---

## What it is

A DSH plugin that adds a second sidebar tab. The tab is a pannable, zoomable canvas where every box is something that can run: a model call, an agent member, a ComfyUI workflow, the chat composer, the chat reply.

- **Nodes are agents.** A model node carries its own provider/model, tools, skills, MCP servers and prompt, and runs with an isolated context.
- **The leader *is* the chat.** Drop one leader node in and it dispatches the conversation to its members, then collects what they return and posts the combined answer back to the chat.
- **ComfyUI is first-class.** Local workflows are listed, converted to a runnable graph, drawn inside the card with litegraph semantics, and their images can feed a vision model.

## Install

Prerequisites: a DSH profile with the right sidebar bundle (`@deepseek-ai/dsh-client-ui-sidebar-right`) and at least one model provider.

```bash
# from the profile folder
pnpm add link:<path-to-this-repo>
```

Then add the bundle to the profile's `package.json`:

```json
{
  "dsh": { "profile": { "bundles": ["dsh-ai-workflow"] } }
}
```

Restart the app (or toggle the plugin), click the pill on the right edge of the window, and the **AI workflow** tab opens.

## Node kinds

| Node | What it does | Ports |
|---|---|---|
| **Leader** | Is the conversation: takes the user message, dispatches it, collects member results, publishes the reply | user message · member results (in), dispatch (out) |
| **Input** | Reads the newest text from the main composer | out |
| **Output** | Whatever arrives becomes the main-chat reply (text and images) | in |
| **Model** | One agent member: provider/model, tools, skills, MCP, own prompt | in · exchange (in/out), out |
| **Exchange** | Follows its own prompt to collect upstream output, rewrite it, route it to named targets | in, dispatch |
| **ComfyUI** | Runs a local ComfyUI workflow; positive/negative prompts and a reference image can be injected | positive · negative · reference (in), out |

### Three rules

- **Isolated context.** Every model node starts from its own system prompt and message array; another node only sees the text an edge carries. Nothing leaks between members.
- **Reloaded every round.** A node's prompt, tools, skills and MCP list are re-read from disk on each run, so an edit applies to the next run — nothing is cached across runs.
- **The leader has two inputs.** One pipeline carries the user message, the other carries member results; member edges never join the execution order, so a leader → members → leader graph cannot deadlock or loop.

## ComfyUI bridge

<img src="docs/canvas-comfy.png" alt="ComfyUI node: the real workflow graph rendered inside the card, injection targets in the inspector">

- Scans the three standard workflow folders, so both UI-format and API-format JSON are listed.
- UI workflows are converted to a runnable graph through `/object_info` widget order; dynamic combos are filled with a valid default, so `/prompt` accepts the job.
- The saved graph is drawn in the card with litegraph semantics: title-bar category colors, typed sockets, widgets, bezier links. Click a node in the card to pick it as the injection target.
- Images come back as attachments, so they can be handed to a vision model downstream.
- The inspector can start a local ComfyUI backend, refresh the list, re-check for updated workflows, and preview the exact payload before submitting.

## Storage

One file per conversation, so a graph belongs to the chat it was drawn in:

```
<workspace>/dsh-workflows/<session-id>/main.json
```

The panel autosaves; editing the file by hand is allowed and picked up on reload.

## Tests

```bash
node --test test/workflow.test.mjs   # 24/24
```

They cover graph normalisation and topology, per-node context isolation, the exchange node's routing, the input/output round trip, both leader pipelines, and the per-round reload of prompts and skills.

## Structure

| File | Role |
|---|---|
| `index.js` | Host half: registers `/api/ai-workflow` routes. |
| `workflow.js` | Graph store, node execution, provider calls, tool loop, ComfyUI scan/convert/run, publish back to chat. |
| `client.js` | Browser half: the canvas, cards, inspector, litegraph renderer, edge pill. |
| `cordis.patch.yml` | Bundle entry for the profile loader. |

## Known limits

- The ComfyUI node needs a running backend (`http://127.0.0.1:8188` by default); the inspector reports when it is not ready.
- Only one leader node may exist per graph — it represents the conversation.
- Live per-node highlighting during a ComfyUI run relies on polling, not the ComfyUI WebSocket.

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).
## Canvas controls

| Action | How |
|---|---|
| Pan | drag the empty canvas |
| Zoom | mouse wheel (anchored at the pointer) |
| Move a node | drag its header |
| Edit a node | right-click it |
| Wire nodes | drag from one port to another port |
| Delete a connection | right-click the line → **Delete connection** |
| Undo / Redo | **Undo** / **Redo** in the toolbar, or Ctrl+Z / Ctrl+Shift+Z while the canvas has focus |
| Delete a node | select it, press Delete (canvas focused) |
| Frame the whole graph | **Fit** |
| Copy the graph out | **Export** (writes JSON to the clipboard) |
| Paste a graph in | **Import** (replaces this conversation's graph) |

### Team briefs

A leader hands every member the same task. Each model node can also carry a
**team brief** — the slice of the job that belongs to that member alone — so
"writer" and "illustrator" receive the same request but different instructions.
The brief is re-read on every run, like the node prompt.

### ComfyUI progress

While a graph runs, the ComfyUI node polls the server's queue and shows
`queue 3/7 · executing` with a progress bar instead of an endless spinner.
### Node status colors

A node wears its state on the card: a **pulsing green ring** while it runs, a
thin green outline when it finished, red when it failed, so a long graph shows
where the work is at a glance.

### Auto-run (experimental)

The **Auto-run** toggle makes a graph the responder for its conversation: a new
chat message should start the graph and suppress the chat agent's own turn.
The wiring is in place (`agent/inbox/inserted` / `session/event` listeners, a
`run/active` route so the canvas adopts runs it did not start, and a pre-step
rejection), but the trigger does not fire reliably on this build yet — treat it
as experimental and use the **Run** button.
### The leader can build its own workflow

Turn on **Build its own workflow** on a leader node and pick a provider/model. On
run, the leader asks its model for a plan — nodes, edges, per-node prompts and
team briefs — and the Host turns it into a real graph:

- the plan JSON is parsed leniently (fenced blocks and prose both work),
- node types are limited to `input` / `output` / `model` / `exchange` / `leader`,
  at most 8 nodes and 12 edges, and `comfy` never comes from a plan,
- the graph is written to this conversation's `main.json`, the canvas reloads it
  and frames it, and the leader reports what it built,
- if the model answers with prose twice, the leader falls back to a three-node
  input → model → output graph instead of failing.

The leader's reply lists every node it created, so the plan is auditable.
### Hand the conversation over (experimental)

**Workflow answers** (the toolbar toggle) is meant to make the workflow the
responder for a conversation: the first message has a graph authored for it, and
every later message runs that graph.

What is in place: a workspace-level `dsh-workflows/.handover` flag (works before a
conversation has an id), the authoring call, the run, and the reply. What this
DSH build does not give a plugin is a way to *end the chat agent's own turn*:
`agent/pre-step` and `agent/inbox/inserted` are agent-scoped events that are not
delivered here, so the chat answer still appears next to the workflow's.
### Run status you can actually read

Every run now reports itself instead of spinning:

- a **run bar** under the toolbar: `running 2/5 · 8.4s` while it works,
  `done · 12.1s` or `failed · 0.6s` with the failing node and its error text;
- the toolbar pill repeats the same numbers;
- each card carries a badge: **running** (green), **failed** (red) with the error
  inside the card;
- the elapsed time ticks live.

And a run always ends with exactly one message in the chat: the output node's
text, otherwise the last node that produced text, and on failure the error itself
(`workflow failed: …`) — so a silent run can no longer happen.