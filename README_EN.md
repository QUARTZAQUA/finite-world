# Finite World

[简体中文](README.md) · [Unity playtest](demo/README.md) · [Architecture](docs/SYSTEM_ARCHITECTURE.md)

The fighting is over. You ask the person who stood by you whether she’ll come to the next world. Her sister is still here.

**Finite World is a 2D squad adventure RPG in development.** You enter small consciousness worlds under attack by an AI, meet the people living there, and work alongside them. After each expedition, you can invite one person into the resistance. What you did together, what you promised, and who they would leave behind all matter.

**Current stage:** a Unity technical prototype with verified in-world NPC actions from Chinese player requests. The full campaign is in design. Gameplay footage is pending.

## A decision you make in the game

Someone is calling for help to the north. You stay with a wounded companion and send another to look. You tell her to come back if she sees anyone, and to stay out of danger.

What interests me is what happens after that. She knows the area better than you. She may recognize the person calling for help. What she does, what she tells you when she returns, and whether you trust her with the next job are part of the same story. This is a design scenario. The prototype has investigation, movement and task feedback. Putting earlier agreements to the test is a goal for the first playable slice. [Game design](docs/GAME_DESIGN.md)

## One real run, and one that failed

In Unity, I told the maid to go home. She found an initially hidden key, picked up that same instance, unlocked the door, and entered the house. The game verified the pickup, the door state and her arrival. This run took about **47 seconds**.

In a later playtest, the same request led her to open an unrelated service louver and walk over to the mayor. She never reached the house. GLM selected the right destination in both runs. The difference was in local planning and how the search used its clues. [Side-by-side run notes](demo/README.md)

## My role

I designed the game and its core mechanics, set the architecture and model direction, and worked on training data, model evaluation, deployment and Unity playtesting. I use AI-assisted coding and trace failures through model decisions and the resulting game state.

GLM interprets the request. A local model, Mapika, chooses and assembles skills. Unity owns execution and verifies what happened. [Runtime and target architecture](docs/SYSTEM_ARCHITECTURE.md)

## Further reading

The detailed documentation is in Chinese. The selected evidence files contain English descriptions.

- [Game design](docs/GAME_DESIGN.md) and [roadmap](docs/ROADMAP.md)
- [Planning](docs/AUTONOMOUS_PLANNING.md) and [character intelligence](docs/CHARACTER_INTELLIGENCE.md)
- [Development results](docs/DEVELOPMENT_RESULTS.md), [training and inference](docs/TRAINING_AND_INFERENCE.md), and [selected run data](evidence/prototype-runs.json)

This public development portfolio contains design notes and selected evidence. The Unity project, game assets and model files are kept separately. No project-wide open-source license is granted here.
