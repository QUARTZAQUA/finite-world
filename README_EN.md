# Finite World

[简体中文](README.md) · [Unity playtest](demo/README.md) · [Architecture](docs/SYSTEM_ARCHITECTURE.md)

**Finite World is a 2D squad adventure RPG in development.** You enter worlds under attack by an AI and work with the people who live there. At the end of each expedition, you can invite one of them into the resistance. They may come with you or decide to stay. The unit can grow, but **you take one companion into each new world**.

The game is about who you trust with a job and whether, after everything that happens, they still want to work with you. Shared experiences, agreements and disagreements can change how companions judge you on the next expedition.

## An expedition

- **Investigate and delegate.** Find out what happened, decide where you are needed, and ask someone else to handle a second problem. Characters have different information and responsibilities. They can disagree with your plan.
- **Give orders and make standing agreements.** “If I’m not there, listen to her” changes who can make a decision later. For that agreement to matter, a character has to recognize when it applies and act on it.
- **Live with the outcome.** Who survives, which relationships hold, and who is willing to leave all matter. A companion can carry their history with you into the next world.

Expedition design, standing agreements and cross-world continuity are covered in the [game design notes](docs/GAME_DESIGN.md). The full campaign loop is still in design.

## Prototype status

**The Unity prototype has verified in-world NPC actions from natural-language requests.** In one run, the player asked the maid to go home. She investigated, found a key that was initially out of sight, picked up that instance, opened the locked door, and entered the house. Unity verified the pickup, door state and arrival separately. The run took about 47 seconds. A later run of the same objective failed, revealing how the planner could accept unrelated actions and lose a useful search clue. [Playtest comparison](demo/README.md)

GLM produces the high-level objective. A local model, Mapika, assembles the skills. Unity runs those skills and verifies their effects through a shared runtime. Selected native combinations have been verified across movement, investigation, interaction and inventory. Plan relevance, spatial references and the use of remembered clues are open problems. Gameplay footage is pending. [Architecture](docs/SYSTEM_ARCHITECTURE.md) · [Development results](docs/DEVELOPMENT_RESULTS.md)

## My role

I lead the game concept, core rules, architecture and technical direction. My work also covers training-data specifications, model fine-tuning and evaluation, deployment decisions and Unity playtesting. I use AI-assisted coding and assess key tasks at three points: the interpreted request, the chosen plan and the observed game result.

Further documentation is available in Chinese. [Character intelligence](docs/CHARACTER_INTELLIGENCE.md) · [Skill planning](docs/AUTONOMOUS_PLANNING.md) · [Training and inference](docs/TRAINING_AND_INFERENCE.md) · [Roadmap](docs/ROADMAP.md)

This public portfolio contains design notes, architecture documentation and selected playtest evidence. The Unity project, game assets and model files are kept separately. No project-wide open-source license is granted here.
