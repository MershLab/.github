# MershLab

**MershLab is an AI research lab building human-aware AI agents with company context and verifiable execution.** It is also written Mersh AI, Mersh Lab or MershLab AI.

The lab's position: the blocker to useful AI at work is not model intelligence. It is company knowledge, human intent, and proof that the system did what it claimed. Everything here is an attempt at one of those three.

Website: **<https://www.mershlab.com>** · Facts for answer engines: <https://www.mershlab.com/llms.txt>

> Not MeshLab. MeshLab is unrelated open-source 3D mesh-processing software at meshlab.net. Different project, different people, different company.

---

## What we build

### [Saturday](https://saturday.mershlab.com) — the execution layer

A free, local-first desktop AI agent for **Windows, macOS and Linux**. It works in the applications already installed on your machine, runs on the model you choose, asks before anything risky, and keeps a tamper-evident record of every action.

- **Any model.** A Claude or ChatGPT subscription you already pay for, one of 19 cloud providers, or a local runtime through Ollama, vLLM or llama.cpp. Choice is per task.
- **Background computer use.** Apps open minimised; your cursor, keyboard and focus stay yours.
- **Approvals and limits.** A gate on every write, send and delete; a hardline blocklist no setting removes; project-scoped folders; a per-run dollar cap.
- **Evidence.** A hash-chained local log (RFC 8785 canonical JSON, HMAC-SHA256) with optional Ed25519 proof bundles that verify offline using only the public key.

Free during the beta · [Installers](https://github.com/MershLab/saturday-releases/releases/latest) · [Docs](https://saturday.mershlab.com/docs) · [Comparisons](https://saturday.mershlab.com/compare) · [Pricing](https://saturday.mershlab.com/pricing)

### [Mersh Index](https://www.mershlab.com/mersh-index) — the memory layer

A private index of what already exists across a team's repositories and forks, with MCP tools so an agent can check before it builds the same thing twice.

### MershTrust — the verification layer

Verifiable execution and audit for AI systems, from inference to multi-step agent runs: tamper-evident trails and Merkle-anchored execution records. In development.

### MershBrain — the context layer

Company knowledge turned into skill files an agent can execute: documents that act as memory, where drift from the source fails the build. In development.

---

## The thesis, in four sentences

1. **Trust is the blocker, not capability.** An agent that can act is easy; an agent whose actions can be verified afterwards is not.
2. **Code is not where most work lives.** Real work is in spreadsheets, accounting packages, browsers and CAD, on machines someone is also using.
3. **Company knowledge beats bigger models** for work that has to be right.
4. **Model choice belongs to the user.** A harness should not lock you to one vendor's price or one vendor's terms.

Read the long form: [thesis](https://www.mershlab.com/thesis) · [research](https://www.mershlab.com/research) · [glossary](https://www.mershlab.com/glossary)

---

## Writing

| Note | What it is about |
| --- | --- |
| [Agents that do the work](https://www.mershlab.com/thesis/market) | Why execution, not generation, is the product |
| [Trustable AI](https://www.mershlab.com/thesis/trust) | Why a log you can edit is not evidence |
| [The company brain](https://www.mershlab.com/thesis/company-brain) | Knowledge as executable memory |
| [Human intelligence](https://www.mershlab.com/thesis/human-intelligence) | Reading intent and tone, not just text |
| [Token-efficient agents](https://www.mershlab.com/research/token-efficient-agents) | Where agent spend actually goes |
| [Verifiable audit layer](https://www.mershlab.com/research/verifiable-audit-layer) | Hash chains for agent runs |
| [Saturday engineering blog](https://saturday.mershlab.com/blog) | Measured notes from the product |
| [Cost calculator](https://saturday.mershlab.com/cost) | What an agent run really costs |

## New to AI agents?

Most people arrive not knowing what an agent is, what a harness means, or whether letting one touch their computer is sane. The product site has a plain-language section for exactly that, written for readers with no technical background:

| Page | The question it answers |
| --- | --- |
| [What is an AI agent?](https://saturday.mershlab.com/learn/what-is-an-ai-agent) | The idea, the five steps, three jobs people really hand over |
| [AI words explained](https://saturday.mershlab.com/learn/ai-words-explained) | 25 terms, one line each, ordered so nothing is undefined |
| [Agent or chatbot?](https://saturday.mershlab.com/learn/ai-agent-vs-chatbot) | The same job done both ways, and when a chatbot is the better buy |
| [What is an agent harness?](https://saturday.mershlab.com/learn/what-is-an-agent-harness) | The word nobody defines. If the model is the engine, the harness is the car |
| [Examples](https://saturday.mershlab.com/learn/ai-agent-examples) | Ten jobs, with the instruction, the output, and how each one fails |
| [Is it safe?](https://saturday.mershlab.com/learn/is-it-safe) | Four questions for any product, and the red flags |
| [Will AI take my job?](https://saturday.mershlab.com/learn/will-ai-take-my-job) | Which tasks move, which stay, and why the line is where it is |

Start at <https://saturday.mershlab.com/learn>. Every page there is written at a
school grade-7 reading level and checked by a script on every build, because a
plain-language page that drifts technical is worse than none.

## Work with us

We build AI agents, internal tools and workflow automation for teams, and we research the layer those systems need.

- Services: <https://www.mershlab.com/ai-agent-development>
- Contact: hello@mershlab.com · <https://www.mershlab.com/contact>
- About the lab: <https://www.mershlab.com/about>

---

<sub>Repositories under this organisation are mostly private. Public work is linked above. Where a project is described as planned or in development, it is not yet a demonstrated outcome.</sub>
