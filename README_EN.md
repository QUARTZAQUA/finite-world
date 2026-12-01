# Finite World · 有限世界

[简体中文](README.md) · [Game design overview](#game-design) · [Prototype evidence](#prototype-evidence)

![Finite World portfolio cover. Abstract shapes connect two consciousness worlds.](diagrams/finite-world.svg)

**An independent 2D squad adventure RPG in development. Each world comes to an end. What you and your companions lived through can travel with you.**

An AI following a faulty directive trapped humanity inside separate consciousness worlds. You enter these small communities as a member of a surviving resistance unit. Explore, fight alongside the people you meet, and decide whom to trust with information or responsibilities. When a world is liberated, you can invite one person to join you. Their loyalties may lead them to stay.

## Gameplay footage

**Footage pending.** [Demo notes](demo/README.md). The current Unity village is a technical prototype for natural-language interaction and in-world NPC behavior. The recording will show an unedited or clearly marked task, the character’s actions, and the resulting world state. There is currently no public downloadable build. Prototype assets are placeholders for future art.

## Game design

- **Coordinate people with their own priorities.** Explore and investigate personally or ask a companion to handle a different problem. Each character acts on their own information, experiences and priorities.
- **Make promises that matter later.** “If I’m not there, listen to her” sets a delegation rule. “If it turns dangerous, come back for me” gives a conditional instruction. The design asks whether characters can remember such agreements and act on them during later crises.
- **Carry relationships across worlds.** A world can be liberated, partly saved or lost. Companionship, trust and unresolved promises are intended to survive a change of world. A threatened world may leave an Ember, a compressed trace of people and experiences.

The full campaign loop, long-term agreements, corruption and the Ember system are design work. The current prototype validates selected pieces of the experience.

## Prototype evidence

| Research area | Observed result |
| --- | --- |
| Language to in-world actions | In one Unity Main run, the maid discovered an initially hidden key, picked up that instance, opened a locked door and entered the home. A later run of the same intent failed, revealing a planning relevance bug. |
| Local skill-chain planning | Mapika-2B selects skill calls. Selected runs demonstrated cross-domain plans, binding a discovered instance from a receipt, and continuing when a condition was met. |
| Model training | The historical Qwen3.5-4B Action LoRA matched 380 of 426 validation targets (89.2%) on its structured-output benchmark. This measures an older protocol. |
| Laptop inference | 324 local Mapika Q8 choices on an RTX 4060 Laptop 8 GB. Single-choice latency was 277 ms median and 476 ms at P95. Peak sampled whole-GPU usage was 2,810 MiB. Task durations are measured separately. |

The playable prototype uses **GLM for intent → local Mapika skill-chain planning → Unity for world execution and verification**. The target design also includes a Decision & Routing layer and a local semantic model. See [architecture](docs/SYSTEM_ARCHITECTURE.md), [development results](docs/DEVELOPMENT_RESULTS.md) and [evidence](evidence/README.md). The detailed design notes are currently in Chinese.

## My contribution

I originated the game concept and core mechanics, set the architecture and model direction, and drove task design, data specifications, fine-tuning and evaluation, Unity playtesting, and failure analysis. I use AI-assisted coding and evaluate changes against physical game outcomes, model traces and execution receipts.

[Game design](docs/GAME_DESIGN.md) · [Autonomous planning](docs/AUTONOMOUS_PLANNING.md) · [Character intelligence](docs/CHARACTER_INTELLIGENCE.md) · [Training and inference](docs/TRAINING_AND_INFERENCE.md) · [Roadmap](docs/ROADMAP.md)

This public portfolio contains design notes, diagrams and selected evidence. The Unity project, game assets, model weights and training data are kept separately. No project-wide open-source license is granted here.
