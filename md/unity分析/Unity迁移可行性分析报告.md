# Desert Frontline Unity 迁移可行性分析报告

日期：2026-07-26  
分析基线：工作树 `main` 的 `eb20ca87fbdd700a256e20708836606b2e41c025`（`v4.99: 增加三域持续受损状态`）及其未提交的 Xcode 签名团队配置修改。

## 结论

**不建议现在立刻停止 SwiftUI + SpriteKit 线、进行一次性全量 Unity 重写。**

更合适的决策是：保持现有 iOS 原型为玩法事实来源，启动一个有明确退出条件的 Unity 垂直切片。该切片通过后，再决定是否让 Unity 成为后续正式产品主线。

选择 Unity 的理由应是未来产品目标，而不是当前代码“已经很长”：若下一个阶段明确需要 PC/Android、多地图和大量可编辑内容、专业美术/关卡协作，或需要更强的性能分析与生产工具，Unity 值得迁移。若仍是 iOS 单平台、目标是尽快把现有 RTS 原型打磨为可玩闭环，继续在 SpriteKit 上推进并先拆分规则层，风险和成本更低。

## 当前项目事实

| 项目 | 当前情况 | 对迁移判断的含义 |
| --- | --- | --- |
| 技术栈 | Swift 6、SwiftUI、SpriteKit、iOS 17 起 | 现有壳很薄，真正需要迁移的是游戏本体。 |
| 代码组织 | 仅 3 个 Swift 源文件；`GameScene.swift` 约 13,006 行 | 维护风险集中，适合重新划分边界；不能直接把这一个类翻译成一个 Unity 脚本。 |
| 核心复杂度 | `GameScene` 中约 457 个函数；静态扫描命中约 493 次 SpriteKit 节点/动作类型、约 1,480 次 UIKit/CoreGraphics 类型 | 模拟、输入、UI、渲染、特效与 CI 场景强耦合；绝大部分实现无法原样复用。 |
| 玩法广度 | 20 类实体、5 个 HUD 页、4 个支援技能、6 个任务阶段，陆海空、经济、建造、生产、AI、迷雾、声呐、航母警戒、胜负均已存在 | Unity 的第一版必须限制范围；“先把所有东西搬过去”会失控。 |
| 画面资产 | 地图、单位、建筑、HUD、特效主要由 `SKShapeNode` 等代码生成 | 没有大量二进制美术资产要搬运，但也没有可直接导入 Unity 的成品资源；视觉需重新实现。 |
| 验证 | GitHub Actions 做静态检查、generic iOS build、Simulator build 与 19 个启动/截图探针 | 已有很好的验收习惯，Unity 必须建立等价而非较弱的 CI 契约。 |
| 自动化测试 | 目前没有 XCTest target；CI 的 JUnit 将其标为 skipped | 迁移前后都应补纯规则测试，否则规则一致性只能依赖人工和截图。 |

上述结论来自 [GameScene.swift](/Users/a114514/Desktop/codex/desert/DesertFrontline/GameScene.swift)、[核心流程](/Users/a114514/Desktop/codex/desert/md/flow/flow.md)、[测试规范](/Users/a114514/Desktop/codex/desert/md/test/test.md) 和 [CI workflow](/Users/a114514/Desktop/codex/desert/.github/workflows/ci-results.yml)。当前提交已经到 `v4.99`，但 [update_log.md](/Users/a114514/Desktop/codex/desert/update_log.md) 的最后正式条目仍为 `v4.98`；这说明迁移前应先冻结并补齐“规则事实清单”，不能把日志当作唯一规格来源。

## 为什么不应直接全量切换

### 现有原型并未卡在引擎能力上

SpriteKit 已经完成当前 2D 等角 RTS 所需的核心能力：节点层级、相机、触摸、程序化地图、特效、战争迷雾和 iOS 打包。现有 CI 还会在 macOS runner 上完成 iOS device/simulator 构建并启动 19 个场景截图探针。没有证据表明当前存在无法通过局部优化解决的 SpriteKit 性能问题。

因此，Unity 不是自动的性能修复。若把当前单场景、每帧直接遍历实体、即时创建特效节点的结构逐行改成 `MonoBehaviour`，会得到同样的耦合和 GC/批次问题，只是换成 C#。

### 全量重写会短期失去已验证的玩法

以下规则是当前体验的关键，也最容易在“视觉已像”时悄悄回归：

- 未完工建筑可受攻击，但不能生产、赚钱、提供视野、覆盖或武器。
- 玩家与 AI 共用移动、攻击、生产与支援执行链路。
- 迷雾由 `visibleTiles`、`exploredTiles`、`supportRevealTiles` 和实体已知性共同控制；未知敌人不能被 HUD、特效或小地图泄露。
- 潜艇隐身依赖声呐、`revealedUntil` 与攻击/支援暴露规则。
- 航母 HOLD 会绑定附近飞机，飞机维持站位并优先处理航母近域的已知威胁。
- 单次攻击的伤害只能在统一战斗链路结算一次，视觉齐射不能额外扣血。

这些并不是 Unity 无法实现的功能，而是迁移时最需要规格化和自动测试的行为。全量切换会让 iOS 版本长期停在未完成状态，并同时承受两套未验证玩法的维护成本。

## Unity 是否适合这个项目

| 目标或约束 | 继续 SpriteKit 更合适 | Unity 更合适 |
| --- | --- | --- |
| 近期平台 | 只承诺 iPhone/iPad | 近两个版本必须覆盖 PC、Android 或主机候选平台 |
| 内容生产 | 一张或少量程序化地图，程序员主导 | 多地图、关卡编辑、丰富动画、音效、外部美术和可配置单位会快速增加 |
| 玩法规模 | 小规模单机 skirmish，现有实体量经实测足够 | 更大单位数、复杂特效、长期性能剖析和工具链必须成为日常工作 |
| 团队能力 | Swift/iOS 优先，发布路径稳定 | 已有稳定 Unity/C#、2D 美术、技术美术或关卡设计能力 |
| 近期目标 | 先补完老兵、胜负、可玩性和触控体验 | 愿意接受一段时间只做迁移与验证，不增加主线玩法 |
| 代码健康 | 可以先把纯规则从 `GameScene` 抽出来 | 已确定要以数据驱动、可测试、可编辑架构重建，而不是翻译旧代码 |

建议的决策门槛：以下六项中至少满足三项，且第一项或第二项必须满足，才进入 Unity 正式迁移。

1. PC 或 Android 是已承诺的产品范围，而非远期想法。
2. 多地图、外部美术、动画或关卡编辑已进入近期里程碑。
3. 在目标最低设备上的实测帧时间/内存数据证明当前实现无法满足目标，且局部 SpriteKit 优化不足以解决。
4. 团队中有人能持续负责 Unity、iOS 导出和 CI，而不是只完成初始 demo。
5. Unity 垂直切片达到下文的全部验收门槛。
6. 接受以功能冻结换取迁移时间，且当前 iOS 原型仍保留为对照版本。

若第一、二项均不成立，应先留在原生技术栈，把规则和显示逻辑拆开，并增加 XCTest；这样无论以后是否迁移，都会降低成本。

## 推荐的迁移原则

1. **并行验证，不做原地替换。** 旧 SpriteKit 版本是规则、交互和截图基线，直到 Unity 通过验收才停止维护。
2. **先移植规格与模拟，再移植画面。** `EntityKind` 数值、地形通行、建造条件、迷雾、声呐和命令优先级必须先成为独立、可测的规则。
3. **不逐行翻译 `GameScene`。** Unity 中的 `Update`、`MonoBehaviour` 或 `GameObject` 不应变成新的总控大类。
4. **先做 2D，不预设 ECS、DOTS、联网或 3D。** 这些都只在性能数据或产品范围明确需要时再引入；首个切片采用普通 C# 数据模型和对象池即可。
5. **定义数据真相来源。** Unity 中用序列化定义文件或 ScriptableObject 管理静态单位/建筑数据；运行态不能修改定义资产。过渡期由一份版本化 JSON/Markdown 规格对照 Swift 与 C#，不要同时手改两套数值后猜谁是正确答案。
6. **维持现有验证强度。** Unity 的 CI 至少要保留格式检查、可复现构建、固定场景截图、日志、JUnit 和可下载结果包；不能因为切引擎而只剩“编辑器能打开”。

## 目标架构映射

| 当前概念 | Unity 目标边界 | 迁移要点 |
| --- | --- | --- |
| `EntityKind` | `UnitDefinition` / `BuildingDefinition` 静态数据 | 成本、时间、HP、速度、射程、攻击域、视野、生产关系等只存在一份。 |
| `GameEntity` | 纯 C# `EntityState` + Unity `EntityView` | `EntityState` 不引用 `GameObject`；`EntityView` 订阅状态/事件、负责 Sprite、血条、朝向和可见性。 |
| `GameScene.update` | `SimulationLoop` 的固定阶段 | 推荐阶段顺序保持：施工、生产、支援冷却、经济、占领、维修、移动、战斗、AI、迷雾、死亡、任务、胜负、表现同步。 |
| `terrain`、路径和地图 seed | `MapDefinition` + `GridMap` + `PathfindingService` | 保留格子语义、道路偏好、地形通行和等角坐标转换；不要把 Unity 物理当作寻路系统。 |
| `visibleTiles` 等迷雾状态 | `FogSystem` | 使用格子集合或位集；渲染遮罩只读模拟结果，不能反向决定目标合法性。 |
| `BuildOrder`、集结点 | `ProductionSystem` | 建筑 operational 状态应是所有生产/收入/覆盖/视野能力的统一前置条件。 |
| `fire`、伤害与特效 helper | `CombatSystem` 发出 `CombatEvent`，`EffectsPresenter` 播放 | 结算与表现分离，齐射、烟迹、命中是事件消费者，不能再次修改 HP。 |
| `updateAI` | `EnemyAISystem` | 与玩家命令调用同一个 command/service API；AI 只能读允许被感知的信息。 |
| SpriteKit HUD、触摸、相机 | `InputController`、`SelectionController`、`HUDPresenter`、`CameraController` | 触控、框选、双指缩放、小地图跳转和 pending 命令做为输入层；不可直接改规则内部集合。 |
| CI capture-only 场景 | `ScenarioHarness` | 固定 seed、命令和时间；生成可比较截图与规则状态摘要。 |

建议的 Unity 目录边界如下。`Core` 不得引用 `UnityEngine`，这是可测性和今后性能替换的关键约束。

```text
Assets/
  DesertFrontline/
    Core/            # 实体状态、规则、命令、地图、寻路、迷雾、战斗
    AI/              # 只依赖 Core
    Presentation/    # Sprite、动画、特效、HUD、minimap、fog renderer
    Input/           # 触控、选择、相机、命令适配
    Content/         # 定义数据、地图、场景、可替换视觉资产
    Scenarios/       # 固定截图与回归场景
    Tests/EditMode/  # Core、AI、数据验证
    Tests/PlayMode/  # 输入、渲染和场景冒烟
```

## 迁移路线

### 阶段 0：迁移准备与基线冻结

目标是让“什么叫做相同玩法”可检查，而不是先创建 Unity 空工程。

- 为 20 类实体、4 个支援、6 个任务阶段和所有建筑 `isOperational` 规则写一份版本化迁移清单。
- 记录固定地图 seed、初始部队、经济 tick、单位数值、攻击目标矩阵、地形通行矩阵和命令优先级。
- 从现有 19 个 CI 探针挑出最小基线：总览、HUD 页、移动、直接攻击、陆战、海战、空战、潜艇/声呐、航母警戒和受损状态。
- 在当前 Swift 版本补纯规则测试或至少形成可机器比较的状态摘要；优先覆盖迷雾、声呐、construction operational、伤害一次结算和生产来源。
- 补记 `v4.99` 的正式日志，消除提交与文档版本不一致。

退出条件：存在可由第二人复核的规则清单和截图基线；未新增 Unity 游戏功能。

### 阶段 1：Unity 可行性垂直切片

建议使用启动时仍受支持的 Unity LTS 版本，并把精确 Editor、Xcode、iOS 和包版本锁定在仓库中。创建一个独立 Unity 原型仓库更稳妥，避免 `Library/`、导出产物和未来美术资产膨胀当前 iOS 原型仓库；旧项目只保存迁移规格和基线证据。若必须单仓库，Unity 工程应位于顶层 `Unity/`，并严格忽略 `Library/`、`Temp/`、`Logs/`、`obj/` 和构建输出。

切片只实现以下内容：

- 一张等角地图、镜头、小地图跳转、单选/框选、移动和 attack-move。
- Humvee、Tank、Helicopter、Battleship 各一类，及 HQ、War Factory、Oil Derrick。
- 生产队列、施工 operational 前置条件、收入、路径、基础 AI。
- 格子迷雾与一个声呐/潜艇检测用例。
- 固定场景下的命令、伤害和截图回归。
- 从 Unity 导出 iOS Xcode 项目，并在 CI 中验证该导出物可 generic iOS build。

这不是“试玩 demo”：它必须证明规则层、表现层、触控和 iOS 输出能共同工作。

退出条件：通过下方的切片验收门槛。失败时保留结果和原因，继续 SpriteKit 主线，不把失败切片升级为正式工程。

### 阶段 2：核心规则与系统覆盖

在切片通过后，按依赖顺序迁移，而不是按单位外观顺序迁移：

1. 所有地形、地图 seed、路径、相机、选择和基础命令。
2. 建造、生产、集结点、经济、控制点、任务和胜负。
3. 可见性、探索、支援揭示、声呐与潜艇隐身。
4. 完整攻击目标矩阵、维修、老兵、伤害事件和对象池特效。
5. 玩家与 AI 共用命令，随后迁移 AI 建造、占点、护航、撤退和支援决策。
6. HUD 所有页面、提示、目标信息、威胁/护航覆盖和重开 skirmish 状态重置。

每一步都增加 EditMode 规则测试与固定场景回归。此阶段功能冻结：旧版如需严重 bug 修复，只同步规格和测试，不再把每个画面增量立刻双端实现。

### 阶段 3：视觉、性能与产品化

- 在功能稳定后再替换程序化 SpriteKit 形状为 Unity 2D Sprite、动画、材质或粒子效果。
- 对投射物、烟尘、爆炸和 UI 标记使用对象池；用 Unity Profiler 在目标最低设备上测量帧时间、GC、draw calls、内存和热路径。
- 以实际单位密度、密集交战和迷雾变化建立性能场景；不以编辑器帧率作为 iPhone 性能结论。
- 只有数据证明需要时才评估 Jobs/Burst/ECS。不要在尚未完成规则验证时把架构复杂度翻倍。

### 阶段 4：切换或停止

Unity 版本达到完整回归与设备验收后，才决定停止旧客户端特性开发。若切片或阶段 2 在关键规则、iOS 构建或性能上连续两轮无有效进展，应停止迁移，回到 SpriteKit 架构拆分路线；这不是失败，而是用低成本验证避免重写陷阱。

## Unity 垂直切片验收门槛

| 类别 | 必须满足的证据 |
| --- | --- |
| 规则 | 生产前置、经济、路径、可见性、声呐、单次伤害结算和命令优先级均有自动化测试。 |
| 玩法 | 玩家和 AI 都经同一命令入口移动、攻击和生产；AI 不读取迷雾内玩家位置。 |
| 交互 | iPhone/iPad 上可单选、框选、移动、attack-move、双指平移/缩放和小地图跳转。 |
| 视觉 | 固定 seed 场景能产生与现有基线语义一致的 HUD、迷雾、攻击和单位可见性截图；不要求像素级复制。 |
| 性能 | 在事先指定的最低目标设备和指定单位/效果密度下，帧时间与内存目标通过实测。目标数值须在启动切片前由产品负责人确定。 |
| 构建 | Unity Editor 的固定版本可无交互导出 iOS Xcode 项目；CI 完成项目构建、日志/JUnit/截图 artifact 上传和 generic iOS build。 |
| 可维护性 | `Core` 没有 `UnityEngine` 依赖；没有单个 "万能 GameManager" 同时处理输入、规则、AI、HUD、渲染与测试场景。 |

## 验证与 CI 方案

Unity 的验证应分三层，避免仅靠截图判断规则正确性。

1. **EditMode：** 对纯 C# `Core` 使用 Unity Test Framework/NUnit，覆盖单位表、命令、生产、迷雾、声呐、路径、战斗和任务。这是最高价值层，应该在不启动画面时运行。
2. **PlayMode：** 固定 seed 的场景验证相机、输入、单位视图、HUD、对象池与场景重置；输出状态 JSON 和截图。
3. **iOS：** CI 导出 Xcode 工程并执行 generic iOS build。iOS Simulator 的 Unity 支持与当前 Xcode/Unity 组合必须在阶段 1 实测，不应假定现有 `simctl` 19 探针可以无改动复用。若不能稳定跑 Simulator，至少用 Editor PlayMode 截图加 Xcode generic iOS build，并保留真机人工检查。

结果包至少包含：commit、Unity/Xcode 版本、构建日志、JUnit XML、状态摘要、截图、失败摘要和 iOS 导出/构建结果。沿用当前“artifact 的 commit SHA、run ID 与 `origin/main` 最新提交一致才可验收”的原则。

## 主要风险与控制措施

| 风险 | 影响 | 控制措施 |
| --- | --- | --- |
| 一次性全量重写 | 旧原型停滞，数月后仍无可玩版本 | 先做有限垂直切片，设置退出门槛。 |
| 规则漂移 | 表面相似但迷雾、声呐、航母或经济行为不同 | 阶段 0 规格化；Core 自动测试；固定 seed 状态摘要。 |
| 新的单体架构 | `GameScene` 问题在 `GameManager` 重演 | 固定 Core/AI/Presentation/Input 边界，代码审查禁止跨层引用。 |
| 视觉重做被低估 | 代码形状不能直接转成可发布 Unity 美术 | 切片先用占位表现，视觉生产单列估算和里程碑。 |
| iOS 构建链不稳定 | Unity 编辑器可运行但 App 无法交付 | 阶段 1 就锁版本并验证 Unity -> Xcode -> generic iOS CI。 |
| Unity 项目文件和产物膨胀 | 仓库、CI、协作质量下降 | 独立仓库优先；若单仓库，严格 `.gitignore`、不提交导出/Library。 |
| 过早 ECS/DOTS | 学习和调试成本吞没玩法迁移 | 先用常规 C# 和 profile；只有明确热路径再引入。 |
| 没有性能基线 | 为假设而重写，最终无收益 | 先在当前 iOS 原型和 Unity 切片采集同口径设备数据。 |

## 如果暂不迁移，原生线的优先动作

即使决定短期不转 Unity，下面三项都是低风险、高收益，也会让未来迁移更便宜：

1. 把 `EntityKind`、地图规则、命令和战斗结算抽成无 SpriteKit 依赖的 Swift 类型；`GameScene` 保留调度和视图同步。
2. 增加 XCTest target，先覆盖 `isOperational`、目标合法性、迷雾/声呐、伤害一次结算、生产来源和 skirmish 重置。
3. 给当前 CI 附加固定 seed 的规则状态摘要，并补齐 `v4.99` 日志记录。

这条路径既能延长现有原型的可维护寿命，也能把未来 C# 迁移从“逆向阅读 13,000 行场景代码”变成“按已验证规则重建”。

## 最终建议

建议授权一个**不扩功能的 Unity 垂直切片**，并在切片开始前完成阶段 0 规则冻结。切片通过全部验收门槛且满足平台/内容扩张目标后，再把 Unity 定为正式主线；否则保持 SpriteKit、优先拆分规则层和补测试。

目前最不建议的路径是：先删除或停止现有 iOS 原型、把 `GameScene` 逐行改写为 Unity 脚本、同时继续追加玩法和美术。这会同时失去当前唯一已通过云端 iOS 验证的版本和可比较的迁移基线。
