# GitHub 展示参考

[首页](../README.md) · [研发结果](DEVELOPMENT_RESULTS.md)

本次改版查阅了 24 个项目公开的 GitHub README。选择范围是自然语言影响游戏行为、具有自身知识和行动的 NPC、可追踪的角色记忆，或 LLM 与游戏规则共同驱动的冒险。以下记录它们各自怎样展示项目，以及对《有限世界》的取舍。

## 游戏或场景放在前面

| 项目 | 阅读到的展示做法 | 本次取舍 |
| --- | --- | --- |
| [The Guest](https://github.com/PeppeLe21/The-Guest/blob/master/README.md) | 先讲嫌疑人、玩家调查和社交潜行，再解释对话与证据系统。首页直达 GDD。 | 先解释玩家为什么需要调查、分工和协商，再展开技术。 |
| [Smallworld Agents](https://github.com/sumnoon/smallworld-agents/blob/main/README.md) | 玩家有名字和可做的事，实际演示提供视频和文字入口。[产品说明](https://github.com/sumnoon/smallworld-agents/blob/main/PRODUCT.md)另列受众与证据。 | 建立独立实机页。录像上线前，可以先读一条实际运行记录。 |
| [Quilltale](https://github.com/Aeesh/Quilltale/blob/main/README.md) | 用遗落物品、被威胁的 NPC 解释持续世界，再进入世界规则和评估。 | 用同一把钥匙、门的状态、人在屋内三个事实说明任务如何结算。 |
| [LLM-RPG](https://github.com/gddickinson/llm_RPG/blob/main/README.md) | 首页区分现有游戏与冒险内容，[模块地图](https://github.com/gddickinson/llm_RPG/blob/main/INTERFACE.md)另供开发者。 | 非技术读者先看能做什么，深读页再列职责和实现接口。 |
| [Simile](https://github.com/mentaldesk/simile/blob/main/README.md) | 用村民的价值观、关系和玩家能在场听到的对话说明社会模拟。 | 角色认知要落到玩家可看见的行为差异。运行说明优先的顺序不适用于这个作品集。 |
| [LLMville](https://github.com/dyang195/llmville/blob/main/README.md) | 先用送礼、偷拿物品等可理解的玩法解释人格与关系会如何影响行动。 | 用调查、协作和长期约定说明角色设定如何影响行动。 |
| [Agent World](https://github.com/philippe-ths/agentWorld/blob/main/README.md) | 交代玩家可移动的场景，独设评估说明和可重跑情境。 | 研发结果区分场景、测试入口、结果，读者能追问某一条是怎么验证的。 |
| [TaleWeaver](https://github.com/jschm42/taleweaver/blob/main/README.md) | 将故事呈现与确定性规则作为一个设计问题，说明状态变化和叙述是怎样衔接的。 | 在实机页用开门和进屋两个不同结果解释执行边界。 |

## 让演示和能力有据可查

| 项目 | 阅读到的展示做法 | 本次取舍 |
| --- | --- | --- |
| [EmbodiedNPC](https://github.com/LYFshota/EmbodiedNPC/blob/main/README.md) | 把下载预览、模型测试、系统架构、源码发布状态分别标明。 | 在首页首屏说明原型状态。当前提供真实记录，录像有了再链接。 |
| [SmartNPC](https://github.com/iiishop/SmartNPC/blob/main/README.md) | 首页简介、功能、演示十分短，[技术文档入口](https://github.com/iiishop/SmartNPC/blob/main/docs/README.md)再展开架构与组件。 | 首页放完整架构图，细读页展开四层职责与九领域的实现边界。 |
| [EmberKeep](https://github.com/PhoenixWild29/emberkeep/blob/main/README.md) | 用三个 NPC 对应技术演示，再分开交代 FPS、硬件与推理测量。 | 把整卡峰值、单次选择、完整任务耗时拆开。卡顿缺少逐帧证据时明确留空。 |
| [LLM-NPC-RPG](https://github.com/JK-remi/LLM-NPC-RPG/blob/main/README.md) | 演示靠前，项目分工与系统架构有各自位置。 | 首页写本人具体做了哪些取舍、测试和评审，说明代码采用 AI 辅助。 |
| [LLM Characters](https://github.com/florigod/LLMCharacters/blob/main/README.md) | 以一次世界上下文注入演示 NPC 反应，并单列生产限制。 | 角色知识页区分公共信息、亲眼所见和历史线索落不到执行的问题。 |
| [MaiMai](https://github.com/JCOMAIA/MaiMai/blob/main/README.md) | 按角色、交互与记忆组件拆解 Unity 系统，另有具体演示场景。 | 把角色智能模块与统一行动链分开说明，避免把已有类文件写成完整功能。 |
| [Mantella](https://github.com/art-from-the-machine/Mantella/blob/main/README.md) | 一个段落交代玩家在游戏里能做什么，跟着给正式预告和源码版本说明。 | 有真实录像再上首页。保留一行明确的入口即可。 |
| [CHIM Server](https://github.com/Dwemer-Dynamics/HerikaServer/blob/aiagent/README.md) | 明确当前仓库是游戏模组的服务端，另指向客户端和开发指引。 | 交代仓库所含内容和运行边界，省去对这个文档仓库无效的安装步骤。 |

## 给技术读者一条追下去的线

| 项目 | 阅读到的展示做法 | 本次取舍 |
| --- | --- | --- |
| [Generative Agents](https://github.com/joonspk-research/generative_agents/blob/main/README.md) | 在安装之前先明确研究命题与实验环境，另指读者看相关论文。 | 说清本项目要验证的游戏体验。公开研发数据标适用场景。 |
| [AI Town](https://github.com/a16z-infra/ai-town/blob/main/README.md) | 首段说明小镇发生什么，再去概览、技术栈和部署。 | 把读者的第一个问题留给游戏，用很短的技术版入口通向详细分工。 |
| [Concordia](https://github.com/google-deepmind/concordia/blob/main/README.md) | 用实体提出行动、主持者判断结果的分工解释底层规则。 | 用提出目标、选择技能、提交和验证效果四步解释实际链。 |
| [agent-sandbox](https://github.com/ccb/agent-sandbox/blob/main/README.md) | 专门区分当前已运行的行为和正在开发的目标。 | 把玩家可观察的成果放进实机页，把跨世界完整玩法写成待验证设计。 |
| [Smallville 2](https://github.com/rhapsodic-legacy/smallville-2/blob/main/README.md) | 同时写当前进度、设计路径，并说明一次调度问题怎样被定位。 | 失败案例也给出实际动作和第一个跑偏的环节。 |
| [Velryn](https://github.com/danielReis404/velryn-ai-npc-engine/blob/main/README.md) | 按决策、记忆、确定性战斗、算力调度组织技术页面。 | 读者能按记忆、规划或推理深入，从首页跳过整套模块列表。 |
| [Voyager](https://github.com/MineDojo/Voyager/blob/main/README.md) | 先解释游戏代理怎样获取、复用技能，再提供结果和复现材料。 | 让技能链以真实选择和真实结果讲清楚，给出受控测试范围。 |
| [Mindcraft](https://github.com/kolbytn/mindcraft/blob/main/README.md) | 从视频、论文和发布入口分别走向任务、配置及限制。 | 录像待补时保留明确状态，现阶段提供有结果的实机案例。 |

## 开发记录与实机证据

- **Veloren** 按发布版本组织大量变更，分开呈现游戏变化与具体修正。这里采用按月入口和有日期的条目，玩家可感知的变化写在当月首要条目。 [Changelog](https://github.com/veloren/veloren/blob/master/CHANGELOG.md)
- **Mantella** 在发布页区分已发布的构建和其他测试状态，正文列出具体变化。这里的研发状态表区分已有模块、真实验收、历史训练和后续开发。 [Releases](https://github.com/art-from-the-machine/Mantella/releases)
- **Cataclysm: Dark Days Ahead** 公开版本状态与比较范围。这里每次长期更新沿用独立的范围说明，测试批次写明入口和初态，回溯日期与公开发布日分别记录。 [Releases](https://github.com/CleverRaven/Cataclysm-DDA/releases)
