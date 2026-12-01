# 系统架构

[首页](../README.md) · [自主规划](AUTONOMOUS_PLANNING.md) · [角色智能](CHARACTER_INTELLIGENCE.md)

## 已运行的主原型

```mermaid
flowchart LR
    A["玩家中文 · 当前角色 · 可信世界投影"] --> B["GLM · 生成类型化阶段目标"]
    B --> C["绑定对象、条件与目标顺序"]
    C --> D["Mapika-2B · 本地拼接技能链"]
    D --> E["合同验证与计划缓冲"]
    E --> F["TaskRunner · LocalRuntime · Unity Provider"]
    F --> G["实际状态与执行收据"]
    G -->|"前提失效或取得新信息"| D
    G --> H["结算 · Game View 反馈"]
    B -->|"聊天或澄清"| H
```

Unity 校验对象和前置条件。模型提出计划，技能组件决定实际效果。成功、取消和失败均根据世界证据结算。普通聊天不进入技能链。持续跟随等已有持续行为由 Runtime 执行，GLM 识别取消后交由 Runtime 结算。另有 GLM-C / Composer 和 Mapika 单步选择的可选回退入口。

## 目标架构

```mermaid
flowchart TB
    I["玩家请求或 NPC 自主意图 · 感知与角色状态"] --> A["01 决策与路由 · Qwen3.5-4B Decision + LoRA · 规划"]
    A --> B["02 云端语义 · GLM · 原型已接入"]
    A --> C["02 本地语义 · Qwen3.5-4B + LoRA · 旧版有结果，新版待训练"]
    B --> D["03 自主技能规划 · Mapika + 任务协调 · 部分实证"]
    C --> D
    D --> E["04 确定性执行 · TaskRunner、LocalRuntime、技能与 Providers"]
    E --> F["世界事实 · Receipt · 角色知识与叙事反馈"]
```

| 层 | 职责与现状 |
| --- | --- |
| Decision & Routing | 分类请求、确定响应方式与推理路径。未来结合角色自主性与许可。旧 Decision 当前未接入这条可玩原型。 |
| Semantic Intent & Goal | 把自然语言变成类型化义务，保留对象、数量、条件、顺序和约束。GLM 已实机接入。历史本地模型的训练目标需要迁移。 |
| Autonomous Skill Planning & Coordination | Mapika 选择每个技能。协调器维护候选、临时事实、计划验证、真实对象引用和重规划。实测仍有相关性缺口。 |
| Deterministic World Execution | 管理权限、任务生命周期、实际导航、碰撞、交互和物品状态，并从结果生成 Receipt。真实 Provider 管理场景效果。 |

高频行为留在普通游戏代码里。混合推理的目标是降低长期云端成本、网络依赖和交互延迟，同时保留复杂语言能力。消费级硬件上的真实运行和分层计时见[训练与推理](TRAINING_AND_INFERENCE.md)。
