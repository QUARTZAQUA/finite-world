# 能力合同与执行示意

[首页](../README.md) · [自主规划](AUTONOMOUS_PLANNING.md)

下面是根据项目接口编写的说明性伪代码。项目中对应职责由 CapabilityDescriptor、CapabilityPlanBuffer、TaskRunner 和 LocalRuntime 分担。本文便于阅读，无法直接编译。

```text
CapabilityDescriptor
  argument types
  requires        facts checked before world effects
  expected effects and side effects
  resource requirements
  proof contract  which Unity outcome can settle a step

TaskRunner
  for each committed step in the current plan:
    bind any result reference to a previous verified instance
    check live actor, world facts and task lifecycle through LocalRuntime
    run the registered Unity provider
    record the receipt and verify the outcome
    on invalidation, preserve settled effects and reconsider the unfinished suffix
```

例如，开门的预期效果是「通道已净空」。Unity 的 Provider 从真实门状态和阻挡 Collider 验证这个效果，后续进屋任务还要验证角色实际到达区域。另一个对象即使已有「打开」状态，也不能满足同一扇门的通行事实。
