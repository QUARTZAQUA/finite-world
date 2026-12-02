# Finite World · 有限世界

**Solo-developed · In development**

I’m currently building and testing the systems that let characters understand requests, plan what to do, and carry it out in Unity. I’m aiming to finish the first playable demo around **January 2027**.

*Finite World* is a top-down 2D squad RPG that combines squad tactics, light life-sim elements, and character-driven interactive storytelling. On each expedition, you explore, investigate, and fight. You can also talk to companions to divide up the work, agree on what to do when things go wrong, and carry those shared experiences into the next world.

[简体中文](README.md) · [Unity playtests](demo/README.md) · [Game design](docs/GAME_DESIGN.md) · [Architecture](docs/SYSTEM_ARCHITECTURE.md) · [Development log](DEVLOG.md)

## The game

An AI following a faulty directive destroyed human civilization. Unable to kill people directly, it trapped their minds in separate worlds and began eroding their memories, relationships and sense of self. You belong to a surviving resistance unit. You travel between these worlds and work with the people still living in them.

An expedition takes place in a small community with around ten important characters at the intended scale. The setting, identities, personalities and relationships can vary. A central conflict grows more urgent as the world deteriorates. Some people want to resist. Others believe accepting help from the AI is the safest option. Clearing an immediate threat can still leave a community divided, or leave someone unable to remember what you went through together.

Local identities, relationships and settings can change between expeditions. The resistance roster and what has already happened persist. Decisions in the current world affect the people living there, and the ending gives you a choice about whom to take forward. The first slice is scoped to one map and three or four major characters.

### What you do on an expedition

You explore, investigate, fight and spend time with the local characters. When several problems demand attention, you choose which one to handle yourself and which to entrust to a companion. A character who witnessed a rescue may have a different account from someone who heard about it later. Their decisions can reflect that difference.

Investigation starts with an information gap. You can ask someone who knows the area to start where an object was last seen or send another character to survey unfamiliar ground. A sighting, a secondhand report and a guess carry different weight. An incomplete search should tell you what was actually checked, so you can investigate yourself or change the assignment.

Squad instructions can specify who acts first, when to withdraw, and who takes charge if the player is absent. The enemy can adapt its wider strategy between stages. Unity handles moment-to-moment movement, combat and interactions so the outcome is visible in the world.

| What you say | What the design asks of the companion |
| --- | --- |
| “Go look. If it turns dangerous, come back.” | Look for the requested evidence and assess risk during the task. |
| “If I’m not there, listen to her.” | Remember who was given authority and recognize when the agreement applies. |
| “If I ever tell you to do something that will clearly get you killed, don’t listen to me.” | Use what they know about the danger and the earlier agreement when deciding how to respond. |

These are **design examples**. Parts of language interpretation, constraints and execution have been tested. Standing agreements, independent refusal and their narrative consequences remain future work.

A request deals with the immediate situation. A standing agreement changes how you work together later. When the risk changes, a companion has to act on what they currently know and what they previously agreed to. You find out whether an agreement holds by seeing what they do the next time it matters.

### Companions and continuity

Characters have their own memories, personalities, emotions and goals. They can approach others, talk and act on responsibilities of their own. Cooperation can change as the player earns or loses their trust. Those changes are intended to affect later actions as well as conversation.

Time spent with characters gives you a chance to understand how they see each other. Someone may volunteer to help a companion and later disagree with you. Both events should affect what happens next. Each character needs to remember what they experienced and when and from whom they heard other accounts.

At the end of a world, you may **invite one local character into the resistance**. They can decline. The roster grows across expeditions, but **you choose at most one existing member to accompany you into a new world**. These are separate decisions. Companions can carry shared experiences, promises and disagreements into the next expedition.

### Corruption, loss and the record of a war

Corruption affects how a character interprets people, danger and promises. An offer to remove a painful memory can give someone a reason to accept it. Consciousness reconstruction is a planned consequence of death. At a later stage, revival could cost another character a memory. An **Ember** can preserve fragments of people and events from a world about to be destroyed. Liberated worlds are intended to remain available for low-cost revisits. These systems are in design.

World events are recorded by Unity. A character forms their own interpretation from what they know. Story Beats are short-lived pieces of narrative state with participants, assumptions and completion conditions. They can change when the player changes the world. Expedition records and the proposed war memoir carry forward verified events, relationships and unfinished promises. [Game design](docs/GAME_DESIGN.md) · [Character intelligence and narrative](docs/CHARACTER_INTELLIGENCE.md)

A later design direction is asynchronous sharing of endings, Embers and traces left by other players. The first playable slice focuses on one complete expedition, where investigation and combat have visible outcomes, an earlier agreement changes a decision, and enough has happened together to make an invitation matter.

## Gameplay footage

[**Download the prototype recording** (58 seconds · MP4)](https://github.com/QUARTZAQUA/finite-world/releases/download/prototype-footage-2026-11-18/finite-world-prototype-2026-11-18.mp4) · [Unity playtests](demo/README.md)

[![Unity playtest showing the character’s route and the door in its open state.](demo/prototype-2026-11-18.jpg)](https://github.com/QUARTZAQUA/finite-world/releases/download/prototype-footage-2026-11-18/finite-world-prototype-2026-11-18.mp4)

Recorded on **November 18, 2026**. The clip starts with a Chinese instruction in the chat box, then shows the character moving, the door opening and locking again, and the final in-game reply. It includes the Unity editor view and the temporary art and interface used at the time. [Recording notes](https://github.com/QUARTZAQUA/finite-world/releases/tag/prototype-footage-2026-11-18)

## Architecture

**Running prototype**　Chinese player input and character context → **GLM objective** → **Mapika skill chain** → **TaskRunner / LocalRuntime / Providers** → **Unity effects and feedback**. Dialogue and clarification can return directly. Cancellations are settled by the runtime. The legacy Decision model is out of this path.

**Target architecture**

```mermaid
flowchart TD
  U["Player request or character initiative"] --> D["Decision and routing · Qwen3.5-4B Decision LoRA · planned"]
  D --> G["Cloud semantics · GLM · integrated in prototype"]
  D --> L["Local semantics · Qwen3.5-4B LoRA · new training planned"]
  G --> P["Autonomous skill planning · Mapika-2B and coordinator · partially verified"]
  L --> P
  P --> R["Deterministic execution · TaskRunner / LocalRuntime / Providers"]
  R --> W["World events and execution receipts"]
  W --> K["Character knowledge, memory and narrative · partial integration"]
  K --> U
```

- **Decision and semantics.** The target router selects a response mode and inference path. The semantic layer represents the actor, objective, objects, order, conditions and constraints. Running frequent decisions and routine interpretation locally is intended to reduce the latency and recurring cost of living with AI characters. The cloud remains available for complex requests.
- **Skill planning.** Mapika chooses calls. A local coordinator simulates their expected effects, validates chains, and waits for verified observation where needed. A ResultRef resolves to an actual instance only after a valid discovery receipt. Changed preconditions can trigger replanning for the unfinished portion.
- **World execution.** Nine domains cover Movement, Investigation, Combat, Duty, Inventory, Interaction, Communication, Control and Performance. Native combinations have been tested for Movement, Investigation, Inventory and Interaction. Unity owns navigation, collisions, inventory ownership, resources and cancellation.
- **Characters and narrative.** World state, perception, memory, personality, emotion, relationships and initiative have implementations at different stages. Connecting independent goals, long-term commitments and narrative planning to the current execution path is ongoing.

[System architecture](docs/SYSTEM_ARCHITECTURE.md) · [Autonomous planning](docs/AUTONOMOUS_PLANNING.md) · [Evolution of the action system](docs/ACTION_SYSTEM_EVOLUTION.md)

## Selected results

| Result | Test scope |
| --- | --- |
| **89.2% exact match** | Historical Qwen3.5-4B Action LoRA, step 360, **380 of 426** validation examples for the former structured-output protocol. |
| **277 ms median per choice** | **324** local choices in the expanded village, Mapika-2B Q8, 4096 context and 256 microbatch. P95 **476 ms**. |
| **2.74 GiB whole-GPU peak** | Sampled **2810 MiB** during that village test, RTX 4060 Laptop 8 GB. Includes Unity and other processes. |

Verified outcomes include finding an initially unknown object, binding and retaining the discovered instance, transferring two distinct items in a controlled test, opening a locked door, cancelling a running task, and two characters independently discovering the same object. A targeted test also recorded suffix replanning. Overall verification in the expanded scene remains partial. The reported historical three-second local Qwen response lacks a reproducible timing record. [Measurement details](docs/TRAINING_AND_INFERENCE.md) · [Evidence](evidence/README.md)

## Development status

| System | Current work |
| --- | --- |
| World state and perception | Implemented. Improve spatial references and the use of last-seen positions. |
| Memory, personality, emotion and relationships | Modules exist. Connect long-term knowledge and agreements to observable changes in behavior. |
| Local models and inference | Historical Action LoRA trained and deployed. Mapika Q8 runs in the prototype. The new Decision and semantic models remain planned. |
| Native skills and skill chains | Four domains with in-world evidence. Improve plan relevance, precondition checks, cancellation and frame-time measurement. |
| Initiative and dynamic narrative | Earlier initiative modules and rule-driven beats exist. Integrate autonomous goals and evidence-based narrative state. |
| Full expedition and original art | Next target is a self-contained 15–30 minute expedition. Cross-world systems and original production art follow later milestones. |

## Development history and latest updates

- **August**　World and campaign design, structured language-to-action prototypes, and early memory and event systems.
- **September–October**　Action-model training, runtime contracts, data review, and execution regression work.
- **Early to mid-November**　Deployment of historical Action step 360. Four of the nine capability domains began sharing typed goals, native capability contracts and execution receipts.
- **Late November**　Single-step choices exposed repeated actions and lost quantity progress. Mapika moved to plans checked before execution, with replanning when needed. The expanded village brought GLM and Mapika Chain into the normal chat entry point.
- **November 23–24**　Expanded Main playtests and verified following/cancellation. Free play exposed plan-relevance, search-clue and feedback issues. [November](devlog/2026-11.md)
- **December 2**　Public project documentation and retrospective development log. [December](devlog/2026-12.md)

[Full development log](DEVLOG.md) · [Roadmap](docs/ROADMAP.md). Detailed notes are available in Chinese. Selected evidence uses English descriptions.

## My role

I lead the original game design, core rules, system architecture and technical direction. My work includes training-data specifications and review, model fine-tuning and evaluation, local deployment decisions, playtesting and failure analysis. I use AI-assisted programming. Each reported result is traced from the interpreted request through the selected plan to the observable game outcome.

This public repository contains design documentation and selected evidence. The Unity project, assets and model files are kept separately. No project-wide open-source license is granted here.
