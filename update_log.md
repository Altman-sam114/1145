# 项目版本更新记录

本文记录 `Desert Frontline` 的正式版本、重要维护事项、关键决策和遗留问题。它不是流水账，只保留影响后续开发判断的信息。历史条目中的角色交接、命令和测试制度仅代表当时语境；现行规则以 `AGENTS.md` 和 `md/test/test.md` 为准，当前任务只写 `work.md`。

## 维护规则

- 每完成一个正式版本或重要任务后追加记录。
- 记录必须包含：版本/任务名、日期、核心变更、关键文件、验证结果、遗留事项。
- 文档整理、目录迁移、回滚、打捞等写入“历史维护记录”，不要伪装成新玩法版本。
- 若核心逻辑、测试规范或项目行为变化，必须同步更新本文。
- 测试结果必须写具体命令和结论；不得只写“已验证”。

## 当前状态

日期：2026-10-28

项目是 iOS RTS 原型，覆盖经济、建造、地图控制、旗点前线建造覆盖、雷达前哨、声呐浮标、防御炮塔、防空阵地、岸防炮、机动防空、陆军、空军、海军、战舰、航母、AI、地图、战争迷雾、老兵经验、支援技能、HUD、任务阶段和 HQ 胜负条件。当前主要逻辑集中在 `DesertFrontline/GameScene.swift`；具体实现和构建/运行结论以当前源码及精确 SHA 对应证据为准，不沿用历史通过状态。

现行迭代由同一模型根据目标自主规划、实现、自查和验证，`work.md` 保存当前任务，完成后清空。仍使用 `main` 与 GitHub Actions 云端构建/测试；除非用户特别要求，本机只做静态轻量检查。验证按本轮改动选择，不增跑无关 CI；云端命令、证据要求及现有完整入口的选择限制统一见 [测试规范](md/test/test.md)。

遗留事项：

- 移动端实际手感仍需要真机或可用模拟器验证。
- 当前没有独立 XCTest target 或自动化玩法回归，Stage / Full 回归仍依赖云端 build 加人工设备或模拟器检查。
- AI 战术分工、平衡、海军/航母深度和建筑科技层仍可继续增强。

## 流程维护记录

### 2026-10-28 / 自主迭代与任务工作台

- 取消固定角色召唤、身份开场、提示词前置和交接验收，由同一模型按目标逐步规划、开发、自查、核对云端证据并交付；历史日志/提示词保留作归档，不再作为现行指令。
- 新增根目录 `work.md`：任务中持续记录计划、范围、进度、验证和下一步，上下文恢复先读；受阻或必需验证未完成时保留，完成后只留空闲占位，不累积历史。
- 参考 AITRANS 的文档职责划分与相关验证选择，但不复制其分支和本机编译策略；保留 `main`、默认云端编译/运行/测试，以及用户特别要求本机模拟器时的唯一设备限制。
- 测试规范改为 `baseline + direct + optional`，纯文档只做 diff/链接/一致性检查；移除 README/test 中逐版堆积的验收描述，历史结论仍在本日志。保留真实证据、失败留证、迷雾/AI/重置等相关验证边界，不要求每个任务跑所有 CI 回归或全部场景。
- 明确当前 workflow 仍对所有 `main` push 执行固定完整链路，尚无定向选择输入；本轮仅调整 Markdown，不修改已有 CI/源码/工程/素材，也不宣称已实现 CI 裁剪。
- 关键文件：`AGENTS.md`、`work.md`、`README.md`、`md/flow/flow.md`、`md/flow/flowchart.md`、`md/test/test.md`、`md/prompt/README.md`、`update_log.md`。
- 验证：`git diff --check` 与新增 `work.md` 的 `git diff --no-index --check` 通过；`python3 /private/tmp/desert-doc-workflow-rq8s9l1v/check_documents.py` 检查 8 个 Markdown、40 个本地链接、9 个 Mermaid 代码块围栏及活动角色标记均通过（未做 Mermaid 渲染）。README 功能/控制正文与旧版本日志保持原文；229 个非本轮文件 SHA-256 与开始时一致。未运行本机编译/模拟器/CI 回归，未提交、推送或触发云端 CI。

遗留：将来实现任务需要更小云端验证集合时，必须先按实际入口能力处理选择缺口；不能以修改规范冒充 workflow 已支持。既有游戏渲染和未验收内容仍按对应历史条目及新证据判断，本次文档维护不为其背书。

## 版本验收摘要

### v5.35 / 战区信息层级与资源卡优化

日期：2026-09-26

验收结论：实现提交及云端 artifact 通过；本条记录作为正式日志 closure。

- 实现提交：`542b7d281711ddfb6d3642a27ecc4eb71f3f48f1`，commit subject 为 `v5.35: 优化战区信息层级与资源卡`；本地 `main`、`origin/main` 和 Actions head 一致。
- `layoutHUD()` 将左上资源卡调整为独立的 348×82 深色玻璃卡，重新安排标题、资金、收入和资源行，避免资源数字贴边；小地图上方增加只读 `THEATER / COASTAL SECTOR` 状态条，统一显示 `MAP LINK / FOG ACTIVE / LIVE`，不增加玩法状态或命中区域。
- README 与 v5.35 Agent A 提示词同步当前 HUD 行为；命令页、按钮 hit frame、pending 状态、迷雾、战斗和实体视觉生命周期保持不变。
- GitHub Actions run：`36262079167`，attempt `1`，head 为实现 SHA，conclusion `success`；artifact ID `10913146678`，名称 `desert-frontline-ci-v5.35-main-542b7d281711-run36262079167-attempt1`，缓存目录 `/private/tmp/desert-frontline-c-review-36262079167/`，官方 ZIP 保留为 `artifact-auth.zip`。
- `ci-artifact-manifest.json` 记录 `branch=main`、实现 `commitSha`、`runId=36262079167`、`runAttempt=1`、`version=v5.35`、`destination=generic/platform=iOS`；static checks、project lint、generic iOS build、simulator launch 均为 `success`，`xcodebuild.log` 含 `** BUILD SUCCEEDED **`，JUnit 的 XCTest 仍准确记录为 skipped（项目没有 XCTest target）。
- 24 张 PNG 均随 artifact 保存并核对，启动日志记录预热和正式截图 PID 存活；主图确认资源卡、任务卡、战区状态条、小地图、选中信息和底部单排命令栏各自可辨，未遮挡海空战斗与地图主体。

证据边界与遗留事项：

- 原始截图为 CI 模拟器纵向容器中的横向内容，不能替代真机横屏手感验证；固定 PNG、generic build 和启动/PID 只能证明本轮固定窗口布局、构建、artifact 完整性与启动稳定性，不能外推任意尺寸、真实触控、长时间战斗、Reduce Motion 或真机性能。
- 本轮按用户要求未运行本地 `xcodebuild`、Simulator、`simctl` 或本地玩法探针；后续可继续从战区地图镜头、海空信息卡或模型细节中选择单一视觉增量。

### v5.39 / 云端探针限时与失败留证（待云端验收）

日期：2026-09-27。

- 诊断 run 36269481315：排队约32分钟，generic build 44秒成功，模拟器系统迁移阶段取消，无本轮App启动证据。
- 新增进程组 watchdog、分阶段超时和30秒进度心跳；启动最多两次，失败/取消后尽力生成并上传结果。
- 修复JUnit tests总数未包含skipped XCTest；保持24项截图探针。
- 本轮仅云端测试；尚未获得修复版本的云端artifact，不计为验收通过。UI全面重构仍为后续目标。

### v5.40 / watchdog 进程组清理修复

日期：2026-09-27。

- 修复 v5.39 在 macOS runner 清理已退出子进程时的 `PermissionError`，超时命令现在仍返回 124，并尽力清理进程组。
- 云端 run `36281321252`，commit `c7d8a256027fdab6c64b07dbe04396c0c969741e`，`staticChecksOutcome=success`、`projectLintOutcome=success`、`buildOutcome=success`、`simulatorLaunchOutcome=success`。
- artifact `desert-frontline-ci-v5.40-main-c7d8a256027f-run36281321252-attempt1` 已下载到 `/private/tmp/desert-frontline-c-review-36281321252/`；manifest、JUnit、构建日志、启动日志和 24 张 PNG 已核对。
- 百度搜索返回安全验证页；改用 Apple App Store Search API 获取 `Desert Stormfront (RTS)` 官方公开描述与截图 URL，确认复刻基线包含沙漠/石油、陆海空/潜艇、战争迷雾、AI 难度、随机地图、单指移动攻击与基地/船厂/机场/油田布局。参考战场截图已查看，作为后续 UI 复刻依据。

遗留：当前仅云端固定窗口截图证明布局与启动，不能替代真机触控或长时间性能；下一轮可继续做一个有限 UI 视觉增量后再走同一云端门槛。

## 历史记录

### v5.53 / 云端探针预算与完整性加固（CI 技术项通过，C 整体不通过）

日期：2026-10-13。

- 真实诊断基线为 v5.51 run `36309267351` success：generic build 41 秒、simulator SDK build 44.4 秒、bootstatus 221.5 秒、首次 prewarm launch 115.3 秒；模拟器步骤 14 分 50 秒距旧 15 分钟硬限时只有约 10 秒。该证据说明 hosted boot / 首次启动和预算脆弱，不证明 Swift 编译卡死。
- 用单用途 `ci/simulator_probe.py` 替换长内联 shell，工作共享 1080 秒 monotonic 总预算，诊断 / 所选设备 shutdown 最多另 90 秒，step 21 分钟；generic build 仍 600 秒，job 45 分钟，metadata / upload 保留 3 / 5 分钟。保持顺序执行，不宣称并行提速；保留全部预热和渲染等待。
- 新增权威 24 项 `ci/probes.json`，原场景 / 名称 / 顺序不变；按可用 runtime 版本、部署目标 / SDK 约束与 iPhone name / UDID 排序选择唯一云端设备，不创建、下载或在重试时切换。
- 增加逐阶段原子 `simulator-probe-summary.json`、PNG CRC / scanline / 横屏 / SHA 与两次 PID 活跃完整性门槛、失败和未运行项区分；metadata 在生成 manifest / JUnit 前二次核验，缺图 / 缺 summary 不能假绿。watchdog 由 runner 直接调用管理唯一子进程组，取消先清理命令、再有界诊断 / shutdown。
- 新增仅云端标准库 scheduler / summary / 完整性负路径回归，watchdog 增加 SIGTERM 后代清理证据；README、test、flow / flowchart 同步。测试结果、generic build 和全部 24 PNG 必须在本轮 push 后由 Agent C 下载最新 artifact 核实；此条尚不宣称通过。
- 继承本地既有 v5.52 `8df6eb4` 的 10 行命令栏操作引导，未修改其 Swift 内容；用户 Team ID、未跟踪 v5.23-v5.33 prompts 与 `md/unity分析/` 原样保留。本机不运行 Xcode、Simulator、simctl 或任何回归，仅静态语法 / AST / diff 检查。

Agent C 复核（2026-10-22）：

- 实现 SHA `073e36b9651c7bc8468d421f508affa8b8330ec2`，与本地/远端 main、run `38344527525` attempt 1 的 head 和 manifest/summary 一致。run completed/success；generic build 35.8 秒，simulator SDK build 30.684 秒，bootstatus 97.018 秒，prewarm launch 69.710 秒；模拟器 step 10 分 26 秒，不支持“Swift 编译卡死”的判断。
- 官方 artifact ID `11788428415`，名称 `desert-frontline-ci-v5.53-main-073e36b9651c-run38344527525-attempt1`，ZIP 30,176,286 字节，SHA-256 `bfc62128b82e9533b0b22adb1b5ea7a68339181889fd3838b850e2e8adaabe23` 与 API digest 一致；缓存 `/private/tmp/desert-frontline-c-review-38344527525/` 保留。JUnit 6/0fail/1skip、watchdog 5 案例、scheduler 16 测试及 24 图 CRC/scanline/SHA/双 PID 证据通过。
- C 目视全部 24 官方原图发现整体倒置 180 度；固定 `sips --rotate 90` 的 portrait 规范化方向错误，宽高门槛未识别。另有 fog 黑三角盖住 TACT/BUILD、THEATER、小地图和部分选择卡：fog 累计约 1300--1411.8，高于 HUD 1000。两项是实际可读性阻塞，Agent X 退回追加修复，不计成功轮次，不继续 HUD 扩展。

遗留：云端固定 capture 和 CI 失败处理不等于动态玩法、多尺寸、真实触控或真机性能认证；全面 UI / 模型 / 陆海空体验重构仍是后续轮次，未宣称完全复刻或总目标完成。

### v5.54 / 云端截图朝向与 HUD 遮挡修复（待云端验收）

日期：2026-10-22。

- 只修复 C 退回的两项阻塞：`GameScene.didMove(to:)` 将 HUD 根 z 提至 10000，保留内部布局/触控与 world/fog 认知和 alpha；`Runner.normalize_screenshot(...)` 对已获证据的 hosted portrait canvas 有界旋转 270 度，native landscape 不改文件、square 明确失败。
- summary schemaVersion 2 每项增加旋转前 `rawImage` bytes/尺寸/SHA、`rotationDegrees`、`normalizationPolicy`，最终 `image` 沿用原字段；runner 与 metadata 共同验证完整性。raw PNG 原地规范化，不默认再上传 24 份重复图，原始 hash 仅为旋转前现场记录。
- `ci/check_probe_runner.py` 增加仅云端真实 sips 不对称 RGB 像素位置回归、native landscape 不执行旋转且 SHA/像素不变、square 拒绝与 raw/角度/policy/尺寸等负路径；结构化结果分开列出 scheduler/evidence 和 normalization suites。原 24 正式探针、设备选择、预算/预热等待、watchdog 和 XCTest skipped 事实不变。
- 关键文件为 `DesertFrontline/GameScene.swift`、`ci/simulator_probe.py`、`ci/check_probe_runner.py`、`ci/package_results.py`、v5.54 提示词与 README/test/flow/flowchart；本机只做 AST/YAML/diff 静态检查，不运行任何 build、Simulator、simctl、sips 或回归。结果须由本轮 main push 后的新 run 官方 ZIP、云端回归及 C 全部 24 图目视确认，目前不宣称通过。

遗留：270 度策略不是任意 runtime 自动方向识别，C 正向/遮挡目视门槛仍必须保留；资源/任务/消息挤压、异形屏安全区和五页导航/动作真正拆分留给后续有限 HUD 重排，未在本轮解决。

### 初始可玩原型

日期：2026-06-28 前

核心变更：

- 建立 iOS SwiftUI + SpriteKit RTS 原型。
- 实现等距沙漠地图、经济、建造、生产、陆海空单位、航母生产、海战、支援技能、战争迷雾、HUD、小地图、AI、任务阶段和 HQ 胜负。

关键文件：

- `README.md`
- `DesertFrontline/GameScene.swift`
- `DesertFrontline/GameView.swift`
- `DesertFrontline/DesertFrontlineApp.swift`
- `DesertFrontline.xcodeproj/project.pbxproj`

验证结果：

- README 记录：generic iOS device build succeeds。
- 当前环境历史上 CoreSimulatorService 不可用，模拟器启动未确认。

遗留事项：

- Git 历史很少，不能依赖提交推断功能演进；必须读取当前代码。

### v0.1 / 建立多 Agent 迭代文档体系

日期：2026-06-28

核心变更：

- 建立“人工目标 -> Agent A 设计提示词 -> Agent B 实现测试 -> Agent C 验收并更新核心逻辑文档 -> 人工复核 -> 下一轮”的长期迭代工作流。
- 将入口规则、历史记录、测试规范、核心流程和提示词目录拆分到标准位置。

关键文件：

- `AGENTS.md`
- `update_log.md`
- `md/prompt/README.md`
- `md/test/test.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`

验证结果：

- 仅文档变更，未运行 Xcode 构建。
- 需运行 `git diff --check` 作为静态检查。

遗留事项：

- 下一轮功能开发建议从老兵/经验系统开始，先由 Agent A 生成版本化实现提示词。

### v0.2 / 明确 Agent C 通过后版本提交规则

日期：2026-06-29

核心变更：

- Agent C 验收不通过时必须列出阻塞问题并退回 Agent B，不创建 git commit。
- Agent C 验收通过后必须更新核心文档和日志，并按版本号自动创建 git commit。
- commit subject 统一为 `版本号: 简要说明`，commit body 简要概括本版本工作内容、影响范围和验证结果。

关键文件：

- `AGENTS.md`
- `md/flow/flowchart.md`
- `README.md`
- `update_log.md`

验证结果：

- 仅文档变更，需运行 `git diff --check`。

遗留事项：

- 本规则从后续 Agent C 验收任务开始执行；普通文档编辑任务不自动提交，除非本轮角色就是 Agent C 且验收通过。

### v0.3 / 协作流程升级为 main 直推与云端结果包验收

日期：2026-07-03

核心变更：

- 将默认协作验证从本机完整构建改为本地轻量检查 + `main` 直推 + GitHub Actions 云端重验证。
- 明确 `agenta` / `a:`、`agentb` / `b:`、`agentc` / `c:` 召唤规则和 Agent A/B/C 最终回复身份标识。
- 明确 Agent B 基于最新 `origin/main` 在 `main` 上实现、commit、push；Agent C 下载未加密结果包，核对 manifest、JUnit、日志和失败摘要。
- 新增 `ci-results` workflow 设计，上传 Agent C 可追溯复核的 CI 结果包。
- 明确本轮制度不引入 `smalldata_test`、`develop`、`codeb/...`、候选分支或 PR 合并流，也不复制 AITRANS 的项目特例。

关键文件：

- `AGENTS.md`
- `README.md`
- `md/prompt/README.md`
- `md/test/test.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `.github/workflows/ci-results.yml`
- `update_log.md`

验证结果：

- 本轮是流程和 CI 改造，不涉及业务逻辑。
- 需运行 `git diff --check`、`plutil -lint DesertFrontline.xcodeproj/project.pbxproj` 和 workflow YAML 解析。
- 本地仓库当前没有 `origin` 远端，无法在本机完成真实 `git push origin main`、GitHub Actions run 和 artifact 下载复核；该限制必须在最终交付中说明，不得伪装为云端已通过。

遗留事项：

- 配置 `origin` 后，需要执行首次真实 `main` push，等待 `ci-results` workflow，下载 `/private/tmp/desert-frontline-c-review-<run_id>/` 下的结果包并核对 manifest。

### v0.5 / 引入 Agent X 循环迭代文档基线

日期：2026-07-04

核心变更：

- 新增 Agent X 召唤、职责、循环判断和停止条件。
- 将现有 Agent A/B/C 云端验证流程扩展为可被 Agent X 多轮调度。
- 更新 flow、flowchart、test、prompt README 和 README 中的协作说明。
- 明确本轮只做文档准备，不启动真实自动循环。

关键文件：

- `AGENTS.md`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/test/test.md`
- `md/prompt/README.md`
- `md/prompt/v0（协作自动化）/v0.5（引入AgentX循环迭代）.md`
- `update_log.md`

验证结果：

- `git diff --check` 通过。

遗留事项：

- 后续人工可用 `agentx:` 提供总目标 X，启动 Agent X 主控循环。
- Agent X 真正执行循环时，仍必须经过 Agent A 提示词、Agent B 实现 push、Agent C 云端 artifact 验收。

### v1.0 / 实现老兵经验系统

日期：2026-07-04

核心变更：

- 新增 `VeterancyRank`，按 XP 计算 Recruit / Hardened / Veteran / Elite 四档等级，不保存第二份可变等级状态。
- 直接开火击杀会为可移动作战单位增加 `killCount` 和 `veterancyXP`，支援技能击杀不计入任何单位 XP。
- 老兵等级影响有效伤害、攻击冷却和玩家视野，玩家与 AI 共享同一套 `fire`、有效数值和授 XP 逻辑。
- 非 Recruit 单位显示 SpriteKit 头顶徽章，徽章作为实体节点子节点随战争迷雾隐藏。
- 选择面板显示单体等级、XP、击杀、有效攻击/视野和多选等级分布。
- `README.md`、`md/flow/flow.md` 和 `md/flow/flowchart.md` 已同步当前真实行为。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v1（核心玩法）/v1.0（实现老兵经验系统）.md`

验证结果：

- Agent B 本地轻量检查：`git diff --check` 通过；`git diff --cached --check` 通过。
- Agent B 提交并推送：`551f9eb182e7b8ea8b65f2f5abfef451141f15f3`，commit subject 为 `v1.0: 实现老兵经验系统`。
- Agent C 复核：`git fetch origin` 成功；本地 `main`、`origin/main` 和 Actions run head SHA 均为 `551f9eb182e7b8ea8b65f2f5abfef451141f15f3`；`git diff --check` 通过。
- GitHub Actions：run `28671220109`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`。
- artifact：`desert-frontline-ci-v1.0-main-551f9eb182e7-run28671220109-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28671220109/` 并核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md` 和 `DesertFrontline.xcresult`。
- manifest 记录 `buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build 或模拟器/真机交互检查；最低验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，老兵击杀、徽章、HUD 和 `SKRM` 重置仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续微调老兵等级阈值、加成强度和 AI 对高等级单位的战术使用。

### v1.1 / 引入雷达前哨

日期：2026-07-04

核心变更：

- 新增 `EntityKind.radarOutpost` / Radar Outpost / `RAD`，作为可建造、可攻击、不可生产单位的普通陆地结构。
- `BASE` 建造轮换加入 Radar Outpost；玩家与 AI 共享现有施工、资金扣除、血条、死亡清理和缺失建筑补建链路。
- 未完工结构不会贡献视野、支援资产或基地覆盖；Radar Outpost 完工后提供 9 格静态视野，并可作为 `SCAN` 资产。
- `SCAN` 资产检查和 HUD 文案同步为 operational HQ 或 Radar Outpost；没有引入费用、冷却、半径折扣或科技树。
- Radar Outpost 已纳入选择信息、战略价值、AI 目标评分、README 和核心流程文档。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v1（核心玩法）/v1.1（引入雷达前哨）.md`
- `update_log.md`

验证结果：

- Agent B 本地轻量检查：`git diff --check` 通过；`git diff --cached --check` 通过。
- Agent B 提交并推送：`6d00cb614addba4b76ab296eef3014efec0fd1d3`，commit subject 为 `v1.1: 引入雷达前哨`。
- Agent C 复核：`git fetch origin` 成功；本地 `main`、`origin/main` 和 Actions run head SHA 均为 `6d00cb614addba4b76ab296eef3014efec0fd1d3`；`git diff --check` 通过。
- GitHub Actions：run `28682629001`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`。
- artifact：`desert-frontline-ci-v1.1-main-6d00cb614add-run28682629001-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28682629001/` 并核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build 或模拟器/真机交互检查；最低验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，Radar Outpost 的放置、未完工/完工视野、`SCAN` 资产失效、AI 补建、摧毁清理和 `SKRM` 重置仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展建筑科技层，例如科技中心、防御塔、SAM、岸防炮或 Radar Outpost 平衡，但这些不属于 v1.1。

### v1.2 / 引入防御炮塔

日期：2026-07-04

核心变更：

- 新增 `EntityKind.guardTower` / Guard Tower / `GT`，作为可由 `BASE` 轮换建造的普通陆地防御结构。
- Guard Tower 复用现有施工、资金扣除、血条、选择、死亡清理、迷雾隐藏和 AI 缺失建筑补建链路，不生产单位、不赚钱、不设置 rally point，也不作为支援技能资产。
- 未完工攻击型结构在 `updateCombat(dt:)` 中会清理攻击目标和计时器并跳过战斗，统一保证施工中结构不能搜索目标、保留目标或开火。
- Guard Tower 完工后共享 `canAttack(_:)`、目标搜索、`isKnownToFaction(...)` 和 `fire(attacker:target:)` 链路，自动攻击可见 land / air / structure 目标，不攻击 naval / submarine，不提供声呐。
- Guard Tower 已纳入选择信息、战略价值、AI 目标评分、README 和核心流程文档；HQ 胜负、任务阶段、经济、支援资产、单位生产列表和潜艇侦测链路保持不变。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v1（核心玩法）/v1.2（引入防御炮塔）.md`
- `update_log.md`

验证结果：

- Agent B 本地轻量检查：`git diff --check` 通过；`git diff --cached --check` 通过。
- Agent B 提交并推送：`a214f35b62ff87ab9c71b2c4d04e0781711144da`，commit subject 为 `v1.2: 引入防御炮塔`。
- Agent C 复核：`git fetch origin` 成功；本地 `main`、`origin/main` 和 Actions run head SHA 均为 `a214f35b62ff87ab9c71b2c4d04e0781711144da`；`git diff --check 8f05554..a214f35b62ff87ab9c71b2c4d04e0781711144da` 通过。
- GitHub Actions：run `28702698407`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`。
- artifact：`desert-frontline-ci-v1.2-main-a214f35b62ff-run28702698407-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28702698407/` 并核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build 或模拟器/真机交互检查；最低验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，Guard Tower 的 `BASE` 放置、未完工禁火/无视野、完工自动攻击、naval/submarine 排除、AI 补建、摧毁清理和 `SKRM` 重置仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展建筑科技层，例如科技中心、SAM、岸防炮、升级系统或 Guard Tower 平衡，但这些不属于 v1.2。

### v1.3 / 支持双击同类选择

日期：2026-07-04

核心变更：

- 玩家双击己方机动单位时，会选择当前摄像机视野内同 `kind` 的己方存活非结构单位。
- 同类选择使用当前相机位置、缩放和场景尺寸计算世界可见矩形，不退化为全地图选择。
- 双击建筑、敌方、中立实体或地面不会触发同类选择；pending 支援、建筑、集结点和 `AMOV` 模式仍优先于普通世界点击。
- 单击选择、框选、HUD、小地图、双指平移缩放、攻击命令、地面移动、集结点和 `SKRM` 重开链路保持原有状态流。
- README、flow 和 flowchart 已同步当前真实输入行为；Agent B 未预写本正式记录。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v1（核心玩法）/v1.3（双击同类选择）.md`
- `update_log.md`

验证结果：

- Agent B 本地轻量检查：`git diff --check` 通过；`git diff --cached --check` 通过。
- Agent B 提交并推送：`bc89f7e8cb2240f8ef53dc09c5a52305d2ee807b`，commit subject 为 `v1.3: 支持双击同类选择`。
- Agent C 复核：`git fetch origin` 成功；本地 `main`、`origin/main` 和 Actions run head SHA 均为 `bc89f7e8cb2240f8ef53dc09c5a52305d2ee807b`；`git diff --check` 通过。
- GitHub Actions：run `28703292884`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`。
- artifact：`desert-frontline-ci-v1.3-main-bc89f7e8cb22-run28703292884-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28703292884/` 并核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build 或模拟器/真机交互检查；最低验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，双击 Tank / Humvee / Artillery / Mechanic / Helicopter / Fighter / Battleship / Submarine / Carrier 的屏幕内同类选择、屏幕外排除、建筑双击退化为单选、pending 模式和 `SKRM` 重置仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展控制编队、命令按钮高亮或非法命令反馈，但这些不属于 v1.3。

### v1.4 / 高亮命令按钮状态

日期：2026-07-04

核心变更：

- `BASE`、`RLY`、`AMOV`、`SCAN`、`REPR`、`AIRS` 和 `BARR` 在等待地图目标时显示明显 stroke/glow 高亮。
- 按钮高亮直接由 `pendingConstructionKind`、`isSettingRallyPoint`、`isSettingAttackMove` 和 `pendingSupportPower` 推导，不保存第二份 active 状态。
- `layoutHUD()` 重建 HUD 后会重新缓存当前按钮 shape 并刷新样式；`updateHUD()` 刷新 subtitle/cooldown 文案后也会刷新样式。
- 按钮命中区域、subtitle、支援冷却文案、pending 清理、触摸优先级、双击同类选择、移动/攻击/集结点/支援目标和游戏规则保持原有状态流。
- README、flow 和 flowchart 已同步当前真实 HUD 行为；Agent B 未预写本正式记录。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v1（核心玩法）/v1.4（命令按钮状态高亮）.md`
- `update_log.md`

验证结果：

- Agent B 本地轻量检查：`git diff --check` 通过；`git diff --cached --check` 通过。
- Agent B 提交并推送：`c780ca0bbdcc25070f9557174586fc7d9a8775c1`，commit subject 为 `v1.4: 高亮命令按钮状态`。
- Agent C 复核：`git fetch origin` 成功；本地 `main`、`origin/main` 和 Actions run head SHA 均为 `c780ca0bbdcc25070f9557174586fc7d9a8775c1`；`git diff --check` 与 `git diff --check c780ca0bbdcc25070f9557174586fc7d9a8775c1^ c780ca0bbdcc25070f9557174586fc7d9a8775c1` 通过。
- GitHub Actions：run `28704548004`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`。
- artifact：`desert-frontline-ci-v1.4-main-c780ca0bbdcc-run28704548004-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28704548004/` 并核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build 或模拟器/真机交互检查；最低验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，`BASE` / `RLY` / `AMOV` / 支援按钮高亮进入和清理、无效支援目标保留 pending、HUD 尺寸变化、`SKRM` 重置和 v1.3 双击同类选择仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展控制编队、非法命令反馈或按钮禁用态，但这些不属于 v1.4。

### v1.5 / 增加非法命令反馈

日期：2026-07-04

核心变更：

- 新增 `showDeniedMarker(at:reason:)`，在 `effectsLayer` 生成短生命周期红橙拒绝标记和短码 label，自动淡出移除，不保存持久状态。
- 建筑放置失败、玩家支援目标失败、失效 `RLY`、失效 `AMOV`、可见敌人但选中单位全不能攻击、选中非移动且非 rally 来源实体后点击空地时，会在世界点击位置补充 denied marker。
- 非法命令反馈只补充 `showMessage(...)`，不改变建筑合法性、支援费用/冷却/资产、pending 清理语义、迷雾边界、移动/攻击规则、AI 内部失败路径或 `SKRM` 重置链路。
- 普通攻击分支不再在没有任何选中单位能攻击目标时误报 `Attack order`，改为显示 `NO ATK` 和简短 HUD 文案，并保持选择与单位命令不变。
- README、flow 和 flowchart 已同步当前真实输入反馈行为；Agent B 未预写本正式记录。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v1（核心玩法）/v1.5（非法命令反馈）.md`
- `update_log.md`

验证结果：

- Agent B 本地轻量检查：`git diff --check` 通过；`git diff --cached --check` 通过。
- Agent B 提交并推送：`4214af67969823990a4f540a389addfc2f786599`，commit subject 为 `v1.5: 增加非法命令反馈`。
- Agent C 复核：`git fetch origin` 成功；本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `4214af67969823990a4f540a389addfc2f786599`；`gh` 当前认证账号为 `Altman-sam114`；`git diff --check 4214af67969823990a4f540a389addfc2f786599^ 4214af67969823990a4f540a389addfc2f786599` 通过。
- GitHub Actions：run `28705182303`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`。
- artifact：`desert-frontline-ci-v1.5-main-4214af679698-run28705182303-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28705182303/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=4214af67969823990a4f540a389addfc2f786599`、`runId=28705182303`、`runAttempt=1`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build 或模拟器/真机交互检查；最低验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，建筑失败、支援失败、失效 `RLY` / `AMOV`、不可攻击敌人、非移动实体点地面、无选中空地点击不刷 marker、v1.4 按钮高亮保留和 `SKRM` 清理仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展控制编队、按钮禁用态或音效反馈，但这些不属于 v1.5。

### v1.6 / 控制组快速编队

日期：2026-07-04

核心变更：

- 底部 HUD 新增 `G1` / `G2` 控制组按钮，放在 `ARMY` 后作为触控编队入口。
- HUD 单击 `G1` / `G2` 会延迟召回对应控制组，以避免双击保存时第一下误触发召回；召回会过滤仍存活、玩家阵营、非结构的机动单位并回写 live ID 集。
- HUD 双击 `G1` / `G2` 会保存当前玩家机动单位选择的 ID 集；空选择或结构-only 选择不会覆盖旧组，也不改变当前选择。
- 控制组操作会清理 pending 建筑、支援技能、集结点、attack-move 和 construction preview；召回空组不会清空当前选择。
- 死亡清理会从控制组移除已清理 ID；`SKRM` 重开会取消待召回动作、重置召回 token 并清空两个控制组。
- README、flow 和 flowchart 已同步控制组保存/召回、subtitle 和 `SKRM` 重置行为。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v1（核心玩法）/v1.6（控制组快速编队）.md`
- `update_log.md`

验证结果：

- Agent B 本地轻量检查：`git diff --check` 通过；`git diff --cached --check` 通过。
- Agent B 实现提交并推送：`6fde9ab91b4e0dba9475f59213cb0a30acad5e4b`，commit subject 为 `v1.6: 增加控制组快速编队`；对应 GitHub Actions run `28705810539` 成功，但不是最终验收 run。
- Agent B 修复提交并推送：`b2c3ee081559d6b01ec36b23cc447966365cb27b`，commit subject 为 `v1.6: 修复控制组双击保存`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和最终 Actions run head SHA 均为 `b2c3ee081559d6b01ec36b23cc447966365cb27b`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions 最终 run：`28706014088`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v1.6-main-b2c3ee081559-run28706014088-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28706014088/`，缓存目录大小 `100K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=b2c3ee081559d6b01ec36b23cc447966365cb27b`、`runId=28706014088`、`runAttempt=1`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build 或模拟器/真机交互检查；最低验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，`G1` / `G2` 双击保存、单击召回、空选择不覆盖、空组召回不清选择、pending 清理、死亡 ID 过滤、HUD subtitle 更新和 `SKRM` 清空控制组仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展编队管理深化、按钮禁用态、命令队列反馈或移动端手感优化，但这些不属于 v1.6。

### v1.7 / AI 跳过不可生产兵种

日期：2026-07-04

核心变更：

- AI 常规生产槽不再只尝试 `aiBuildCursor` 当前指向的兵种，而是从 cursor 开始最多扫描一次完整 `aiBuildPattern()`。
- 新增 `canQueueBuild(kind:faction:)` 和 `nextAvailableAIBuildKind(in:startingAt:)`，可生产判定复用 `productionSource(for:faction:)` 并检查资金，保持 War Factory、Airfield、Shipyard 和 Carrier 的现有 operational 来源规则。
- 当前缺 Airfield / Shipyard / Carrier 或资金不足时，AI 会跳过对应兵种并选择后续当前可生产单位；成功排队后 cursor 推进到命中项之后。
- 若整轮 pattern 都不可生产，AI 本槽不排队、不扣钱、不显示玩家 HUD message 或 denied marker，并将 cursor 有界推进 1，避免长期从同一不可生产起点开始扫描。
- 玩家生产、生产队列执行、AI 补建建筑、攻击波次、支援技能、经济、迷雾、战斗、老兵、胜负、控制组和 `SKRM` 重置链路保持不变。
- README、flow 和 flowchart 已同步当前 AI 生产选择行为；Agent B 未预写本正式记录。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v1（核心玩法）/v1.7（AI跳过不可生产兵种）.md`
- `update_log.md`

验证结果：

- Agent B 实现提交并推送：`82a30a580b05387d3606c78f7a6db1d2764676eb`，commit subject 为 `v1.7: 优化AI生产选择`。
- Agent B 本地轻量检查：交接未提供原始命令输出；本轮按提示词要求应为 `git diff --check` 和 `git diff --cached --check`，最终以云端 static checks 与 Agent C 本地复核为准。
- Agent C 复核：`git fetch origin` 成功；普通沙箱执行 `git pull --ff-only origin main` 因 `.git/FETCH_HEAD` 权限失败，提升权限重试成功且显示 `Already up to date`；本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `82a30a580b05387d3606c78f7a6db1d2764676eb`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28709813494`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v1.7-main-82a30a580b05-run28709813494-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28709813494/`，缓存目录大小 `100K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=82a30a580b05387d3606c78f7a6db1d2764676eb`、`runId=28709813494`、`runAttempt=1`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build 或模拟器/真机交互检查；最低验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，AI 在缺 Airfield / Shipyard / Carrier、资金不足、来源完工后重新纳入空海军、全部不可生产时无玩家反馈、cursor 失败推进 1 和 `SKRM` 重置 cursor 仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展 AI 战术分工、编队管理深化、按钮禁用态、命令队列反馈或移动端手感优化，但这些不属于 v1.7。

### v1.8 / 支援命中潜艇短暂暴露

日期：2026-07-04

核心变更：

- `AIRS` / `BARR` 伤害型支援在 `applySupportDamage(...)` 中真实命中潜艇并扣血后，会把该潜艇 `revealedUntil` 延长到当前时间后 2.4 秒。
- 新增 `revealSubmarineHitBySupport(...)` 小 helper，使用 `max(...)` 延长暴露，避免缩短 `SCAN` 的 8 秒侦察暴露。
- 未命中的支援打击不暴露潜艇；`SCAN` 仍走 `revealSupportTargets(... duration: 8.0 ...)`，`REPR` 仍只走维修路径。
- 本轮没有新增 `showSonarPing(...)` 调用，不把支援命中表现成声呐扫描，也不新增可能泄露未知潜艇位置的 HUD 文案。
- 支援伤害路径仍不调用 `awardVeterancyKill(...)`，支援技能击杀不计入任何单位 XP。
- README、flow 和 flowchart 已同步当前真实海战 / 迷雾行为；Agent B 未预写本正式记录。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v1（核心玩法）/v1.8（支援命中潜艇短暂暴露）.md`
- `update_log.md`

验证结果：

- Agent B 本地轻量检查：`git diff --check` 通过；`git diff --cached --check` 通过。
- Agent B 实现提交并推送：`5a4c48c5776025ad1e2852c6efdb53fc23909c1c`，commit subject 为 `v1.8: 支援命中潜艇短暂暴露`。
- Agent C 复核：`git fetch origin` 成功；本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `5a4c48c5776025ad1e2852c6efdb53fc23909c1c`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28710696003`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v1.8-main-5a4c48c57760-run28710696003-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28710696003/`，缓存目录大小 `100K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=5a4c48c5776025ad1e2852c6efdb53fc23909c1c`、`runId=28710696003`、`runAttempt=1`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build 或模拟器/真机交互检查；最低验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，`AIRS` / `BARR` 命中未死亡潜艇短暂可见、未命中不暴露、过期后无声呐重新隐藏、`SCAN` 仍保持 8 秒暴露、`REPR` 不暴露潜艇和支援击杀不授 XP 仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展 AI 占点队保护、旗点建造覆盖、岸防炮或反潜 HUD 信息，但这些不属于 v1.8。

### v1.9 / AI 占点队保留任务

日期：2026-07-04

核心变更：

- AI 占点候选新增 `isAvailableEnemyCaptureUnit(...)` 小 helper，只选择当前空闲、存活、已完工、无攻击目标、无 attack-move 意图、无普通目的地的 Red 陆地单位。
- `updateAI(dt:)` 在同一指挥周期内记录已分配的占点 runner，避免同一个 Humvee / Mechanic 先被派去油井又立刻被改派去旗点。
- `commandEnemyAttackers(...)` 的主攻波次筛选新增 `destination == nil` 条件，正在执行普通移动 / 占点移动的作战单位不会被立即改派成 attack-move 波次。
- AI 生产、支援技能、波次目标、波次规模、玩家命令链路、占领规则、经济、迷雾、胜负和 `SKRM` 重置链路保持不变。
- README、flow 和 flowchart 已同步当前真实 AI 行为；Agent B 未预写本正式记录。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v1（核心玩法）/v1.9（AI占点队保留任务）.md`
- `update_log.md`

验证结果：

- Agent B 本地轻量检查：`git diff --check` 通过；`git diff --cached --check` 通过。
- Agent B 实现提交并推送：`646cf8fc7dfa92caf285746f4f2da39461d6da97`，commit subject 为 `v1.9: 保留AI占点队任务`。
- Agent C 复核：`git fetch origin` 成功；本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `646cf8fc7dfa92caf285746f4f2da39461d6da97`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28711230416`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v1.9-main-646cf8fc7dfa-run28711230416-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28711230416/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=646cf8fc7dfa92caf285746f4f2da39461d6da97`、`runId=28711230416`、`runAttempt=1`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build 或模拟器/真机交互检查；最低验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，AI 油井 / 旗点 runner 同轮不复用、移动中的占点 runner 不被主攻波次抢走、真正 idle 作战单位仍能发起 attack-move、以及 v1.7 生产扫描行为仍建议在可用模拟器或真机上做人工 Stage Regression。
- 本轮只保护仍有普通 `destination` 的移动中占点 runner；单位到达占领半径且 `destination` 清空后，若占领尚未完成，后续周期仍可能被重新调度。若要长期占点 reservation，需要另开小版本设计。
- 后续可继续扩展旗点建造覆盖、岸防炮、长期 AI 角色 reservation 或反潜 HUD 信息，但这些不属于 v1.9。

### v2.0 / 旗点提供建造覆盖

日期：2026-07-05

核心变更：

- 新增结构建造覆盖、旗点建造覆盖和旗点中心 no-build 半径常量；己方已完工结构继续提供 390 像素覆盖，己方已占领旗点提供 180 像素有限覆盖。
- `constructionIssue(...)` 改为共享 `hasNearbyBuildCoverage(...)`，玩家和 AI 都使用己方已完工结构或己方已占旗点作为建造覆盖来源。
- 玩家建造仍必须有目标视野；Shipyard 海岸、Oil Derrick 油田、普通陆地结构、碰撞检查和资金扣除规则保持不变。
- `isOccupiedForConstruction(...)` 增加旗点中心 56 像素保护，避免普通建筑压住旗点视觉和交互中心，同时保留 Oil Derrick 复用 / 改建旧油井的既有例外。
- `setControlPointFaction(...)` 在玩家相关旗点归属变化时强制刷新 fog，让刚占旗后的视野和建造覆盖立即进入合法性判断。
- AI 普通建筑选点把 Red 已占旗点加入 build anchor，但最终仍走 `constructionIssue(...)`，不能绕过海岸、油田、陆地、碰撞或覆盖规则。
- README、flow、flowchart 和 v2.0 Agent A 提示词已同步当前真实行为；本轮没有新增建筑、科技树、支援资产、旗点武器或声呐能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v2（地图控制）/v2.0（旗点建造覆盖）.md`
- `update_log.md`

验证结果：

- Agent B 本地轻量检查：`git diff --check` 通过；`git diff --cached --check` 通过。
- Agent B 实现提交并推送：`c943446a173704b973ae4fb89cef01b7531bebca`，commit subject 为 `v2.0: 旗点提供建造覆盖`。
- Agent X 并行只读子 agent 复核：代码审查和文档审查均返回 `No issues`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `c943446a173704b973ae4fb89cef01b7531bebca`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28712236687`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v2.0-main-c943446a1737-run28712236687-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28712236687/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=c943446a173704b973ae4fb89cef01b7531bebca`、`runId=28712236687`、`runAttempt=1`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build 或模拟器/真机交互检查；最低验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，玩家占旗后立即放置 Radar Outpost / Guard Tower、敌方或中立旗点不提供玩家覆盖、AI 围绕已占旗点前线补建、旗点中心 no-build、Oil Derrick 复用、Shipyard 海岸限制和 `SKRM` 重置后旗点覆盖清空仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展岸防炮、SAM、长期 AI 角色 reservation、旗点争夺奖励或反潜 HUD 信息，但这些不属于 v2.0。

### v2.1 / 引入岸防炮

日期：2026-07-05

核心变更：

- 新增 `EntityKind.coastalBattery` / Coastal Battery / `CB`，作为可由 `BASE` 轮换建造的海岸防御结构。
- Coastal Battery 使用现有施工、资金扣除、血条、选择、死亡清理、迷雾隐藏和 `SKRM` 重置链路；未完工前不能开火、提供视野、提供 build coverage、生产、赚钱或成为支援资产。
- `constructionIssue(...)` 让 Coastal Battery 和 Shipyard 一样要求 coast tile，同时继续共享玩家视野、己方结构 / 旗点 build coverage、碰撞和旗点中心 no-build 规则。
- 完工 Coastal Battery 共享 `canAttack(...)`、目标搜索、`isKnownToFaction(...)` 和 `fire(attacker:target:)` 链路，只攻击可见水面海军目标，不攻击潜艇、陆地、空中或建筑目标，不提供 sonar，也不改变潜艇暴露逻辑。
- AI 缺失建筑补建列表纳入 Coastal Battery；目标价值、主攻目标优先级和 Red 防御结构评分已同步。
- README、flow、flowchart 和 v2.1 Agent A 提示词已同步当前真实行为；本轮没有新增 SAM、科技树、支援资产、声呐或外部素材。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v2（地图控制）/v2.1（引入岸防炮）.md`
- `update_log.md`

验证结果：

- Agent B 本地轻量检查：`git diff --check` 通过；`git diff --cached --check` 通过。
- Agent B 实现提交并推送：`b666f6ebaf523e421ebff89e1b675984da39b80b`，commit subject 为 `v2.1: 引入岸防炮`。
- Agent X 并行只读子 agent 复核：代码审查返回 `No issues`；文档审查指出 `md/flow/flow.md` 未来扩展点仍把岸防炮列为未来项，已修正为岸防炮平衡 / 升级。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `b666f6ebaf523e421ebff89e1b675984da39b80b`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28713037948`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v2.1-main-b666f6ebaf52-run28713037948-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28713037948/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=b666f6ebaf523e421ebff89e1b675984da39b80b`、`runId=28713037948`、`runAttempt=1`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build 或模拟器/真机交互检查；最低验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，`BASE` 轮换到 Coastal Battery、coast-only 放置、旗点 build coverage 下的海岸放置、完工后只攻击 Battleship / Carrier 等水面海军、不攻击 Submarine / 陆空 / 建筑、AI 补建岸防炮、目标排序和 `SKRM` 重置仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展 SAM、岸防炮平衡 / 升级、长期 AI 角色 reservation、旗点争夺奖励或反潜 HUD 信息，但这些不属于 v2.1。

### v2.2 / 引入防空阵地

日期：2026-07-05

核心变更：

- 新增 `EntityKind.samSite` / SAM Site / `SAM`，作为可由 `BASE` 轮换建造的普通陆地防空结构。
- SAM Site 使用现有施工、资金扣除、血条、选择、死亡清理、迷雾隐藏和 `SKRM` 重置链路；未完工前不能开火、提供视野、提供 build coverage、生产、赚钱或成为支援资产。
- `constructionIssue(...)` 没有为 SAM Site 增加特殊地形分支；它继续共享玩家视野、己方结构 / 旗点 build coverage、clear land、碰撞和旗点中心 no-build 规则。
- 完工 SAM Site 共享 `canAttack(...)`、目标搜索、`isKnownToFaction(...)` 和 `fire(attacker:target:)` 链路，只攻击可见空中目标，不攻击潜艇、陆地、海军或建筑目标，不提供 sonar，也不改变潜艇暴露逻辑。
- AI 缺失建筑补建列表纳入 SAM Site；目标价值、主攻目标优先级和 Red 防御结构评分已同步。
- README、flow、flowchart 和 v2.2 Agent A 提示词已同步当前真实行为；本轮没有新增科技树、升级、支援资产、声呐或外部素材。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v2（地图控制）/v2.2（引入防空阵地）.md`
- `update_log.md`

验证结果：

- Agent B 本地轻量检查：`git diff --check` 通过；`git diff --cached --check` 通过。
- Agent B 实现提交并推送：`095a0c73314089de86a124d4db14b99ac350c2d6`，commit subject 为 `v2.2: 引入防空阵地`。
- Agent X 并行只读子 agent 复核：代码审查和文档审查均返回 `No issues`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `095a0c73314089de86a124d4db14b99ac350c2d6`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28714849676`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v2.2-main-095a0c733140-run28714849676-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28714849676/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=095a0c73314089de86a124d4db14b99ac350c2d6`、`runId=28714849676`、`runAttempt=1`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build 或模拟器/真机交互检查；最低验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，`BASE` 轮换到 SAM Site、普通陆地放置、旗点 build coverage 下的前线防空放置、完工后只攻击 Helicopter / Fighter、不攻击 Submarine / 陆地 / 海军 / 建筑、AI 补建防空阵地、目标排序和 `SKRM` 重置仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展 SAM / 岸防炮平衡与升级、长期 AI 角色 reservation、旗点争夺奖励或反潜 HUD 信息，但这些不属于 v2.2。

### v2.3 / 引入机动防空车

日期：2026-07-05

核心变更：

- 新增 `EntityKind.aaTruck` / AA Truck / `AA`，作为 War Factory 生产的移动陆地防空单位。
- AA Truck 使用现有 War Factory 生产、资金扣除、队列、集结点、ready pulse、选择、控制组、移动、hold、attack-move、迷雾显示、血条、死亡清理、老兵 XP 和 `SKRM` 重置链路。
- HUD 新增 `AA` 生产按钮，成本、来源检查、队列深度和 selected factory routing 继续复用 `queueBuild(...)` / `productionSource(...)`。
- AA Truck 共享 `canAttack(...)`、目标搜索、`isKnownToFaction(...)` 和 `fire(attacker:target:)` 链路，只攻击可见空中目标，不攻击潜艇、陆地、海军或建筑目标，不提供 sonar，也不改变潜艇暴露逻辑。
- AI 常规 build pattern 纳入 AA Truck，仍通过 `queueBuild(...)` / `productionSource(...)` 排队；缺 War Factory、未完工 War Factory 或资金不足时自然跳过。
- README、flow、flowchart 和 v2.3 Agent A 提示词已同步当前真实行为；本轮没有新增科技树、支援资产、声呐、弹药系统或外部素材。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v2（地图控制）/v2.3（引入机动防空车）.md`
- `update_log.md`

验证结果：

- Agent B 本地轻量检查：`git diff --check` 通过；`git diff --cached --check` 通过。
- Agent B 实现提交并推送：`b77e0f1166c42a5b3dee1612531df57a5e222645`，commit subject 为 `v2.3: 引入机动防空车`。
- Agent X 并行只读子 agent 复核：代码审查和文档审查均返回 `No issues`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `b77e0f1166c42a5b3dee1612531df57a5e222645`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28715392503`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v2.3-main-b77e0f1166c4-run28715392503-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28715392503/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=b77e0f1166c42a5b3dee1612531df57a5e222645`、`runId=28715392503`、`runAttempt=1`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build 或模拟器/真机交互检查；最低验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，War Factory 生产 AA Truck、HUD `AA` 按钮、selected factory routing、集结点出兵、AA Truck 只攻击 Helicopter / Fighter、不攻击 Submarine / 陆地 / 海军 / 建筑、AI 混合生产 AA Truck、目标排序和 `SKRM` 重置仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展 SAM / AA Truck 平衡与升级、长期 AI 角色 reservation、旗点争夺奖励或反潜 HUD 信息，但这些不属于 v2.3。

### v2.4 / 引入声呐浮标

日期：2026-07-05

核心变更：

- 新增 `EntityKind.sonarBuoy` / Sonar Buoy / `SON`，作为可由 `BASE` 轮换建造的海岸侦测结构。
- Sonar Buoy 使用现有施工、资金扣除、血条、选择、死亡清理、迷雾隐藏和 `SKRM` 重置链路；未完工前不能提供视野、build coverage、sonar、生产、赚钱或成为支援资产。
- `constructionIssue(...)` 让 Sonar Buoy 和 Shipyard / Coastal Battery 一样要求 coast tile，同时继续共享玩家视野、己方结构 / 旗点 build coverage、碰撞和旗点中心 no-build 规则。
- 完工 Sonar Buoy 提供普通静态视野和 300 像素 sonar 检测；结构类 sonar 必须 `isOperational` 才能生效，移动 sonar 单位保持既有行为。
- Sonar Buoy 不攻击任何目标，不写入潜艇 `revealedUntil`，不作为 `SCAN`、`REPR`、`AIRS` 或 `BARR` 资产；`SCAN` 仍只认 operational HQ 或 Radar Outpost。
- AI 缺失建筑补建列表纳入 Sonar Buoy；战略价值、Red 结构目标评分和主目标优先级已同步。
- README、flow、flowchart 和 v2.4 Agent A 提示词已同步当前真实行为；本轮没有新增反潜武器、科技树、升级、音效、图片素材或外部依赖。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v2（地图控制）/v2.4（引入声呐浮标）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试或本机构建作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`81928d3f9eedb92b21fcfb48007ada2eb0819cd6`，commit subject 为 `v2.4: 引入声呐浮标`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `81928d3f9eedb92b21fcfb48007ada2eb0819cd6`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28725950719`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v2.4-main-81928d3f9eed-run28725950719-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28725950719/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=81928d3f9eedb92b21fcfb48007ada2eb0819cd6`、`runId=28725950719`、`runAttempt=1`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器或真机交互检查；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，`BASE` 轮换到 Sonar Buoy、coast-only 放置、旗点 build coverage 下的海岸放置、完工后侦测潜艇、不攻击任何目标、不作为 `SCAN` 资产、AI 补建声呐浮标、目标排序和 `SKRM` 重置仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展 Sonar Buoy 平衡 / 升级、AI 空军威胁防空响应、长期 AI 角色 reservation、旗点争夺奖励或反潜 HUD 信息，但这些不属于 v2.4。

### v2.5 / AI 空军威胁防空响应

日期：2026-07-05

核心变更：

- AI 在保底 Mechanic 之后、常规 `aiBuildPattern()` 生产扫描之前，会根据 Red 当前认知评估玩家空军压力。
- Red 已知玩家空军只统计玩家存活 air 单位，并额外要求处于 Red 存活单位、Red 已完工建筑或 Red 已占旗点视野内；本轮不复用玩家 `visibleTiles`，也不全图作弊。
- AI 防空覆盖会统计 Red 存活 `.aaTruck` / `.fighter`，以及已完工 `.guardTower` / `.samSite`；同时统计已排队的 `.aaTruck` / `.fighter`，避免重复堆订单。
- 当已知玩家空军达到阈值且现有 / 已排队防空不足时，AI 每个指挥周期最多额外尝试排一个 `.aaTruck`，其次 `.fighter`。
- 动态防空仍走 `canQueueBuild(...)`、`queueBuild(...)` 和 `productionSource(...)`，缺资金、缺 operational War Factory / Airfield / Carrier 或队列来源时自然跳过；成功补防空后不阻断本周期常规生产扫描。
- 本轮没有改变玩家 HUD、单位 / 建筑数值、`canAttack(...)`、支援技能、潜艇隐身、声呐检测或 Sonar Buoy 行为。
- README、flow、flowchart 和 v2.5 Agent A 提示词已同步当前真实行为。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v2（地图控制）/v2.5（AI空军威胁防空响应）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查或本机构建作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`319032f94679523ebbdc310da38acc0831053f7c`，commit subject 为 `v2.5: AI响应空军威胁补防空`。
- Agent X 并行只读子 agent 复核：当前 diff 审查返回 `No issues`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `319032f94679523ebbdc310da38acc0831053f7c`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28728193870`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v2.5-main-319032f94679-run28728193870-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28728193870/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=319032f94679523ebbdc310da38acc0831053f7c`、`runId=28728193870`、`runAttempt=1`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器或真机交互检查；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，Red 视野内 2 架以上玩家空军触发 AA Truck / Fighter 补单、视野外玩家空军不触发、已排队防空不重复堆单、缺生产来源 / 资金时自然跳过、补防空后常规生产仍继续、以及 `SKRM` 重置后 AI 正常重新评估仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展长期 AI 角色 reservation、旗点争夺奖励、AI 编队比例、高价值老兵保护或反潜 HUD 信息，但这些不属于 v2.5。

### v2.6 / AI 占点任务长期保留

日期：2026-07-05

核心变更：

- 新增 `EnemyCaptureReservation` 和 `enemyCaptureReservations`，记录 Red AI 自己分配的占油 / 占旗 runner 与目标关系。
- AI 在每个指挥周期开始维护 reservation：目标已归 Red、目标消失、单位死亡、单位不再有效或被 attack target / attack-move 外部战斗状态打断时自动释放。
- AI 分配 oil runner 和 flag runner 时会登记 reservation；有效 reservation 会让 runner 不再被重复挑为其他占点任务。
- `commandEnemyAttackers(...)` 的常规主攻波次会跳过有效 reservation 的 runner，即使该 runner 已到达占领半径且 `destination == nil`。
- 如果 runner 仍有有效 reservation、没有战斗目标或 attack-move 且不在目标占领半径内，AI 会重新给它设置到目标附近的 destination，避免路径结束在占领半径外。
- `cullDestroyedEntities()` 会清理死亡单位和失效目标对应 reservation；`SKRM` 重开会清空全部 reservation。
- 本轮没有改变玩家命令、占领半径、占领速度、收入、视野、build coverage、AI 生产、动态防空、支援技能或紧急基地防守响应。
- README、flow、flowchart 和 v2.6 Agent A 提示词已同步当前真实行为。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v2（地图控制）/v2.6（AI占点任务长期保留）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查或本机构建作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`93242ef80e82f7f89d6b211d44341f2a8516e252`，commit subject 为 `v2.6: 保留AI占点任务`。
- Agent X 只读子 agent 调查确认最小实现位置；实现后按 diff 和云端 artifact 复核。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `93242ef80e82f7f89d6b211d44341f2a8516e252`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28729127625`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v2.6-main-93242ef80e82-run28729127625-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28729127625/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=93242ef80e82f7f89d6b211d44341f2a8516e252`、`runId=28729127625`、`runAttempt=1`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器或真机交互检查；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，AI 油井 / 旗点 runner 到达占领半径后持续完成占领、目标归 Red 后释放 reservation、runner 死亡 / 被防守反应打断后释放、多个未占旗点不会重复派同一目标、以及 `SKRM` 重置后 reservation 清空仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展旗点争夺奖励、AI 编队比例、高价值老兵保护、反潜 HUD 信息或更完整的 AI 角色系统，但这些不属于 v2.6。

### v2.7 / AI 旗点防守响应

日期：2026-07-05

核心变更：

- 玩家单位开始夺取 Red 已占旗点时，Red 会用自己的单位、已完工建筑或已占旗点视野确认抢点单位；确认后才触发防守响应，不复用玩家 `visibleTiles`，也不全图作弊。
- 新增 `lastEnemyControlPointDefenseResponseTime`，为旗点防守响应提供独立 cooldown；Red 确认抢点后即刷新尝试时间，避免无合格守军时每帧重复扫描。
- 旗点防守响应最多调附近少量 Red 非结构作战单位，要求单位存活、有伤害、能攻击抢点单位，并限制在旗点附近。
- 旗点防守响应会跳过 `isEnemyCaptureReserved(...)` 为 true 的占油 / 占旗 runner，避免破坏 v2.6 的长期占点任务保留。
- 防守单位继续复用现有 `attackTarget`、`attackDestination(for:target:)`、`setDestination(for:near:)`、移动和战斗链路；没有新增平行 AI、寻路或战斗系统。
- `SKRM` 重开会重置旗点防守 cooldown；本轮没有改变旗点占领半径、占领速度、收入、视野、build coverage、任务阶段、玩家命令、AI 生产或支援技能。
- README、flow、flowchart 和 v2.7 Agent A 提示词已同步当前真实行为。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v2（地图控制）/v2.7（AI旗点防守响应）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查或本机构建作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`3907db50fe419a0e27276ecaa421ae83612f9be4`，commit subject 为 `v2.7: AI旗点防守响应`。
- Agent X 并行只读子 agent 调查建议本轮做 AI 旗点防守响应；diff reviewer 发现无 P0 / P1，指出无守军场景下 cooldown 语义可更严谨，已修正为确认 Red 感知后即刷新尝试 cooldown。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `3907db50fe419a0e27276ecaa421ae83612f9be4`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28729671852`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v2.7-main-3907db50fe41-run28729671852-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28729671852/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=3907db50fe419a0e27276ecaa421ae83612f9be4`、`runId=28729671852`、`runAttempt=1`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器或真机交互检查；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，玩家单位抢 Red 已占旗点时触发附近 Red 非 reservation 作战单位防守、Red 视野外抢点不触发、无合格守军时 cooldown 正常节流、占点 runner 不被抢走、以及 `SKRM` 重置后旗点防守 cooldown 清空仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展旗点争夺奖励、AI 编队比例、高价值老兵保护、反潜 HUD 信息或更完整的 AI 角色系统，但这些不属于 v2.7。

### v2.8 / AI 优先反夺旗点

日期：2026-07-05

核心变更：

- `enemyControlPointTarget(excludingReserved:)` 从单纯选择离 Red 基地最近的非 Red 旗点，改为按玩家控制、玩家正在占领和距离 Red 基地的组合评分选择旗点目标。
- 玩家已占旗点优先于中立旗点；玩家正在占领的旗点获得最高优先级，包含 Red 已占但正在被玩家夺取的旗点。
- 新增 `isPlayerPressuringControlPoint(...)`、`enemyControlPointNeedsAction(...)` 和 `enemyControlPointPriority(...)`，集中表达 Red 是否需要处理某个旗点以及对应排序分数。
- `enemyCaptureTargetNeedsCapture(.controlPoint)` 改为共享 `enemyControlPointNeedsAction(...)`，让 Red 已占但被玩家争夺的旗点可以维持占点 reservation。
- `excludingReserved: true` 仍跳过已有 `.controlPoint(point.id)` reservation 的目标，避免多个 runner 重复抢同一旗点。
- 占旗 runner 和主攻 attack-move 波次继续通过同一个 `enemyControlPointTarget(...)` 入口受益；本轮没有改变旗点占领半径、占领速度、收入、视野、build coverage、玩家命令、AI 防守响应、AI 生产或支援技能。
- README、flow、flowchart 和 v2.8 Agent A 提示词已同步当前真实行为。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v2（地图控制）/v2.8（AI优先反夺旗点）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查或本机构建作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`13e3934bd3d6c9d729f7624de2b982e89d3599bc`，commit subject 为 `v2.8: AI优先反夺旗点`。
- Agent X 并行只读子 agent 调查确认该小增量合适，并指出 Red 已占但被玩家夺取的旗点也应进入候选；diff reviewer 返回 `No issues`，确认排序方向、reservation、`excludingReserved`、v2.7 sensor gate 和文档一致性。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `13e3934bd3d6c9d729f7624de2b982e89d3599bc`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28730096484`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v2.8-main-13e3934bd3d6-run28730096484-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28730096484/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=13e3934bd3d6c9d729f7624de2b982e89d3599bc`、`runId=28730096484`、`runAttempt=1`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器或真机交互检查；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，Red 优先派 runner / attack-move 波次反夺玩家已占旗点、Red 已占但正在被玩家夺取的旗点进入候选、已有 reservation 不重复派同一旗点、没有玩家控制或争夺旗点时仍按距离选择中立旗点、以及 v2.7 抢点防守 sensor gate 不被绕开仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展旗点争夺奖励、AI 编队比例、高价值老兵保护、反潜 HUD 信息或更完整的 AI 角色系统，但这些不属于 v2.8。

### v2.9 / 旗点占领奖励

日期：2026-07-05

核心变更：

- 新增 `controlPointCaptureBonus = 260`，为前线旗点归属实际变化提供一次性资金奖励。
- `setControlPointFaction(_:,for:)` 在 `previousFaction != faction` 时通过共享 `changeMoney(for:by:)` 给新归属方发放奖金；玩家和 AI 共享同一经济入口，`.neutral` 通过 `changeMoney` no-op 保持安全。
- 玩家成功占领旗点时，原有 HUD 消息会显示 `+$260` 奖金；AI 占领旗点不新增玩家提示，但同样获得资金。
- `incomePerTick(for:)` 未改变，旗点持续收入仍为 `$95/s`；本轮没有把一次性奖金混入每秒收入。
- 本轮没有改变旗点占领半径、占领速度、视野、build coverage、任务阶段、AI 占点 reservation、AI 防守响应、AI 反夺优先级、AI 生产或玩家命令。
- README、flow、flowchart 和 v2.9 Agent A 提示词已同步当前真实行为。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v2（地图控制）/v2.9（旗点占领奖励）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查或本机构建作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`7872f2a1da18389175660c0873d95e37f1997dcd`，commit subject 为 `v2.9: 旗点占领奖励`。
- Agent X 并行只读子 agent 调查确认该小增量适合；diff reviewer 返回 `No issues`，确认奖金只在归属变化时发放、玩家 / AI 共享 `changeMoney(...)`、持续收入未改、文档一致且 v2.6-v2.8 AI 逻辑未被当前 diff 修改。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `7872f2a1da18389175660c0873d95e37f1997dcd`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28730455859`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v2.9-main-7872f2a1da18-run28730455859-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28730455859/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=7872f2a1da18389175660c0873d95e37f1997dcd`、`runId=28730455859`、`runAttempt=1`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器或真机交互检查；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，玩家占旗时资金立即增加并显示 `+$260`、AI 占旗同额加钱、同归属重复调用不重复发奖、旗点持续收入仍为 `$95/s`、`SKRM` 后资金重置自然清空奖金影响仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展旗点争夺奖励平衡、AI 编队比例、高价值老兵保护、反潜 HUD 信息或更完整的 AI 角色系统，但这些不属于 v2.9。

### v3.0 / 反潜 HUD 信息

日期：2026-07-05

核心变更：

- 选择面板新增 active sonar range 展示，已完工 Sonar Buoy 以及 Battleship、Carrier、Helicopter、Submarine 会显示 `Sonar <range>`；未完工 Sonar Buoy 仍显示 offline，不被当作 active sonar sensor。
- 潜艇单选状态从含糊的 `Stealth  Sonar yes` 改为区分 `Stealth while undetected` 与 `Temporary detected <Ns>`，sonar range 由统一 sonar 信息行展示。
- 多选 combat summary 在存在 active sonar asset 时追加 `Sonar <count>/<maxRange>`，不覆盖 hold、attack-move 或老兵分布行。
- Operational Sonar Buoy 的结构状态显示 `Sonar <range>  No SCAN`，继续明确它不作为 `SCAN` 资产。
- 本轮只改 HUD 可读性和文档，没有改变 `isSubmarineDetected(...)`、`sonarRange(for:)`、`revealedUntil`、`SCAN`、`AIRS` / `BARR`、AI、战斗、迷雾合法性、Sonar Buoy 放置或数值。
- README、flow、flowchart 和 v3.0 Agent A 提示词已同步当前真实行为。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v3（海战反潜）/v3.0（反潜HUD信息）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查或本机构建作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`dc15666f89d218aef31b331a9b0ec0c95ddfd423`，commit subject 为 `v3.0: 显示反潜HUD信息`。
- Agent X 并行只读子 agent 调查确认该小增量适合开启海战 / 反潜可读性阶段；diff reviewer 返回 `No issues`，确认当前 diff 只改 HUD 文案与文档、active sonar helper 有 operational 边界、未修改潜艇侦测 / 战斗 / AI / 迷雾规则。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `dc15666f89d218aef31b331a9b0ec0c95ddfd423`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28730937122`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v3.0-main-dc15666f89d2-run28730937122-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28730937122/`，缓存目录大小 `100K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=dc15666f89d218aef31b331a9b0ec0c95ddfd423`、`runId=28730937122`、`runAttempt=1`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器或真机交互检查；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，单选 Submarine / Sonar Buoy / Battleship / Carrier / Helicopter、多选混编 sonar asset、未完工 Sonar Buoy offline 文案、潜艇 detected 倒计时显示和 HUD 文案是否在小屏不溢出仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展反潜交互反馈、Sonar Buoy 平衡 / 升级、AI 编队比例、高价值老兵保护或更完整的海军 / 航母机制，但这些不属于 v3.0。

### v3.1 / 反潜攻击 HUD 信息

日期：2026-07-05

核心变更：

- 选择面板区分 ASW attack capability 与 sonar sensor：单选 Fighter 会显示 `ASW attack  No sonar`，说明它能攻击潜艇但不能侦测潜艇。
- Battleship、Submarine、Carrier 和 Helicopter 单选会同时显示 `ASW attack` 与 `Sonar <range>`；Sonar Buoy 只显示 sonar / `No SCAN`，不显示 `ASW attack`。
- 多选 combat summary 追加 `ASW <count>  Sonar <count>/<maxRange>`，Fighter 只计入 ASW，不计入 sonar；active Sonar Buoy 只计入 sonar，不计入 ASW。
- 第 4 行 hold / attack-move / veterancy 优先级保持不变，选择面板仍维持 4 行信息结构。
- 本轮只改 HUD 可读性和文档，没有改变 `canAttack(...)`、`hasSonar`、`sonarRange(for:)`、`isSubmarineDetected(...)`、`revealedUntil`、`SCAN`、`AIRS` / `BARR`、AI、战斗、迷雾合法性、单位数值或建筑规则。
- README、flow、flowchart 和 v3.1 Agent A 提示词已同步当前真实行为。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v3（海战反潜）/v3.1（反潜攻击HUD信息）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查或本机构建作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`b82a89ccbb6bdcfc50a3b60d1814f359f9ddab4c`，commit subject 为 `v3.1: 区分ASW攻击与声呐HUD信息`。
- Agent A 子 agent 生成 v3.1 实现提示词；Agent X 并行只读 reviewer 返回 `No issues`，确认 diff 只改 HUD helper / 文案和必要文档，没有修改潜艇侦测、战斗、AI 或迷雾规则。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `b82a89ccbb6bdcfc50a3b60d1814f359f9ddab4c`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28731507221`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v3.1-main-b82a89ccbb6b-run28731507221-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28731507221/`，缓存目录大小 `100K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=b82a89ccbb6bdcfc50a3b60d1814f359f9ddab4c`、`runId=28731507221`、`runAttempt=1`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器或真机交互检查；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，Fighter 单选 `ASW attack  No sonar`、Battleship / Submarine / Carrier / Helicopter 同时显示 ASW 与 sonar、Sonar Buoy 不显示 ASW、多选 ASW / sonar 统计和小屏 HUD 文案长度仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展反潜交互反馈、Sonar Buoy 平衡 / 升级、AI 编队比例、高价值老兵保护或更完整的海军 / 航母机制，但这些不属于 v3.1。

### v3.2 / AI 已知潜艇压力补 ASW

日期：2026-07-05

核心变更：

- Red AI 在常规生产扫描前新增已知玩家潜艇压力评估；只有玩家 Submarine 同时满足 `isKnownToFaction(..., observer: .enemy)` 和 Red 单位 / 已完工建筑 / 已占旗点视野边界时，才计入已知潜艇威胁。
- 新增 Red ASW committed count，统计 Red 存活 ASW 攻击单位和已排队 ASW 订单，避免每个 AI 周期重复堆单。
- 当已知潜艇威胁至少为 1 且 Red 现有 / 已排队 ASW 不足时，每个 AI 指挥周期最多额外尝试排产一个 Helicopter、Fighter、Submarine、Battleship 或 Carrier。
- 动态 ASW 响应仍走 `canQueueBuild(...)`、`queueBuild(...)` 和 `productionSource(...)`；缺资金、缺 operational Airfield / Carrier / Shipyard 或队列来源时自然跳过，不直接生成单位。
- Fighter 计为 ASW attacker 但不是 sonar sensor；Sonar Buoy 计为 sonar sensor 但不是 ASW attacker。
- 本轮没有改变 `canAttack(...)`、`hasSonar`、`sonarRange(for:)`、`isSubmarineDetected(...)`、`revealedUntil`、`SCAN`、`AIRS` / `BARR`、战斗、迷雾、单位数值、建筑规则或 HUD 输入。
- README、flow、flowchart 和 v3.2 Agent A 提示词已同步当前真实行为。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v3（海战反潜）/v3.2（AI已知潜艇压力补ASW）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查或本机构建作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`a05570bb485e46977ced21d88d6ddec9eb8c72ac`，commit subject 为 `v3.2: AI已知潜艇压力补ASW`。
- Agent A 子 agent 生成 v3.2 实现提示词；Agent X 并行只读 reviewer 返回 `No issues`，确认 diff 只改 AI ASW helper / 接入和必要文档，没有修改潜艇侦测、战斗、迷雾或单位规则。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `a05570bb485e46977ced21d88d6ddec9eb8c72ac`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28732957239`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v3.2-main-a05570bb485e-run28732957239-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28732957239/`，缓存目录大小 `100K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=a05570bb485e46977ced21d88d6ddec9eb8c72ac`、`runId=28732957239`、`runAttempt=1`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器或真机交互检查；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，Red 只在自身视野 / sonar / `revealedUntil` 认知内响应玩家潜艇、不会全图补 ASW、不会把 Fighter 当 sonar、不会把 Sonar Buoy 当 ASW attacker、不会绕过生产来源和资金限制仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展反潜交互反馈、Sonar Buoy 平衡 / 升级、AI 编队比例、高价值老兵保护或更完整的海军 / 航母机制，但这些不属于 v3.2。

### v3.3 / 反潜命中战场反馈

日期：2026-07-05

核心变更：

- 直接火力命中玩家潜艇或玩家已知敌方潜艇时，会在目标位置显示短暂 `ASW HIT` 文案和水下冲击圈反馈。
- 新增 `shouldShowAntiSubmarineHitFeedback(for:)`，仅允许玩家潜艇或满足 `isKnownToFaction(..., observer: .player)` 的潜艇显示命中特效，避免泄露隐藏敌方潜艇位置。
- 新增 `showAntiSubmarineHit(at:faction:)`，复用 `effectsLayer`、`SKShapeNode` 和 `SKLabelNode(fontNamed: "Menlo-Bold")` 创建短生命周期 visual-only 特效。
- 本轮只接入 `fire(attacker:target:)` direct-fire 路径；`AIRS` / `BARR` / `applySupportDamage(...)` 不显示 `ASW HIT`，仍只负责既有支援命中短暂暴露。
- 本轮没有改变伤害公式、`armorMultiplier`、kill / XP、`canAttack(...)`、sonar、`revealedUntil`、AI、迷雾、单位数值、HUD 输入或建筑规则。
- README、flow、flowchart 和 v3.3 Agent A 提示词已同步当前真实行为。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v3（海战反潜）/v3.3（反潜命中战场反馈）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查或本机构建作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`ed55fe662740fccbba612d3f6817a93d24fa8382`，commit subject 为 `v3.3: 反潜命中战场反馈`。
- Agent A 子 agent 生成 v3.3 实现提示词；Agent X 并行只读定位子 agent 确认 `fire(attacker:target:)` 是 direct-fire 入口；diff reviewer 返回 `No issues`，确认未修改伤害、`armorMultiplier`、kill / XP、`revealedUntil`、sonar、`SCAN` / `AIRS` / `BARR`、AI 或 HUD 输入。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `ed55fe662740fccbba612d3f6817a93d24fa8382`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28734041508`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v3.3-main-ed55fe662740-run28734041508-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28734041508/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=ed55fe662740fccbba612d3f6817a93d24fa8382`、`runId=28734041508`、`runAttempt=1`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器或真机交互检查；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，敌方 direct-fire 命中玩家潜艇、玩家 direct-fire 命中已知敌潜艇、隐藏敌潜艇不泄露 `ASW HIT`、`AIRS` / `BARR` 命中潜艇不显示该反馈、以及特效在实机 HUD / 迷雾层级下是否足够清楚仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展 Sonar Buoy 平衡 / 升级、AI 编队比例、高价值老兵保护或更完整的海军 / 航母机制，但这些不属于 v3.3。

### v3.4 / 声呐覆盖选择反馈

日期：2026-07-05

核心变更：

- 玩家选中 active sonar sensor 时在战场显示声呐覆盖圈，范围由既有 `sonarRange(for:)` 推导。
- 多选多个玩家 active sonar sensor 时同时显示多个覆盖圈；未完工 Sonar Buoy 和敌方 sensor 不显示覆盖圈。
- 新增 `sonarCoverageNode`、`configureSonarCoverageNode(for:)` 和 `shouldShowSonarCoverage(for:)`，通过 `refreshSelection()` 与选择态同步显隐。
- 玩家建筑施工完成后刷新 selection visual，确保已选中的 Sonar Buoy 进入 operational 状态后能显示覆盖圈。
- 本轮是 visual-only 反馈，没有改变 `sonarRange(for:)`、`isSubmarineDetected(...)`、`revealedUntil`、迷雾数据、AI、伤害、HUD 按钮、单位数值或建筑规则。
- README、flow、flowchart 和 v3.4 Agent A 提示词已同步当前真实行为。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v3（海战反潜）/v3.4（声呐覆盖选择反馈）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查或本机构建作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`4b26de43bb713fb40705c5e0ed7867c67ea8cffc`，commit subject 为 `v3.4: 声呐覆盖选择反馈`。
- Agent A 子 agent 生成 v3.4 实现提示词；只读评估子 agent 确认声呐覆盖圈可作为纯选择态 visual 接入；diff reviewer 返回 `No issues`，确认未修改 sonar、潜艇侦测、迷雾、AI、伤害或 HUD 按钮。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `4b26de43bb713fb40705c5e0ed7867c67ea8cffc`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28734758814`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v3.4-main-4b26de43bb71-run28734758814-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28734758814/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=4b26de43bb713fb40705c5e0ed7867c67ea8cffc`、`runId=28734758814`、`runAttempt=1`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器或真机交互检查；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，单选 Battleship / Submarine / Carrier / Helicopter / active Sonar Buoy、多选多个 sonar sensor、未完工 Sonar Buoy 不显示覆盖圈、施工完成后显示覆盖圈、敌方 sensor 不显示覆盖圈、取消选择 / 死亡 / SKRM 重开不残留、以及覆盖圈在迷雾和单位层级下的清晰度仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展 Sonar Buoy 平衡 / 升级、AI 编队比例、高价值老兵保护或更完整的海军 / 航母机制，但这些不属于 v3.4。

### v3.5 / 收紧 AI 侦察反潜目标

日期：2026-07-05

核心变更：

- Red AI 的 `enemyReconSupportPoint()` 不再读取 Red 未知玩家潜艇的真实坐标来投放 `SCAN`。
- Red `SCAN` 精确反潜目标只来自 Red 已知玩家潜艇；已知条件复用 `isKnownPlayerSubmarineThreat(_:)`，同时要求 `isKnownToFaction(..., observer: .enemy)` 和 Red 单位 / 已完工建筑 / 已占旗点视野边界。
- 没有已知玩家潜艇时，Red 只能从己方 active sonar sensor 或已占旗点周边生成水域 / 海岸巡扫热点；找不到合法热点时不释放 `SCAN`，不会回退到隐藏潜艇坐标。
- 新增 `enemyReconKnownSubmarineScore(_:)`、`enemyReconPatrolHotspot()`、`enemyReconPatrolHotspotCandidates()`、`enemyReconPatrolAnchors()` 和 `enemyReconHotspotCandidates(around:)`，只使用 Red 自身 anchor 和地图地形生成巡扫点。
- 本轮没有改变 `sonarRange(for:)`、`isSubmarineDetected(...)`、`revealedUntil`、`SCAN` 半径 / 持续时间 / 费用 / 冷却 / 资产需求、玩家 `SCAN`、AI ASW 生产、伤害、单位数值或建筑规则。
- README、flow、flowchart 和 v3.5 Agent A 提示词已同步当前真实行为。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v3（海战反潜）/v3.5（收紧AI侦察反潜目标）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查或本机构建作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`018c0a0020739f40bfe118c229f52e81cc5ce4b3`，commit subject 为 `v3.5: 收紧AI侦察反潜目标`。
- Agent A 子 agent 生成 v3.5 实现提示词；候选目标子 agent 首推该 AI 侦察公平性修复；声呐 / 潜艇入口定位子 agent 标出 `isKnownToFaction(...)`、`isSubmarineDetected(...)`、`fire(...)` 和 AI ASW 语义边界；diff reviewer 返回 `No issues`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `018c0a0020739f40bfe118c229f52e81cc5ce4b3`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28735429615`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v3.5-main-018c0a002073-run28735429615-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28735429615/`，缓存目录大小 `100K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=018c0a0020739f40bfe118c229f52e81cc5ce4b3`、`runId=28735429615`、`runAttempt=1`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器或真机交互检查；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，Red 已知玩家潜艇时 `SCAN` 精确落点、Red 未知玩家潜艇时只做己方旗点 / sonar 周边巡扫、隐藏玩家潜艇不被真实坐标点名、Fighter 不被当作 sonar anchor、未完工 Sonar Buoy 不参与巡扫 anchor、以及 Easy / Normal / Hard 下 `SCAN` 使用频率仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展 AI 编队比例、高价值老兵保护、Sonar Buoy 平衡 / 升级或更完整的海军 / 航母机制，但这些不属于 v3.5。

### v3.6 / AI 高价值海军护航门槛

日期：2026-07-05

核心变更：

- Red routine attack-move 主攻波次会先形成 provisional wave，再过滤缺少护航的 Battleship / Carrier。
- Carrier 至少需要 2 个本轮 provisional wave escort，Battleship 至少需要 1 个本轮 provisional wave escort；如果本轮 provisional wave 已有足够非高价值可战斗单位形成混合大波次，高价值海军也可加入。
- Escort 必须是 Red 存活、非结构、operational、有伤害、非占点 reservation、非 Battleship / Carrier，且近距离同属本轮 provisional wave，避免附近但不会随行的单位让高价值海军孤立出击。
- 缺少护航的 Battleship / Carrier 会保持 idle，不设置 `attackMoveDestination`、`destination` 或 `attackTarget`；后续 AI 周期满足条件后仍可进入下一波。
- 本轮没有改变 `issueFormationMove(...)`、玩家 `AMOV`、生产、寻路、战斗、迷雾、支援技能、AI ASW / 防空、战术目标评分或单位数值。
- README、flow、flowchart 和 v3.6 Agent A 提示词已同步当前真实行为。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v3（海战反潜）/v3.6（AI高价值海军护航门槛）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查或本机构建作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`ecdd43bad3a0c39de4b1c2236b106846e4d30d72`，commit subject 为 `v3.6: AI高价值海军护航门槛`。
- 定位子 agent 确认 `commandEnemyAttackers(_:)` 是正确接入点；Agent A 生成 v3.6 实现提示词并要求 escort 必须同属本轮 provisional wave；diff reviewer 返回 `No issues`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `ecdd43bad3a0c39de4b1c2236b106846e4d30d72`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28736297558`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v3.6-main-ecdd43bad3a0-run28736297558-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28736297558/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=ecdd43bad3a0c39de4b1c2236b106846e4d30d72`、`runId=28736297558`、`runAttempt=1`、`version=v3.6`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互或本地静态检查；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，孤立 Red Carrier / Battleship 留在 idle、有足够同波次 escort 时加入 routine assault、足够混合大波次时加入、玩家 `AMOV` 不受影响、Red 防守响应和出厂 tactical target 不受影响、`SKRM` 后无残留仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展高价值老兵保护、AI 编队比例、Sonar Buoy 平衡 / 升级或更完整的航母 / 海军机制，但这些不属于 v3.6。

### v3.7 / AI 编队比例混编进攻

日期：2026-07-05

核心变更：

- Red routine attack-move 主攻波次不再只按距离截取最近单位，而是先形成 mixed provisional wave。
- mixed provisional wave 会优先尝试带入前排陆军、防空、远程火力、空军支援和海军支援，再用按距离 / `formationPriority(for:)` 排序的剩余单位补齐。
- 兵种不足时仍 fallback 到现有可战斗单位出击，不因缺少某个角色而卡死。
- v3.6 Battleship / Carrier 护航过滤仍在最终 `issueFormationMove(... attackMove: true)` 之前执行，高价值海军不会因混编选择绕过护航门槛。
- Easy / Normal / Hard 的常规 `aiBuildPattern()` 只做小顺序调整，更稳定穿插陆军核心、AA、空军和海军支援；实际排产仍走 `canQueueBuild(...)`、`queueBuild(...)` 和 `productionSource(...)`。
- 本轮没有改变玩家 `AMOV`、`issueFormationMove(...)`、动态 AA / ASW 生产、生产来源、寻路、战斗、迷雾、支援、防守响应、单位数值或 Xcode/workflow 配置。
- README、flow、flowchart 和 v3.7 Agent A 提示词已同步当前真实行为。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v3（海战反潜）/v3.7（AI编队比例混编进攻）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查或本机构建作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`d632b78644d731f20894e24e5bd21a9dac0d3aea`，commit subject 为 `v3.7: AI编队比例混编进攻`。
- 编队比例调查子 agent 推荐该小目标并定位 `commandEnemyAttackers(_:)`、`aiBuildPattern()` 和 v3.6 护航边界；只读 diff reviewer 返回 `No issues`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `d632b78644d731f20894e24e5bd21a9dac0d3aea`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28737636057`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v3.7-main-d632b78644d7-run28737636057-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28737636057/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=d632b78644d731f20894e24e5bd21a9dac0d3aea`、`runId=28737636057`、`runAttempt=1`、`version=v3.7`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互或本地静态检查；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，Red 在具备多兵种时是否稳定形成混编主攻、兵种不足时是否继续出击、Battleship / Carrier 是否仍受护航门槛约束、占点 reservation 是否不被抢走、动态 AA / ASW 补单是否保持原语义仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展高价值老兵保护、AI 前线撤退 / 维修行为、Sonar Buoy 平衡 / 升级或更完整的航母 / 海军机制，但这些不属于 v3.7。

### v3.8 / AI 高价值老兵主攻保护

日期：2026-07-05

核心变更：

- Red routine attack-move 主攻波次会在最终入波过滤中排除低血 Veteran / Elite 机动战斗单位。
- 保护对象必须是 Red 存活、非结构、operational、有伤害、Veteran 或 Elite，且 HP 比例低于 55%。
- 受保护老兵不进入本轮 `issueFormationMove(... attackMove: true)`，因此不会被设置 `attackMoveDestination`、`destination` 或 `attackTarget`；HP 恢复到阈值以上后可按既有规则重新加入后续主攻。
- Battleship / Carrier 仍受 v3.6 护航门槛约束；若同时是低血 Veteran / Elite，会先被老兵保护过滤，不会因护航满足而带伤出击。
- Red `REPR` 支援评分会偏向低血 Veteran / Elite 作战单位；实际维修量、费用、冷却、半径、资产需求和玩家手动 `REPR` 行为不变。
- 本轮没有改变 XP 规则、老兵加成、玩家 `AMOV`、`issueFormationMove(...)`、v3.7 mixed provisional wave、生产、寻路、战斗、迷雾、声呐、支援技能数值、单位数值或 Xcode/workflow 配置。
- README、flow、flowchart 和 v3.8 Agent A 提示词已同步当前真实行为。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v3（海战反潜）/v3.8（AI高价值老兵主攻保护）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查或本机构建作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`4990612ae8faac2841f1fad07752faee38c4652b`，commit subject 为 `v3.8: AI高价值老兵主攻保护`。
- 老兵保护调查子 agent 推荐该小目标并定位 `VeterancyRank`、`GameEntity.veterancyRank`、`canJoinEnemyAssaultWave(...)`、`supportRepairScore(...)` 和 v3.6/v3.7 过滤边界。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `4990612ae8faac2841f1fad07752faee38c4652b`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28738199147`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v3.8-main-4990612ae8fa-run28738199147-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28738199147/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=4990612ae8faac2841f1fad07752faee38c4652b`、`runId=28738199147`、`runAttempt=1`、`version=v3.8`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互或本地静态检查；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，低血 Red Veteran / Elite 是否留在 idle、HP 恢复后是否重新入波、低血 Veteran / Elite Battleship / Carrier 是否仍被保护、Red `REPR` 是否更常覆盖这些单位、玩家手动 `REPR` 是否无变化仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展 AI 前线撤退 / 回修行为、Sonar Buoy 平衡 / 升级、航母舰载机巡逻或更完整的海军机制，但这些不属于 v3.8。

### v3.9 / AI 低血单位撤退回修

日期：2026-07-05

核心变更：

- Red routine attack-move 主攻波次会在 provisional wave 形成后，把低血 Red 机动作战单位从本轮主攻中剥离并改派回修。
- 撤退对象必须是 Red 存活、非结构、operational、有伤害、非占点 reservation 的机动战斗单位，且 HP 比例低于 38%。
- 撤退单位会清理 `attackMoveDestination` 和 `attackTarget`，临时用 `holdPosition` 锚定维修点，并通过既有 `setDestination(for:near:)` 后撤；恢复到 62% HP 以上或被外部防守目标接管后会退出撤退集合。
- 回修目标优先选择最近 Red Mechanic；没有 Mechanic 时退回 `enemyBaseAnchorPoint()`，实际回血仍由既有 Mechanic 自动维修和 `REPR` 支援完成。
- Red `REPR` 支援评分会轻量偏向正在撤退回修或低血待撤退的作战单位；实际维修量、费用、冷却、半径、资产需求和玩家手动 `REPR` 行为不变。
- 本轮没有改变玩家 `AMOV`、`issueFormationMove(...)`、`updateMovement(...)`、`updateCombat(...)`、`updateRepair(...)`、`applySupportRepair(...)`、占点 reservation、防守响应、生产、寻路、迷雾、声呐、支援技能数值、单位数值或 Xcode/workflow 配置。
- README、flow、flowchart 和 v3.9 Agent A 提示词已同步当前真实行为。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v3（海战反潜）/v3.9（AI低血单位撤退回修）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查或本机构建作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`85590418f0851645e0a6854777a8d62cb95f1bcb`，commit subject 为 `v3.9: AI低血单位撤退回修`。
- 初次云端验证失败：run `28740172701`，attempt `1`，manifest 记录 `buildOutcome=failure`，`xcodebuild.log` 指向 `enemyRepairAnchor(for:)` 的 Swift `guard` 链式写法编译错误。
- Agent B 追加修复提交并推送：`aca9f80cc067d0fb9e8ceb87874db048a555eafd`，commit subject 为 `v3.9: 修复AI撤退回修编译`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `aca9f80cc067d0fb9e8ceb87874db048a555eafd`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28740622459`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v3.9-main-aca9f80cc067-run28740622459-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28740622459/`，缓存目录大小 `100K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=aca9f80cc067d0fb9e8ceb87874db048a555eafd`、`runId=28740622459`、`runAttempt=1`、`version=v3.9`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互或本地静态检查；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，Red 低血主攻单位是否稳定脱离本轮 wave、是否优先回到 Mechanic、无 Mechanic 时是否退回基地锚点、HP 恢复后是否重入后续波次、防守响应是否能接管撤退单位、玩家命令和 `REPR` 数值是否无变化仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展 Sonar Buoy 平衡 / 升级、航母舰载机巡逻、AI 撤退反馈或更完整的海军机制，但这些不属于 v3.9。

### v4.0 / 声呐浮标专职反潜再平衡

日期：2026-07-05

核心变更：

- 将 Sonar Buoy 调整为更便宜、更快部署、更脆弱、普通视野更小但 sonar 覆盖更大的沿海专职反潜传感器。
- Sonar Buoy 成本从 1150 降到 850，建造时间从 9.0 秒降到 7.0 秒，HP 从 540 降到 360。
- Sonar Buoy 普通视野从 6 降到 4，`sonarRange(for:)` 中的 Sonar Buoy 检测范围从 300 提升到 340。
- Sonar Buoy 仍然不攻击、不生产、不赚钱、不作为 `SCAN` 资产，不计入 ASW attacker，且仍只有 operational 后才提供视野、sonar 检测、选择态覆盖圈和 AI 巡扫 anchor。
- 本轮没有改变 `isSubmarineDetected(...)`、`isKnownToFaction(...)`、`revealedUntil`、`supportRevealTiles`、`SCAN` / `AIRS` / `BARR`、AI 动态 ASW、Red `SCAN` 公平认知、玩家命令、建造海岸规则、战斗数值或 Xcode/workflow 配置。
- README、flow、flowchart 和 v4.0 Agent A 提示词已同步当前真实行为。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.0（声呐浮标专职反潜再平衡）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查或本机构建作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`02e4ade21a67be359433ffac16e89a0df73b3556`，commit subject 为 `v4.0: 声呐浮标专职反潜再平衡`。
- Agent X 使用只读子 agent 对比 Sonar Buoy 平衡与航母视觉增强两个候选后，选择 Sonar Buoy 专职反潜再平衡作为 v4.0 小目标。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `02e4ade21a67be359433ffac16e89a0df73b3556`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28741939923`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.0-main-02e4ade21a67-run28741939923-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28741939923/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=02e4ade21a67be359433ffac16e89a0df73b3556`、`runId=28741939923`、`runAttempt=1`、`version=v4.0`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互或本地静态检查；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，Sonar Buoy 新成本 / HP / 普通视野 / sonar 覆盖在实机手感中的平衡、覆盖圈与 HUD range 是否足够清楚、AI 巡扫热点是否因为更大 sonar range 更频繁覆盖海岸入口仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展航母舰载机巡逻 / launch 反馈、Sonar Buoy 升级、海军海岸争夺或更多地图目标，但这些不属于 v4.0。

### v4.1 / 航母舰载机弹射反馈增强

日期：2026-07-05

核心变更：

- Carrier 生产 Helicopter / Fighter 完成时，除通用 ready pulse 外，会显示更明确的短暂甲板 launch 反馈。
- Carrier launch visual 现在接收产物类型，可用不同短暂机体 cue 和 `CV HLO LAUNCH` / `CV JET LAUNCH` 文案区分 Helicopter 与 Fighter。
- Carrier 直接开火时会显示短暂 deck pulse 和 wing-strike 视觉，但仍走既有 `fire(attacker:target:)` 直接火力结算。
- 新增视觉全部是 `effectsLayer` 上的短生命周期 SpriteKit 节点，动画结束后移除；没有新增持久舰载机实体、状态字段、HUD 命令或外部素材。
- 本轮没有改变 Carrier / Helicopter / Fighter 数值、生产来源、队列推进、spawn point、rally point、AI build pattern、AI 进攻、防空 / 反潜、支援技能、潜艇侦测、迷雾合法性、伤害、冷却、射程、XP、胜负或 Xcode/workflow 配置。
- README、flow、flowchart 和 v4.1 Agent A 提示词已同步当前真实行为，未宣称已实现舰载机巡逻、CAP、截击或舰载机 AI。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.1（航母舰载机弹射反馈增强）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查或本机构建作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`df16f14f079782137054f9665283f08d50516bf8`，commit subject 为 `v4.1: 航母舰载机弹射反馈增强`。
- Agent X 使用两个只读子 agent 调查 v4.1 候选，均推荐“航母 launch 反馈增强”并明确不做真实巡逻 / CAP；diff reviewer 返回 `No issues`，确认未修改生产、AI、伤害、迷雾、单位数值或文档边界。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `df16f14f079782137054f9665283f08d50516bf8`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28742553955`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.1-main-df16f14f0797-run28742553955-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28742553955/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=df16f14f079782137054f9665283f08d50516bf8`、`runId=28742553955`、`runAttempt=1`、`version=v4.1`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互或本地静态检查；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，Carrier 生产 Helicopter / Fighter 时的 deck launch 视觉清晰度、Carrier 高频开火时 wing-strike 反馈是否遮挡战场、敌方可见 Carrier 的反馈是否符合预期、以及 `SKRM` 后是否无特效残留仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展真实舰载机巡逻 / CAP、航母护航行为、海军海岸争夺或 Sonar Buoy 升级，但这些不属于 v4.1。

### v4.2 / AI 海岸目标权重微调

日期：2026-07-05

核心变更：

- Red routine assault 的战略结构评分新增海岸基础设施权重：当 Red 拥有可攻击结构的 operational 海军压力时，已知玩家 Shipyard、Sonar Buoy 和 Coastal Battery 会获得额外目标分。
- Red 海军单位的战术目标评分会更重视已知且可攻击的玩家海岸基础设施。
- 新增 `isCoastalInfrastructure(...)`、`hasActiveCoastalAssaultNavy(...)`、`isCoastalAssaultNavalUnit(...)` 和 `isCoastalInfrastructureAttackCapable(...)`，只用于局部 AI 评分。
- 该权重仍在 `enemyStrategicAssaultTarget()` 和 `tacticalTarget(for:)` 既有过滤之后生效，不绕过 `isKnownToFaction(...)` 或 `canAttack(...)`。
- 只有能攻击 Shipyard / Sonar Buoy / Coastal Battery 至少一种结构的 Red operational 海军会触发战略加分；单独潜艇不会触发海岸结构优先。
- 本轮没有改变生产队列、AI build pattern、动态 AA / ASW、单位数值、伤害、射程、冷却、迷雾、潜艇侦测、支援技能、建造海岸规则、路径、XP、胜负或 Xcode/workflow 配置。
- README、flow、flowchart 和 v4.2 Agent A 提示词已同步当前真实行为，未宣称新增地图目标、任务阶段、海岸旗点或科技升级。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.2（AI海岸目标权重微调）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查或本机构建作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`1010ec4eb9ad2eaa6109ec7a897c63093c881fee`，commit subject 为 `v4.2: AI海岸目标权重微调`。
- 只读调查子 agent 推荐该小目标，确认 `enemyStrategicAssaultScore(_:)` 与 `targetScore(for:target:)` 是合适接入点；diff reviewer 返回 `No issues`，确认未绕过 `isKnownToFaction` / `canAttack`，只有潜艇不会触发海岸结构优先，也未修改生产、AI build pattern、单位数值、伤害、迷雾或支援技能。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `1010ec4eb9ad2eaa6109ec7a897c63093c881fee`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28743446836`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.2-main-1010ec4eb9ad-run28743446836-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28743446836/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=1010ec4eb9ad2eaa6109ec7a897c63093c881fee`、`runId=28743446836`、`runAttempt=1`、`version=v4.2`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互或本地静态检查；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，Red 具备 Battleship / Carrier 时是否更稳定压制玩家 Shipyard / Sonar Buoy / Coastal Battery、只有 Submarine 时是否不会错误偏向岸上结构、旗点 / 油井优先级是否仍符合预期、以及不同 AI 难度下海岸战斗节奏仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展真实舰载机巡逻 / CAP、航母护航行为、海岸任务目标、Sonar Buoy 升级或更多地图目标，但这些不属于 v4.2。

### v4.3 / 建立海岸据点任务阶段

日期：2026-07-05

核心变更：

- 任务链新增 `Secure Coast` 阶段，顺序为占油、夺旗、建立海岸据点、混合军种、摧毁 Red 生产、摧毁 Red HQ。
- `Secure Coast` 要求玩家拥有 2 个存活且已完工的海岸资产，计入 Shipyard、Sonar Buoy 和 Coastal Battery。
- 新增 `coastalAssetCount(for:)` 作为任务专用计数 helper；未完工建筑、死亡建筑和非目标阵营建筑不计入。
- HUD 任务详情会显示 `Hold 2 coastal assets. X/2 secured.`，进度最多显示 2/2；初始玩家 Shipyard 若仍 operational，则进入该阶段时通常显示 1/2。
- 启动提示文案同步加入 secure coast，避免玩家可见任务摘要遗漏新增阶段。
- `SKRM` 仍通过清空 `completedMissionStages` 并重建实体自然重置任务进度，没有新增独立状态。
- 本轮没有改变海岸建造规则、奖励、AI、生产队列、单位数值、伤害、射程、冷却、迷雾、潜艇侦测、支援技能、路径、XP、胜负或 Xcode/workflow 配置。
- README、flow、flowchart 和 v4.3 Agent A 提示词已同步当前真实行为，未宣称新增海岸旗点、奖励、战役地图、科技升级或 AI 新能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.3（建立海岸据点任务阶段）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查或本机构建作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`474569bdf51d060427c23aee67842713c9e45c8e`，commit subject 为 `v4.3: 新增海岸据点任务阶段`。
- Agent B 文案修复提交并推送：`c4b59498825edc12a071829ab837cb411bc7cb09`，commit subject 为 `v4.3: 同步海岸任务启动提示`。
- 只读调查子 agent 推荐该小目标，认为它比 Sonar Buoy 升级或航母 CAP / 巡逻前置更小、更贴近现有任务系统；diff reviewer 未发现阻塞问题，并确认阶段顺序、HUD 文案、完成判定、operational 计数、SKRM 重置和文档同步均符合边界。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `c4b59498825edc12a071829ab837cb411bc7cb09`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28744114432`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.3-main-c4b59498825e-run28744114432-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28744114432/`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=c4b59498825edc12a071829ab837cb411bc7cb09`、`runId=28744114432`、`runAttempt=1`、`version=v4.3`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互或本地静态检查；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，任务链中 Secure Coast 进入时是否稳定显示 1/2、完工 Sonar Buoy / Coastal Battery 是否立即完成阶段、未完工海岸建筑是否不计入、任务文案在实际 HUD 宽度下是否足够清晰仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展真实舰载机巡逻 / CAP、航母护航行为、海岸任务奖励、Sonar Buoy 升级或更多地图目标，但这些不属于 v4.3。

### v4.4 / 海岸据点任务奖励

日期：2026-07-05

核心变更：

- `Secure Coast` 任务阶段首次完成时，现在通过 `changeMoney(for: .player, by: 600)` 给玩家一次性 `$600` 资源奖励。
- 新增 `missionReward(for:)` 作为任务奖励 helper；当前只有 `.secureCoast` 返回 `600`，其他阶段返回 `0`。
- 奖励发放发生在 `updateMissionProgress()` 将阶段写入 `completedMissionStages` 的首次完成路径中，不新增独立奖励状态，依赖既有完成集合避免重复发放。
- 若同一帧连续完成多个阶段，奖励仍按实际发奖阶段在循环内发放，完成消息以最后完成阶段为标题并附本轮累计奖励，避免消息停留在早先阶段。
- `Secure Coast` HUD 详情追加 `+$600`，让玩家进入该阶段时能看到完成奖励。
- README、flow、flowchart 和 v4.4 Agent A 提示词已同步当前真实行为，未宣称新增完整战役奖励系统、海岸旗点、科技升级、AI 新能力或新地图。
- 本轮没有改变 `Secure Coast` 完成条件、海岸建造规则、AI、生产队列、单位数值、伤害、射程、冷却、迷雾、潜艇侦测、支援技能、路径、XP、胜负或 Xcode/workflow 配置。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.4（海岸据点任务奖励）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查或本机构建作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`0650c5fb445ab4608441a9d980106afd4985d776`，commit subject 为 `v4.4: 增加海岸据点任务奖励`。
- 只读候选评估子 agent 推荐该小目标，认为它比 Sonar Buoy 升级或 Carrier CAP / 巡逻前置更小、更贴合 v4.3 的新增任务阶段。
- diff reviewer 初次发现同一帧连续完成多个阶段时，完成消息可能停留在 `Secure Coast`；Agent B 已在提交前修正为最后完成阶段标题加本轮累计奖励，并确认未发现重复发奖、SKRM 重置或范围控制问题。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `0650c5fb445ab4608441a9d980106afd4985d776`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28744577617`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.4-main-0650c5fb445a-run28744577617-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28744577617/`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=0650c5fb445ab4608441a9d980106afd4985d776`、`runId=28744577617`、`runAttempt=1`、`version=v4.4`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互或本地静态检查；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，Secure Coast 首次完成时 `$600` 是否在 HUD 金钱上即时可感知、同一帧连续完成 Secure Coast / Combined Arms 时的顶部消息是否最符合玩家预期、任务详情 `+$600` 在实际 HUD 宽度下是否足够清晰仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续扩展更多任务阶段奖励、真实舰载机巡逻 / CAP、航母护航行为、Sonar Buoy 升级或更多地图目标，但这些不属于 v4.4。

### v4.5 / 混合军种任务奖励

日期：2026-07-05

核心变更：

- `Deploy Combined Arms` 任务阶段首次完成时，现在通过 `changeMoney(for: .player, by: 800)` 给玩家一次性 `$800` 资源奖励。
- `missionReward(for:)` 当前奖励表为：`Secure Coast` `$600`，`Deploy Combined Arms` `$800`，其他阶段 `$0`。
- 奖励仍只在 `updateMissionProgress()` 将阶段写入 `completedMissionStages` 的首次完成路径中发放，不新增独立奖励状态，依赖既有完成集合避免重复发放。
- 同一帧连续完成 `Secure Coast` 和 `Deploy Combined Arms` 时，会分别发放 `$600` 和 `$800`，完成消息沿用 v4.4 语义显示最后完成阶段标题和本轮累计奖励。
- `Deploy Combined Arms` HUD 详情追加 `+$800`，让玩家在混编目标阶段看到主攻前补给奖励。
- README、flow、flowchart 和 v4.5 Agent A 提示词已同步当前真实行为，未宣称新增完整战役奖励系统、支援冷却、免费技能、科技升级、AI 新能力或新地图。
- 本轮没有改变 `Deploy Combined Arms` 完成条件、`playerMobileDomainCounts()`、AI、生产队列、单位数值、伤害、射程、冷却、迷雾、潜艇侦测、支援技能、路径、XP、胜负或 Xcode/workflow 配置。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.5（混合军种任务奖励）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查或本机构建作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`c9626e4f6dab4dafbc3eaea6a194774aab9ca78a`，commit subject 为 `v4.5: 增加混合军种任务奖励`。
- 只读候选评估子 agent 推荐 `Deploy Combined Arms` 奖励，认为它比 `Break Red Production` 奖励更早进入主攻前补给窗口，且明显小于支援冷却、Sonar Buoy 升级或 Carrier CAP / 巡逻。
- diff reviewer 返回 `Findings: none`，确认奖励仍只在首次完成路径发放、同帧 `Secure Coast` + `Deploy Combined Arms` 会累计 `$1400` 并显示最后完成阶段标题、完成条件 / AI / 单位数值 / 建造 / 迷雾 / 支援 / 测试规范未变。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `c9626e4f6dab4dafbc3eaea6a194774aab9ca78a`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28745016027`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.5-main-c9626e4f6dab-run28745016027-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28745016027/`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=c9626e4f6dab4dafbc3eaea6a194774aab9ca78a`、`runId=28745016027`、`runAttempt=1`、`version=v4.5`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互或本地静态检查；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，`Deploy Combined Arms` 首次完成时 `$800` 是否在 HUD 金钱上即时可感知、同一帧连续完成 `Secure Coast` / `Deploy Combined Arms` 时 `+$1400` 顶部消息是否最符合玩家预期、任务详情 `+$800` 在实际 HUD 宽度下是否足够清晰仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续补齐 `Break Red Production` 奖励、真实舰载机巡逻 / CAP、航母护航行为、Sonar Buoy 升级或更多地图目标，但这些不属于 v4.5。

### v4.6 / 摧毁生产任务奖励

日期：2026-07-05

核心变更：

- `Break Red Production` 任务阶段首次完成时，现在通过 `changeMoney(for: .player, by: 900)` 给玩家一次性 `$900` 资源奖励。
- `missionReward(for:)` 当前奖励表为：`Secure Coast` `$600`，`Deploy Combined Arms` `$800`，`Break Red Production` `$900`，其他阶段 `$0`。
- 奖励仍只在 `updateMissionProgress()` 将阶段写入 `completedMissionStages` 的首次完成路径中发放，不新增独立奖励状态，依赖既有完成集合避免重复发放。
- `Break Red Production` HUD 详情在剩余 Red 生产来源计数旁追加 `+$900`，完成态文案也保留终局推进提示和奖励数值。
- README、flow、flowchart 和 v4.6 Agent A 提示词已同步当前真实行为，未宣称新增完整战役奖励系统、支援冷却、免费技能、科技升级、AI 新能力或新地图。
- 本轮没有改变 `Break Red Production` 完成条件、`enemyProductionCount()`、AI、生产队列、单位数值、伤害、射程、冷却、迷雾、潜艇侦测、支援技能、路径、XP、胜负或 Xcode/workflow 配置。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.6（摧毁生产任务奖励）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查或本机构建作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`aac32fc47a8bac7218211862c5116f9ba68bb796`，commit subject 为 `v4.6: 增加摧毁生产任务奖励`。
- diff reviewer 返回 `No issues`，确认未发现越界改动；只读定位子 agent 因并发限制断开，未影响主线程已完成的源码定位和实现复核。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `aac32fc47a8bac7218211862c5116f9ba68bb796`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28745659738`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.6-main-aac32fc47a8b-run28745659738-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28745659738/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=aac32fc47a8bac7218211862c5116f9ba68bb796`、`runId=28745659738`、`runAttempt=1`、`version=v4.6`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互或本地静态检查；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，`Break Red Production` 首次完成时 `$900` 是否在 HUD 金钱上即时可感知、终局任务详情 `+$900` 在实际 HUD 宽度下是否足够清晰、以及摧毁最后生产来源后玩家补给节奏是否合适仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续做真实舰载机巡逻 / CAP、航母护航行为、Sonar Buoy 升级、更多地图目标或任务奖励平衡，但这些不属于 v4.6。

### v4.7 / 终局 HQ 任务情报

日期：2026-07-05

核心变更：

- `Destroy Red HQ` 任务阶段现在会在 Red HQ 存活且满足 `isKnownToFaction(redHQ, observer: .player)` 时显示 `Red HQ HP 当前/最大`，帮助玩家组织终局攻势。
- Red HQ 存活但玩家未知时，任务详情只提示用 scouts 或 `SCAN` 侦察后再进攻，不显示隐藏 HQ 的 HP、位置、距离或路径。
- Red HQ 已不存在时，任务详情显示 `Red Command HQ destroyed.`，胜利状态仍由现有 `updateVictoryState()` 和 `victoryState` 文案负责。
- 新增 `enemyHQ()` 作为任务详情专用的 Red HQ 查找 helper；没有改变 `Destroy Red HQ` 完成条件、胜负触发、迷雾、支援侦察、潜艇侦测、AI 或战斗逻辑。
- README、flow、flowchart 和 v4.7 Agent A 提示词已同步当前真实行为，未宣称新增地图 ping、小地图标记、战役系统、任务奖励或新 AI 能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.7（终局HQ任务情报）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查或本机构建作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`55be31620ffea8af2126835c076e2d93163c695c`，commit subject 为 `v4.7: 增加终局HQ任务情报`。
- diff reviewer 返回 `No issues`，确认未发现迷雾泄露、任务完成条件 / 胜负 / AI / 单位数值 / 支援 / Xcode workflow 越界，也未看到本地测试、构建或静态检查证据。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `55be31620ffea8af2126835c076e2d93163c695c`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28746496986`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.7-main-55be31620ffe-run28746496986-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28746496986/`，缓存目录大小 `100K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=55be31620ffea8af2126835c076e2d93163c695c`、`runId=28746496986`、`runAttempt=1`、`version=v4.7`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互或本地静态检查；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，终局 Red HQ 未知 / 已知 / 已毁三种任务详情状态、`SCAN` 暴露 HQ 后 HP 是否立即显示、以及文案在实际 HUD 宽度下是否足够清晰仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续做真实舰载机巡逻 / CAP、航母护航行为、Sonar Buoy 升级、更多地图目标或终局攻势反馈，但这些不属于 v4.7。

### v4.8 / 终局 HQ 攻击指引

日期：2026-07-05

核心变更：

- `Destroy Red HQ` 阶段中，玩家选中可 attack-move 的作战单位并点击 `AMOV` 时，如果 Red HQ 存活且满足 `isKnownToFaction(redHQ, observer: .player)`，会显示 `Red HQ known: tap HQ or map for attack-move.`。
- 同一条件下会在 Red HQ 位置显示短暂 `HQ` 目标标记，作为终局攻势的视觉指引。
- Red HQ 未知时仍只显示通用 `Tap the map to attack-move.`，不显示隐藏 HQ 的位置、距离、标记或额外状态。
- 新增 `playerKnownEnemyHQ()` 复用 `enemyHQ()` 和 `isKnownToFaction(...)` 作为唯一已知边界；v4.7 的 HP 任务详情也改为复用该 helper。
- `AMOV` 仍只进入 pending attack-move，玩家随后点击地图或可见敌人时才下达命令；没有改变 attack-move 目标选择、编队、寻路、沿途交战、AI、胜负、单位数值、迷雾、潜艇侦测或支援技能。
- README、flow、flowchart 和 v4.8 Agent A 提示词已同步当前真实行为，未宣称自动攻击、小地图标记、新奖励、战役系统或新 AI 能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.8（终局HQ攻击指引）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查或本机构建作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`c02bb55dfb9beea54b4f50032a920753bcc87f68`，commit subject 为 `v4.8: 增加终局HQ攻击指引`。
- diff reviewer 返回 `No issues`，确认未发现迷雾泄露、AMOV 命令语义改变、Swift 编译风险或文档夸大；该 reviewer 未运行本地测试、构建或静态检查。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `c02bb55dfb9beea54b4f50032a920753bcc87f68`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28746995064`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.8-main-c02bb55dfb9b-run28746995064-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28746995064/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=c02bb55dfb9beea54b4f50032a920753bcc87f68`、`runId=28746995064`、`runAttempt=1`、`version=v4.8`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互或本地静态检查；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，终局 Red HQ 已知时 `AMOV` 文案与短暂 HQ 标记是否在真实 HUD 宽度和触摸节奏下足够清晰、未知 Red HQ 时是否保持无标记、以及玩家点击 HQ / 地面后的攻势手感仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续做航母 CAP / 巡逻、航母护航行为、Sonar Buoy 升级、终局攻势提示深化或更多地图目标，但这些不属于 v4.8。

### v4.9 / 恢复 AMOV 按钮入口

日期：2026-07-05

核心变更：

- `layoutHUD()` 的底部命令条 actions 重新加入 `.attackMove`，位置在 `.holdPosition` 后，使 `HOLD` / `AMOV` 基础军队命令相邻且玩家可直接从 HUD 触发 attack-move。
- 保持既有 `HudAction.attackMove` title/subtitle/color/highlight、`handleHudAction(.attackMove)`、`issueAttackMoveOrder(...)` 和 `issueFormationMove(... attackMove: true)` 语义不变。
- 保持 v4.8 终局 Red HQ 已知提示和短暂 HQ 标记逻辑不变，仍只在 `isKnownToFaction(..., observer: .player)` 成立时显示。
- 为 24 个命令按钮补上响应式布局保护：`compactHUD` 现在会按按钮数量、48pt 最小按钮宽度、7pt 间距和 32pt 横向边距计算 non-compact 所需宽度；中等宽度不足以容纳单行时自动走现有 compact 双行布局，避免边缘按钮溢出。
- README、flow、flowchart 和 v4.9 Agent A 提示词已同步当前真实行为，未宣称新增自动攻击、地图导航、AI 能力、任务奖励或 HUD 重做。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.9（恢复AMOV按钮入口）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查或本机构建作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`0dc94bbb86cc843d75540c3f259b1cc59fde2a5d`，commit subject 为 `v4.9: 恢复AMOV按钮入口`。
- diff reviewer 首轮指出 24 个按钮在 1180-1313 宽的 non-compact HUD 下可能因 48pt 最小按钮宽度溢出；Agent B 已通过按按钮数量计算 compact 阈值修复。
- diff reviewer 复查返回 `No issues`，确认之前的溢出风险已解决，attack-move 语义、迷雾、AI 和文档仍保持一致；该 reviewer 未运行本地测试、构建或静态检查。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `0dc94bbb86cc843d75540c3f259b1cc59fde2a5d`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28747360775`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.9-main-0dc94bbb86cc-run28747360775-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28747360775/`，缓存目录大小 `100K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=0dc94bbb86cc843d75540c3f259b1cc59fde2a5d`、`runId=28747360775`、`runAttempt=1`、`version=v4.9`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互或本地静态检查；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，恢复后的 `AMOV` 按钮在真机触摸尺寸、1366 固定场景缩放和较窄设备 aspect-fill 显示下的实际手感仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续做航母 CAP / 巡逻、航母护航行为、Sonar Buoy 升级、终局攻势提示深化或更多地图目标，但这些不属于 v4.9。

### v4.10 / AMOV 终局目标面板

日期：2026-07-06

核心变更：

- `AMOV` armed 且当前任务阶段为 `Destroy Red HQ` 时，选择信息面板现在会在 Red HQ 满足 `playerKnownEnemyHQ()` 的同一合法认知边界下显示终局目标摘要。
- 终局目标摘要保持 4 行：选中玩家存活机动作战单位数量、Red HQ 当前 / 最大 HP、最近选中作战单位到 Red HQ 的 approximate 直线距离或 `Select combat units`、以及 `Tap map to push formation`。
- Red HQ 未知或非终局阶段时，`AMOV` armed 面板保持通用 attack-move 文案，不显示隐藏 HQ 的 HP、位置、距离或路线。
- 本轮只新增选择面板文案 helper，没有改变 `handleHudAction(.attackMove)`、`issueAttackMoveOrder(...)`、地图点击下令、编队、沿途交战、AI、战斗、胜负、迷雾、潜艇侦测或支援技能。
- README、flow、flowchart 和 v4.10 Agent A 提示词已同步当前真实行为，未宣称自动攻击、路径距离、ETA、新任务奖励、新 AI 能力或 HUD 重做。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.10（AMOV终局目标面板）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查或本机构建作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`203858e03e2ce7bbd1a57863c440eb67cca23dce`，commit subject 为 `v4.10: 增强AMOV终局目标面板`。
- diff reviewer 返回 `No issues`，确认未发现迷雾泄露、AMOV 命令语义改变、README / flow 夸大或明显 Swift 编译风险；该 reviewer 未运行本地测试、构建或静态检查。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `203858e03e2ce7bbd1a57863c440eb67cca23dce`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28760150087`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.10-main-203858e03e2c-run28760150087-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28760150087/`，缓存目录大小 `100K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=203858e03e2ce7bbd1a57863c440eb67cca23dce`、`runId=28760150087`、`runAttempt=1`、`version=v4.10`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试或本地静态检查；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，终局 Red HQ 已知 / 未知时 `AMOV` armed 面板切换、nearest approximate 距离在真实地图尺度下是否足够可读、以及玩家点击地图推进时的终局操作节奏仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续做航母 CAP / 巡逻、航母护航行为、Sonar Buoy 升级、终局攻势提示深化或更多地图目标，但这些不属于 v4.10。

### v4.11 / 航母甲板状态面板

日期：2026-07-06

核心变更：

- 单选 Carrier 时，选择信息面板现在用专用行显示 `Deck builds Helicopter/Fighter`，明确既有甲板空军生产能力。
- 单选 Carrier 时，选择信息面板现在显示 `Rally set` 或 `Rally unset`，并保留当前 Carrier 队列状态：无队列显示 `Queue idle`，有队列显示 `Queue <shortCode> <remaining>s` 和额外排队数。
- Carrier 的 HP、攻击 / 射程 / 视野、ASW attack / sonar 信息仍沿用现有选择面板链路；`selectionCapabilityInfoLine(for:)` 仍统一追加到攻击信息行。
- 本轮只增强 Carrier 单选 HUD 文案，没有改变 `EntityKind.canProduce(_:)`、`productionSource(for:faction:)`、`queueBuild(...)`、`updateBuildOrders(dt:)`、出机点、deck-launch 反馈、rally 执行、AI、战斗、迷雾、潜艇侦测、支援技能、任务或胜负。
- README、flow、flowchart 和 v4.11 Agent A 提示词已同步当前真实行为，未宣称新增生产系统、自动巡逻、CAP、AI 新能力或新单位。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.11（航母甲板状态面板）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`5427a7dd1c9d5b763b636e08d4d82a03414e943e`，commit subject 为 `v4.11: 增强航母甲板状态面板`。
- diff reviewer 返回 `No issues`，确认只增强 Carrier 单选 selection info，未误改生产、rally、AI、战斗或迷雾路径，Carrier ASW / sonar 信息仍会追加，文档未夸大，且未发现明显 Swift 编译风险；该 reviewer 未运行本地测试、构建或静态检查。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `5427a7dd1c9d5b763b636e08d4d82a03414e943e`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28760524538`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.11-main-5427a7dd1c9d-run28760524538-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28760524538/`，缓存目录大小 `100K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=5427a7dd1c9d5b763b636e08d4d82a03414e943e`、`runId=28760524538`、`runAttempt=1`、`version=v4.11`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，Carrier 单选面板在实际 HUD 宽度下的 `Deck builds Helicopter/Fighter`、`Rally set/unset` 与队列文案可读性仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续做航母 CAP / 巡逻、航母护航行为、Sonar Buoy 升级、终局攻势提示深化或更多地图目标，但这些不属于 v4.11。

### v4.12 / 海岸据点任务摘要

日期：2026-07-06

核心变更：

- `Secure Coast` 任务详情现在在总进度之外显示 operational player coastal assets 的分项摘要，例如 `SY1 SON0 CB1`。
- 新增 `coastalAssetBreakdown(for:)`，用同一口径统计指定阵营、存活、已完工 operational 的 Shipyard、Sonar Buoy 和 Coastal Battery。
- `coastalAssetCount(for:)` 现在复用分项统计并返回三项总和，`.secureCoast` 完成条件仍是任意 2 个 operational coastal assets，不要求三类各一个。
- `missionReward(for: .secureCoast)` 仍为 `$600`，`completedMissionStages` 防重复发奖、任务顺序、完成消息和胜负逻辑不变。
- README、flow、flowchart 和 v4.12 Agent A 提示词已同步当前真实行为，未宣称新增任务系统、新奖励、新建筑能力、AI 新能力或海岸资产新规则。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.12（海岸据点任务摘要）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`2869abc41ae8dcb28cfc7046585c40bf4ea0033e`，commit subject 为 `v4.12: 增强海岸据点任务摘要`。
- diff reviewer 返回 `No issues`，确认 Secure Coast 完成条件仍是 `coastalAssetCount(for: .player) >= 2`，分项计数只统计指定 faction、存活、operational 的三类海岸资产，奖励、任务顺序、AI、建造、战斗、迷雾路径未改，文档未夸大，且未发现明显 Swift 编译风险；该 reviewer 未运行本地测试、构建或静态检查。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `2869abc41ae8dcb28cfc7046585c40bf4ea0033e`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28760867129`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.12-main-2869abc41ae8-run28760867129-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28760867129/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=2869abc41ae8dcb28cfc7046585c40bf4ea0033e`、`runId=28760867129`、`runAttempt=1`、`version=v4.12`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，`Secure Coast` 任务详情在不同 HUD 宽度下的 `SY` / `SON` / `CB` 摘要可读性，以及任意 2 个已完工海岸资产完成任务的玩家理解度，仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续做航母 CAP / 巡逻、航母护航行为、Sonar Buoy 升级、终局攻势提示深化或更多地图目标，但这些不属于 v4.12。

### v4.13 / 支援按钮资产提示

日期：2026-07-06

核心变更：

- `SCAN`、`REPR`、`AIRS` 和 `BARR` 的底部 HUD subtitle 现在按冷却秒数、`need asset`、价格的优先级显示状态。
- 新增 `supportButtonSubtitle(for:)`，缺资产提示复用 `hasOperationalSupportAsset(for:faction:)` 的真实 operational asset 口径。
- 资金不足但资产满足且未冷却时仍显示价格；点击后仍由 `supportIssue(for:faction:)` 按原顺序处理冷却、资金和资产提示。
- 本轮只增强支援按钮可读性，没有改变支援技能费用、冷却、资产需求、执行效果、pending support、denied marker、AI、迷雾、潜艇暴露、维修、伤害、任务或胜负。
- README、flow、flowchart 和 v4.13 Agent A 提示词已同步当前真实行为，未宣称按钮禁用、灰化、资金状态提示或新支援系统。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.13（支援按钮资产提示）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`18abd75c3a634dd422c66f00600b4793571c389c`，commit subject 为 `v4.13: 增强支援按钮资产提示`。
- diff reviewer 返回 `No issues`，确认本轮只改支援 HUD subtitle，冷却优先于缺资产，缺资产复用 `hasOperationalSupportAsset`，不检查资金，未改变 `supportIssue`、执行、AI 或迷雾路径，文档未夸大为禁用按钮；该 reviewer 未运行本地测试、构建或静态检查。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `18abd75c3a634dd422c66f00600b4793571c389c`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28763108746`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.13-main-18abd75c3a63-run28763108746-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28763108746/`，缓存目录大小 `100K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=18abd75c3a634dd422c66f00600b4793571c389c`、`runId=28763108746`、`runAttempt=1`、`version=v4.13`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，支援按钮在实际设备 HUD 宽度下显示 `need asset` 的可读性，以及四个支援按钮在资产缺失 / 冷却 / 可用三态之间切换的触感，仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续做航母 CAP / 巡逻、航母护航行为、Sonar Buoy 升级、终局攻势提示深化或更多地图目标，但这些不属于 v4.13。

### v4.14 / 海岸资产职责面板

日期：2026-07-06

核心变更：

- 单选 Shipyard、Sonar Buoy 或 Coastal Battery 时，选择信息面板现在显示对应海岸资产职责摘要。
- Shipyard 显示 `Builds BB/SUB/CV`，operational 时同一行附带短队列 / rally 状态；这只是文案压缩，不改变生产来源、队列、rally 或 AI。
- Sonar Buoy 显示 `Coastal sonar  No SCAN`，继续明确它不是 `SCAN` 支援资产；Coastal Battery 显示 `Coastal anti-ship  No sonar`，继续明确它不提供声呐。
- 新增 `Secure Coast: counted/pending/not counted` 单体状态；只有 Blue 存活且 operational 的三类海岸资产显示 counted，未完工 Blue 显示 pending，非 Blue 显示 not counted。
- 本轮只增强 selection info 文案，没有改变 `Secure Coast` 完成条件、任务奖励、`coastalAssetBreakdown(for:)`、建造、生产、sonar、战斗、支援、AI、迷雾、胜负或 HUD 布局。
- README、flow、flowchart 和 v4.14 Agent A 提示词已同步当前真实行为，未宣称新增建筑能力、新任务系统、新奖励、新 AI 能力或新 sonar / combat 规则。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.14（海岸资产职责面板）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`7a3c320bb40dcabe29a321d5caf2a5ce4858c69a`，commit subject 为 `v4.14: 增强海岸资产职责面板`。
- diff reviewer 返回 `No issues`，确认单选 Shipyard / Sonar Buoy / Coastal Battery 显示职责和 `Secure Coast` 状态，未改任务计数、建造、生产、sonar、战斗、支援、AI 或迷雾，Shipyard 队列仍可读，Sonar Buoy 保留 `No SCAN`，Coastal Battery 保留 `No sonar`，文档未夸大；该 reviewer 未运行本地测试、构建或静态检查。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `7a3c320bb40dcabe29a321d5caf2a5ce4858c69a`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28764079979`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.14-main-7a3c320bb40d-run28764079979-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28764079979/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=7a3c320bb40dcabe29a321d5caf2a5ce4858c69a`、`runId=28764079979`、`runAttempt=1`、`version=v4.14`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，三类海岸资产单选面板在真实设备 HUD 宽度下的短文案可读性，以及 `counted/pending/not counted` 对玩家的理解度，仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续做支援目标面板资产状态、集结点 pending 摘要、航母生产来源提示、航母 CAP / 巡逻、航母护航行为或更多地图目标，但这些不属于 v4.14。

### v4.15 / 集结点 pending 面板摘要

日期：2026-07-06

核心变更：

- 玩家点击 `RLY` 并进入 rally pending 后，选择信息面板现在显示 `RALLY POINT` 专用摘要。
- 摘要显示当前 `selectedPlayerRallyFactories()` 来源数量、按 `rallyDomain(for:)` 计算的 `Land` / `Air` / `Naval` 类型数量、已有 rally point 的 set/unset 数量，以及 `Tap map to set rally` 操作提示。
- 本轮只读现有选择和 `rallyPoint` 状态，没有改变 `selectedPlayerRallyFactories()`、`handleHudAction(.setRally)`、`handleWorldTap(at:)`、`setRallyPoint(to:for:)`、`rallyDomain(for:)`、生产来源、出兵、AI、移动路径、按钮布局或 pending 优先级。
- README、flow、flowchart 和 v4.15 Agent A 提示词已同步当前真实行为，未宣称 rally 合法性变化、生产系统变化、AI 新能力或移动路径变化。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.15（集结点pending面板摘要）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`7c076ecc58e7d60d0b588115ccd970c383522074`，commit subject 为 `v4.15: 增强集结点pending面板摘要`。
- diff reviewer 返回 `No issues`，确认 `RLY` pending 面板显示 title、sources、land/air/naval、set/unset 和 tap map 提示，来源口径复用 `selectedPlayerRallyFactories()`，类型复用 `rallyDomain(for:)`，未改变 rally 执行、生产、AI、路径或按钮布局，construction/support/AMOV pending 未被错误覆盖，文档未夸大；该 reviewer 未运行本地测试、构建或静态检查。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `7c076ecc58e7d60d0b588115ccd970c383522074`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28764856393`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.15-main-7c076ecc58e7-run28764856393-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28764856393/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=7c076ecc58e7d60d0b588115ccd970c383522074`、`runId=28764856393`、`runAttempt=1`、`version=v4.15`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，`RLY` pending 面板在真实设备 HUD 宽度下的 land/air/naval 与 set/unset 文案可读性，以及多来源 rally 设置时的触感，仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续做支援目标面板资产状态、航母生产来源提示、航母 CAP / 巡逻、航母护航行为、Sonar Buoy 升级或更多地图目标，但这些不属于 v4.15。

### v4.16 / 支援目标面板资产状态

日期：2026-07-06

核心变更：

- 玩家点击 `SCAN`、`REPR`、`AIRS` 或 `BARR` 并进入 support pending 后，选择信息面板的资产行现在显示真实资产状态。
- 资产满足时显示 `Asset ready: HQ/RAD`、`Asset ready: HQ/MECH`、`Asset ready: AF/CV` 或 `Asset ready: BB/CV`；资产不满足时显示对应 `Need ...` 文案。
- 资产状态复用 `hasOperationalSupportAsset(for:faction:)` 的现有 operational asset 口径，不在 HUD helper 中重写资产搜索规则。
- 本轮只增强 pending support 目标面板的只读文案，没有改变 `supportIssue`、支援费用、冷却、资产需求、`selectSupportPower`、`executeSupportPower`、AI、迷雾、潜艇暴露、支援效果、pending 行为或按钮 subtitle / layout。
- README、flow、flowchart 和 v4.16 Agent A 提示词已同步当前真实行为，未宣称新增支援能力、资产需求变化、按钮禁用、费用变化、冷却变化或 AI 新能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.16（支援目标面板资产状态）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`54c51214312ea85426f89a0f82fffeb8daff2183`，commit subject 为 `v4.16: 增强支援目标面板资产状态`。
- diff reviewer 返回 `No issues`，确认 support pending 面板资产行通过 `hasOperationalSupportAsset(for:faction:)` 判断并显示 `Asset ready` / `Need`，未改变 `supportIssue`、费用、冷却、资产需求、`selectSupportPower`、`executeSupportPower`、AI、fog、submarine reveal、support effects、pending 行为或按钮 subtitle / layout，文档未夸大；该 reviewer 未运行本地测试、构建或静态检查。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `54c51214312ea85426f89a0f82fffeb8daff2183`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28765877621`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.16-main-54c51214312e-run28765877621-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28765877621/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=54c51214312ea85426f89a0f82fffeb8daff2183`、`runId=28765877621`、`runAttempt=1`、`version=v4.16`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，support pending 面板在真实设备 HUD 宽度下的 `Asset ready` / `Need` 文案可读性，以及支援进入 pending 后资产状态与按钮 subtitle 的一致理解，仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续做航母生产来源提示、航母 CAP / 巡逻、航母护航行为、Sonar Buoy 升级、终局攻势提示深化或更多地图目标，但这些不属于 v4.16。

### v4.17 / 空军生产按钮来源提示

日期：2026-07-06

核心变更：

- `HELI` 和 `JET` 底部按钮 subtitle 现在显示当前实际空军生产来源。
- 当 `productionSource(for:faction:)` 选择 Airfield 时显示 `AF $...`，选择 Carrier 时显示 `CV $...`；没有 operational Airfield 或 Carrier 时显示 `need AF/CV`。
- 其他生产按钮 subtitle 保持 `$<cost>`，没有新增 land / naval 来源提示。
- 本轮只增强 HUD 只读文案，没有改变 `queueBuild`、`productionSource`、`BuildOrder`、费用、建造时间、资金检查、队列排序、AI 生产、Carrier launch、rally point、支援、迷雾、任务或按钮布局。
- README、flow、flowchart 和 v4.17 Agent A 提示词已同步当前真实行为，未宣称新增生产规则、按钮禁用、队列变化、新单位或 AI 新能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.17（空军生产按钮来源提示）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`8beff04b44ad98a71e3961df8527d9721764b80e`，commit subject 为 `v4.17: 增强空军生产按钮来源提示`。
- diff reviewer 返回 `No issues`，确认 `HELI` / `JET` subtitle 通过 `productionSource(for:faction:)` 显示 `AF` / `CV` 来源或 `need AF/CV`，其他 build subtitle 仍显示价格，未改变 `queueBuild`、`productionSource`、`BuildOrder`、AI、支援、fog、任务、Carrier launch、rally 或按钮布局，文档未夸大；该 reviewer 未运行本地测试、构建或静态检查。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `8beff04b44ad98a71e3961df8527d9721764b80e`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28766534937`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.17-main-8beff04b44ad-run28766534937-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28766534937/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=8beff04b44ad98a71e3961df8527d9721764b80e`、`runId=28766534937`、`runAttempt=1`、`version=v4.17`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，`HELI` / `JET` subtitle 在真实设备 HUD 宽度下显示 `AF $...`、`CV $...` 和 `need AF/CV` 的可读性，以及选中 Carrier 或 Airfield 后来源提示随选择变化的玩家理解度，仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续做航母 CAP / 巡逻、航母护航行为、Sonar Buoy 升级、终局攻势提示深化或更多地图目标，但这些不属于 v4.17。

### v4.18 / 高价值海军护航状态面板

日期：2026-07-06

核心变更：

- 玩家单选 Carrier 时，选择信息面板现在在 deck 行显示 `Deck HEL/JET  Escort x/2`，并继续保留 rally set/unset 与 queue 状态。
- 玩家单选 Battleship 时，移动信息行现在显示 `Escort x/1`，HP、攻击 / 射程 / 视野、移动 / domain 和老兵信息仍保留。
- 新增只读护航统计 helper：统计同阵营、存活、operational、非结构、可攻击、非当前实体、非 Battleship / Carrier、距离不超过 620 的附近单位。
- 本轮只增强 HUD 只读文案，没有改变 Red AI 高价值海军护航门槛、attack-move wave、reservation、玩家命令、移动、战斗、生产、Carrier launch、rally point、支援、迷雾、任务、胜负或 HUD 布局。
- README、flow、flowchart 和 v4.18 Agent A 提示词已同步当前真实行为，未宣称自动护航、CAP、巡逻、战斗加成、AI 行为变化或新命令。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.18（高价值海军护航状态面板）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`558af7b46d7f876607d57ba223af5869f2ee96aa`，commit subject 为 `v4.18: 增强高价值海军护航状态面板`。
- diff reviewer 返回 `No issues`，确认 Carrier 单选显示 `Deck HEL/JET  Escort x/2` 且 rally / queue 保留，Battleship 单选追加 `Escort x/1` 且核心信息仍可读，escort helper 是只读统计，未触碰 AI wave、玩家命令、战斗、生产、支援、fog、任务或 HUD 布局，文档未夸大；该 reviewer 未运行本地测试、构建或静态检查。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `558af7b46d7f876607d57ba223af5869f2ee96aa`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28767124714`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.18-main-558af7b46d7f-run28767124714-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28767124714/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=558af7b46d7f876607d57ba223af5869f2ee96aa`、`runId=28767124714`、`runAttempt=1`、`version=v4.18`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，Carrier / Battleship 单选面板在真实设备 HUD 宽度下显示 `Escort x/y` 的可读性，以及玩家对护航状态只是只读提示而非自动护航命令的理解度，仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续做航母 CAP / 巡逻、航母护航命令、Sonar Buoy 升级、终局攻势提示深化或更多地图目标，但这些不属于 v4.18。

### v4.19 / 高价值海军护航半径圈

日期：2026-07-06

核心变更：

- 玩家选中 operational Carrier 或 Battleship 时，场景中现在显示独立的暖色护航半径圈，对应高价值海军单位的 620 护航统计范围。
- 多选多个玩家高价值海军单位时，可同时显示多个护航半径圈；取消选择或单位不再满足条件时自动隐藏。
- 新增独立 `escortCoverageNode`，与声呐覆盖圈分离；声呐显示规则、潜艇侦测、护航计数口径和选择状态刷新链路保持原语义。
- 本轮只增加选中态可视化提示，没有改变 Red AI 高价值海军护航门槛、attack-move wave、reservation、玩家命令、移动、战斗、生产、Carrier launch、rally point、支援、迷雾、任务、胜负或 HUD 布局。
- README、flow、flowchart 和 v4.19 Agent A 提示词已同步当前真实行为，未宣称自动护航、CAP、巡逻、侦测加成、战斗加成、AI 行为变化或新命令。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.19（高价值海军护航半径圈）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`9c94c42a3e290d6c2b88c492d703299577bf7961`，commit subject 为 `v4.19: 增强高价值海军护航半径圈`。
- diff reviewer 返回 `No issues`，确认暖色护航半径圈只在玩家选中 operational Carrier / Battleship 时显示，使用独立 `escortCoverageNode`，未改变 sonar、escort count、AI、玩家命令、战斗、生产、支援、fog、任务或 HUD 文案，文档未夸大；该 reviewer 曾误运行一次 `git diff --check --quiet` 且无输出，本轮不把该命令作为验证依据。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `9c94c42a3e290d6c2b88c492d703299577bf7961`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28767811686`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.19-main-9c94c42a3e29-run28767811686-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28767811686/`，缓存目录大小 `100K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=9c94c42a3e290d6c2b88c492d703299577bf7961`、`runId=28767811686`、`runAttempt=1`、`version=v4.19`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，Carrier / Battleship 护航半径圈在真实设备 HUD 和战场缩放下的可读性，以及多个半径圈与声呐圈同时显示时的视觉区分，仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续做航母 CAP / 巡逻、航母护航命令、Sonar Buoy 升级、终局攻势提示深化或更多地图目标，但这些不属于 v4.19。

### v4.20 / 多选高价值海军护航摘要

日期：2026-07-06

核心变更：

- 玩家多选或框选包含 Carrier / Battleship 的编队时，选择信息面板现在显示只读高价值海军护航满足摘要。
- 摘要按每艘被选中的高价值海军逐个判断自身护航需求：Carrier 需要 2 个 escort，Battleship 需要 1 个 escort；满足数显示为 `HV Navy x/y escorted`，不足时追加 `Need n`。
- 摘要复用 `highValueNavalEscortRequirement(for:)` 与 `nearbyNavalEscortCount(for:)`，继续使用 620 护航半径和既有 escort 口径，没有复制或分叉统计规则。
- 多选面板仍保持 `Holding ...` 和 `Attack move ...` 状态优先；没有 HOLD / AMOV 状态且存在高价值海军时才用护航摘要替代老兵分布行。
- 本轮只增强 HUD 只读文案，没有改变 Red AI 高价值海军护航门槛、attack-move wave、reservation、玩家命令、移动、战斗、生产、Carrier launch、rally point、支援、迷雾、声呐、护航半径圈、任务或胜负。
- README、flow、flowchart 和 v4.20 Agent A 提示词已同步当前真实行为，未宣称自动护航、CAP、巡逻、follow、侦测加成、战斗加成、AI 行为变化或新命令。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.20（多选高价值海军护航摘要）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`707532f3b7eb80d7bf7dfe355ab7e234e13554a9`，commit subject 为 `v4.20: 增强多选高价值海军护航摘要`。
- diff reviewer 返回 `No issues`，确认当前 diff 只新增多选高价值海军护航摘要和必要文档，HOLD / AMOV 优先级不回归，摘要逐个 Carrier / Battleship 复用现有 `nearbyNavalEscortCount` 和 `highValueNavalEscortRequirement`，未改变 AI、命令、战斗、生产、支援、fog、sonar 或 escort coverage；该 reviewer 未运行本地测试、构建或静态检查。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `707532f3b7eb80d7bf7dfe355ab7e234e13554a9`。
- GitHub Actions：run `28768399462`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.20-main-707532f3b7eb-run28768399462-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28768399462/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=707532f3b7eb80d7bf7dfe355ab7e234e13554a9`、`runId=28768399462`、`runAttempt=1`、`version=v4.20`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备 HUD 宽度下 `HV Navy x/y escorted  Need n` 文案的可读性，以及多选同时含 HOLD / AMOV 状态时玩家是否理解护航摘要被战术状态优先隐藏，仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续做航母 CAP / 巡逻、航母护航命令、Sonar Buoy 升级、终局攻势提示深化或更多地图目标，但这些不属于 v4.20。

### v4.21 / 海军生产按钮来源提示

日期：2026-07-06

核心变更：

- `SHIP`、`SUB` 和 `CV` 底部生产按钮 subtitle 现在显示当前实际海军生产来源。
- 当 `productionSource(for:faction:)` 找到 operational Shipyard 时显示 `SY $...`；没有 operational Shipyard 可生产对应海军单位时显示 `need SY`。
- `HELI` / `JET` 继续显示 `AF $...`、`CV $...` 或 `need AF/CV`；陆军生产按钮仍显示 `$<cost>`。
- 本轮只增强 HUD 只读文案，没有改变 `queueBuild`、`productionSource`、`canQueueBuild`、`BuildOrder`、费用、建造时间、资金检查、队列排序、AI 生产、Shipyard、Carrier、rally point、支援、迷雾、任务、胜负或按钮布局。
- README、flow、flowchart 和 v4.21 Agent A 提示词已同步当前真实行为，未宣称新增生产来源、按钮禁用、队列变化、新海军能力、AI 行为变化或任务变化。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.21（海军生产按钮来源提示）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`f8fedd378dc24d2441ed17210a8ed30b3c8ccf8e`，commit subject 为 `v4.21: 增强海军生产按钮来源提示`。
- diff reviewer 返回 `No issues`，确认当前 diff 只扩展 `SHIP` / `SUB` / `CV` subtitle 为 `SY $cost` 或 `need SY`，复用 `productionSource`，未改变 `queueBuild`、`productionSource`、`BuildOrder`、AI、生产规则、支援、fog、任务或按钮布局，`HELI` / `JET` 与陆军按钮不回归，文档未夸大；该 reviewer 未运行本地测试、构建或静态检查。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `f8fedd378dc24d2441ed17210a8ed30b3c8ccf8e`。
- GitHub Actions：run `28769017078`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.21-main-f8fedd378dc2-run28769017078-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28769017078/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=f8fedd378dc24d2441ed17210a8ed30b3c8ccf8e`、`runId=28769017078`、`runAttempt=1`、`version=v4.21`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备 HUD 宽度下 `SY $...` 和 `need SY` 在 `SHIP` / `SUB` / `CV` subtitle 中的可读性，以及玩家对该提示只是来源提示而非按钮禁用的理解度，仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续做航母 CAP / 巡逻、航母护航命令、Sonar Buoy 升级、终局攻势提示深化或更多地图目标，但这些不属于 v4.21。

### v4.22 / 声呐选中面板潜艇接触数

日期：2026-07-06

核心变更：

- 玩家单选 active sonar sensor 时，选择信息面板现在显示 sonar range 和该 sensor 范围内已知敌方潜艇 contact 数，文案为 `Sonar <range> Ctc <count>`。
- contact count 只统计敌方、存活、kind 为 Submarine，且 `isKnownToFaction(..., observer: .player)` 已成立、距离不超过该 sensor `sonarRange(for:)` 的目标。
- 统计 helper 继续复用 `isActiveSonarSensor(_:)`，未完工 Sonar Buoy 不显示 contacts；非玩家 sensor 保留原 `Sonar <range>` 文案，避免混用玩家观测口径。
- 本轮只增强 HUD 只读文案，没有改变 `isKnownToFaction`、`isSubmarineDetected`、`sonarRange`、`revealedUntil`、`visibleTiles`、`exploredTiles`、`supportRevealTiles`、声呐覆盖圈、支援、AI、战斗、目标合法性、任务或胜负。
- README、flow 和 v4.22 Agent A 提示词已同步当前真实行为；`flowchart.md` 现有 HUD 节点已覆盖「选择/反潜/声呐信息」，本轮未强行改图。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/prompt/v4（海军航母）/v4.22（声呐选中面板潜艇接触数）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`8f04d68b05435273319f9eb6c240ab4805c4537a`，commit subject 为 `v4.22: 显示声呐潜艇接触数`。
- diff reviewer 返回 `No issues`，确认 contact count 只统计 enemy live submarine，必须经过 `isKnownToFaction(..., observer: .player)` 和选中 sensor 的 `sonarRange(for:)`，未写入 `revealedUntil`、fog、AI、combat、support 或 targeting 状态，文档未夸大；该 reviewer 未运行本地测试、构建或静态检查。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `8f04d68b05435273319f9eb6c240ab4805c4537a`。
- GitHub Actions：run `28769815270`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.22-main-8f04d68b0543-run28769815270-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28769815270/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=8f04d68b05435273319f9eb6c240ab4805c4537a`、`runId=28769815270`、`runAttempt=1`、`version=v4.22`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备 HUD 宽度下 `Sonar 340 Ctc n` 文案的可读性，以及已知 / 未知敌方潜艇不会被 contact count 泄露的实战场景，仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续做航母 CAP / 巡逻、航母护航命令、Sonar Buoy 升级、终局攻势提示深化或更多地图目标，但这些不属于 v4.22。

### v4.23 / Mechanic 维修选择反馈

日期：2026-07-06

核心变更：

- 玩家单选 Mechanic 时，选择信息面板现在显示自动维修范围和范围内己方受损可修目标数，文案为 `Repair 95  Damaged n`。
- 玩家选中 Mechanic 时，战场显示独立绿色维修范围圈；多选多个玩家 Mechanic 时可同时显示多个圈。
- 新增 `repairCoverageNode`，与 `sonarCoverageNode` 和 `escortCoverageNode` 分离；范围圈只由选择状态派生，未选中、敌方 Mechanic、非 Mechanic 不显示。
- 将 Mechanic 自动维修范围和维修速度抽为私有常量，数值仍为范围 95、每秒 22；`updateRepair(dt:)` 仍保持同阵营、存活、非自身、受损目标的最近目标选择与 `< 95` 范围语义。
- 本轮只增强 HUD / selection-derived visual，没有改变 Field Repair 支援、AI 生产 / 回修 / `REPR` 评分、移动、战斗、迷雾、潜艇侦测、声呐、护航、任务、胜负或 `SKRM` 重置。
- README、flow、flowchart 和 v4.23 Agent A 提示词已同步当前真实行为，未宣称新增手动维修命令、维修升级、AI 新策略或规则变化。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.23（Mechanic维修选择反馈）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`dd2524d3c4c78af1531cf79246d5dbb078f7ab9c`，commit subject 为 `v4.23: 增强Mechanic维修选择反馈`。
- diff reviewer 返回 `No issues`，确认 `updateRepair` 行为保持范围 95、维修量 22/s、候选过滤和 `<` 比较语义；damaged count 只读且与候选口径一致；维修范围圈只在选中玩家 Mechanic 时显示，未影响 fog、AI、support、combat 或 targeting；文档未夸大为手动维修或规则变化。该 reviewer 未运行本地测试、构建或静态检查。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `dd2524d3c4c78af1531cf79246d5dbb078f7ab9c`。
- GitHub Actions：run `28770957347`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.23-main-dd2524d3c4c7-run28770957347-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28770957347/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=dd2524d3c4c78af1531cf79246d5dbb078f7ab9c`、`runId=28770957347`、`runAttempt=1`、`version=v4.23`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备 HUD 宽度下 `Repair 95  Damaged n` 文案可读性、多个 Mechanic 范围圈显示、取消选择 / 死亡 / `SKRM` 后范围圈不残留，以及 damaged count 随距离和 HP 变化，仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续做航母 CAP / 巡逻、航母护航命令、Sonar Buoy 升级、终局攻势提示深化或更多地图目标，但这些不属于 v4.23。

### v4.24 / 受损机动单位维修来源提示

日期：2026-07-06

核心变更：

- 玩家单选受损、存活、己方、非结构、非 Mechanic 的机动单位时，选择信息面板现在显示最近己方存活 Mechanic 的维修来源提示。
- 范围内显示 `MECH in range`；没有存活己方 Mechanic 时显示 `Need MECH`；有 Mechanic 但不在自动维修范围内时显示 `Need MECH  <distance>`。
- 提示只在没有 Submarine、Mechanic、Carrier、AMOV 或 HOLD 等更高优先级状态时显示，避免覆盖潜艇状态、Mechanic 自身维修摘要、航母专用面板和战术命令状态。
- 新增最近己方 Mechanic 距离和受损单位维修来源的纯查询 helper，只读取同阵营、存活、kind 为 Mechanic 的实体位置。
- 本轮只增强 HUD 只读文案，没有改变 `updateRepair(dt:)`、`mechanicRepairRange = 95`、`mechanicRepairPerSecond = 22`、维修目标选择、Field Repair 支援、AI、移动、战斗、迷雾、声呐、护航、任务、胜负或 `SKRM` 重置。
- README、flow、flowchart 和 v4.24 Agent A 提示词已同步当前真实行为，未宣称新增手动维修、自动寻路回修、维修升级或 AI 新能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.24（受损机动单位维修来源提示）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`93942178f4a8c7fc5f608a4617f38bae161a4596`，commit subject 为 `v4.24: 增强受损单位维修来源提示`。
- diff reviewer 返回 `No issues`，确认提示只在玩家己方、存活、受损、非结构、非 Mechanic 单选机动单位显示；Submarine / Mechanic / Carrier / AMOV / HOLD 不被覆盖；最近 Mechanic 查询只读、同阵营、存活、kind 为 Mechanic，并用 `distance < mechanicRepairRange` 判断范围内；未改变 `updateRepair`、AI、Field Repair、移动、战斗、迷雾或任务；文档未夸大。该 reviewer 未运行本地测试、构建或静态检查。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `93942178f4a8c7fc5f608a4617f38bae161a4596`。
- GitHub Actions：run `28772435918`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.24-main-93942178f4a8-run28772435918-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28772435918/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=93942178f4a8c7fc5f608a4617f38bae161a4596`、`runId=28772435918`、`runAttempt=1`、`version=v4.24`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备 HUD 宽度下 `MECH in range` / `Need MECH <distance>` 文案可读性、满血单位不显示提示、AMOV / HOLD 优先级，以及距离跨过 95 边界时的提示变化，仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续做航母 CAP / 巡逻、航母护航命令、Sonar Buoy 升级、终局攻势提示深化或更多地图目标，但这些不属于 v4.24。

### v4.25 / 支援按钮具体缺失资产提示

日期：2026-07-06

核心变更：

- 支援技能按钮在无冷却但缺少 operational asset 时，不再显示泛化 `need asset`，而是显示具体缺失资产短码。
- `SCAN` 显示 `need HQ/RAD`，`REPR` 显示 `need HQ/MECH`，`AIRS` 显示 `need AF/CV`，`BARR` 显示 `need BB/CV`。
- 缺资产短码复用 `supportAssetRequirementLabel(for:)`，与支援 pending 目标面板的 `Asset ready` / `Need` 口径保持一致。
- 支援按钮仍保持冷却秒数优先，资产满足时仍显示价格。
- 本轮只增强 HUD 只读文案，没有改变 `supportIssue(for:faction:)`、`hasOperationalSupportAsset(for:faction:)`、`executeSupportPower(...)`、支援费用、冷却、半径、效果、AI、pending、目标合法性、任务或胜负。
- README、flow、flowchart 和 v4.25 Agent A 提示词已同步当前真实行为，未宣称新增支援资产、按钮禁用、AI 行为变化或支援规则变化。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.25（支援按钮具体缺失资产提示）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`493e1e883205445e753eb6ef3a31d7872816282b`，commit subject 为 `v4.25: 支援按钮具体缺失资产提示`。
- diff reviewer 返回 `No issues`，确认 `supportButtonSubtitle(for:)` 保持冷却优先，缺资产分支复用 `supportAssetRequirementLabel(for:)`，价格 fallback 保持不变，未修改 `supportIssue`、`hasOperationalSupportAsset`、`executeSupportPower`、AI、费用、冷却或效果，README / flow / flowchart 未夸大范围。该 reviewer 未运行本地测试、构建或静态检查。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `493e1e883205445e753eb6ef3a31d7872816282b`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28775057730`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.25-main-493e1e883205-run28775057730-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28775057730/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=493e1e883205445e753eb6ef3a31d7872816282b`、`runId=28775057730`、`runAttempt=1`、`version=v4.25`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备 HUD 宽度下 `need HQ/RAD`、`need HQ/MECH`、`need AF/CV`、`need BB/CV` 的可读性，以及支援按钮冷却 / 缺资产 / 价格三种状态切换，仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续做航母 CAP / 巡逻、航母护航命令、Sonar Buoy 升级、终局攻势提示深化或更多地图目标，但这些不属于 v4.25。

### v4.26 / 单选高价值海军护航缺口文案

日期：2026-07-06

核心变更：

- 玩家单选 Carrier 或 Battleship 时，选择信息面板的护航行现在直接显示护航是否达标。
- Carrier 达标时显示 `Escort x/2 OK`，不足时显示 `Escort x/2 Need n`。
- Battleship 达标时显示 `Escort x/1 OK`，不足时显示 `Escort x/1 Need n`。
- 缺口 `n` 由 `max(0, requirement - nearby)` 得出，并继续复用 `highValueNavalEscortRequirement(for:)` 和 `nearbyNavalEscortCount(for:)` 的既有口径。
- 本轮只增强单选 HUD 只读文案，没有改变多选高价值海军护航摘要、escort radius ring、Red AI 护航门槛、attack-move wave、玩家命令、移动、战斗、生产、支援、迷雾、任务、胜负或 `SKRM` 重置。
- README、flow 和 v4.26 Agent A 提示词已同步当前真实行为；`flowchart.md` 现有 HUD 节点已覆盖高价值海军护航状态 / 半径圈 / 多选摘要，本轮未强行改图。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/prompt/v4（海军航母）/v4.26（单选高价值海军护航缺口文案）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`e4a5aa0bdff469ddeddfe69fea4ce8dc2a2a7272`，commit subject 为 `v4.26: 单选高价值海军护航缺口文案`。
- diff reviewer 返回 `No issues`，确认 `highValueNavalEscortLine(for:)` 复用 `highValueNavalEscortRequirement(for:)` 和 `nearbyNavalEscortCount(for:)`，非 Carrier / Battleship 仍返回 `nil`，满足显示 `OK`，不足显示 `Need n`；未修改多选摘要、escort ring、AI、移动、战斗、生产、支援或 fog；文档未夸大。该 reviewer 未运行本地测试、构建或静态检查。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `e4a5aa0bdff469ddeddfe69fea4ce8dc2a2a7272`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28775989654`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.26-main-e4a5aa0bdff4-run28775989654-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28775989654/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=e4a5aa0bdff469ddeddfe69fea4ce8dc2a2a7272`、`runId=28775989654`、`runAttempt=1`、`version=v4.26`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备 HUD 宽度下 `Escort x/y OK` 与 `Escort x/y Need n` 在 Carrier deck 行和 Battleship 移动行中的可读性，以及 escort 数量跨过达标边界时的文案变化，仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续做多选声呐接触数摘要、潜艇声呐接触状态、陆军生产按钮来源提示、航母 CAP / 巡逻或更多地图目标，但这些不属于 v4.26。

### v4.27 / 多选声呐编队接触数摘要

日期：2026-07-06

核心变更：

- 玩家多选包含至少一个玩家 active sonar sensor 时，多选反潜 / 声呐摘要现在追加去重后的已知敌方潜艇接触数，文案为 `Ctc n`。
- 多选摘要仍保留原有 `ASW n  Sonar n/maxRange` 格式，只在存在玩家 active sonar sensor 时追加 `Ctc n`。
- `Ctc n` 只统计敌方、存活、kind 为 Submarine、`isKnownToFaction(..., observer: .player)` 已成立、且处于至少一个已选玩家 active sonar sensor 的 `sonarRange(for:)` 内的目标。
- 多个已选 sonar sensor 覆盖同一潜艇时，按实体 id 去重，只计 1 次。
- 本轮只增强 HUD 只读文案，没有改变单选 sonar contact、`isKnownToFaction(...)`、`isSubmarineDetected(...)`、`revealedUntil`、战争迷雾集合、声呐覆盖圈、AI、战斗、支援、targeting、任务、胜负或 `SKRM` 重置。
- README、flow 和 v4.27 Agent A 提示词已同步当前真实行为；`flowchart.md` 现有 HUD 节点已覆盖选择 / 反潜 / 声呐信息，本轮未强行改图。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/prompt/v4（海军航母）/v4.27（多选声呐编队接触数摘要）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`84f1781fbc59a04a8ba514cb185ef38b1990abf9`，commit subject 为 `v4.27: 多选声呐编队接触数摘要`。
- diff reviewer 返回 `No issues`，确认多选含玩家 active sonar sensor 时追加 `Ctc`，contact 统计必须是敌方存活 submarine、玩家已知、位于至少一个已选玩家 sensor range 内，并按 Int id 去重；未修改单选 sonar、`isKnownToFaction`、`isSubmarineDetected`、`revealedUntil`、fog、AI、combat、support 或 targeting；文档未夸大。该 reviewer 未运行本地测试、构建或静态检查。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `84f1781fbc59a04a8ba514cb185ef38b1990abf9`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28777394287`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.27-main-84f1781fbc59-run28777394287-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28777394287/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=84f1781fbc59a04a8ba514cb185ef38b1990abf9`、`runId=28777394287`、`runAttempt=1`、`version=v4.27`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备 HUD 宽度下 `Dmg ... Max rng ... ASW ... Sonar ... Ctc n` 第三行的可读性，以及多个 sonar sensor 重叠覆盖、隐藏潜艇不泄露、未完工 Sonar Buoy 不计入的实战场景，仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续做潜艇声呐接触状态、陆军生产按钮来源提示、支援资金不足提示、航母 CAP / 巡逻或更多地图目标，但这些不属于 v4.27。

### v4.28 / 陆军生产按钮来源提示

日期：2026-07-06

核心变更：

- `HMV` / `AA` / `TANK` / `ART` / `MECH` 陆军生产按钮 subtitle 现在复用 `productionSource(for:faction:)` 显示 War Factory 来源。
- 有玩家 operational War Factory 来源时，陆军按钮显示 `WF $cost`；没有可用 War Factory 来源时显示 `need WF`。
- 该提示与实际 `queueBuild(kind:faction:showFeedback:)` 的来源选择口径一致，继续过滤未完工、死亡、敌方、中立或不能生产对应单位的实体，并保留玩家选中来源优先和最短队列口径。
- 本轮只增强 HUD 只读文案，没有改变 `queueBuild`、`productionSource`、`canQueueBuild`、`BuildOrder`、费用、建造时间、资金检查、玩家或 AI 生产、支援、迷雾、任务、胜负、按钮布局或 `SKRM` 重置。
- README、flow 和 v4.28 Agent A 提示词已同步当前真实行为；`flowchart.md` 现有 HUD 节点已覆盖生产来源提示，本轮未强行改图。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/prompt/v4（海军航母）/v4.28（陆军生产按钮来源提示）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`9478ad649c38584bbf7d9928e68c6c0cb3587ff5`，commit subject 为 `v4.28: 陆军生产按钮来源提示`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `9478ad649c38584bbf7d9928e68c6c0cb3587ff5`。
- GitHub Actions：run `28778044804`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.28-main-9478ad649c38-run28778044804-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28778044804/`，缓存目录大小 `100K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=9478ad649c38584bbf7d9928e68c6c0cb3587ff5`、`runId=28778044804`、`runAttempt=1`、`version=v4.28`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备 HUD 宽度下 `WF $cost` 与 `need WF` 的可读性、War Factory 施工完成前后的按钮切换、资金不足但有来源时的文案和点击拒绝，以及空军 / 海军来源提示不回归，仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续做潜艇声呐接触状态、支援资金不足提示、航母 CAP / 巡逻、航母护航命令或更多地图目标，但这些不属于 v4.28。

### v4.29 / 支援按钮资金不足提示

日期：2026-07-06

核心变更：

- `SCAN` / `REPR` / `AIRS` / `BARR` 支援按钮在未冷却、支援资产满足但玩家资金不足时，现在显示短缺金额，文案为 `need $shortfall`。
- 支援按钮显示优先级保持为冷却秒数、具体缺失资产短码、资金短缺金额、价格；缺资产时仍显示 `need HQ/RAD`、`need HQ/MECH`、`need AF/CV` 或 `need BB/CV`。
- 本轮只增强 HUD 只读文案，没有改变 `supportIssue(for:faction:)`、`selectSupportPower(_:)`、`executeSupportPower(...)`、支援费用、冷却、资产需求、半径、伤害、维修量、AI 支援使用、pending、目标合法性、迷雾、任务、胜负或 `SKRM` 重置。
- README、flow、flowchart 和 v4.29 Agent A 提示词已同步当前真实行为，未宣称按钮禁用、规则变化、资金预扣或 AI 新能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.29（支援按钮资金不足提示）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`792173aba73f2b4b8b28ff73bf4acffb9f5b42e1`，commit subject 为 `v4.29: 支援按钮资金不足提示`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `792173aba73f2b4b8b28ff73bf4acffb9f5b42e1`。
- GitHub Actions：run `28778944403`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.29-main-792173aba73f-run28778944403-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28778944403/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=792173aba73f2b4b8b28ff73bf4acffb9f5b42e1`、`runId=28778944403`、`runAttempt=1`、`version=v4.29`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备 HUD 宽度下 `need $shortfall` 的可读性、缺资产且缺钱时仍优先显示具体资产、资产满足但资金跨过费用阈值时的文案切换，以及点击资金不足支援仍保持原有拒绝反馈，仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续做潜艇声呐接触状态、航母 CAP / 巡逻、航母护航命令、Sonar Buoy 升级或更多地图目标，但这些不属于 v4.29。

### v4.30 / 玩家潜艇已知声呐接触状态

日期：2026-07-06

核心变更：

- 玩家单选己方 Submarine 时，选择信息面板的潜艇状态现在区分临时暴露、玩家已知敌方声呐接触和无已知声呐接触。
- `revealedUntil` 有效时继续显示 `Temporary detected Ns`；未临时暴露且处于玩家已知敌方 active sonar sensor 范围内时显示 `Known sonar contact`；否则显示 `Stealth / no known contact`。
- 已知声呐接触只统计玩家已知的敌方 active sonar sensor，必须满足 `isKnownToFaction(sensor, observer: .player)`，不会通过隐藏敌方 Sonar Buoy、Submarine、Battleship、Carrier 或 Helicopter 泄露玩家未知情报。
- 本轮只增强 HUD 只读文案，没有改变 `isSubmarineDetected(...)`、`isKnownToFaction(...)`、`revealedUntil` 写入、战争迷雾集合、敌方显示、声呐 contact count、多选 `Ctc` 摘要、AI ASW、支援、战斗、任务、胜负或 `SKRM` 重置。
- README、flow 和 v4.30 Agent A 提示词已同步当前真实行为；`flowchart.md` 现有 HUD 节点已覆盖选择 / 反潜 / 声呐信息，本轮未强行改图。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/prompt/v4（海军航母）/v4.30（玩家潜艇已知声呐接触状态）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`d057f9f3eec0de07e361cb2f56b21f45829dd604`，commit subject 为 `v4.30: 玩家潜艇已知声呐接触状态`。
- diff reviewer 返回 `No issues`，确认状态行只对玩家己方潜艇追加已知声呐接触判断，隐藏敌方 sensor 受 `isKnownToFaction(sensor, observer: .player)` 约束不会泄露；未修改 `isSubmarineDetected`、`isKnownToFaction`、`revealedUntil`、fog、AI、support、combat、任务或胜负。该 reviewer 未运行本地测试、构建或静态检查。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `d057f9f3eec0de07e361cb2f56b21f45829dd604`。
- GitHub Actions：run `28780647763`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.30-main-d057f9f3eec0-run28780647763-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28780647763/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=d057f9f3eec0de07e361cb2f56b21f45829dd604`、`runId=28780647763`、`runAttempt=1`、`version=v4.30`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备 HUD 宽度下 `Known sonar contact` 和 `Stealth / no known contact` 的可读性、玩家已知 / 未知敌方 sonar sensor 边界、临时暴露倒计时优先级，以及单选 / 多选声呐摘要不回归，仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续做航母 CAP / 巡逻、航母护航命令、Sonar Buoy 升级、潜艇战术反馈深化或更多地图目标，但这些不属于 v4.30。

### v4.31 / 高价值海军护航缺口类型提示

日期：2026-07-06

核心变更：

- 玩家单选 Carrier 或 Battleship 且附近护航不足时，选择信息面板的护航行现在在 `Need n` 后追加短缺口类型提示。
- 缺口类型只来自当前合法 nearby escort 集合：没有 air escort 时提示 `Air`，否则没有 naval escort 时提示 `Sea`，否则没有 land escort 时提示 `Ground`，三类都有但数量仍不足时提示 `Mix`。
- 达标时仍显示 `Escort x/y OK`，不追加缺口类型。
- `nearbyNavalEscortCount(for:)` 和缺口类型提示现在共享 `nearbyNavalEscorts(for:)` 的同一合法 escort 集合口径，继续过滤敌方/中立、死亡、未 operational、结构、非作战、高价值海军自身和范围外单位。
- 本轮只增强单选 HUD 只读文案，没有改变多选 `HV Navy` 摘要、escort radius ring、sonar coverage、Red AI 护航门槛、attack-move wave、玩家命令、移动、战斗、生产、支援、迷雾、任务、胜负或 `SKRM` 重置。
- README、flow、flowchart 和 v4.31 Agent A 提示词已同步当前真实行为，未宣称自动护航、CAP、巡逻、战斗加成或新命令。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.31（高价值海军护航缺口类型提示）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`153562c2943a2e94b78342f1cef42cb0cd5fef93`，commit subject 为 `v4.31: 高价值海军护航缺口类型提示`。
- diff reviewer 返回 `No issues`，确认本轮只改 HUD 文案 helper；`nearbyNavalEscorts(for:)` 与原 `nearbyNavalEscortCount(for:)` 口径一致；未破坏多选摘要、AI、escort ring、sonar、移动或战斗。该 reviewer 未运行本地测试、构建或静态检查。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `153562c2943a2e94b78342f1cef42cb0cd5fef93`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28786905554`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.31-main-153562c2943a-run28786905554-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28786905554/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=153562c2943a2e94b78342f1cef42cb0cd5fef93`、`runId=28786905554`、`runAttempt=1`、`version=v4.31`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备 HUD 宽度下 `Escort x/y Need n Air/Sea/Ground/Mix` 在 Carrier deck 行和 Battleship 移动行的可读性，以及护航单位组成变化时的文案切换，仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续做航母 CAP / 巡逻、航母护航命令、Sonar Buoy 升级、潜艇战术反馈深化或更多地图目标，但这些不属于 v4.31。

### v4.32 / 多选高价值海军护航缺口类型摘要

日期：2026-07-06

核心变更：

- 玩家多选包含 Carrier / Battleship 且至少一个高价值海军护航不足时，多选摘要现在在总缺口 `Need n` 后追加 Air / Sea / Ground / Mix 缺口类型。
- 多个不足项缺口类型一致时显示该类型；多个不足项类型不一致时显示 `Mix`。
- 所有被选中高价值海军护航达标时，仍显示原有 `HV Navy x/y escorted`，不追加缺口类型。
- 多选摘要复用 `nearbyNavalEscorts(for:)` 和 `highValueNavalEscortNeedType(for:)`，与单选 Carrier / Battleship 护航提示共享同一合法 escort 集合口径。
- 本轮只增强多选 HUD 只读文案，没有改变单选护航文案、HOLD / AMOV 多选优先级、escort radius ring、sonar coverage、Red AI 护航门槛、attack-move wave、玩家命令、移动、战斗、生产、支援、迷雾、任务、胜负或 `SKRM` 重置。
- README、flow 和 v4.32 Agent A 提示词已同步当前真实行为；`flowchart.md` 现有 HUD 节点已覆盖高价值海军护航状态 / 缺口类型 / 半径圈 / 多选摘要，本轮未强行改图。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/prompt/v4（海军航母）/v4.32（多选高价值海军护航缺口类型摘要）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`ba42f2db151cd67e4b19811b8f65a7ae04257296`，commit subject 为 `v4.32: 多选高价值海军护航缺口类型摘要`。
- diff reviewer 返回 `No issues`，确认本轮只改多选 HUD 摘要生成，复用 `nearbyNavalEscorts(for:)` 和 `highValueNavalEscortNeedType(for:)`，保留 HOLD / AMOV 优先级，未触碰 AI、escort ring、sonar、移动、战斗或单选逻辑。该 reviewer 未运行本地测试、构建或静态检查。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `ba42f2db151cd67e4b19811b8f65a7ae04257296`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28787678569`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.32-main-ba42f2db151c-run28787678569-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28787678569/`，缓存目录大小 `100K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=ba42f2db151cd67e4b19811b8f65a7ae04257296`、`runId=28787678569`、`runAttempt=1`、`version=v4.32`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备 HUD 宽度下 `HV Navy x/y escorted  Need n Air/Sea/Ground/Mix` 的可读性，以及多艘高价值海军不同缺口类型汇总为 `Mix` 的场景，仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续做航母 CAP / 巡逻、航母护航命令、Sonar Buoy 升级、潜艇战术反馈深化或更多地图目标，但这些不属于 v4.32。

### v4.33 / 航母空中翼队状态提示

日期：2026-07-06

核心变更：

- 玩家单选 Carrier 时，选择信息面板的 rally / queue 行现在追加附近友方 HEL/JET 空中翼队 readiness。
- 翼队状态统计同阵营、存活、operational、非结构、kind 为 Helicopter 或 Fighter、距离 Carrier 不超过 `highValueNavalEscortRadius` 的单位。
- 达标时显示 `Wing x/2 OK`，不足时显示 `Wing x/2 Need n`。
- 本轮只增强 Carrier 单选 HUD 只读文案，没有实现 CAP、巡逻、自动护航、follow、拦截、自动起飞、命令队列或新 HUD action。
- 本轮没有改变 Carrier 生产、deck launch、rally、air source hint、BuildOrder、queueBuild、高价值海军 escort 统计、AI 护航门槛、attack-move wave、玩家命令、移动、战斗、支援、迷雾、声呐、任务、胜负或 `SKRM` 重置。
- README、flow、flowchart 和 v4.33 Agent A 提示词已同步当前真实行为，未宣称 CAP、巡逻、自动护航、拦截、战斗加成或新命令。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.33（航母空中翼队状态提示）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`13eb2de0a411a2b98e8c2c6f1ddbef551c274505`，commit subject 为 `v4.33: 航母空中翼队状态提示`。
- diff reviewer 返回 `No issues`，确认本轮只做只读静态 review，未改文件、未运行测试 / 构建 / 本地检查或 `git diff --check`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `13eb2de0a411a2b98e8c2c6f1ddbef551c274505`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28788465753`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.33-main-13eb2de0a411-run28788465753-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28788465753/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=13eb2de0a411a2b98e8c2c6f1ddbef551c274505`、`runId=28788465753`、`runAttempt=1`、`version=v4.33`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备 HUD 宽度下 Carrier rally / queue 行追加 `Wing x/2 OK` 或 `Wing x/2 Need n` 后的可读性，以及 HEL/JET 进出航母半径时的文案切换，仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续把本轮 wing readiness 扩展为航母 CAP / 巡逻的第一条真实命令链，或继续做 Sonar Buoy 升级、潜艇战术反馈深化或更多地图目标，但这些不属于 v4.33。

### v4.34 / 航母 HOLD 空中警戒翼队

日期：2026-07-06

核心变更：

- 玩家对选中 Carrier 下达 `HOLD` 时，Carrier 本身仍按普通 HOLD 记录当前位置并进入警戒。
- 同一次 HOLD 会把附近同阵营、存活、operational、非结构、位于 `highValueNavalEscortRadius` 内的 Helicopter / Fighter 一次性设为 guard wing。
- guard wing 不新增独立状态机或 Carrier 绑定，只把相关 HEL/JET 的 `holdPosition` 设置为飞机当前位置，并清理原攻击目标、attack-move、destination 和 path，复用现有 HOLD 警戒、交战和回位链路。
- Carrier 单选 HUD 未 HOLD 时继续显示 `Wing x/2 OK` 或 `Wing x/2 Need n` readiness；Carrier HOLD 时改为只统计附近已 HOLD 的 HEL/JET，并显示 `Guard wing x/2 OK` 或 `Guard wing x/2 Need n`。
- HOLD 反馈消息会在实际分配到 guard wing 时追加 `Guard wing n.`。
- 本轮没有实现 CAP、巡逻、自动跟随、拦截、自动起飞、新 HUD action、AI 航母策略、战斗加成、生产来源变化、集结点变化、声呐/潜艇隐身变化、任务或胜负变化。
- README、flow、flowchart 和 v4.34 Agent A 提示词已同步当前真实行为，未宣称未实现的自动护航能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.34（航母HOLD空中警戒翼队）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`fb8a0c0a4d52dc46b1948314ded57b83607ec0cf`，commit subject 为 `v4.34: 航母HOLD空中警戒翼队`。
- diff reviewer 首轮发现 `nearbyCarrierAirWing(for:)` 返回类型与残留 `.count` 不一致的 Swift 类型错误；已修复后，二审返回 `No issues`。两个 reviewer 均未运行本地测试、构建、静态检查或 `git diff --check`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `fb8a0c0a4d52dc46b1948314ded57b83607ec0cf`。
- GitHub Actions：run `28789672979`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.34-main-fb8a0c0a4d52-run28789672979-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28789672979/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=fb8a0c0a4d52dc46b1948314ded57b83607ec0cf`、`runId=28789672979`、`runAttempt=1`、`version=v4.34`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备 HUD 宽度下 `Guard wing x/2 OK` / `Need n` 的可读性、HOLD 航母时附近 HEL/JET 被正确设为警戒、后续单独移动/AMOV/攻击可自然脱离 HOLD、以及多艘 Carrier 半径重叠时的 guard wing 分配体验，仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续在本轮 guard wing 基础上设计真正 CAP / 巡逻 / 截击或航母翼队 UI，但这些不属于 v4.34。

### v4.35 / 航母警戒翼队锚点绑定

日期：2026-07-06

核心变更：

- `GameEntity` 新增 `guardAnchorCarrierID` 运行态字段，用于 HEL/JET 记录当前 Carrier HOLD guard wing 的归属。
- Carrier HOLD 分配附近己方 operational HEL/JET 为 guard wing 时，会继续把飞机设为自身当前位置 HOLD，并写入当前 Carrier id。
- Carrier 单选 HUD 未 HOLD 时仍按附近 HEL/JET 显示 `Wing x/2 OK` 或 `Wing x/2 Need n` readiness；Carrier HOLD 时只把附近仍 HOLD 且 `guardAnchorCarrierID` 等于该 Carrier id 的 HEL/JET 计入 `Guard wing x/2 OK` 或 `Guard wing x/2 Need n`。
- HEL/JET 收到普通移动、AMOV、直接攻击或普通 HOLD 时会清理旧 Carrier guard anchor；再次被 Carrier HOLD 分配时可改写为新 Carrier id。
- 本轮没有实现 CAP、巡逻、自动跟随、拦截、新 HUD action、AI 航母策略、战斗加成、生产来源变化、集结点变化、声呐/潜艇隐身变化、任务或胜负变化。
- README、flow、flowchart 和 v4.35 Agent A 提示词已同步当前真实行为，未宣称未实现的自动护航能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.35（航母警戒翼队锚点绑定）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`b76a8cda05e075b4a15e4c568ce271c309a4af82`，commit subject 为 `v4.35: 航母警戒翼队锚点绑定`。
- diff reviewer 返回 `No issues`，确认本轮满足 v4.35 提示词，清理点覆盖普通 HOLD、普通移动 / AMOV 和直接攻击，未误改 AI、生产、迷雾、声呐或战斗公式。该 reviewer 未运行本地测试、构建、静态检查或 `git diff --check`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `b76a8cda05e075b4a15e4c568ce271c309a4af82`。
- GitHub Actions：run `28790651099`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.35-main-b76a8cda05e0-run28790651099-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28790651099/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=b76a8cda05e075b4a15e4c568ce271c309a4af82`、`runId=28790651099`、`runAttempt=1`、`version=v4.35`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备 HUD 宽度下绑定后的 `Guard wing x/2 OK` / `Need n` 文案、多艘 Carrier 半径重叠时的改绑体验、HEL/JET 普通移动 / AMOV / 攻击 / HOLD 后旧绑定清理，以及 Carrier 移动后回到 readiness 的体验，仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可在该 anchor 口径上继续设计真正 CAP / 巡逻 / 截击或航母翼队 UI，但这些不属于 v4.35。

### v4.36 / 航母警戒翼队站位保持

日期：2026-07-06

核心变更：

- Carrier HOLD guard wing 从只读绑定推进到轻量实际行为：已绑定到 Carrier 的 Helicopter / Fighter 会在 Carrier 仍 HOLD 时维护 Carrier 附近稳定站位。
- 新增 `updateCarrierGuardStation(for:)` 和 `carrierGuardStationPoint(for:carrier:)`，每帧移动更新先刷新绑定翼队的 `holdPosition`，再继续复用既有 HOLD 回位、警戒和交战链路。
- 站位点由 wing id 和单位类型派生，Helicopter / Fighter 使用不同相位和半径，避免所有翼队重叠；站位半径小于 `highValueNavalEscortRadius`。
- 绑定 Carrier 不存在、死亡、阵营不匹配、不是 Carrier 或不再 HOLD 时，只清理该 HEL/JET 的 `guardAnchorCarrierID`，不强行清理其普通 HOLD、目标、destination 或 path。
- v4.35 的普通移动、AMOV、直接攻击和普通 HOLD 清理旧 anchor 语义保持不变；再次 Carrier HOLD 仍可改写绑定。
- 本轮没有实现完整 CAP、巡逻路径、主动截击、新 HUD action、AI 航母策略、战斗加成、生产来源变化、集结点变化、声呐 / 潜艇隐身变化、任务或胜负变化。
- README、flow、flowchart 和 v4.36 Agent A 提示词已同步当前真实行为，未宣称未实现的 CAP / 巡逻 / 截击能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.36（航母警戒翼队站位保持）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`5abe0e1c9d0949c5d4fc2151646afe83c85f0cc8`，commit subject 为 `v4.36: 航母警戒翼队站位保持`。
- 本轮未运行本地 diff reviewer 子 agent；由 Agent C 直接复核实际 diff、提示词、文档和云端 artifact。Agent C 未运行本地测试、构建、静态检查或 `git diff --check`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `5abe0e1c9d0949c5d4fc2151646afe83c85f0cc8`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28792235758`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.36-main-5abe0e1c9d09-run28792235758-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28792235758/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=5abe0e1c9d0949c5d4fc2151646afe83c85f0cc8`、`runId=28792235758`、`runAttempt=1`、`version=v4.36`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备 HUD 宽度下 `Guard wing x/2 OK` / `Need n` 与站位保持的体验、多艘 Carrier 半径重叠时的站位分配、Carrier 警戒交战时翼队回位表现、以及 Carrier 取消 HOLD 后翼队保留普通 HOLD 的体验，仍建议在可用模拟器或真机上做人工 Stage Regression。
- 后续可继续在该站位保持基础上设计真正 CAP / 巡逻 / 截击或航母翼队 UI，但这些不属于 v4.36。

### v4.37 / 航母警戒翼队近域威胁优先

日期：2026-07-06

核心变更：

- Carrier HOLD guard wing 在 v4.36 站位保持基础上新增近域威胁优先目标选择。
- 新增 `carrierGuardAnchor(for:)` 复用绑定 Carrier 有效性判断，减少站位保持和目标优先逻辑的条件重复。
- 新增 `carrierGuardPriorityTarget(for:)`，只在 HEL/JET 仍绑定到存活、同阵营、仍 HOLD 的 Carrier 且自身仍有 `holdPosition` 时生效。
- 绑定翼队没有当前攻击目标时，会优先选择 Carrier 近域内已知、敌对、可攻击且仍位于自身 HOLD 站位警戒半径内的威胁；无合法近域威胁时回落到原普通 HOLD / AMOV / 射程目标搜索。
- 目标过滤继续检查 `isKnownToFaction(...)`、`EntityKind.canAttack(...)`、Carrier 近域半径和翼队 HOLD 站位半径，不绕过迷雾、潜艇隐身或可攻击规则。
- 目标排序以靠近被守护 Carrier 为主，并给 Fighter 对空、Helicopter 对潜艇 / 海军目标一个轻量优先级；不改变伤害、射程、冷却或目标清理规则。
- 本轮没有实现完整 CAP、巡逻路径、主动截击状态机、新 HUD action、AI 航母策略、战斗加成、生产来源变化、集结点变化、声呐 / 潜艇隐身变化、任务或胜负变化。
- README、flow、flowchart 和 v4.37 Agent A 提示词已同步当前真实行为，未宣称未实现的完整 CAP / 巡逻 / 截击能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.37（航母警戒翼队近域威胁优先）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`47916cca095d475114e58de887e107bed179d4ff`，commit subject 为 `v4.37: 航母警戒翼队近域威胁优先`。
- 本轮未运行本地 diff reviewer 子 agent；由 Agent C 直接复核实际 diff、提示词、文档和云端 artifact。Agent C 未运行本地测试、构建、静态检查或 `git diff --check`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `47916cca095d475114e58de887e107bed179d4ff`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28793777782`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.37-main-47916cca095d-run28793777782-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28793777782/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=47916cca095d475114e58de887e107bed179d4ff`、`runId=28793777782`、`runAttempt=1`、`version=v4.37`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备上仍建议人工检查：Fighter guard wing 对 Carrier 近域空中威胁的优先级、Helicopter guard wing 对已知潜艇 / 海军威胁的优先级、威胁离开 HOLD 站位半径后的目标清理、隐藏潜艇不被 HUD 或目标选择泄露。
- 后续可继续在该目标优先基础上设计更明确的 CAP / 巡逻 / 截击 UI 或 AI 航母使用，但这些不属于 v4.37。

### v4.38 / 航母警戒翼队接触数提示

日期：2026-07-06

核心变更：

- Carrier HOLD guard wing 的单选 HUD 行在 `Guard wing x/2 OK` 或 `Guard wing x/2 Need n` 后追加 `Ctc n` 已知接触数。
- `Ctc n` 只统计当前 Carrier 附近仍 HOLD 且 `guardAnchorCarrierID` 等于该 Carrier id 的 HEL/JET 可处理的近域威胁，并按目标 entity id 去重。
- 新增 `boundCarrierGuardWing(for:)` 统一 Carrier HOLD guard wing 统计口径，避免 HUD 计数和绑定翼队列表分叉。
- 新增 `carrierGuardContactCount(for:guardWing:)` 和 `isCarrierGuardContact(...)`，让 HUD 接触数与 v4.37 的近域威胁优先目标过滤共享同一合法性判断。
- 接触过滤继续要求目标存活、敌对、非中立、对该 wing 可攻击、对 wing 阵营已知、位于 Carrier 近域半径内且仍满足 wing HOLD 站位警戒半径，不绕过迷雾、潜艇隐身或 `canAttack` 规则。
- 本轮只读增强 HUD，没有改变 combat/AI/visibility、`revealedUntil`、迷雾集合、攻击目标、命令状态、伤害、射程、冷却、生产、支援、任务或胜负。
- README、flow、flowchart 和 v4.38 Agent A 提示词已同步当前真实行为，未宣称未实现的完整 CAP / 巡逻 / 截击能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.38（航母警戒翼队接触数提示）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`76c51dec39920afddbe2a9f905e1b49b592f0e79`，commit subject 为 `v4.38: 航母警戒翼队接触数提示`。
- diff reviewer 子 agent 返回 `No issues`，确认 `Ctc n` 统计复用 guard wing 目标合法性 predicate，按目标 id 去重，未发现写入 combat/AI/visibility/命令状态的路径；该 reviewer 未运行本地测试、构建、静态检查或 `git diff --check`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `76c51dec39920afddbe2a9f905e1b49b592f0e79`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28795132865`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.38-main-76c51dec3992-run28795132865-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28795132865/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=76c51dec39920afddbe2a9f905e1b49b592f0e79`、`runId=28795132865`、`runAttempt=1`、`version=v4.38`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备上仍建议人工检查：Carrier HOLD 面板中 `Guard wing x/2 ...  Ctc n` 的宽度、多个 wing 共同发现同一目标时的去重、隐藏潜艇不被接触数泄露、目标离开 Carrier 近域或 wing HOLD 半径后的接触数回落。
- 后续可继续在该接触数提示基础上设计更明确的 CAP / 巡逻 / 截击 UI、航母翼队命令或 AI 航母使用，但这些不属于 v4.38。

### v4.39 / 航母警戒翼队接触类型提示

日期：2026-07-06

核心变更：

- Carrier HOLD guard wing 的单选 HUD 行在 `Ctc n` 非零时追加接触类型摘要：`Air`、`Sea`、`Sub`、`Ground` 或 `Mix`。
- `Ctc 0` 不追加类型，避免无接触时显示无意义的类型。
- `carrierGuardContactCount(for:guardWing:)` 升级为 `carrierGuardContactSummary(for:guardWing:)`，同时返回去重数量和类型摘要。
- 新增 `carrierGuardContactType(for:)`，将已合法 contact 分为空中、水面、潜艇和地面 / 结构四类；多类型集合显示 `Mix`。
- 类型摘要和接触数使用同一个 `Set<Int>` 目标 id 去重集合，同一个目标被多个 wing 看到或可攻击时只贡献一次数量和一次类型。
- 类型摘要继续复用 `isCarrierGuardContact(...)` 过滤结果，保持 `isKnownToFaction(...)`、`canAttack(...)`、Carrier 近域半径和 wing HOLD 站位警戒半径边界，不泄露隐藏潜艇或未知目标。
- 本轮只读增强 HUD，没有改变 combat/AI/visibility、`revealedUntil`、迷雾集合、攻击目标、命令状态、伤害、射程、冷却、生产、支援、任务或胜负。
- README、flow、flowchart 和 v4.39 Agent A 提示词已同步当前真实行为，未宣称未实现的完整 CAP / 巡逻 / 截击能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.39（航母警戒翼队接触类型提示）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`a87c213270263e93b17631d55e58be97a551c6ea`，commit subject 为 `v4.39: 航母警戒翼队接触类型提示`。
- diff reviewer 子 agent 返回 `No issues`，确认 `Ctc n` 类型摘要复用 `isCarrierGuardContact(...)` 过滤后的同一去重 contact 集合，未发现写入 combat、AI、visibility、命令或迷雾状态的路径；该 reviewer 未运行本地测试、构建、静态检查或 `git diff --check`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `a87c213270263e93b17631d55e58be97a551c6ea`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28796279462`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.39-main-a87c21327026-run28796279462-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28796279462/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=a87c213270263e93b17631d55e58be97a551c6ea`、`runId=28796279462`、`runAttempt=1`、`version=v4.39`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备上仍建议人工检查：Carrier HOLD 面板中 `Ctc n Air/Sea/Sub/Ground/Mix` 的宽度、多个类型混合时显示 `Mix`、`Ctc 0` 不显示类型、隐藏潜艇不会通过 `Sub` 类型泄露。
- 后续可继续在该接触类型提示基础上设计更明确的 CAP / 巡逻 / 截击 UI、航母翼队命令或 AI 航母使用，但这些不属于 v4.39。

### v4.40 / 航母警戒翼队优先接触提示

日期：2026-07-06

核心变更：

- Carrier HOLD guard wing 的单选 HUD 行在 `Ctc n` 非零时追加 `Tgt XXX`，用目标 `shortCode` 只读显示当前 guard wing 合法接触集合中的优先接触。
- `Ctc 0` 不追加类型或 `Tgt`，避免无接触时显示伪目标。
- `carrierGuardContactSummary(for:guardWing:)` 继续用同一循环统计去重数量和类型摘要，并新增 `targetCode` 返回值。
- 优先接触候选只来自已通过 `isCarrierGuardContact(...)` 的 wing-target pair，继续要求目标已知、敌对、非中立、可被该 wing 攻击、位于 Carrier 近域内并满足 wing HOLD 站位警戒半径。
- `Tgt XXX` 镜像现有优先规则：`carrierGuardTargetPriority(for:target:)` 值更小者优先，优先级相同时距离 Carrier 更近者优先，距离近似相同时 entity id 更小者优先。
- 本轮只读增强 HUD，没有改变 `carrierGuardPriorityTarget(for:)` 的 combat 目标选择，没有写入 `attackTarget`、`destination`、`revealedUntil`、迷雾集合、命令状态、AI 评分、生产、支援、任务或胜负。
- README、flow、flowchart 和 v4.40 Agent A 提示词已同步当前真实行为，未宣称完整 CAP / 巡逻 / 真实锁定 / 截击能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.40（航母警戒翼队优先接触提示）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent B 实现提交并推送：`f2d5d013b122b0885e3db690f907304bea56a76c`，commit subject 为 `v4.40: 航母警戒翼队优先接触提示`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `f2d5d013b122b0885e3db690f907304bea56a76c`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28798004734`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.40-main-f2d5d013b122-run28798004734-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28798004734/`，缓存目录大小 `100K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=f2d5d013b122b0885e3db690f907304bea56a76c`、`runId=28798004734`、`runAttempt=1`、`version=v4.40`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备上仍建议人工检查：Carrier HOLD 面板中 `Ctc n ... Tgt XXX` 的宽度、`Ctc 0` 不显示 `Tgt`、多个 wing 可攻击不同目标时 `Tgt` 与实际优先口径一致、隐藏潜艇不会通过 `Tgt SUB` 泄露。
- 后续可继续在该优先接触提示基础上设计更明确的 CAP / 巡逻 / 截击 UI、航母翼队命令或 AI 航母使用，但这些不属于 v4.40。

### v4.41 / 航母警戒翼队 HUD 紧凑化

日期：2026-07-06

核心变更：

- Carrier HOLD guard wing 的单选 HUD 行从较长的 `Guard wing ... Ctc ...` 格式压缩为 `GW ... Cn` 格式，降低与 Carrier queue / rally 行拼接后的宽度压力。
- Carrier 未 HOLD 时仍显示 `Wing x/2 OK` 或 `Wing x/2 Need n` readiness；Carrier HOLD 时显示 `GW x/2 OK C0`、`GW x/2 Need n C0` 或非零接触时的 `GW x/2 ... Cm Air/Sea/Sub/Ground/Mix Tgt XXX`。
- `C0` 只表示 0 接触，不追加 Air / Sea / Sub / Ground / Mix 类型或 `Tgt XXX`，保留 v4.40 的 0 接触不显示伪目标语义。
- 非零接触仍只消费 `carrierGuardContactSummary(for:guardWing:)` 的 `count`、`type` 和 `targetCode`，没有改变 contact predicate、目标排序、去重、迷雾或潜艇侦测边界。
- 本轮只读压缩 HUD 文案，没有改变 `isCarrierGuardContact(...)`、`carrierGuardTargetPriority(for:target:)`、`carrierGuardPriorityTarget(for:)`、guard wing 绑定 / 站位、combat、AI、visibility、`revealedUntil`、迷雾集合、攻击目标、命令状态、生产、支援、任务或胜负。
- README、flow、flowchart 和 v4.41 Agent A 提示词已同步当前真实行为，未宣称完整 CAP / 巡逻 / 真实锁定 / 截击能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.41（航母警戒翼队HUD紧凑化）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent A 创建 v4.41 实现提示词；Agent X 并行只读 scout 建议优先处理 v4.38-v4.40 叠加后的 HUD 行宽风险。
- Agent B 实现提交并推送：`59150246cde68cc6d7b45b0c5c0acdf78fa11d32`，commit subject 为 `v4.41: 航母警戒翼队HUD紧凑化`。
- diff reviewer 子 agent 返回 `No issues`，确认本轮只压缩 Carrier HOLD guard wing HUD 文案并同步文档，未发现 contact predicate、目标排序、迷雾、潜艇侦测、AI、移动、战斗、生产或 `SKRM` 被误改；该 reviewer 未运行本地测试、构建、静态检查或 `git diff --check`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `59150246cde68cc6d7b45b0c5c0acdf78fa11d32`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28800608099`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.41-main-59150246cde6-run28800608099-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28800608099/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=59150246cde68cc6d7b45b0c5c0acdf78fa11d32`、`runId=28800608099`、`runAttempt=1`、`version=v4.41`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备上仍建议人工检查：Carrier HOLD 面板中 `GW x/2 ... Cn ...` 的可读性、`C0` 不显示类型 / `Tgt`、非零接触类型和 `Tgt` 仍与实际优先口径一致、隐藏潜艇不会通过 `Sub` 或 `Tgt SUB` 泄露。
- 后续可在该紧凑格式基础上继续设计更明确的 guard wing 交战状态、CAP / 巡逻 / 截击 UI、航母翼队命令或 AI 航母使用，但这些不属于 v4.41。

### v4.42 / 航母警戒翼队交战数提示

日期：2026-07-06

核心变更：

- Carrier HOLD guard wing 的单选 HUD 紧凑行在存在实际交战翼队时追加非零 `Eng n`，例如 `GW 2/2 OK C1 Air Tgt JET Eng 1`。
- `Eng n` 统计当前绑定该 Carrier 的 HEL/JET 中，当前 `attackTarget` 仍满足 `isCarrierGuardContact(...)` 的翼队成员数量；两个翼队攻击同一合法目标时计为 `Eng 2`。
- `Eng 0` 不显示，以保持 v4.41 后的紧凑 HUD 宽度；0 交战时仍只显示 `GW ... C0` 或现有非零 contact / type / `Tgt` 摘要。
- 新增 `carrierGuardEngagedCount(for:guardWing:)` 作为只读 helper，只读取 `holdPosition` 与 `attackTarget` 并复用 `isCarrierGuardContact(...)`，不写入任何实体、命令、迷雾或战斗状态。
- 本轮没有改变 `isCarrierGuardContact(...)`、`carrierGuardPriorityTarget(for:)`、`updateCombat(dt:)` 的目标写入 / 清理、contact 去重、类型摘要、`Tgt` 排序、迷雾、潜艇侦测、AI、移动、战斗、生产、支援、任务或胜负。
- README、flow、flowchart 和 v4.42 Agent A 提示词已同步当前真实行为，未宣称完整 CAP / 巡逻 / 真实锁定 / 截击能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.42（航母警戒翼队交战数提示）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent A 创建 v4.42 实现提示词；Agent X 只读 scout 确认 `carrierAirWingLine(...)` 是安全入口，`Eng n` 应只读 `guardWing.attackTarget` 且复用 `isCarrierGuardContact(...)`。
- Agent B 实现提交并推送：`1c3055528aa4ba1c7b623a77f0f4a84a25aafd24`，commit subject 为 `v4.42: 航母警戒翼队交战数提示`。
- diff reviewer 子 agent 返回 `No issues`，确认本轮只给单选 HOLD Carrier 的 `GW ... Cn` HUD 行追加非零 `Eng n`，未发现 contact predicate、目标排序、attackTarget 写入、迷雾、潜艇侦测、AI、移动、战斗、生产或 `SKRM` 被误改；该 reviewer 未运行本地测试、构建、静态检查或 `git diff --check`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `1c3055528aa4ba1c7b623a77f0f4a84a25aafd24`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28803820429`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.42-main-1c3055528aa4-run28803820429-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28803820429/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=1c3055528aa4ba1c7b623a77f0f4a84a25aafd24`、`runId=28803820429`、`runAttempt=1`、`version=v4.42`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备上仍建议人工检查：Carrier HOLD 面板中非零 `Eng n` 的可读性、翼队目标过期 / 离开合法半径后 `Eng` 回落、两个翼队攻击同一目标时显示翼队数量而不是去重目标数、隐藏潜艇不会通过 `Eng` 与 `Tgt SUB` 泄露。
- 后续可继续在该 guard wing 可读性基础上设计更明确的 CAP / 巡逻 / 截击 UI、航母翼队命令或 AI 航母使用，但这些不属于 v4.42。

### v4.43 / 多选航母警戒翼队摘要

日期：2026-07-06

核心变更：

- 多选面板在选中集合包含玩家 HOLD Carrier 时，会在 HOLD 状态行追加紧凑 `CV GW x/y OK/Need Cn Eng n` 摘要。
- `x` 统计选中 HOLD Carrier 当前绑定的 HEL/JET 总数，复用 `boundCarrierGuardWing(for:)` 口径；`y` 为选中 HOLD Carrier 数量乘以 2。
- `C` 按目标 entity id 跨选中 HOLD Carrier 去重，只统计仍满足 `isCarrierGuardContact(...)` 的合法 guard contact。
- `Eng n` 只在非零时显示，统计绑定 wing 中当前 `attackTarget` 仍满足 `isCarrierGuardContact(...)` 的 HEL/JET 数量；两个 wing 攻击同一合法目标时仍按 wing 数计。
- 没有选中 HOLD Carrier 时，多选 HOLD 行仍保持普通 `Holding n  Guard ...`；单选 Carrier 的 `GW ... Cn ... Tgt ... Eng n` 行、AMOV、高价值海军 escort 摘要和老兵摘要优先级保持原语义。
- 本轮只读增强 HUD，没有改变 `isCarrierGuardContact(...)`、`carrierGuardPriorityTarget(for:)`、`updateCombat(dt:)` 的目标写入 / 清理、guard anchor 写入 / 清理、迷雾、潜艇侦测、AI、移动、战斗、生产、支援、任务或胜负。
- README、flow、flowchart 和 v4.43 Agent A 提示词已同步当前真实行为，未宣称完整 CAP / 巡逻 / 截击能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.43（多选航母警戒翼队摘要）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent A 创建 v4.43 实现提示词；Agent X 并行只读 scout 确认多选面板会丢失 Carrier guard wing 信息，适合补只读摘要。
- Agent B 实现提交并推送：`4e685d7109406d7c4ac34cb27d1550ab69d7b424`，commit subject 为 `v4.43: 多选航母警戒翼队摘要`。
- diff reviewer 子 agent 返回 `No issues`，确认本轮新增 `groupCarrierGuardWingSummary` 为只读统计，复用 `boundCarrierGuardWing`、`carrierGuardEngagedCount` 和 `isCarrierGuardContact`，未发现单选 Carrier、普通 HOLD、AMOV、高价值海军 escort、迷雾或潜艇边界被误改；该 reviewer 未运行本地测试、构建、静态检查或 `git diff --check`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `4e685d7109406d7c4ac34cb27d1550ab69d7b424`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28805154005`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.43-main-4e685d710940-run28805154005-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28805154005/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=4e685d7109406d7c4ac34cb27d1550ab69d7b424`、`runId=28805154005`、`runAttempt=1`、`version=v4.43`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备上仍建议人工检查：多选 HOLD Carrier 编队时 `CV GW x/y OK/Need Cn Eng n` 的宽度、多个 Carrier 共享同一目标时 `C` 是否按目标去重、多个 wing 攻击同一目标时 `Eng` 是否按 wing 计数、隐藏潜艇不会通过 `C` 或 `Eng` 泄露。
- 后续可继续在 guard wing 可读性基础上设计 HOLD 下达时的短视觉反馈、CAP / 巡逻 / 截击 UI、航母翼队命令或 AI 航母使用，但这些不属于 v4.43。

### v4.44 / 航母HOLD警戒翼队分配反馈

日期：2026-07-07

核心变更：

- 玩家对包含 Carrier 的选择下达 `HOLD` 且本次确实绑定至少一个 guard wing 时，会在拥有绑定翼队的 Carrier 甲板位置显示短暂 `CV GUARD` cue。
- 该 cue 复用现有 `showCarrierDeckPulse(at:faction:label:)`，自动淡出，不新增持久节点、命令状态或实体字段。
- `issueHoldPositionOrder(units:)` 现在先保存本次 HOLD 的 Carrier 集合，再调用原有 `assignCarrierGuardWing(for:)`；绑定成功后只读回查 `boundCarrierGuardWing(for:)`，避免无翼队 Carrier 显示误导性 guard cue。
- 原普通 `showHoldMarker(at:)` 和 `Hold position: ... Guard wing n.` 顶部消息保留。
- 本轮没有改变 `assignCarrierGuardWing(for:)` 的筛选条件、`guardAnchorCarrierID` 写入 / 清理、`isCarrierGuardContact(...)`、`carrierGuardPriorityTarget(for:)`、单选 `GW` 行、多选 `CV GW` 摘要、迷雾、潜艇侦测、AI、移动、战斗、生产、支援、任务或胜负。
- README、flow、flowchart 和 v4.44 Agent A 提示词已同步当前真实行为，未宣称完整 CAP / 巡逻 / 截击能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.44（航母HOLD警戒翼队分配反馈）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent A 创建 v4.44 实现提示词；Agent X 并行只读 scout 确认最小安全实现是不改 `assignCarrierGuardWing` 返回结构，绑定后用 `boundCarrierGuardWing(for:)` 回查并复用 `showCarrierDeckPulse(...)`。
- Agent B 实现提交并推送：`76d7eab1d221ca2f1cca241110e3a61040e97eb1`，commit subject 为 `v4.44: 航母HOLD警戒翼队分配反馈`。
- diff reviewer 子 agent 返回 `No issues`，确认本轮只改 `issueHoldPositionOrder` 的视觉反馈，未发现 `assignCarrierGuardWing`、`guardAnchorCarrierID`、目标搜索、AI、迷雾、战斗或目标逻辑被误改；该 reviewer 未运行本地测试、构建、静态检查或 `git diff --check`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `76d7eab1d221ca2f1cca241110e3a61040e97eb1`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28806217987`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.44-main-76d7eab1d221-run28806217987-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28806217987/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=76d7eab1d221ca2f1cca241110e3a61040e97eb1`、`runId=28806217987`、`runAttempt=1`、`version=v4.44`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备上仍建议人工检查：Carrier HOLD 成功绑定时 `CV GUARD` cue 的位置与可读性、多个 Carrier 同时 HOLD 时 cue 是否可辨认、无可绑定 HEL/JET 时不会显示 guard cue、重新 HOLD 已绑定翼队时 cue 是否符合操作预期。
- 后续可继续在 guard wing 可读性基础上设计更明确的舰载机命令 UI、CAP / 巡逻 / 截击系统或 AI 航母使用，但这些不属于 v4.44。

### v4.45 / 航母警戒翼队飞机状态提示

日期：2026-07-07

核心变更：

- 单选已被有效 Carrier guard anchor 绑定的玩家 Helicopter / Fighter 时，选择面板状态行显示 `CV GUARD Dn  Guard ...`，用只读方式展示其到 anchor Carrier 的近似距离。
- 多选这些已绑定 HEL/JET 且未选中 HOLD Carrier 时，HOLD 行显示紧凑 `CV GUARD n Dm` 摘要，`n` 统计当前选中且 anchor 有效的 guard aircraft，`D` 使用最近 anchor 距离。
- 多选含 HOLD Carrier 时，仍优先显示既有 `CV GW x/y OK/Need Cn Eng n` Carrier 聚合摘要，不被飞机自身摘要覆盖。
- 新增 `carrierGuardWingStatusLine(for:)` 和 `groupSelectedCarrierGuardWingSummary(for:)`，二者都复用 `carrierGuardAnchor(for:)` 判断 anchor 是否仍有效；anchor 无效时保守回落既有普通 HOLD 文案，不清理字段、不显示误导性 lost 状态。
- 本轮没有改变 `assignCarrierGuardWing(for:)`、`clearCarrierGuardAnchor(for:)`、`updateCarrierGuardStation(for:)`、`carrierGuardStationPoint(...)`、`isCarrierGuardContact(...)`、`carrierGuardPriorityTarget(for:)`、combat、AI、迷雾、潜艇侦测、生产、支援、任务或胜负。
- README、flow、flowchart 和 v4.45 Agent A 提示词已同步当前真实行为，未宣称完整 CAP / 巡逻 / 截击能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.45（航母警戒翼队飞机状态提示）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent A 创建 v4.45 实现提示词；Agent X 并行只读 scout 确认最小安全入口是 `mobileStatusLine(for:)` 和 `groupSelectionInfo(for:)`，并复用 `carrierGuardAnchor(for:)`。
- Agent B 实现提交并推送：`d35d721a47c1ab6364cc2290f4d41be76384b196`，commit subject 为 `v4.45: 航母警戒翼队飞机状态提示`。
- diff reviewer 子 agent 返回 `No issues`，确认本轮只改选择面板 HUD 文案和文档，未发现 HOLD / AMOV / Carrier / Mechanic / Submarine 文案优先级、guard anchor、combat 或文档范围问题；该 reviewer 未运行本地测试、构建、静态检查或 `git diff --check`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `d35d721a47c1ab6364cc2290f4d41be76384b196`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28807423249`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.45-main-d35d721a47c1-run28807423249-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28807423249/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=d35d721a47c1ab6364cc2290f4d41be76384b196`、`runId=28807423249`、`runAttempt=1`、`version=v4.45`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备上仍建议人工检查：单选已绑定 HEL/JET 时 `CV GUARD Dn` 的可读性、多选纯 guard aircraft 时 `CV GUARD n Dm` 的宽度、多选含 HOLD Carrier 时仍显示 `CV GW ...`、移动 / AMOV / 直接攻击 / 普通 HOLD 后飞机状态是否回落既有文案。
- 后续可继续在 guard wing 可读性基础上设计更明确的舰载机命令 UI、CAP / 巡逻 / 截击系统或 AI 航母使用，但这些不属于 v4.45。

### v4.46 / 航母警戒翼队锚点范围圈

日期：2026-07-07

核心变更：

- 选中已被有效 Carrier guard anchor 绑定的玩家 Helicopter / Fighter 时，会在其 anchor Carrier 上显示只读 guard anchor 范围圈。
- 多选多个已绑定 HEL/JET 时，所有有效 anchor Carrier 都显示范围圈；未绑定飞机、敌方飞机、失效 anchor 或非 HOLD Carrier 不显示额外范围圈。
- 新范围圈挂在 Carrier 实体节点下，半径使用 `carrierGuardThreatRadius`，避免复用 `highValueNavalEscortRadius` 的护航半径造成语义混淆。
- 新增 `carrierGuardAnchorCoverageNode`、`configureCarrierGuardAnchorCoverageNode(for:)` 和 `shouldShowCarrierGuardAnchorCoverage(for:)`，显隐仍由 `refreshSelection()` 统一驱动，并复用 `carrierGuardAnchor(for:)` 判断 anchor 是否有效。
- 现有 sonar / escort / repair coverage、Carrier / Battleship escort ring、`CV GUARD Dn` HUD 行、Carrier `GW ... Cn ... Tgt ... Eng n`、多选 `CV GW ...` 摘要保持原语义。
- 本轮没有改变 `assignCarrierGuardWing(for:)`、`clearCarrierGuardAnchor(for:)`、`updateCarrierGuardStation(for:)`、`carrierGuardAnchor(for:)`、`isCarrierGuardContact(...)`、`carrierGuardPriorityTarget(for:)`、combat、AI、迷雾、潜艇侦测、生产、支援、任务或胜负。
- README、flow、flowchart 和 v4.46 Agent A 提示词已同步当前真实行为，未宣称完整 CAP / 巡逻 / 截击能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.46（航母警戒翼队锚点范围圈）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent A 创建 v4.46 实现提示词；Agent X 并行只读 scout 确认最小安全入口是现有 selection-derived coverage visual 链路，推荐使用独立 guard anchor 范围圈并复用 `carrierGuardAnchor(for:)`。
- Agent B 实现提交并推送：`75577319e7646b8d10914d6fd59276fc7fd4850a`，commit subject 为 `v4.46: 航母警戒翼队锚点范围圈`。
- diff reviewer 子 agent 返回 `No issues`，确认本轮新增 coverage node / 显隐逻辑不破坏 sonar / escort / repair coverage、selection、guard anchor、combat、AI、fog，文档未夸大为 CAP / 巡逻 / 截击；该 reviewer 未运行本地测试、构建、静态检查或 `git diff --check`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `75577319e7646b8d10914d6fd59276fc7fd4850a`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28808841103`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.46-main-75577319e764-run28808841103-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28808841103/`，缓存目录大小 `116K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=75577319e7646b8d10914d6fd59276fc7fd4850a`、`runId=28808841103`、`runAttempt=1`、`version=v4.46`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备上仍建议人工检查：单选 bound HEL/JET 时 anchor Carrier 范围圈的颜色和半径可读性、多选多个 guard aircraft 时多个 anchor Carrier 是否同时显示、未绑定 / anchor 失效飞机不会显示、与 Carrier / Battleship escort ring 同屏时是否容易区分。
- 后续可继续在 guard wing 可读性基础上设计更明确的舰载机命令 UI、CAP / 巡逻 / 截击系统或 AI 航母使用，但这些不属于 v4.46。


### v4.47 / 选中航母显示警戒锚点范围圈

日期：2026-07-06

核心变更：

- 玩家选中正在 HOLD 且拥有至少一个有效绑定 HEL/JET guard wing 的 Carrier 时，会在该 Carrier 上显示基于 `carrierGuardThreatRadius` 的只读 guard anchor 范围圈。
- v4.46 的“选中 bound HEL/JET 时在 anchor Carrier 上显示 guard anchor 范围圈”路径保持不变；同选 Carrier 与 bound aircraft 时仍复用同一个 Carrier 节点上的同一个范围圈。
- 没有绑定翼队的 HOLD Carrier、非 HOLD Carrier、敌方 Carrier、死亡 Carrier、未绑定或 anchor 无效的 HEL/JET 不会触发额外 guard anchor 范围圈。
- 现有 Carrier / Battleship escort ring、sonar ring、repair ring、`CV GUARD Dn` HUD 行、Carrier `GW ... Cn ... Tgt ... Eng n` 和多选 `CV GW ...` 摘要保持原语义。
- 本轮没有改变 `assignCarrierGuardWing(for:)`、`clearCarrierGuardAnchor(for:)`、`updateCarrierGuardStation(for:)`、`carrierGuardAnchor(for:)`、`isCarrierGuardContact(...)`、`carrierGuardPriorityTarget(for:)`、combat、AI、迷雾、潜艇侦测、生产、支援、任务或胜负。
- README、flow、flowchart 和 v4.47 Agent A 提示词已同步当前真实行为，未宣称完整 CAP / 巡逻 / 截击能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.47（选中航母显示警戒锚点范围圈）.md`
- `update_log.md`

验证结果：

- Agent B 本地轻量检查：`git diff --check` 通过；`git diff --cached --check` 通过。
- Agent B 实现提交并推送：`29310c72e3a6ddab8dc4bb3e507af8a338b4c294`，commit subject 为 `v4.47: 选中航母显示警戒锚点范围圈`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `29310c72e3a6ddab8dc4bb3e507af8a338b4c294`；`gh` 当前认证账号为 `Altman-sam114`；`git diff --check 29310c72e3a6ddab8dc4bb3e507af8a338b4c294^ 29310c72e3a6ddab8dc4bb3e507af8a338b4c294` 通过。
- GitHub Actions：run `28811684483`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.47-main-29310c72e3a6-run28811684483-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28811684483/`，缓存目录大小 `132K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=29310c72e3a6ddab8dc4bb3e507af8a338b4c294`、`runId=28811684483`、`runAttempt=1`、`version=v4.47`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器或真机交互检查；最低验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备上仍建议人工检查：单选 HOLD Carrier 且有绑定翼队时 guard anchor 范围圈是否可读、多选多个 HOLD Carrier 时多个范围圈是否同时显示、HOLD Carrier 无绑定翼队时不显示额外范围圈、与高价值海军 escort ring 同屏时是否容易区分。
- 后续可继续在 guard wing 可读性基础上设计更明确的舰载机命令 UI、CAP / 巡逻 / 截击系统或 AI 航母使用，但这些不属于 v4.47。


### v4.48 / AI 航母警戒翼队

日期：2026-07-06

核心变更：

- Red AI 指挥周期现在会让空闲 operational Carrier 绑定附近空闲 Red Helicopter / Fighter 作为 guard wing，最多补齐 2 架。
- AI guard wing 复用现有 `holdPosition`、`guardAnchorCarrierID`、`updateCarrierGuardStation(for:)`、`carrierGuardPriorityTarget(for:)` 和 `isCarrierGuardContact(...)` 链路；Red wing 仍只会处理 Red 已知且自身可攻击的 Carrier 近域目标。
- 正在 attack-move、已有 target、正在普通移动、占点 reservation 或撤退中的 Red HEL/JET 不会被抢去当 guard wing；已被本周期其他 Carrier 使用的 wing 也不会重复分配。
- 后续 routine attack-move wave 仍可通过既有 `issueFormationMove(...)` 接管 Carrier / wing；本轮没有新增 CAP、巡逻、截击状态机、玩家按钮或 AI 作弊侦察。
- 玩家 Carrier HOLD、HUD、selection ring、`CV GUARD` 文案、护航摘要、生产、支援、迷雾、潜艇侦测和胜负逻辑保持原语义。
- README、flow、flowchart 和 v4.48 Agent A 提示词已同步当前真实行为，未宣称完整 CAP / 巡逻 / 截击能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.48（AI航母警戒翼队）.md`
- `update_log.md`

验证结果：

- Agent B 本地轻量检查：`git diff --check` 通过；`git diff --cached --check` 通过。
- Agent B 实现提交并推送：`ce5b46ed16bb679bfe6cb99b8170088b2958f98e`，commit subject 为 `v4.48: AI航母警戒翼队`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `ce5b46ed16bb679bfe6cb99b8170088b2958f98e`；`git diff --check ce5b46ed16bb679bfe6cb99b8170088b2958f98e^ ce5b46ed16bb679bfe6cb99b8170088b2958f98e` 通过。
- GitHub Actions：run `28812163374`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.48-main-ce5b46ed16bb-run28812163374-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28812163374/`，缓存目录大小 `132K`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=ce5b46ed16bb679bfe6cb99b8170088b2958f98e`、`runId=28812163374`、`runAttempt=1`、`version=v4.48`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器或真机交互检查；最低验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备上仍建议人工检查：Red Carrier 空闲时是否稳定绑定附近 HEL/JET、正在移动 / attack-move / retreat 的空军不被抢走、routine attack-move 是否仍能接管 Carrier 与 wing、隐藏玩家目标不会被 guard wing 泄露或攻击。
- 后续可继续在 guard wing 基础上设计更明确的舰载机命令 UI、CAP / 巡逻 / 截击系统、AI 航母进攻节奏或 Sonar Buoy 升级，但这些不属于 v4.48。


### v4.49 / 航母警戒翼队组成提示

日期：2026-07-07

核心变更：

- 单选 HOLD Carrier 时，既有 `GW` 行会在 readiness 后、`C...` 接触信息前追加当前绑定 guard wing 的 HEL/JET 组成，例如 `H1 J1`、`H2` 或 `J2`。
- 多选 HOLD Carrier 时，既有 `CV GW` 摘要会用同一口径聚合显示绑定 guard wing 组成，例如 `CV GW 3/4 Need 1 H2 J1 C2 Eng 1`。
- 组成统计只复用 `boundCarrierGuardWing(for:)` 返回的有效绑定翼队，不把附近但未绑定的 Helicopter / Fighter 计入。
- 0 数量类型会省略，空 guard wing 不追加组成，避免 HUD 文案无意义变长。
- `C` 接触数、Air / Sea / Sub / Ground / Mix 类型、`Tgt XXX`、`Eng n`、`CV GUARD` 飞机状态、anchor 范围圈、玩家 Carrier HOLD、Red AI guard wing、移动、战斗、迷雾、潜艇侦测、生产、支援、任务和胜负逻辑保持原语义。
- README、flow、flowchart 和 v4.49 Agent A 提示词已同步当前真实行为，未宣称完整 CAP / 巡逻 / 截击能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.49（航母警戒翼队组成提示）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent A 创建 v4.49 实现提示词；Agent X 复用并行只读 scout 结论，确认只读 HUD 组成提示是低风险小目标。
- Agent B 实现提交并推送：`a8f9a1aeb47930acb5b20aece742bc08fc9312f1`，commit subject 为 `v4.49: 航母警戒翼队组成提示`。
- diff reviewer 子 agent 返回 `No issues`，确认本轮只在 Carrier HOLD 的 `GW` / 多选 `CV GW` HUD 行追加 `Hn/Jn` 组成，复用 `boundCarrierGuardWing(for:)` 口径，未触碰 contact、`Eng`、AI、战斗或迷雾逻辑；该 reviewer 未运行本地测试、构建、静态检查或 `git diff --check`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `a8f9a1aeb47930acb5b20aece742bc08fc9312f1`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28838248006`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.49-main-a8f9a1aeb479-run28838248006-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28838248006/`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=a8f9a1aeb47930acb5b20aece742bc08fc9312f1`、`runId=28838248006`、`runAttempt=1`、`version=v4.49`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备上仍建议人工检查：单选 HOLD Carrier 的 `GW ... Hn/Jn ...` 宽度、多选 HOLD Carrier 的 `CV GW ... Hn/Jn ...` 宽度、空 wing 不显示组成、隐藏或未绑定 HEL/JET 不会进入组成统计。
- 后续可继续在 guard wing 基础上设计更明确的舰载机命令 UI、CAP / 巡逻 / 截击系统、AI 航母进攻节奏或 Sonar Buoy 升级，但这些不属于 v4.49。


### v4.50 / 航母警戒翼队脱离反馈

日期：2026-07-07

核心变更：

- 玩家对已被有效 Carrier guard anchor 绑定的 Helicopter / Fighter 成功下达普通移动、AMOV、直接攻击或 ordinary HOLD 时，原成功消息会追加 `CV guard released n.` 短反馈。
- 普通移动和 AMOV 在 `issueFormationMove(...)` 清理 guard anchor 前统计 release 数，并只在 `showFeedback == true` 的玩家命令路径显示消息；Red AI routine wave 的 `showFeedback=false` 路径不会外显。
- 直接攻击只统计本次实际 `canAttack` 且会被赋予 `attackTarget` 的玩家单位，避免混编选择中不能攻击目标的 bound wing 被误报。
- ordinary HOLD 会在清理前记录有效 bound wing，执行可能的 Carrier guard 重新绑定后再按最终有效 anchor 统计 release，避免同次 Carrier HOLD 重绑定误报。
- `clearCarrierGuardAnchor(for:)` 仍只清理字段，不显示消息；内部 anchor 失效维护、AI guard wing、routine wave、combat、迷雾、潜艇侦测、生产、支援、任务和胜负逻辑保持原语义。
- README、flow、flowchart 和 v4.50 Agent A 提示词已同步当前真实行为，未宣称完整 CAP / 巡逻 / 截击能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.50（航母警戒翼队脱离反馈）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent A 创建 v4.50 实现提示词；Agent X 并行只读 scout 确认该目标适合做小增量，并指出必须避免在 `clearCarrierGuardAnchor(for:)` 内产生 UI 副作用。
- Agent B 实现提交并推送：`32d3ac42c8f12bca1a5640fe5e9bdface567b568`，commit subject 为 `v4.50: 航母警戒翼队脱离反馈`。
- scout 复核当前实现方向正确：普通移动 / AMOV 只在 `showFeedback=true` 时外显、直接攻击只统计 attackers、ordinary HOLD 重绑定后再统计最终 release，Red AI routine wave 不外显；该 scout 未运行本地测试、构建、静态检查或联网。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `32d3ac42c8f12bca1a5640fe5e9bdface567b568`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28838998545`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.50-main-32d3ac42c8f1-run28838998545-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28838998545/`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=32d3ac42c8f12bca1a5640fe5e9bdface567b568`、`runId=28838998545`、`runAttempt=1`、`version=v4.50`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备上仍建议人工检查：移动 / AMOV / 直接攻击 / ordinary HOLD 的 release 消息是否可读，Carrier + wing 同次 HOLD 重绑定时不误报，AI wave 和内部 anchor 失效清理不会产生玩家消息。
- 后续可继续在 guard wing 基础上设计更明确的舰载机命令 UI、CAP / 巡逻 / 截击系统、AI 航母进攻节奏或未 HOLD Carrier 的 `Wing Hn/Jn` 组成提示，但这些不属于 v4.50。


### v4.51 / 航母翼队组成提示

日期：2026-07-07

核心变更：

- 单选未 HOLD Carrier 时，既有 `Wing` readiness 行会追加附近 HEL/JET 组成，例如 `Wing 2/2 OK H1 J1`、`Wing 1/2 Need 1 H1` 或 `Wing 2/2 OK J2`。
- 组成统计复用 `nearbyCarrierAirWing(for:)` 口径，只统计同阵营、存活、operational、非结构、位于 `highValueNavalEscortRadius` 内的 Helicopter / Fighter。
- 空翼队不追加 `H0` 或 `J0`，0 数量类型仍省略，避免 HUD 文案无意义变长。
- v4.49 的 HOLD Carrier `GW ... Hn/Jn ...` 和多选 `CV GW ... Hn/Jn ...` 语义保持不变，只把 composition helper 泛化为 `carrierAirWingCompositionSuffix(for:)`。
- Guard anchor、Carrier HOLD、Red AI guard wing、`CV guard released n.` 反馈、combat、迷雾、潜艇侦测、生产、支援、任务和胜负逻辑保持原语义。
- README、flow、flowchart 和 v4.51 Agent A 提示词已同步当前真实行为，未宣称完整 CAP / 巡逻 / 截击能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.51（航母翼队组成提示）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent A 创建 v4.51 实现提示词；Agent X 基于 v4.50 遗留建议和当前代码确认未 HOLD Carrier `Wing` 行尚无组成提示。
- Agent B 实现提交并推送：`800109cdd66b681c091e61d52cae9b34256c6f5c`，commit subject 为 `v4.51: 航母翼队组成提示`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `800109cdd66b681c091e61d52cae9b34256c6f5c`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28839427071`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.51-main-800109cdd66b-run28839427071-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28839427071/`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`ci-run.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=800109cdd66b681c091e61d52cae9b34256c6f5c`、`runId=28839427071`、`runAttempt=1`、`version=v4.51`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备上仍建议人工检查：未 HOLD Carrier 的 `Wing ... Hn/Jn` 宽度、附近空翼队进出范围时组成是否刷新、空翼队不显示组成、HOLD Carrier 的 `GW` / 多选 `CV GW` 组成和接触信息不回退。
- 后续可继续在 guard wing 基础上设计更明确的舰载机命令 UI、CAP / 巡逻 / 截击系统、AI 航母进攻节奏或多选 bound guard aircraft 的 `CV GUARD Hn/Jn` 摘要，但这些不属于 v4.51。


### v4.52 / 航母警戒翼队多选组成提示

日期：2026-07-07

核心变更：

- 多选已被有效 Carrier guard anchor 绑定的玩家 Helicopter / Fighter，且未选中 HOLD Carrier 时，HOLD 行摘要从 `CV GUARD n Dm` 扩展为 `CV GUARD n Hn/Jn Dm`。
- 组成统计复用 `carrierAirWingCompositionSuffix(for:)` 口径，只统计当前选中且 `carrierGuardAnchor(for:)` 仍有效的玩家 HEL/JET；未选中、敌方、非 HEL/JET、anchor 失效或未绑定的飞机不会计入。
- 单一类型时只显示存在的类型，例如 `CV GUARD 2 H2 D140` 或 `CV GUARD 1 J1 D95`；混合翼队显示如 `CV GUARD 2 H1 J1 D180`。
- 多选 HOLD Carrier 时仍优先显示 `CV GW x/y OK/Need Hn/Jn Cn Eng n`，不会被 bound HEL/JET 自身摘要覆盖。
- Guard anchor、Carrier HOLD、Red AI guard wing、`CV guard released n.` 反馈、combat、迷雾、潜艇侦测、生产、支援、任务和胜负逻辑保持原语义。
- README、flow、flowchart 和 v4.52 Agent A 提示词已同步当前真实行为，未宣称完整 CAP / 巡逻 / 截击能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.52（航母警戒翼队多选组成提示）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent A 创建 v4.52 实现提示词；Agent X 基于 v4.51 遗留建议选定多选 bound guard aircraft 组成提示作为低风险 HUD-only 小目标。
- 并行只读 explorer 子 agent 复核确认：只改 `groupSelectedCarrierGuardWingSummary(for:)` 字符串组装并复用 `carrierAirWingCompositionSuffix(for:)` 是安全范围；不得改变 `groupSelectionInfo` 优先级、guard 绑定/释放、目标选择、迷雾、AI、生产或战斗逻辑。该子 agent 未改文件、未运行本地测试、构建、静态检查或联网。
- Agent B 实现提交并推送：`8d9c0349bbdb27f4e4aa8035c1e823e297542a7a`，commit subject 为 `v4.52: 航母警戒翼队多选组成提示`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `8d9c0349bbdb27f4e4aa8035c1e823e297542a7a`；`gh` 当前认证账号为 `Altman-sam114`。
- GitHub Actions：run `28840037641`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.52-main-8d9c0349bbdb-run28840037641-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28840037641/`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=8d9c0349bbdb27f4e4aa8035c1e823e297542a7a`、`runId=28840037641`、`runAttempt=1`、`version=v4.52`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备上仍建议人工检查：多选 bound HEL/JET 的 `CV GUARD ... Hn/Jn ...` 宽度、混合 / 单一类型显示、未绑定或 anchor 失效飞机不计入、多选 HOLD Carrier 仍显示 `CV GW ...` 优先摘要。
- 后续可继续在 guard wing 基础上设计更明确的舰载机命令 UI、CAP / 巡逻 / 截击系统、AI 航母进攻节奏或海军科技层，但这些不属于 v4.52。


### v4.53 / 航母警戒翼队分配组成反馈

日期：2026-07-07

核心变更：

- 玩家对包含 Carrier 的选择下达 `HOLD` 且实际绑定 guard wing 时，顶部成功消息从只显示 `Guard wing n.` 扩展为 `Guard wing n Hn/Jn.`。
- 每艘本次 HOLD 后拥有 bound guard wing 的玩家 Carrier，甲板短 cue 从泛化 `CV GUARD` 改为该 Carrier 自身组成的 `GW Hn/Jn`，例如 `GW H1 J1`、`GW H2` 或 `GW J1`。
- 组成统计复用 `carrierAirWingCompositionSuffix(for:)` 和 `boundCarrierGuardWing(for:)` 口径，0 数量类型省略，不另写 HEL/JET 统计逻辑。
- 没有可绑定 HEL/JET 时不显示 guard wing 组成或 deck cue；多 Carrier 同时 HOLD 时顶部组成按去重 bound wing 聚合，deck cue 按每艘 Carrier 自身 bound wing 显示。
- `assignCarrierGuardWing(for:)` 的绑定条件、去重逻辑和返回数量保持不变；guard anchor、Carrier HOLD、Red AI guard wing、`CV guard released n.` 反馈、combat、迷雾、潜艇侦测、生产、支援、任务和胜负逻辑保持原语义。
- README、flow、flowchart 和 v4.53 Agent A 提示词已同步当前真实行为，未宣称完整 CAP / 巡逻 / 截击能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.53（航母警戒翼队分配组成反馈）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent A 创建 v4.53 实现提示词；Agent X 基于 v4.52 后的当前代码选定 Carrier HOLD 分配反馈组成提示作为低风险操作反馈小目标。
- 并行只读 explorer 子 agent 复核确认：该目标适合作为小步增量，推荐在 `issueHoldPositionOrder(units:)` 中复用 `boundCarrierGuardWing(for:)` 和 `carrierAirWingCompositionSuffix(for:)`，不得改变 `assignCarrierGuardWing` 绑定条件、AI、release 反馈、选择状态、guard ring、威胁优先、迷雾或 HOLD 回位逻辑。该子 agent 未改文件、未运行本地测试、构建、静态检查或联网。
- Agent B 实现提交并推送：`f4e56097ad4b1192c39826936741e67242420f64`，commit subject 为 `v4.53: 航母警戒翼队分配组成反馈`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `f4e56097ad4b1192c39826936741e67242420f64`。
- GitHub Actions：run `28840639326`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.53-main-f4e56097ad4b-run28840639326-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28840639326/`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=f4e56097ad4b1192c39826936741e67242420f64`、`runId=28840639326`、`runAttempt=1`、`version=v4.53`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备上仍建议人工检查：Carrier HOLD 成功消息的 `Guard wing n Hn/Jn` 宽度、每艘 Carrier 的 `GW Hn/Jn` deck cue 可读性、多 Carrier 同时 HOLD 时 cue 是否可接受、无可绑定 wing 时不显示误导 cue。
- 后续可继续在 guard wing 基础上设计更明确的舰载机命令 UI、CAP / 巡逻 / 截击系统、AI 航母进攻节奏或海军科技层，但这些不属于 v4.53。

### v4.54 / 航母警戒翼队规模口径统一

日期：2026-07-07

核心变更：

- 新增 `carrierGuardWingRequirement = 2` 作为 Carrier guard wing 的统一规模口径。
- 玩家 Carrier 下达 `HOLD` 时，每艘 Carrier 只从现有 `nearbyCarrierAirWing(for:)` 候选中绑定最近的最多 2 架 Helicopter / Fighter，并继续用 `assignedWingIDs` 避免同一架 wing 被多艘 Carrier 重复分配。
- 候选排序按距 Carrier 近到远，等距时按 entity id 固定 tie-breaker，避免等距分配结果不稳定。
- 单选 Carrier `Wing x/2` / `GW x/2`、多选 HOLD Carrier `CV GW x/y` 需求合计、Red AI 空闲 Carrier 自动补 wing 的 `missing` 均复用同一 2 架口径。
- 不改变 `nearbyCarrierAirWing(for:)` 的候选资格、guard anchor、station keeping、target priority、combat、fog、潜艇侦测、生产、支援、任务、胜负或 SKRM 重置语义。
- README、flow、flowchart 和 v4.54 Agent A 提示词已同步当前真实行为，未新增或宣称完整 CAP / 巡逻 / 截击能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.54（航母警戒翼队规模口径统一）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent A 创建 v4.54 实现提示词；Agent X 基于 v4.53 后的当前代码选定玩家 Carrier HOLD 绑定规模和 HUD / Red AI 口径一致性作为低风险小目标。
- 并行只读 explorer 子 agent 复核确认：该目标适合作为小步玩法增量，推荐统一常量、玩家每 Carrier 最近最多 2 架、保留 `assignedWingIDs`，并建议排序加入 id tie-breaker；该子 agent 未改文件、未运行本地测试、构建、静态检查或联网。
- Agent B 实现提交并推送：`ff8e311e36a43520ec5d7fcabcf05196692db5bc`，commit subject 为 `v4.54: 航母警戒翼队规模口径统一`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `ff8e311e36a43520ec5d7fcabcf05196692db5bc`。
- GitHub Actions：run `28841188673`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.54-main-ff8e311e36a4-run28841188673-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28841188673/`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=ff8e311e36a43520ec5d7fcabcf05196692db5bc`、`runId=28841188673`、`runAttempt=1`、`version=v4.54`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备上仍建议人工检查：一艘 Carrier 附近超过 2 架 HEL/JET 时只绑定最近 2 架、多艘 Carrier 同时 HOLD 时 wing 不重复归属、额外飞机未被误报为 `CV GUARD`。
- 后续可继续在 guard wing 基础上设计更明确的舰载机命令 UI、CAP / 巡逻 / 截击系统、AI 航母进攻节奏或海军科技层，但这些不属于 v4.54。

### v4.55 / 航母警戒翼队脱离组成反馈

日期：2026-07-07

核心变更：

- 玩家移动、AMOV、直接攻击或 ordinary HOLD 让有效 bound Carrier guard HEL/JET 脱离 anchor 时，顶部成功消息从 `CV guard released n.` 扩展为 `CV guard released n Hn/Jn.`。
- 新增 `carrierGuardReleaseWing(for:)` 作为 release feedback 的统一只读 wing 列表口径，并让 `carrierGuardReleaseSuffix(for:)` 复用现有 `carrierAirWingCompositionSuffix(for:)` 生成 HEL/JET 组成。
- 直接攻击、普通移动和 AMOV 都在清理 anchor 前保存本次会释放的 bound wing 列表，再复用同一 suffix 输出消息。
- ordinary HOLD 继续先记录旧 bound wing id，执行 HOLD 和可能的 Carrier 重新绑定后，再只统计最终已经脱离 anchor 的 wing 及组成，保持“同次重新绑定不误报 released”的语义。
- 不改变 `clearCarrierGuardAnchor(for:)`、`assignCarrierGuardWing(for:)`、`boundCarrierGuardWing(for:)`、候选资格、guard anchor、station keeping、target priority、combat、fog、潜艇侦测、AI、生产、支援、任务、胜负或 SKRM 重置语义。
- README、flow 和 v4.55 Agent A 提示词已同步当前真实行为，未新增或宣称完整 CAP / 巡逻 / 截击能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/prompt/v4（海军航母）/v4.55（航母警戒翼队脱离组成反馈）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent A 创建 v4.55 实现提示词；Agent X 基于 v4.54 后的当前代码选定 Carrier guard wing release feedback 组成补齐作为低风险小目标。
- 并行只读 explorer 子 agent 复核确认：该目标合理，推荐只在 `carrierGuardReleaseSuffix(for:)` 复用组成 helper，并避免改变 release 候选、ordinary HOLD 统计时机、AI、combat、fog、selection ring、HOLD 绑定和 guard contact；该子 agent 未改文件、未运行本地测试、构建、静态检查或联网。
- Agent B 实现提交并推送：`f3ce1920e5679b4dc1bdc2bc64fcb8a2dec559ca`，commit subject 为 `v4.55: 航母警戒翼队脱离组成反馈`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `f3ce1920e5679b4dc1bdc2bc64fcb8a2dec559ca`。
- GitHub Actions：run `28841685944`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.55-main-f3ce1920e567-run28841685944-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28841685944/`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=f3ce1920e5679b4dc1bdc2bc64fcb8a2dec559ca`、`runId=28841685944`、`runAttempt=1`、`version=v4.55`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备上仍建议人工检查：移动、AMOV、直接攻击和 ordinary HOLD 四条释放路径的顶部消息是否都显示 `CV guard released n Hn/Jn.`，以及同次 Carrier HOLD 重新绑定时不会误报 release。
- 后续可继续在 guard wing 基础上设计更明确的舰载机命令 UI、CAP / 巡逻 / 截击系统、AI 航母进攻节奏或海军科技层，但这些不属于 v4.55。

### v4.56 / 航母 HOLD 警戒范围空翼可见

日期：2026-07-07

核心变更：

- 玩家选中己方存活 HOLD Carrier 时，即使当前没有 bound HEL/JET guard wing，也会显示该 Carrier 自身基于 `carrierGuardThreatRadius` 的 guard anchor 范围圈。
- 选中有效 bound Carrier guard HEL/JET 时，仍继续在 anchor Carrier 上显示同一个 guard anchor 范围圈。
- 实现只移除 `shouldShowCarrierGuardAnchorCoverage(for:)` 中选中 Carrier 自身分支对 `boundCarrierGuardWing(for:)` 非空的要求；未改范围圈颜色、半径、zPosition 或 node 配置。
- `boundCarrierGuardWing(for:)` 仍只用于真实绑定统计和 HUD `GW` 口径；HOLD Carrier 没有 wing 时仍显示 `GW 0/2 Need 2` 等真实状态，不被范围圈视觉误改。
- 不改变 Carrier HOLD 绑定 HEL/JET 的条件、数量、排序、guard anchor 写入、station keeping、target priority、combat、fog、潜艇侦测、AI、生产、支援、任务、胜负或 SKRM 重置语义。
- README、flow、flowchart 和 v4.56 Agent A 提示词已同步当前真实行为，未新增或宣称完整 CAP / 巡逻 / 截击能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.56（航母HOLD警戒范围空翼可见）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent A 创建 v4.56 实现提示词；Agent X 基于 v4.55 后的当前代码选定 HOLD Carrier 空翼状态下 guard anchor 范围可见性作为低风险 visual-only 小目标。
- 并行只读 explorer 子 agent 复核确认：该目标合理，推荐只移除 `!boundCarrierGuardWing(for: entity).isEmpty`，保留 bound HEL/JET 显示 anchor ring 的现有分支，并避免改变 HUD 绑定统计、迷雾、目标合法性、contact 统计、AI、站位或攻击优先级；该子 agent 未改文件、未运行本地测试、构建、静态检查或联网。
- Agent B 实现提交并推送：`e79b6e7518d1fc12b48159c5613229d78ead6bcc`，commit subject 为 `v4.56: 航母HOLD警戒范围空翼可见`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `e79b6e7518d1fc12b48159c5613229d78ead6bcc`。
- GitHub Actions：run `28842142026`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.56-main-e79b6e7518d1-run28842142026-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28842142026/`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=e79b6e7518d1fc12b48159c5613229d78ead6bcc`、`runId=28842142026`、`runAttempt=1`、`version=v4.56`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备上仍建议人工检查：HOLD Carrier 无 bound wing 时选中是否显示 guard anchor 范围圈、未 HOLD Carrier 是否仍不显示该圈、bound HEL/JET 选中时 anchor ring 是否保持。
- 后续可继续在 guard wing 基础上设计更明确的舰载机命令 UI、CAP / 巡逻 / 截击系统、AI 航母进攻节奏或海军科技层，但这些不属于 v4.56。

### v4.57 / AI 航母警戒翼队保留护航

日期：2026-07-07

核心变更：

- Red routine attack-move 波次在构造普通 idle assault candidates 时，会排除当前仍有有效 Carrier anchor 的 Red Helicopter / Fighter。
- 新增 `isEnemyCarrierGuardWingReservedForAnchor(_:)` 作为 AI routine wave 候选过滤 helper，只命中 Red HEL/JET 且 `carrierGuardAnchor(for:) != nil` 的有效绑定翼队。
- 已绑定 Red Carrier guard wing 的 HEL/JET 会继续走现有 Carrier HOLD anchor、station keeping 和近域已知威胁优先链路，不会在同一指挥周期被 ordinary routine assault wave 立即通过 `issueFormationMove(... attackMove: true)` 抽走。
- 未绑定 Red HEL/JET、Red Carrier、Battleship 和其他作战单位仍按原 routine wave、低血撤退、Veteran / Elite 保护和高价值海军 escort 门槛参与 AI 行为。
- README、flow 和 v4.57 Agent A 提示词已同步当前真实行为，未新增或宣称完整 CAP / 巡逻 / 截击能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/prompt/v4（海军航母）/v4.57（AI航母警戒翼队保留护航）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent A 创建 v4.57 实现提示词；Agent X 基于 v4.56 后的当前代码选定 Red AI routine wave 保留已绑定 Carrier guard wing 作为低风险 AI 稳定性小目标。
- 并行只读 explorer 子 agent 复核确认：当前修复已经放在 `commandEnemyAttackers(_:)` 的 routine wave 入口过滤，避免修改 `issueFormationMove(...)` 的通用释放语义；该子 agent 未改文件、未运行本地测试、构建、静态检查或联网。
- Agent B 实现提交并推送：`fb90cc3ca8019479e07cf2fac882a4b66c1e406d`，commit subject 为 `v4.57: AI航母警戒翼队保留护航`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `fb90cc3ca8019479e07cf2fac882a4b66c1e406d`。
- GitHub Actions：run `28842809505`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.57-main-fb90cc3ca801-run28842809505-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28842809505/`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=fb90cc3ca8019479e07cf2fac882a4b66c1e406d`、`runId=28842809505`、`runAttempt=1`、`version=v4.57`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备上仍建议人工检查：Red Carrier 绑定 guard wing 后普通进攻波不再马上抽走 HEL/JET、未绑定 Red 空军仍能加入进攻波、玩家命令释放 guard wing 的语义不变。
- 后续可继续单独设计 Carrier battle group，让 Carrier 真正出击时按明确规则携带 escort / wing；这不属于 v4.57。

### v4.58 / AI 航母战斗群携带警戒翼队

日期：2026-07-07

核心变更：

- Red Carrier 进入 routine provisional assault wave 时，会把该 Carrier 当前有效、空闲、同 anchor 的 bound HEL/JET guard wing 追加到本轮 assault candidates。
- 追加的 bound wing 会先排除本轮应撤退的低血飞机；如果 anchor Carrier 本轮被低血撤退移出候选，该 wing 也不会参与 escort 计算或最终出击。
- `enemyAssaultWaveKeepingCarrierGuardAnchors(_:)` 确保 bound wing 只有在 anchor Carrier 也保留于 accepted wave 时才会随同进入最终 `issueFormationMove(... attackMove: true)`。
- 已绑定 Red Carrier guard wing 平时仍不会作为 ordinary idle assault candidate 被 routine wave 抽走；只有 anchor Carrier 自身被接受出击时，才随同形成小型 battle group。
- 不改变玩家 Carrier guard wing、玩家命令释放语义、HUD、范围圈、释放反馈、潜艇侦测、迷雾、生产、支援、任务、胜负或 SKRM 重置语义。
- README、flow 和 v4.58 Agent A 提示词已同步当前真实行为，未新增或宣称完整 CAP / 巡逻 / 截击能力。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/prompt/v4（海军航母）/v4.58（AI航母战斗群携带警戒翼队）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent A 创建 v4.58 实现提示词；Agent X 基于 v4.57 后的当前代码选定 Red Carrier 入波时携带自身 bound guard wing 作为低风险 AI battle group 小目标。
- 并行只读 explorer 子 agent 复核确认：当前代码不支持 Carrier 同波次带上 bound wing；推荐在 `commandEnemyAttackers(_:)` 的 provisional wave 之后追加 Carrier 的 `boundCarrierGuardWing(for:)`，并防止 Carrier 被过滤后 wing 孤立出击。该子 agent 未改文件、未运行本地测试、构建、静态检查或联网。
- Agent B 实现提交并推送：`c9678ded5511561e7b47deb68e7d541dae8d2bf8`，commit subject 为 `v4.58: AI航母战斗群携带警戒翼队`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `c9678ded5511561e7b47deb68e7d541dae8d2bf8`。
- GitHub Actions：run `28844236580`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.58-main-c9678ded5511-run28844236580-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28844236580/`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=c9678ded5511561e7b47deb68e7d541dae8d2bf8`、`runId=28844236580`、`runAttempt=1`、`version=v4.58`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备上仍建议人工检查：Red Carrier 被接受出击时 bound HEL/JET 是否随队 attack-move、Carrier 被低血撤退或护航门槛过滤时 bound wing 是否继续留在 guard anchor、未绑定 Red 空军仍能按常规角色加入波次。
- 后续可继续细化 Carrier battle group 的出击可读性、战斗群组成反馈或更完整的舰载机命令 UI；这些不属于 v4.58。

### v4.59 / AI 主攻波 HUD 摘要

日期：2026-07-07

核心变更：

- 新增 `lastEnemyAssaultWaveSummary`，记录最近一次玩家可感知的 Red routine assault wave 子集摘要。
- Red 主攻波成功下发后，先用 `isKnownToFaction(..., observer: .player)` 过滤出玩家已知的 wave 单位；只有该子集非空时才更新 HUD 摘要。
- HUD Red 状态行从长文本压缩为 `R# F# ...`，默认显示 `AI <difficulty>`；有可感知主攻波时显示 `Wave n Lx/Ax/Nx`，并在非零时追加 `CVc`、`Hh`、`Jj`。
- 摘要只统计玩家已知的 wave 子集，不显示目标坐标、隐藏单位位置、隐藏单位组成或额外侦察信息；完全不可知的 Red wave 不更新玩家可见摘要。
- `SKRM` 重开会清空 `lastEnemyAssaultWaveSummary`。
- 不改变 AI 进攻选择、Carrier guard wing battle group、低血撤退、escort 门槛、fog、combat、production、support、mission 或 victory 语义。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/prompt/v4（海军航母）/v4.59（AI主攻波HUD摘要）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent A 创建 v4.59 实现提示词；Agent X 基于 v4.58 后的当前代码选定 Red 最近主攻波可感知 HUD 摘要作为低风险 AI 可读性小目标。
- 并行只读 explorer 子 agent 复核确认：推荐使用现有 `aiStatusLabel`，不使用顶部消息；必须避免泄露隐藏 Carrier / wing 组成。该子 agent 未改文件、未运行本地测试、构建、静态检查或联网。
- Agent B 实现提交并推送：`eba1215aef31c501942563cc1715543869ea61ec`，commit subject 为 `v4.59: AI主攻波HUD摘要`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `eba1215aef31c501942563cc1715543869ea61ec`。
- GitHub Actions：run `28846430390`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.59-main-eba1215aef31-run28846430390-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28846430390/`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=eba1215aef31c501942563cc1715543869ea61ec`、`runId=28846430390`、`runAttempt=1`、`version=v4.59`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备上仍建议人工检查：HUD 状态行在无可感知 wave 时显示 `R# F# AI ...`，有可感知 wave 后显示 `R# F# Wave ...` 且不溢出，隐藏 Red wave 不提前泄露组成，`SKRM` 重开后摘要清空。
- 后续可继续细化 AI wave 状态的持续时间、更多玩家可感知事件摘要或 Carrier battle group 可读性，但这些不属于 v4.59。

### v4.60 / AI 主攻波 HUD 摘要过期

日期：2026-07-07

核心变更：

- 新增 `lastEnemyAssaultWaveSummaryTime` 和 `enemyAssaultWaveSummaryDuration = 12`，让 Red 主攻波 HUD 摘要成为有时效的显示状态。
- `updateEnemyAssaultWaveSummary(for:)` 仍只在玩家已知 wave 子集非空时更新摘要，并同步刷新摘要时间戳。
- `updateHUD()` 通过 `currentEnemyAssaultWaveSummary()` 判断摘要是否仍有效；超过约 12 秒后恢复显示 `AI <difficulty>`。
- `SKRM` 重开会同时清空 `lastEnemyAssaultWaveSummary` 和时间戳。
- 不改变 AI 进攻选择、Carrier guard wing battle group、低血撤退、escort 门槛、fog、combat、production、support、mission 或 victory 语义。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/prompt/v4（海军航母）/v4.60（AI主攻波HUD摘要过期）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent A 创建 v4.60 实现提示词；Agent X 基于 v4.59 后的当前代码选定 Red 主攻波 HUD 摘要过期作为低风险 AI 可读性小目标。
- 并行只读 explorer 子 agent 复核确认：时间戳使用 `lastUpdateTime`，过期 helper 只影响 HUD 展示，不参与 AI 决策、战斗、移动或目标选择；该子 agent 未改文件、未运行本地测试、构建、静态检查或联网。
- Agent B 实现提交并推送：`2309520f91d199f635be05da27b7ebe3a2a4ecdd`，commit subject 为 `v4.60: AI主攻波HUD摘要过期`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `2309520f91d199f635be05da27b7ebe3a2a4ecdd`。
- GitHub Actions：run `28846987775`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.60-main-2309520f91d1-run28846987775-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28846987775/`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=2309520f91d199f635be05da27b7ebe3a2a4ecdd`、`runId=28846987775`、`runAttempt=1`、`version=v4.60`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备上仍建议人工检查：HUD 状态行在可感知 wave 后短暂显示 `R# F# Wave ...`，约 12 秒后恢复 `R# F# AI ...`，新的可感知 wave 能刷新摘要，隐藏 Red wave 不提前泄露组成，`SKRM` 重开后摘要清空。
- 后续可继续细化更多玩家可感知战场事件摘要、AI 主攻节奏提示或 Carrier battle group 可读性，但这些不属于 v4.60。

### v4.61 / AI 航母战斗群携带站位翼队

日期：2026-07-07

核心变更：

- 新增 `canEnemyCarrierGuardWingJoinAssault(_:with:)`，作为 Red Carrier 入波携带自身 bound guard wing 的专用过滤 helper。
- 当 Red anchor Carrier 自身进入 routine provisional assault wave 时，同 anchor、有效、无 attack target、无 attack-move、未撤退且不应低血回修的 bound HEL/JET 可加入本轮 assault candidates，即使它们正在返回 guard station。
- `isAvailableEnemyCarrierGuardWing(_:)` 保持原样，Red Carrier 自动绑定候选和 ordinary idle 语义仍要求 wing 没有 destination。
- ordinary routine assault candidates 仍排除已绑定 Red Carrier guard wing；只有 anchor Carrier 自身入波时，站位中的 wing 才可随队。
- 不改变玩家 Carrier guard wing、玩家命令释放语义、AI 目标、escort 门槛、低血撤退、fog、combat、production、support、mission 或 victory 语义。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/prompt/v4（海军航母）/v4.61（AI航母战斗群携带站位翼队）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent A 创建 v4.61 实现提示词；Agent X 基于 v4.60 后的当前代码选定 Red Carrier battle group 携带站位中的 guard wing 作为窄范围 AI 航母行为补齐。
- 并行只读 explorer 子 agent 复核候选目标；另一只读 explorer 子 agent 复核最终 diff，确认新 helper 只放宽 `destination == nil` 条件，未影响 ordinary routine candidates、自动绑定候选、玩家 release、低血撤退、迷雾或战斗；这些子 agent 均未改文件、未运行本地测试、构建、静态检查或联网。
- Agent B 实现提交并推送：`4d8b604beb2e21ddb04267ad5f676d8134530205`，commit subject 为 `v4.61: AI航母战斗群携带站位翼队`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `4d8b604beb2e21ddb04267ad5f676d8134530205`。
- GitHub Actions：run `28848767781`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.61-main-4d8b604beb2e-run28848767781-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28848767781/`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=4d8b604beb2e21ddb04267ad5f676d8134530205`、`runId=28848767781`、`runAttempt=1`、`version=v4.61`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备上仍建议人工检查：Red Carrier 被接受出击时，正在返回 guard station 的同 anchor HEL/JET 是否随队 attack-move；有 attack target、attack-move、低血应撤退或其他 anchor 的 wing 是否仍不会被携带；普通 bound guard wing 是否仍不会在 anchor Carrier 未出击时被 routine wave 单独抽走。
- 后续可继续细化 AI wave HUD 的“已感知子集”措辞、多选 HOLD Carrier 接触类型 / 目标摘要，或更完整的舰载机命令 UI；这些不属于 v4.61。

### v4.62 / 多选航母警戒接触目标摘要

日期：2026-07-07

核心变更：

- 多选玩家 HOLD Carrier 的 `CV GW` 摘要继续聚合 bound wing 数、需求、HEL/JET 组成、去重 `C` 和非零 `Eng`。
- `C` 非零时，多选 `CV GW` 摘要现在追加合法 guard contact 类型：`Air` / `Sea` / `Sub` / `Ground` / `Mix`。
- `C` 非零且存在优先接触时，多选 `CV GW` 摘要追加 `Tgt XXX`，优先规则沿用单选 Carrier 的 priority、anchor 距离和 entity id tie-breaker。
- `C0` 时仍只显示 `C0`，不追加类型或目标。
- 所有 contact 仍来自 `isCarrierGuardContact(...)`，只读复用已知、可攻击、Carrier 近域和 wing HOLD 警戒半径边界；不写入 `attackTarget`、迷雾集合、命令状态、AI 状态或战斗状态。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/prompt/v4（海军航母）/v4.62（多选航母警戒接触目标摘要）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent A 创建 v4.62 实现提示词；Agent X 基于 v4.61 后的当前代码选定多选 HOLD Carrier guard contact 类型 / 目标摘要作为小范围 HUD 可读性增强。
- 只读 explorer 子 agent 复核候选目标与最终 diff，确认改动只在 `groupCarrierGuardWingSummary(for:)` 内新增 HUD 聚合字段和字符串拼接，仍走 `isCarrierGuardContact(...)`，未泄露隐藏单位，未改命令、战斗、AI 或迷雾；该子 agent 未改文件、未运行本地测试、构建、静态检查或联网。
- Agent B 实现提交并推送：`bc42082a8e79d5090570fdadc66684c42cd1f9a2`，commit subject 为 `v4.62: 多选航母警戒接触目标摘要`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `bc42082a8e79d5090570fdadc66684c42cd1f9a2`。
- GitHub Actions：run `28849514163`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.62-main-bc42082a8e79-run28849514163-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28849514163/`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=bc42082a8e79d5090570fdadc66684c42cd1f9a2`、`runId=28849514163`、`runAttempt=1`、`version=v4.62`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备上仍建议人工检查：多选多个 HOLD Carrier 且存在已知合法 guard contacts 时，`CV GW` 是否追加类型和 `Tgt XXX`；`C0` 时是否仍保持紧凑；隐藏敌方是否不会通过该摘要泄露。
- 后续可继续微调 AI wave HUD 的“已感知子集”措辞、Carrier guard wing 命令 UI 或更完整的舰载机巡逻 / 截击能力；这些不属于 v4.62。

### v4.63 / AI 主攻波已感知摘要措辞

日期：2026-07-07

核心变更：

- Red routine assault wave 成功下发后，HUD Red 状态行的玩家可感知 wave 子集摘要首段从 `Wave n` 改为 `Seen n`。
- `Seen n` 仍只统计 `knownWave = wave.filter { isKnownToFaction($0, observer: .player) }` 的玩家已知子集数量，不表示完整 Red wave 总规模。
- 组成摘要仍保持 `Lx/Ax/Nx`，非零时追加 `CVc`、`Hh`、`Jj`。
- 12 秒过期、`SKRM` 清空、隐藏单位过滤、AI 选波、目标、护航门槛、低血撤退、Carrier guard wing、战斗、生产、支援、任务和胜负逻辑均未改变。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/prompt/v4（海军航母）/v4.63（AI主攻波已感知摘要措辞）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent A 创建 v4.63 实现提示词；Agent X 基于 v4.62 遗留事项选定 AI 主攻波 HUD “已感知子集”措辞作为小范围 HUD 可读性增量。
- 只读 explorer 子 agent 定位并确认：最小安全改动点是 `enemyAssaultWaveSummary(for:)` 中的字符串前缀；`wave.count` 实际来自已过滤的 `knownWave`，该 helper 只返回字符串，不影响 AI、战斗、移动、迷雾或感知状态；该子 agent 未改文件、未运行本地测试、构建、静态检查或联网。
- Agent B 实现提交并推送：`47dd836e0b30a077dc2f5417d7aa9973ab62c639`，commit subject 为 `v4.63: AI主攻波已感知摘要措辞`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `47dd836e0b30a077dc2f5417d7aa9973ab62c639`。
- GitHub Actions：run `28850163391`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.63-main-47dd836e0b30-run28850163391-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28850163391/`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=47dd836e0b30a077dc2f5417d7aa9973ab62c639`、`runId=28850163391`、`runAttempt=1`、`version=v4.63`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备上仍建议人工检查：玩家看见 Red routine assault wave 子集时 HUD 是否显示 `R# F# Seen n Lx/Ax/Nx`，约 12 秒后是否恢复 `AI <difficulty>`，隐藏 Red wave 是否不会提前泄露数量或组成。
- 后续可继续细化 Carrier guard wing 命令 UI、更多玩家可感知战场事件摘要，或拆分更完整的舰载机巡逻 / 截击能力；这些不属于 v4.63。

### v4.64 / HOLD 按钮航母警戒提示

日期：2026-07-07

核心变更：

- `HOLD` 按钮 subtitle 不再固定只显示 `guard`，会根据当前玩家移动单位选择只读显示上下文提示。
- 当前选择包含玩家 Carrier 时，`HOLD` subtitle 显示 `CV GW`，提示本次 HOLD 会尝试让 Carrier 绑定附近 HEL/JET guard wing。
- 当前选择包含已绑定有效 Carrier guard anchor 的玩家 HEL/JET，且未选中 Carrier 时，`HOLD` subtitle 显示 `CV rel`，提示 ordinary HOLD 会释放旧 Carrier guard anchor。
- 其他选择仍显示 `guard`。
- 本轮只新增 `holdButtonSubtitle()` 并接入 `subtitle(for:)` 的 `.holdPosition` 分支；不改变 `issueHoldPositionOrder(...)`、`assignCarrierGuardWing(...)`、`clearCarrierGuardAnchor(...)`、`carrierGuardAnchor(...)`、AI、战斗、迷雾、生产、支援、任务或胜负逻辑。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/prompt/v4（海军航母）/v4.64（HOLD按钮航母警戒提示）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent A 创建 v4.64 实现提示词；Agent X 基于 v4.63 遗留事项选定 `HOLD` 按钮 Carrier guard wing subtitle 作为小范围命令 UI 可读性增量。
- 只读 explorer 子 agent 定位并确认：最小安全改动点是 `subtitle(for:)` 的 `.holdPosition` 分支和一个只读 helper；不得修改 HOLD 命令语义、Carrier guard anchor 写入 / 清理、AI guard wing、战斗或迷雾；该子 agent 未改文件、未运行本地测试、构建、静态检查或联网。
- Agent B 实现提交并推送：`b72b3f29771d3b08ef2d2d517d4f730209ccb0a5`，commit subject 为 `v4.64: HOLD按钮航母警戒提示`。
- Agent C 复核：本地 `main`、`origin/main`、`HEAD` 和 Actions run head SHA 均为 `b72b3f29771d3b08ef2d2d517d4f730209ccb0a5`。
- GitHub Actions：run `28851210871`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.64-main-b72b3f29771d-run28851210871-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28851210871/`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=b72b3f29771d3b08ef2d2d517d4f730209ccb0a5`、`runId=28851210871`、`runAttempt=1`、`version=v4.64`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备上仍建议人工检查：选中普通移动单位时 `HOLD` subtitle 是否仍为 `guard`，选中 Carrier 时是否显示 `CV GW`，选中已绑定 Carrier guard HEL/JET 且未选中 Carrier 时是否显示 `CV rel`，点击 HOLD 后原有绑定 / 释放行为是否保持。
- 后续可继续细化 Carrier guard wing 命令 UI、更多玩家可感知战场事件摘要，或拆分更完整的舰载机巡逻 / 截击能力；这些不属于 v4.64。

### v4.65 / HOLD 航母警戒缺口反馈

日期：2026-07-07

核心变更：

- 玩家对包含 Carrier 的机动单位选择下达 `HOLD` 后，顶部成功消息现在总会只读汇总该次 Carrier guard wing 最终绑定结果。
- 单 Carrier 没有绑定到 HEL/JET 时，消息会显示 `Guard wing 0 Need 2.`；只绑定 1 架时显示 `Guard wing 1 Hn/Jn Need 1.`；满编时继续显示 `Guard wing 2 Hn/Jn.` 且不显示 `Need 0`。
- 多 Carrier 同选时，需求数按 `Carrier 数 * carrierGuardWingRequirement` 聚合，绑定 HEL/JET 按实体 id 去重，组成后缀继续复用 `carrierAirWingCompositionSuffix(for:)` 的 `Hn/Jn` 口径。
- 甲板 cue 仍只在实际绑定到 guard wing 时显示，不为 `0 Need n` 新增 cue。
- 本轮只改变 `issueHoldPositionOrder(units:)` 中成功消息的只读 suffix；不改变 `assignCarrierGuardWing(...)`、`guardAnchorCarrierID` 写入 / 清理、普通 HOLD、release 反馈、AI、战斗、迷雾、生产、支援、任务或胜负逻辑。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/prompt/v4（海军航母）/v4.65（HOLD航母警戒缺口反馈）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent A 创建 v4.65 实现提示词；Agent X 基于 v4.64 遗留事项和两个只读子 agent 侦查结果，选定 Carrier HOLD 后 guard wing 缺口反馈作为小范围命令 UI 可读性增量。
- 只读 reviewer 子 agent 复核当前 diff，结论为 `No issues`；该子 agent 未改文件、未运行本地测试、构建或静态检查。
- Agent B 实现提交并推送：`b031c32a6974b9cd333d8b81e5c9cb390ae75c75`，commit subject 为 `v4.65: HOLD航母警戒缺口反馈`。
- Agent C 复核：GitHub Actions run head branch 为 `main`，head SHA 为 `b031c32a6974b9cd333d8b81e5c9cb390ae75c75`，与本轮实现 commit 一致。
- GitHub Actions：run `28855983038`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`。
- artifact：`desert-frontline-ci-v4.65-main-b031c32a6974-run28855983038-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28855983038/`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=b031c32a6974b9cd333d8b81e5c9cb390ae75c75`、`runId=28855983038`、`runAttempt=1`、`version=v4.65`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。
- artifact 下载目录大小约 `100K`，未下载大体积无关产物。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备上仍建议人工检查：Carrier HOLD 附近无 HEL/JET、1 架 HEL/JET、满 2 架 HEL/JET 和多 Carrier 同选时的顶部消息是否分别显示预期 `Guard wing` / `Need` 结果，且普通 HOLD release 反馈是否保持。
- 后续可继续细化 Carrier guard wing 命令 UI、更多玩家可感知战场事件摘要，或拆分更完整的舰载机巡逻 / 截击能力；这些不属于 v4.65。

### v4.66 / 单机警戒目标状态

日期：2026-07-07

核心变更：

- 单选玩家已绑定有效 Carrier guard anchor 的 HEL/JET 时，`CV GUARD` 状态行现在会在存在合法 Carrier guard contact 时追加只读 `Tgt XXX Air/Sea/Sub/Ground` 摘要。
- 目标短码来自 `target.kind.shortCode`，类型复用 `carrierGuardContactType(for:)`；目标选择复用 `carrierGuardPriorityTarget(for:)`，继续间接遵守 `isCarrierGuardContact(...)`、`canAttack(...)`、Carrier 近域、HOLD 站位警戒半径和 `isKnownToFaction(...)` 迷雾边界。
- 没有合法 contact 时，单选 bound HEL/JET 状态行仍保持 `CV GUARD Dn  Guard ...`。
- 本轮只改变 `carrierGuardWingStatusLine(for:)` 的只读 HUD 文案；不写入 `attackTarget`、`revealedUntil`、迷雾集合、命令状态或 AI 状态，也不改变 Carrier 单选 / 多选摘要、`Eng n`、release feedback、guard ring、AI、战斗、生产、支援、任务或胜负逻辑。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/prompt/v4（海军航母）/v4.66（单机警戒目标状态）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent A 创建 v4.66 实现提示词；Agent X 基于 v4.65 遗留事项和只读子 agent 侦查结果，选定单选 bound HEL/JET 的合法 guard target 状态作为小范围命令 UI 可读性增量。
- 只读 reviewer 子 agent 复核当前 diff，结论为 `No issues`；该子 agent 未改文件、未运行本地测试、构建或静态检查。
- Agent B 实现提交并推送：`cedc0259f09bf5602c6f890704a9069d8b1e3d7d`，commit subject 为 `v4.66: 单机警戒目标状态`。
- Agent C 复核：GitHub Actions run head branch 为 `main`，head SHA 为 `cedc0259f09bf5602c6f890704a9069d8b1e3d7d`，与本轮实现 commit 一致。
- GitHub Actions：run `28862100898`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`。
- artifact：`desert-frontline-ci-v4.66-main-cedc0259f09b-run28862100898-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28862100898/`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=cedc0259f09bf5602c6f890704a9069d8b1e3d7d`、`runId=28862100898`、`runAttempt=1`、`version=v4.66`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。
- artifact 下载目录大小约 `100K`，未下载大体积无关产物。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备上仍建议人工检查：单选未绑定 HEL/JET、bound HEL/JET 无合法 contact、bound HEL/JET 有合法 contact 时的 `CV GUARD` 状态行是否分别保持/显示预期 `Tgt`，且隐藏目标不会通过 HUD 泄露。
- 后续可继续细化 Carrier guard wing 命令 UI、更多玩家可感知战场事件摘要，或拆分更完整的舰载机巡逻 / 截击能力；这些不属于 v4.66。

### v4.67 / 多机警戒目标摘要

日期：2026-07-07

核心变更：

- 多选玩家已绑定有效 Carrier guard anchor 的 HEL/JET，且未选中 HOLD Carrier 时，`CV GUARD n Hn/Jn Dm` 摘要现在会在存在合法 Carrier guard contact 时追加只读 `Tgt XXX Air/Sea/Sub/Ground`。
- 多个 selected guard wing 同时存在候选 contact 时，摘要目标按 `carrierGuardTargetPriority(for:target:)`、target 到 anchor Carrier 距离和 target id 稳定打平。
- 目标合法性继续来自 `carrierGuardPriorityTarget(for:)`，间接遵守 `isCarrierGuardContact(...)`、可攻击、Carrier 近域、HOLD 站位警戒半径和 `isKnownToFaction(...)` 迷雾边界。
- 没有合法 contact 时，多选摘要仍保持原有 `CV GUARD n Hn/Jn Dm`。
- 本轮只改变多选 bound HEL/JET 的只读 HUD 摘要；不写入 `attackTarget`、迷雾集合、命令状态或 AI 状态，也不改变单选 bound HEL/JET、Carrier `GW` 摘要、`Eng n`、release feedback、guard ring、AI、战斗、生产、支援、任务或胜负逻辑。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/prompt/v4（海军航母）/v4.67（多机警戒目标摘要）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent A 创建 v4.67 实现提示词；Agent X 基于 v4.66 遗留事项和只读子 agent 侦查结果，选定多选 bound HEL/JET 的合法 guard target 摘要作为小范围命令 UI 可读性增量。
- 只读 reviewer 子 agent 复核当前 diff，结论为 `No issues`；该子 agent 未改文件、未运行本地构建或联网，但误运行了一次 `git diff --check`，未作为本轮验收依据。
- Agent B 实现提交并推送：`de81741fc3cf5f3fdad5f314bbdd5a7645c027e8`，commit subject 为 `v4.67: 多机警戒目标摘要`。
- Agent C 复核：GitHub Actions run head branch 为 `main`，head SHA 为 `de81741fc3cf5f3fdad5f314bbdd5a7645c027e8`，与本轮实现 commit 一致。
- GitHub Actions：run `28864746853`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`。
- artifact：`desert-frontline-ci-v4.67-main-de81741fc3cf-run28864746853-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28864746853/`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=de81741fc3cf5f3fdad5f314bbdd5a7645c027e8`、`runId=28864746853`、`runAttempt=1`、`version=v4.67`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。
- artifact 下载目录大小约 `116K`，未下载大体积无关产物。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互或本地测试；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备上仍建议人工检查：多选 bound HEL/JET 无合法 contact 时是否保持 `CV GUARD n Hn/Jn Dm`，有合法 contact 时是否追加 `Tgt XXX Air/Sea/Sub/Ground`，且隐藏目标不会通过 HUD 泄露。
- 后续可继续细化 Carrier guard wing 命令 UI、更多玩家可感知战场事件摘要，或拆分更完整的舰载机巡逻 / 截击能力；这些不属于 v4.67。

### v4.68 / AMOV 按钮航母警戒释放提示

日期：2026-07-07

核心变更：

- `AMOV` 按钮 subtitle 不再固定只显示 `push`，会在当前 attack-move 选择会释放 Carrier guard 关系时只读显示 `CV rel`。
- 选中玩家可战斗移动单位中存在已绑定有效 Carrier guard anchor 的 HEL/JET 时，`AMOV` subtitle 显示 `CV rel`。
- 选中玩家 HOLD Carrier 且该 Carrier 当前有 bound guard wing 时，`AMOV` subtitle 显示 `CV rel`，预告该 Carrier 退出 HOLD 后会让相关 guard anchor 失效。
- 其他可战斗移动单位选择仍显示 `push`。
- 本轮只新增 `attackMoveButtonSubtitle()` 并接入 `subtitle(for:)` 的 `.attackMove` 分支；不改变 AMOV 执行、release feedback、`clearCarrierGuardAnchor(...)`、HOLD、Carrier guard station keeping、AI、战斗、迷雾、生产、支援、任务或胜负逻辑。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/prompt/v4（海军航母）/v4.68（AMOV按钮航母警戒释放提示）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent A 创建 v4.68 实现提示词；Agent X 基于 v4.67 遗留事项和只读子 agent 侦查结果，选定 `AMOV` 按钮 Carrier guard release 预告作为小范围命令 UI 可读性增量。
- 只读 reviewer 子 agent 复核当前 diff，结论为 `No issues`；该子 agent 未改文件、未运行本地测试、构建、静态检查或联网。
- Agent B 实现提交并推送：`23b052215bfc7f14178e7d596f29b567526227f0`，commit subject 为 `v4.68: AMOV按钮航母警戒释放提示`。
- Agent C 复核：GitHub Actions run head branch 为 `main`，head SHA 为 `23b052215bfc7f14178e7d596f29b567526227f0`，与本轮实现 commit 一致。
- GitHub Actions：run `28865889903`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`。
- artifact：`desert-frontline-ci-v4.68-main-23b052215bfc-run28865889903-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28865889903/`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=23b052215bfc7f14178e7d596f29b567526227f0`、`runId=28865889903`、`runAttempt=1`、`version=v4.68`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。
- artifact 下载目录大小约 `116K`，未下载大体积无关产物。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 当前没有独立 XCTest target，真实设备上仍建议人工检查：普通 combat selection 的 `AMOV` subtitle 是否仍为 `push`，bound HEL/JET 或带 bound guard wing 的 HOLD Carrier 选择是否显示 `CV rel`，点击 AMOV 后原有 release feedback 和 attack-move 行为是否保持。
- 后续可继续细化 bound HEL/JET `CV GUARD` 接触数 `C0/Cn`、Carrier guard wing 命令 UI、更多玩家可感知战场事件摘要，或拆分更完整的舰载机巡逻 / 截击能力；这些不属于 v4.68。

### v4.69 / 启动视口自适应修复

日期：2026-07-07

核心变更：

- `GameView` 改为用 `GeometryReader` 承载全屏 `SpriteView`，并显式设置 SpriteKit 视图 frame 为当前 SwiftUI 容器尺寸。
- `SpriteView` 和外层容器增加黑色背景兜底，降低场景尚未渲染或视图未铺满时露出系统白屏的风险。
- `SceneHolder` 保留非零初始 `GameScene(size: 1366x1024)`，但将 `scaleMode` 从 `.aspectFill` 改为 `.resizeFill`。
- 新增 `resizeScene(to:)`，在 `onAppear` 和窗口尺寸变化时把有效容器尺寸同步到 `scene.size`，让 HUD、camera clamp、小地图 camera box 和触摸坐标以真实窗口尺寸布局。
- 本轮只修改 SwiftUI / SpriteKit 宿主和启动视口适配；不改变 `GameScene.didMove(to:)` 初始化链路、地图、单位、AI、战斗、HUD 内容、命令、迷雾、任务、胜负或经济规则。
- 当前工作区存在用户本地 `DesertFrontline.xcodeproj/project.pbxproj` 的 `DEVELOPMENT_TEAM = C9YV46L3GA;` 签名改动；本轮提交未包含该无关改动。

关键文件：

- `DesertFrontline/GameView.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.69（启动视口自适应修复）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮不以本地测试、本地静态检查、本机构建或 `git diff --check` 作为验收依据；提交后通过 GitHub Actions 云端验证。
- Agent A 创建 v4.69 实现提示词；用户反馈打开后黑屏 / 白屏不可玩，Agent X 暂停继续扩展玩法，优先选择 SwiftUI / SpriteKit 视口自适应作为启动阻断热修。
- 只读 reviewer 子 agent 复核当前 diff，确认 `GameView` 修复方向无问题、文档已同步、暂存区未混入 `project.pbxproj`；该子 agent 未改文件、未构建、未联网，但误运行了一次仅针对已暂存文件的 `git diff --cached --check`，未作为本轮验收依据。
- Agent B 实现提交并推送：`53d82d9a4b4189948ab14b3869ba63e15b681a02`，commit subject 为 `v4.69: 修复启动视口空白`。
- Agent C 复核：GitHub Actions run head branch 为 `main`，head SHA 为 `53d82d9a4b4189948ab14b3869ba63e15b681a02`，与本轮实现 commit 一致。
- GitHub Actions：run `28868381367`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`。
- artifact：`desert-frontline-ci-v4.69-main-53d82d9a4b41-run28868381367-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-28868381367/`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=53d82d9a4b4189948ab14b3869ba63e15b681a02`、`runId=28868381367`、`runAttempt=1`、`version=v4.69`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`testOutcome=skipped`；`xcodebuild.log` 包含 `** BUILD SUCCEEDED **`。
- artifact 下载目录大小约 `100K`，未下载大体积无关产物。

遗留事项：

- 本轮未运行本机 Xcode build、模拟器、真机交互、本地测试、本地静态检查或 `git diff --check`；验证依据是云端 generic iOS device build 结果包。
- 黑屏 / 白屏是否完全消失仍需要人工打开最新 `origin/main` 构建在目标设备或云端可交互环境确认；若仍为空白，下一轮应优先采集启动日志或截图，而不是继续扩展玩法。
- 后续可继续细化 bound HEL/JET `CV GUARD` 接触数 `C0/Cn`、Carrier guard wing 命令 UI、更多玩家可感知战场事件摘要，或拆分更完整的舰载机巡逻 / 截击能力；这些不属于 v4.69。

### v4.70 / 启动闪退保护与云端探针

日期：2026-07-10

核心变更：

- `GameScene.didChangeSize(_:)` 在地形尚未初始化时提前返回，避免 `.resizeFill` 启动阶段过早调用 `layoutHUD()` 并由小地图读取空 `terrain` 导致数组越界。
- GitHub Actions 在 generic iOS device build 后增加 iOS Simulator 启动探针，动态选择可用 iPhone simulator，构建、安装并启动 App，等待后保存截图和 App 日志。
- 启动探针捕获 `simctl launch` 返回的 PID，并通过宿主机 `kill -0` 确认 App 在等待后仍存活；不再依赖模拟器运行时中不存在的 `ps`。
- CI manifest、JUnit、failure summary 和最终失败门禁加入 `simulatorLaunchOutcome`，结果包增加 `simulator-launch.log`、`simulator-app.log` 和 `simulator-screenshot.png`。
- `md/flow/flow.md` 和 `md/test/test.md` 已同步云端启动探针数据流、artifact 内容和 Agent C 验收门槛；玩法、AI、战斗、迷雾、任务、经济和胜负规则未改变。
- 当前工作区的 `DesertFrontline.xcodeproj/project.pbxproj` 团队签名改动保持未暂存，未进入 v4.70 提交。

关键文件：

- `DesertFrontline/GameScene.swift`
- `.github/workflows/ci-results.yml`
- `md/flow/flow.md`
- `md/test/test.md`
- `md/prompt/v4（海军航母）/v4.70（启动闪退保护与云端探针）.md`
- `update_log.md`

验证结果：

- Agent B 实现提交并推送：`c59b1793dcb3dd7aa5b4d40bf11f3e656587be72`，commit subject 为 `v4.70: 修复启动闪退并加入云端探针`。
- 首次 GitHub Actions run `29095993664` 的 generic iOS build、静态检查和工程检查成功，App 也已启动并生成截图，但模拟器运行时没有 `ps`，导致 `simulatorLaunchOutcome=failure`；Agent C 据此退回修复，未把该 run 计为通过。
- Agent B 追加修复提交并推送：`684913271101c0c9a48544a0cfca4c98f25255ee`，commit subject 为 `v4.70: 修复模拟器进程存活检查`。
- Agent C 独立复核：`origin/main`、Actions run head SHA 和 artifact manifest commit SHA 均为 `684913271101c0c9a48544a0cfca4c98f25255ee`。
- GitHub Actions：run `29098058752`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.70-main-684913271101-run29098058752-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-29098058752/`。
- 已核对 `ci-artifact-manifest.json`、`junit.xml`、`xcodebuild.log`、`ci-failure-summary.md`、`static-checks.log`、`project-lint.log`、`simulator-launch.log`、`simulator-app.log`、`simulator-screenshot.png` 和 `DesertFrontline.xcresult`。
- manifest 记录 `branch=main`、`commitSha=684913271101c0c9a48544a0cfca4c98f25255ee`、`runId=29098058752`、`runAttempt=1`、`version=v4.70`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`simulatorLaunchOutcome=success`、`testOutcome=skipped`。
- JUnit 记录 4 个 CI testcase、0 失败、1 skipped；skipped 仅表示当前没有独立 XCTest target。generic iOS device build 和 simulator build 均包含 `** BUILD SUCCEEDED **`。
- `simulator-launch.log` 确认 `DesertFrontline process 10507 is still running.`；App 日志未发现启动崩溃或数组越界关键字，`1206x2622` PNG 截图显示真实游戏画面而非空白页。

遗留事项：

- 云端启动探针验证了 App 可启动、可渲染并在短等待后存活，但不能替代真机上的触摸、旋转、性能和长时间玩法检查。
- 当前没有独立 XCTest target；`didChangeSize(_:)` 的初始化时序保护仍缺少自动化单元测试，主要由云端 simulator launch probe 覆盖。
- 若目标设备仍发生闪退，应采集对应设备 crash log，与本轮 `simulator-app.log` 对照定位；在启动阻断确认解除前不应以新增玩法掩盖设备问题。

### v4.71 / 小地图海空态势图标

日期：2026-07-11

核心变更：

- 小地图实体符号从主要依赖同类圆点，升级为按领域区分的轻量图形：结构方块、陆军圆点、空军三角和海军菱形。
- 潜艇使用低填充空心菱形，Battleship / Carrier 使用更大的菱形和高对比描边，密集混合编队中更容易判断海空单位和高价值舰艇。
- 当前 `selectedIDs` 中的实体在小地图上显示青白色选择外圈，便于快速定位当前编队或建筑。
- 敌方实体仍在创建小地图符号前经过 `isKnownToFaction(..., observer: .player)`；本轮没有修改战争迷雾、声呐、潜艇暴露或目标合法性，不会通过新符号泄露未知敌人。
- 控制点、小地图相机框、点击跳转、单位命令、AI、战斗、生产、经济、任务和胜负规则保持不变。
- `README.md`、`md/flow/flow.md` 和 `md/flow/flowchart.md` 已同步当前真实行为。
- 工作区中的 `DesertFrontline.xcodeproj/project.pbxproj` 团队签名改动保持未暂存，未进入 v4.71 提交。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/prompt/v4（海军航母）/v4.71（小地图海空态势图标）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮未运行本地测试、本地静态检查、本机 Xcode build、本地模拟器或本地探针；验证依据是 GitHub Actions 云端结果包。
- Agent B 实现提交并推送：`42ad136c2f1c461a8eb136d10c7a5fafc39c5201`，commit subject 为 `v4.71: 强化小地图海空态势图标`。
- Agent C 复核：本地 `main`、`origin/main`、Actions run head SHA 和 artifact manifest commit SHA 均为 `42ad136c2f1c461a8eb136d10c7a5fafc39c5201`。
- GitHub Actions：run `29117377034`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.71-main-42ad136c2f1c-run29117377034-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-29117377034/`。
- manifest 记录 `branch=main`、`commitSha=42ad136c2f1c461a8eb136d10c7a5fafc39c5201`、`runId=29117377034`、`runAttempt=1`、`version=v4.71`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`simulatorLaunchOutcome=success`、`testOutcome=skipped`。
- JUnit 记录 4 个 CI testcase、0 失败、1 skipped；skipped 仅表示当前没有独立 XCTest target。
- generic iOS device build 和 simulator build 均包含 `** BUILD SUCCEEDED **`。
- `simulator-launch.log` 确认 `DesertFrontline process 8904 is still running.`；App 日志未发现启动崩溃、数组越界、未捕获异常或异常退出关键字。
- simulator screenshot 显示真实游戏画面而非黑屏 / 白屏，小地图已渲染方形结构、圆形陆军、三角空军、菱形海军、空心潜艇符号、高价值舰艇描边和选择外圈。

遗留事项：

- 云端截图证明新符号已渲染，但不能替代真机上对密集编队、缩放、触摸跳转和长时间性能的人工检查。
- 当前没有独立 XCTest target，小地图迷雾过滤和选择外圈主要由现有逻辑审阅、云端 build 与 simulator screenshot 覆盖。
- 下一轮可继续做海岸浅滩、浪线和近岸水面层次，强化 Desert Stormfront 风格海战区域；该视觉增量不属于 v4.71。

### v4.72 / 海岸浅滩与浪线细节

日期：2026-07-11

核心变更：

- 邻接陆地的水格增加内缩浅水菱形，形成深水到近岸青绿色的层次过渡。
- 水格四个正交邻格映射到等距菱形四边；每条真实水陆边绘制低透明度青白冲洗带和细白泡沫线，开阔水格保留稀疏方向波纹。
- 岸线节点只在静态 `drawMap()` 阶段生成，位于 terrain detail 层，不增加每帧动画，不修改 fog、entity 或 HUD 层级。
- `terrain`、`isWaterCoordinate(_:)`、`isCoastal(_:)`、陆海寻路、海岸建造、AI、战斗、声呐、潜艇、经济、任务和胜负规则保持不变。
- 云端 simulator launch 通过 `DESERT_CI_CAMERA_FOCUS=coast` 聚焦玩家 Shipyard 海岸，普通玩家默认启动镜头保持原中央 tile。
- Agent C 首次截图复核发现 runner 延迟期间 skirmish 已推进到玩家失败，Shipyard 被摧毁，无法稳定证明初始海岸资产；追加 `DESERT_CI_CAPTURE_MODE=1`，仅云端截图时保持 HUD 渲染并暂停经济、AI、战斗和胜负推进。普通玩家不设置该变量，实时循环不变。
- `README.md`、`md/flow/flow.md`、`md/flow/flowchart.md` 和 `md/test/test.md` 已同步当前行为与云端截图规则。
- 工作区中的 `DesertFrontline.xcodeproj/project.pbxproj` 团队号改动保持未暂存，未进入 v4.72 提交。

关键文件：

- `DesertFrontline/GameScene.swift`
- `.github/workflows/ci-results.yml`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/test/test.md`
- `md/prompt/v4（海军航母）/v4.72（海岸浅滩与浪线细节）.md`
- `update_log.md`

验证结果：

- 按人工要求，本轮未运行本地测试、本地静态检查、本机 Xcode build、本地模拟器或本地探针；全部验证来自 GitHub Actions 云端结果包。
- Agent B 实现提交并推送：`e3aa719f215dd761d626f90f071704944ef78051`，commit subject 为 `v4.72: 增强海岸浅滩与浪线细节`。
- 首次实现 run：`29119227669`，conclusion `success`；manifest、JUnit、两类 build 和 PID 存活均通过，海岸聚焦截图已显示浅水层和岸线泡沫。
- Agent C 未直接接受首次 run：截图时显示 `$15340`、Blue 0、任务失败且玩家 Shipyard 已消失，说明 runner 延迟让 skirmish 继续推进，不能稳定满足初始海岸视觉验收。
- Agent B 追加修复提交并推送：`fd3ad07849d2c6b7086bfcbf73fb906ecce88860`，commit subject 为 `v4.72: 稳定云端海岸截图状态`。
- GitHub Actions 修复 run：`29119817302`，attempt `1`，workflow `Desert Frontline CI Results`，conclusion `success`，head branch 为 `main`。
- artifact：`desert-frontline-ci-v4.72-main-fd3ad07849d2-run29119817302-attempt1`，已下载到 `/private/tmp/desert-frontline-c-review-29119817302/`。
- manifest 记录 `branch=main`、`commitSha=fd3ad07849d2c6b7086bfcbf73fb906ecce88860`、`runId=29119817302`、`runAttempt=1`、`version=v4.72`、`buildOutcome=success`、`staticChecksOutcome=success`、`projectLintOutcome=success`、`simulatorLaunchOutcome=success`、`testOutcome=skipped`。
- JUnit 记录 4 个 CI testcase、0 失败、1 skipped；skipped 仅表示当前没有独立 XCTest target。
- generic iOS device build 和 simulator build 均包含 `** BUILD SUCCEEDED **`。
- `simulator-launch.log` 确认 `DesertFrontline process 11962 is still running.`；App 日志未发现启动崩溃、数组越界、未捕获异常或异常退出关键字。
- 修复后的 simulator screenshot 在长 runner 延迟后仍保持初始 `$5200`、Blue 8 / Red 7、Oil 1、任务未失败，并显示玩家 Shipyard、Battleship、Carrier、浅滩、冲洗带、泡沫线、小地图和 HUD，不是黑屏或白屏。

遗留事项：

- 云端截图模式用于稳定视觉证据，会暂停玩法推进；普通实时循环仍由 generic iOS build 覆盖，但真机长时间玩法、触摸和性能仍需人工检查。
- 当前没有独立 XCTest target，四边岸线映射和默认镜头 / CI 镜头分流主要由源码审阅、云端 build 和 simulator screenshot 覆盖。
- 后续可继续增加海军航迹、舰炮命中水柱或空军投影等海空战细节，但应保持每轮一个可验证增量。

### v4.73 / 移动海军方向航迹

日期：2026-07-11

核心变更：

- Battleship、Submarine 和 Carrier 各自预创建方向化 `navalWakeNode`，包含双侧青白冲洗、细泡沫线和中心扰流，尺寸按舰种区分。
- `updateMovement(dt:)` 只在海军单位实际位移时按世界方向和实体镜像换算局部舰艉方向，显示并轻微调制航迹；idle 时隐藏。
- 航迹是实体子节点，随敌方实体迷雾可见性一起隐藏，不创建独立残留效果，不泄露隐藏海军位置，节点数量不按帧增长。
- 航迹不修改速度、寻路、编队、碰撞、攻击、AI、声呐、潜艇暴露、经济、任务或胜负。
- CI capture scene 仅在 `DESERT_CI_CAPTURE_MODE=1` 时把初始玩家 Carrier 临时编排到可见近岸水域，并给玩家海军设置确定性移动意图以稳定展示 BB/CV 航迹；普通启动的初始位置和实时玩法不变。
- README、核心 flow、flowchart、测试规则和 v4.73 提示词已同步。
- 工作区中的 `DesertFrontline.xcodeproj/project.pbxproj` 团队号改动保持未暂存，未进入 v4.73 提交。

验证结果：

- 按人工要求未运行本地测试、本地静态检查、本机 Xcode build、本地模拟器或本地探针；全部重验证来自 GitHub Actions 云端 artifact。
- 实现提交：`691dab259add2168f4e7b0bba4f4a20c1c457012`，run `29121258596` 成功，artifact 的 manifest、JUnit、两类 build、PID 和日志检查通过。
- Agent C 首次截图未直接接受：Battleship 航迹可见，但初始 Carrier 被底部 HUD / 取景边缘遮挡，不能同时证明 Carrier 航迹。
- 取景修复提交：`105d783dc9c4b47e99f151c8f2b89d3730645f10`，run `29121967218` 成功。
- 修复 artifact：`desert-frontline-ci-v4.73-main-105d783dc9c4-run29121967218-attempt1`，缓存于 `/private/tmp/desert-frontline-c-review-29121967218/`。
- manifest 记录 `branch=main`、`commitSha=105d783dc9c4b47e99f151c8f2b89d3730645f10`、`runId=29121967218`、`version=v4.73`，build、static checks、project lint、simulator launch 均为 success。
- JUnit 记录 4 项 CI 检查、0 失败、1 skipped；skipped 仅表示当前没有 XCTest target。
- generic iOS device build 和 simulator build 均包含 `** BUILD SUCCEEDED **`；启动 PID `6430` 等待后仍存活，App 日志未命中启动崩溃、数组越界、未捕获异常或异常退出关键字。
- 1206x2622 simulator screenshot 显示稳定的 `$5200` 初始战场、玩家 Shipyard、Carrier `CV`、Battleship `BB`、两艘舰体后的方向泡沫 / 冲洗航迹、海岸层次、小地图和 HUD，不是黑屏或白屏。

遗留事项：

- 当前云端截图只证明确定性 BB/CV 航迹和启动稳定性；真实连续转向、不同缩放、密集舰队、敌方迷雾切换和真机性能仍需人工玩法检查。
- 当前没有独立 XCTest target，航迹方向与迷雾同步主要由源码边界、云端 build 和 simulator screenshot 覆盖。
- 下一轮可增加舰炮命中水柱和水面冲击圈，继续保持单一海战视觉增量。

### v4.74 / 舰炮命中水柱与冲击圈

日期：2026-07-11

核心变更：

- 参考 Noble Master 官方 Desert Stormfront 产品页、官方预告片入口和官方截图资源，采用适合俯视等距战场的短促高对比海战反馈。
- Battleship、Coastal Battery、Artillery 通过共享 `fire(attacker:target:)` 链路命中水面舰艇时，显示双层椭圆冲击圈、窄水柱、冠状泡沫和四个碎滴。
- 命中位置按目标 id 确定性偏离舰体中心，减少水柱完全遮挡舰体；Battleship 使用较大效果，岸防炮和火炮使用较小效果。
- 玩家舰艇被命中时可显示；敌方舰艇必须满足玩家已知边界。Submarine 继续使用既有 `ASW HIT`，Carrier 继续使用 wing-strike，不叠加错误反馈。
- 普通战斗效果约 0.56 秒后整体移除，不持续增加节点；CI capture mode 才在 BB/CV 附近保留两个确定性效果，经 runner 长延迟仍可截图。
- 伤害、射速、射程、护甲、攻击合法性、AI、路径、经济、任务、胜负、声呐和潜艇暴露均未改变。
- README、核心 flow、flowchart、测试规范和 v4.74 提示词已同步。
- 工作区中的 `DesertFrontline.xcodeproj/project.pbxproj` 团队号改动保持未暂存，未进入 v4.74 提交。

验证结果：

- 按人工要求未运行本地测试、本地静态检查、本机 Xcode build、本地模拟器或本地探针；全部验证来自 GitHub Actions 云端 artifact。
- 实现提交：`9a423cb70de22b2587a9567815d31fb37b9e1eff`，commit subject 为 `v4.74: 增强舰炮水面命中反馈`。
- GitHub Actions run：`29123274761`，attempt `1`，conclusion `success`。
- artifact：`desert-frontline-ci-v4.74-main-9a423cb70de2-run29123274761-attempt1`，缓存于 `/private/tmp/desert-frontline-c-review-29123274761/`。
- manifest 记录 `branch=main`、`commitSha=9a423cb70de22b2587a9567815d31fb37b9e1eff`、`runId=29123274761`、`version=v4.74`，build、static checks、project lint、simulator launch 均为 success。
- JUnit 记录 4 项 CI 检查、0 失败、1 skipped；skipped 仅表示当前没有 XCTest target。
- generic iOS device build 和 simulator build 均包含 `** BUILD SUCCEEDED **`；启动 PID `11581` 等待后仍存活，App 日志未命中启动崩溃、数组越界、未捕获异常或异常退出关键字。
- 1206x2622 simulator screenshot 显示稳定的 `$5200` 初始战场、Shipyard、BB/CV、舰艉航迹、两组水柱、冲击圈、泡沫冠、碎滴、小地图和 HUD，不是黑屏或白屏。

遗留事项：

- 云端截图证明持久化 CI 样例的构图和层级；真实 0.56 秒动画节奏、连续齐射、多个舰队密集命中、缩放和真机性能仍需人工玩法检查。
- 当前没有独立 XCTest target，攻击者 / 目标过滤与迷雾边界主要由源码审阅、云端 build 和 simulator screenshot 覆盖。
- 下一轮可强化空战：加入战机投影、导弹尾迹或防空命中反馈，仍保持每轮一个可验证增量。

### v4.75 / 空军投影与导弹尾迹

日期：2026-07-11

核心变更：

- 参考 Noble Master 官方 1 分钟 trailer、TouchGameplay 15 分钟 gameplay 和官方产品页中的 Helicopter / Plane 俯视战斗表现。
- Helicopter 新增机身、尾梁和旋翼轮廓投影；Fighter 新增缩小 jet 轮廓投影。旧通用椭圆影子只对空军隐藏，不影响陆海单位。
- 空军投影作为 `GameEntity.airShadowNode` 子节点随实体迷雾隐藏；实际移动时按方向和实体镜像调整局部偏移，并轻微调制透明度，不按帧创建节点。
- Fighter、SAM Site、AA Truck 的 `showProjectile(...)` 分支改为宽低透明度烟迹、阵营弹道色高亮线和沿轨迹移动的发光弹体。
- 上述三类攻击命中玩家空军或玩家已知敌方空军时显示双环和六向火花；隐藏敌方空军不通过反馈泄露位置。
- 普通导弹烟迹和命中反馈约 0.38 / 0.42 秒后清理；CI air capture scene 才临时编排 Blue / Red HEL/JET 并持久化一条 Fighter 导弹和命中环。
- workflow 从 coast screenshot 切换到 `DESERT_CI_CAMERA_FOCUS=air`，当前版本优先验证空战主体；普通启动的单位、镜头和实时循环不变。
- 飞行速度、高度、路径、伤害、射速、射程、目标合法性、AI、Carrier guard、经济、任务、胜负和迷雾规则均未改变。
- README、核心 flow、flowchart、测试规范和 v4.75 提示词已同步。
- 工作区中的 `DesertFrontline.xcodeproj/project.pbxproj` 团队号改动保持未暂存，未进入 v4.75 提交。

验证结果：

- 按人工要求未运行本地测试、本地静态检查、本机 Xcode build、本地模拟器或本地探针；全部验证来自 GitHub Actions 云端 artifact。
- 实现提交：`f10bbaca59ad9bbb8247ee7c68c6739488e85fa1`，commit subject 为 `v4.75: 强化空军投影与导弹尾迹`。
- GitHub Actions run：`29124625386`，attempt `1`，conclusion `success`。
- artifact：`desert-frontline-ci-v4.75-main-f10bbaca59ad-run29124625386-attempt1`，缓存于 `/private/tmp/desert-frontline-c-review-29124625386/`。
- manifest 记录 `branch=main`、`commitSha=f10bbaca59ad9bbb8247ee7c68c6739488e85fa1`、`runId=29124625386`、`version=v4.75`，build、static checks、project lint、simulator launch 均为 success。
- JUnit 记录 4 项 CI 检查、0 失败、1 skipped；skipped 仅表示当前没有 XCTest target。
- generic iOS device build 和 simulator build 均包含 `** BUILD SUCCEEDED **`；启动 PID `15703` 等待后仍存活，App 日志未命中启动崩溃、数组越界、未捕获异常或异常退出关键字。
- 1206x2622 air screenshot 显示 `$5200` 稳定战场、Blue / Red HEL/JET、空军轮廓投影、导弹高亮线、烟迹、白色弹体、双环 / 六向命中火花、小地图和 HUD，不是黑屏或白屏。

遗留事项：

- 云端截图证明持久化空战样例的构图和层级；真实 0.38 秒导弹运动、连续防空齐射、密集空军、缩放和真机性能仍需人工玩法检查。
- 当前没有独立 XCTest target，三类导弹分流、目标可见性和节点清理主要由源码审阅、云端 build 与 simulator screenshot 覆盖。
- 下一轮可细化空军模型：Fighter 机翼挂点、Helicopter 旋翼盘 / 尾桨或空军编队间距，保持单一可验证增量。

### v4.76 / 空军模型几何细化

日期：2026-07-11

核心变更：

- 再次参考 Desert Stormfront 官方截图、官方 trailer 和 TouchGameplay 15 分钟 gameplay，以移动端俯视辨识为目标细化 HEL/JET 几何。
- Helicopter 增加阵营化座舱玻璃、双侧武器短舱、主旋翼盘和轴心、动画尾桨、双侧滑橇和四根起落架支杆。
- Fighter 增加阵营化座舱玻璃、机身脊线、双侧翼下挂弹和挂架、尾部稳定翼及机鼻传感器。
- Blue / Red 继续使用原机身阵营色；Blue 玻璃偏青蓝，Red 玻璃偏橙红，在同一 air screenshot 中保持阵营可读性。
- 所有新部件都位于现有 `addAirUnitBody(...)` 的 `base` 子树内，随实体移动、镜像、迷雾、选择和销毁，不新增独立玩法对象或逐帧节点。
- 模型细节保持在现有 footprint 内，不修改碰撞、弹药、挂载消耗、攻击、速度、路径、AI、Carrier guard、经济、任务或胜负。
- README、核心 flow、flowchart、测试规范和 v4.76 提示词已同步。
- 工作区中的 `DesertFrontline.xcodeproj/project.pbxproj` 团队号改动保持未暂存，未进入 v4.76 提交。

验证结果：

- 按人工要求未运行本地测试、本地静态检查、本机 Xcode build、本地模拟器或本地探针；全部验证来自 GitHub Actions 云端 artifact。
- 实现提交：`c3b645d5a6349105153b01b23ff4c690cf09a306`，commit subject 为 `v4.76: 细化空军机体模型`。
- GitHub Actions run：`29127209976`，attempt `1`，conclusion `success`。
- artifact：`desert-frontline-ci-v4.76-main-c3b645d5a634-run29127209976-attempt1`，缓存于 `/private/tmp/desert-frontline-c-review-29127209976/`。
- manifest 记录 `branch=main`、`commitSha=c3b645d5a6349105153b01b23ff4c690cf09a306`、`runId=29127209976`、`version=v4.76`，build、static checks、project lint、simulator launch 均为 success。
- JUnit 记录 4 项 CI 检查、0 失败、1 skipped；skipped 仅表示当前没有 XCTest target。
- generic iOS device build 和 simulator build 均包含 `** BUILD SUCCEEDED **`；启动 PID `8602` 等待后仍存活，App 日志未命中启动崩溃、数组越界、未捕获异常或异常退出关键字。
- 1206x2622 air screenshot 清楚显示 Red HEL 的座舱、短舱、旋翼盘 / 轴心、尾桨、滑橇，以及 Red JET 的座舱、挂弹、挂架、尾翼和机鼻传感器；空军投影、导弹、命中环、小地图和 HUD 仍正常，不是黑屏或白屏。

遗留事项：

- 云端静态截图不能证明主旋翼 / 尾桨动画节奏、快速镜像转向或密集编队性能，仍需人工真机玩法检查。
- 当前没有独立 XCTest target，模型层级和 footprint 主要由源码审阅、云端 build 和 simulator screenshot 覆盖。
- 下一轮可优化空军编队间距和同域避让，减少 HEL/JET 密集叠放，同时保持移动命令语义不变。

### v4.77 / 空军编队间距与同域避让

日期：2026-07-11

核心变更：

- 空军 formation slot 间距由 58 提高到 84；陆军 40、海军 70 保持不变，玩家和 AI 继续共享既有编队命令入口。
- 空军实际移动时对 76pt 内同阵营存活空军叠加轻量分离方向，并要求调整方向保留到目的地的正向分量；不推开敌军、结构或其他领域单位，也不引入物理碰撞。
- 空军攻击接近点按 attacker id 分配为目标周围 8 个确定性椭圆站位，减少 HEL/JET 同时收敛到目标中心造成的机体、投影和生命条重叠；射程、伤害、目标合法性和开火链路保持不变。
- CI air capture scene 改用真实 `formationOffsets(...)` 编排 Blue / Red 各 3 架 HEL/JET，并保留 Fighter 导弹和命中环证据。
- README、核心 flow、flowchart、测试规范和 v4.77 提示词已同步。
- 工作区中的 `DesertFrontline.xcodeproj/project.pbxproj` 团队号改动保持未暂存，未进入 v4.77 提交。

验证结果：

- 按人工要求未运行本地测试、本地静态检查、本机 Xcode build、本地模拟器或本地探针；全部验证来自 GitHub Actions 云端 artifact。
- 实现提交：`c51e104882fbf2011925665d4e52fe0731f11116`，commit subject 为 `v4.77: 优化空军编队间距与避让`。
- GitHub Actions run：`29129470381`，attempt `1`，conclusion `success`。
- artifact：`desert-frontline-ci-v4.77-main-c51e104882fb-run29129470381-attempt1`，缓存于 `/private/tmp/desert-frontline-c-review-29129470381/`。
- manifest 记录 `branch=main`、`commitSha=c51e104882fbf2011925665d4e52fe0731f11116`、`runId=29129470381`、`version=v4.77`，build、static checks、project lint、simulator launch 均为 success。
- JUnit 记录 4 项 CI 检查、0 失败、1 skipped；skipped 仅表示当前没有 XCTest target。
- generic iOS device build 和 simulator build 均包含 `** BUILD SUCCEEDED **`；启动 PID `49193` 等待后仍存活，App 日志未命中启动崩溃、数组越界、未捕获异常或异常退出关键字。
- 1206x2622 air screenshot 显示 Blue / Red 各 3 架 HEL/JET 以清晰间距分组，机体、投影、生命条、队旗、导弹和命中环均已渲染，不是黑屏或白屏。

遗留事项：

- 云端静态 capture scene 冻结玩法循环，可证明编队初始间距和渲染层级，但不能覆盖真实移动中的持续避让、目标移动、密集空战和长时间性能，仍需人工真机玩法检查。
- 当前没有独立 XCTest target，同域过滤、正向分量和攻击站位主要由源码审阅、云端 build 和 simulator screenshot 覆盖。
- 下一轮可继续优化空军战斗可读性，例如防空威胁提示或选择态航线，但应保持单一、可云端验证的增量。

### v4.78 / 选中空军防空威胁态势

日期：2026-07-11

核心变更：

- 参考 Noble Master 官方 Desert Stormfront itch.io 产品页的 5 张 1280x800 截图，借鉴其密集战场中橙色顶标、红色地面标记、高对比投影和紧凑态势反馈，不复制原素材或 UI 布局。
- 玩家选中 Helicopter / Fighter 时，只收集玩家当前已知、存活、operational 且真实射程覆盖至少一架选中空军的敌方 SAM Site / AA Truck。
- 合法威胁显示低填充红橙射程圈、三重橙色顶标和核心警示点；节点随实体迷雾隐藏，不为未知敌军扩大视野或泄露位置。
- 选择状态行及普通单选 / 多选信息显示紧凑 `AA THRn Sn Mn Cx/y` 摘要，其中 `S` 为 SAM、`M` 为 mobile AA、`C` 为被覆盖的选中空军；无合法威胁显示 `CLEAR`。HOLD、CV GUARD 和 attack-move 原状态行保持不变。
- 覆盖判断复用 `isKnownToFaction(...)`、`canAttack(...)`、静态 `attackRange`、存活与 operational 边界；不修改防空射程、伤害、冷却、目标获取、AI、移动、生产或迷雾。
- CI air capture scene 选中 Blue 三架 HEL/JET，并在真实覆盖距离内布置 Red SAM Site / AA Truck，继续保留空军模型、投影、导弹、命中环和 v4.77 编队证据。
- README、核心 flow、flowchart、测试规范和 v4.78 提示词已同步。
- 工作区中的 `DesertFrontline.xcodeproj/project.pbxproj` 团队号改动保持未暂存，未进入 v4.78 提交。

验证结果：

- 按人工要求未运行本地测试、本地静态检查、本机 Xcode build、本地模拟器或本地探针；全部验证来自 GitHub Actions 云端 artifact。
- 实现提交：`3d7fa81a2068ae563151bca58ea120f444c3de9c`，commit subject 为 `v4.78: 增强空军防空威胁态势`。
- GitHub Actions run：`29134910857`，attempt `1`，conclusion `success`。
- artifact：`desert-frontline-ci-v4.78-main-3d7fa81a2068-run29134910857-attempt1`，缓存于 `/private/tmp/desert-frontline-c-review-29134910857/`。
- manifest 记录 `branch=main`、`commitSha=3d7fa81a2068ae563151bca58ea120f444c3de9c`、`runId=29134910857`、`version=v4.78`，build、static checks、project lint、simulator launch 均为 success。
- JUnit 记录 4 项 CI 检查、0 失败、1 skipped；skipped 仅表示当前没有 XCTest target。
- generic iOS device build 和 simulator build 均包含 `** BUILD SUCCEEDED **`；启动 PID `9520` 等待后仍存活，App 日志未命中启动崩溃、数组越界、未捕获异常或异常退出关键字。
- 1206x2622 air screenshot 显示 Blue 三机绿色选择环、Red SAM / AA 机体、两个红橙覆盖圈、两处橙色三重顶标、`AA THR2 S1 M1 C3/3` 状态摘要、空军投影、导弹和命中环，不是黑屏或白屏；圈线未完全遮挡战场主体。

遗留事项：

- 云端冻结截图证明确定性覆盖判定、HUD 和视觉层级，但不能覆盖真实飞入 / 飞出射程、敌方移动 AA、迷雾切换、密集防空区和长时间性能，仍需人工真机玩法检查。
- 当前没有独立 XCTest target，威胁过滤、覆盖计数和未知敌军不泄露主要由源码边界、云端 build 与 simulator screenshot 覆盖。
- 下一轮可依据官方截图继续压缩战场 HUD 占用或增强移动 / 攻击目标标记，优先改善小屏幕战场可见面积与操作效率。

### v4.79 / 五页单排战术 HUD

日期：2026-07-11

核心变更：

- 继续参考 Noble Master 官方 Desert Stormfront 产品截图与玩法视频中紧凑、按作战域分组的移动端命令区，优先扩大横屏战场可视面积和降低常用命令查找成本，不复制原素材或 UI 布局。
- 原固定两排 24 个按钮改为 `TACT`、`BUILD`、`AIR`、`SEA`、`SUP` 五个常驻页签和单排动作区，底部命令区高度由约 114pt 压缩至约 54pt。
- `TACT` 提供 `ARMY / G1 / G2 / HOLD / AMOV / RLY / HQ`；`BUILD` 提供 `HMV / AA / TANK / ART / MECH / BASE`；`AIR` 提供 `HELI / JET`；`SEA` 提供 `SHIP / SUB / CV`；`SUP` 提供 `SCAN / REPR / AIRS / BARR / AI / SKRM`。
- 当前页签使用金色描边与辉光；隐藏页若持有已武装的待执行命令，也保留提示辉光，避免切页后遗忘支援、建造或攻击移动状态。
- 切换页面只重建 HUD，不清空选择、编队、生产队列或 pending mode；重新开始 skirmish 时命令页恢复为 `TACT`。
- GitHub Actions 新增 `DESERT_CI_HUD_PAGE=tactical/build/air/naval/support`，同一 run 分别启动并截图五个页面，覆盖页面映射、页签高亮和单排布局。
- README、核心 flow、flowchart、测试规范和 v4.79 提示词已同步。
- 工作区中的 `DesertFrontline.xcodeproj/project.pbxproj` 团队号改动保持未暂存，未进入 v4.79 提交。

验证结果：

- 按人工要求未运行本地测试、本地静态检查、本机 Xcode build、本地模拟器或本地探针；全部验证来自 GitHub Actions 云端 artifact。
- 实现提交：`ddf0c3e2ae5fdcc0660937f7886ae68ef08a5071`，commit subject 为 `v4.79: 重构五页单排战术HUD`。
- GitHub Actions run：`29138765401`，attempt `1`，conclusion `success`。
- artifact：`desert-frontline-ci-v4.79-main-ddf0c3e2ae5f-run29138765401-attempt1`，缓存于 `/private/tmp/desert-frontline-c-review-29138765401/`。
- manifest 记录 `branch=main`、`commitSha=ddf0c3e2ae5fdcc0660937f7886ae68ef08a5071`、`runId=29138765401`、`version=v4.79`，build、static checks、project lint、simulator launch 均为 success。
- JUnit 记录 4 项 CI 检查、0 失败、1 skipped；skipped 仅表示当前没有 XCTest target。
- generic iOS device build 和 simulator build 均包含 `** BUILD SUCCEEDED **`；五次页面启动 PID `29927`、`31194`、`32381`、`33116`、`33847` 等待后均仍存活，App 日志未命中启动崩溃、数组越界、未捕获异常或异常退出关键字。
- 五张 1206x2622 云端截图均显示真实战场而非黑屏或白屏；`TACT / BUILD / AIR / SEA / SUP` 各页正确金色高亮，页面动作完整显示在一排且无文字或按钮裁切。
- 战场纵向可视面积相较 v4.78 双排 HUD 明显增加；空军编队、SAM / AA 威胁圈、导弹与命中反馈、小地图和 `AA THR2 S1 M1 C3/3` 状态摘要仍正常显示。

遗留事项：

- 云端五页截图和进程存活证明页面构成与启动稳定性，但真实触摸切页、连续快速切页、跨页 pending mode 辉光和真机横屏适配仍需人工玩法检查。
- 当前没有独立 XCTest target，页签状态保持、skirmish 重置和武装态跨页提示主要由源码边界、云端 build 与确定性截图覆盖。
- 下一轮可增强移动、攻击移动和攻击目标的落点反馈，使压缩 HUD 后的战场操作意图更清晰，并保持单一可云端验证增量。

### v4.80 / 三类战场命令落点反馈

日期：2026-07-12

核心变更：

- 参考 Noble Master 官方 Desert Stormfront 产品截图与 trailer 中“瞬时、高对比、贴地、低遮挡”的命令确认方式，不复制原素材或 UI 布局。
- 普通移动在 domain anchor 显示青绿色 `MOVE` 贴地环、方向箭头与短刻度。
- 攻击移动显示琥珀色双环 `AMOV`、十字推进箭头和标签，视觉上与 `MOVE` 明显区分。
- 直接攻击仅在 `assignedAttackers > 0` 后，对 `entity(at:)` 已通过玩家迷雾认知过滤的目标显示红色 footprint-aware `ATK <shortCode>` 四角框。
- 三类组合节点进入 `effectsLayer`，普通启动约 0.68 秒淡出移除；CI 通过 `DESERT_CI_COMMAND_MARKER=move|attack-move|attack-target` 持久冻结以便云端截图。
- 不修改目的地、攻击合法性、编队、伤害、射程、AI、HUD 五页映射或迷雾集合。
- README、核心 flow、flowchart、测试规范和 v4.80 提示词已同步。
- 工作区中的 `DesertFrontline.xcodeproj/project.pbxproj` 团队号改动保持未暂存，未进入 v4.80 提交。

验证结果：

- 按人工要求未运行本地测试、本地静态检查、本机 Xcode build、本地模拟器或本地探针；全部验证来自 GitHub Actions 云端 artifact。
- 实现提交：`3e55966d9f9292d6880a755303104825a95f0baa`，commit subject 为 `v4.80: 强化战场命令落点反馈`。
- GitHub Actions run：`29144924115`，attempt `1`，conclusion `success`。
- artifact：`desert-frontline-ci-v4.80-main-3e55966d9f92-run29144924115-attempt1`，缓存于 `/private/tmp/desert-frontline-c-review-29144924115/`。
- manifest 记录 `branch=main`、`commitSha=3e55966d9f9292d6880a755303104825a95f0baa`、`runId=29144924115`、`version=v4.80`，build、static checks、project lint、simulator launch 均为 success。
- JUnit 记录 4 项 CI 检查、0 失败、1 skipped；skipped 仅表示当前没有 XCTest target。
- generic iOS device build 和 simulator build 均包含 `** BUILD SUCCEEDED **`；八次启动 PID `12536`、`13706`、`14056`、`14572`、`14600`、`15130`、`15909`、`16316` 等待后均仍存活，App 日志未命中启动崩溃、数组越界、未捕获异常或异常退出关键字。
- 八张 1206x2622 云端截图均显示真实战场而非黑屏或白屏。对 command 截图与 baseline HUD 截图做像素差分：`MOVE` 热区以青绿色为主（cyan_frac≈0.51），`AMOV` 热区以琥珀色为主（amber_frac≈0.72），`ATK` 热区以红色为主（red_frac≈0.61）；三类 marker 彼此可区分，目标框不遮挡机体主体。
- 源码审阅确认 `showAttackTargetMarker` 仅在分配成功后调用，目标来自 `entity(at:)` 迷雾过滤；普通 marker 经 `presentCommandMarker` 自动移除，CI `persistent` 不进入普通启动。

遗留事项：

- 云端冻结截图证明三类落点反馈的颜色、标签与启动稳定性，但不能覆盖真实触摸落点、多 domain 同时下达、密集单位遮挡和长时间性能，仍需人工真机玩法检查。
- 当前没有独立 XCTest target，命令 marker 生命周期与迷雾边界主要由源码边界、云端 build 与差分截图覆盖。
- 下一轮可继续增强战斗可读性，例如选中单位当前命令意图线 / 目标连线，或海军 / 空战命中反馈细化，并保持单一可云端验证增量。
### v4.81 / 选中单位命令意图线

日期：2026-07-12

核心变更：

- 玩家选中且存活的己方机动单位显示只读命令意图线，优先级为已知 `attackTarget`（红虚线）>`attackMoveDestination`（琥珀虚线）>`destination/path`（青绿虚线）>`holdPosition`（淡金虚线）。
- 节点挂在实体 `commandIntentNode`，经 `refreshSelection` / `updateHUD` 刷新；取消选中即隐藏并清空子节点。
- 直接攻击线仅当目标存活且 `isKnownToFaction(..., observer: .player)` 时绘制，不泄露隐藏敌军或潜艇。
- CI air capture 场景为选中玩家空军冻结代表性意图：主战 Fighter 指向已知敌机，一架 HEL 保留 AMOV 终点，其余 Fighter 保留 move destination，便于主截图验证分色意图线。
- 不修改命令语义、寻路、伤害、射程、AI、HUD 五页映射或迷雾集合。
- README、核心 flow、flowchart、测试规范和 v4.81 提示词已同步。
- 同步清理 v4.80 验收日志末尾多余空行，避免 `git diff --check` static checks 失败。
- 工作区中的 `DesertFrontline.xcodeproj/project.pbxproj` 团队号改动保持未暂存，未进入 v4.81 提交。

验证结果：

- 按人工要求未运行本地测试、本地静态检查、本机 Xcode build、本地模拟器或本地探针；全部验证来自 GitHub Actions 云端 artifact。
- 实现提交：`9319000131a647266a43df608c6ed541e16e0ff8`，commit subject 为 `v4.81: 增加选中单位命令意图线`。
- GitHub Actions run：`29165208722`，attempt `1`，conclusion `success`。
- artifact：`desert-frontline-ci-v4.81-main-9319000131a6-run29165208722-attempt1`，缓存于 `/private/tmp/desert-frontline-c-review-29165208722/`。
- manifest 记录 `branch=main`、`commitSha=9319000131a647266a43df608c6ed541e16e0ff8`、`runId=29165208722`、`version=v4.81`，build、static checks、project lint、simulator launch 均为 success。
- JUnit 记录 4 项 CI 检查、0 失败、1 skipped；skipped 仅表示当前没有 XCTest target。
- generic iOS device build 和 simulator build 均包含 `** BUILD SUCCEEDED **`；八次启动 PID `10811`、`12084`、`12838`、`12994`、`13656`、`13992`、`14670`、`15354` 等待后均仍存活，App 日志未命中启动崩溃、数组越界、未捕获异常或异常退出关键字。
- 八张 1206x2622 云端截图均为真实战场而非黑屏或白屏。相对 v4.80 baseline 主截图差分热区约 0.34%，热区颜色同时覆盖青绿 / 琥珀 / 红色意图反馈；command marker 三张图继续可用。
- 源码审阅确认意图线只读、选中边界正确，攻击线复用玩家迷雾认知过滤。

遗留事项：

- 云端冻结截图证明选中态分色意图线与启动稳定性，但不能覆盖真实连续下令、目标死亡 / 迷雾切换、多 domain 混选和长时间性能，仍需人工真机玩法检查。
- 当前没有独立 XCTest target，意图优先级与隐藏逻辑主要由源码边界、云端 build 与差分截图覆盖。
- 下一轮可继续增强战斗可读性，例如命中飘字 / 伤害数字、海军交战方位扇区或选中编队共用目标标记，并保持单一可云端验证增量。
### v4.82 / 命中伤害飘字

日期：2026-07-12

核心变更：

- `fire(attacker:target:)` 对玩家单位或玩家已知敌方目标显示短促伤害飘字 `-\(Int)`，进入 `effectsLayer` 后上浮淡出。
- 显示边界复用 `isKnownToFaction(..., observer: .player)`；未知敌军不显示，不改变伤害、目标、AI 或迷雾。
- CI air capture 在导弹命中附近冻结 persistent 示例飘字，便于主截图核对。
- README、核心 flow、flowchart、测试规范和 v4.82 提示词已同步。
- 工作区中的 `DesertFrontline.xcodeproj/project.pbxproj` 团队号改动保持未暂存，未进入 v4.82 提交。

验证结果：

- 按人工要求未运行本地测试、本地静态检查、本机 Xcode build、本地模拟器或本地探针；全部验证来自 GitHub Actions 云端 artifact。
- 实现提交：`09c728597b7b0cba0ba838da26eab8ffd4a5b027`，commit subject 为 `v4.82: 增加命中伤害飘字反馈`。
- GitHub Actions run：`29166263191`，attempt `1`，conclusion `success`。
- artifact：`desert-frontline-ci-v4.82-main-09c728597b7b-run29166263191-attempt1`，缓存于 `/private/tmp/desert-frontline-c-review-29166263191/`。
- manifest 记录 `branch=main`、`commitSha=09c728597b7b0cba0ba838da26eab8ffd4a5b027`、`runId=29166263191`、`version=v4.82`，build、static checks、project lint、simulator launch 均为 success。
- JUnit 记录 4 项 CI 检查、0 失败、1 skipped；skipped 仅表示当前没有 XCTest target。
- generic iOS device build 和 simulator build 均包含 `** BUILD SUCCEEDED **`；八次启动 PID `19362`、`20538`、`21233`、`22123`、`22639`、`23091`、`23401`、`23868` 等待后均仍存活，App 日志未命中启动崩溃、数组越界、未捕获异常或异常退出关键字。
- 1206x2622 云端截图为真实战场而非黑屏或白屏；相对 v4.81 baseline 差分热区约 0.12%，空战区域可见黄橙色伤害飘字样本，command marker 与意图线探针继续可用。
- 源码审阅确认飘字只读、迷雾边界正确，CI persistent 示例不进入普通启动。

遗留事项：

- 云端冻结截图证明可见命中飘字与启动稳定性，但不能覆盖真实连射、多单位重叠、目标移出迷雾和长时间性能，仍需人工真机玩法检查。
- 当前没有独立 XCTest target，显示过滤主要由源码边界、云端 build 与差分截图覆盖。
- 下一轮可继续增强战斗/海空细节，例如选中编队共用目标标线、舰炮方位扇区或更细的爆炸分层，并保持单一可云端验证增量。
### v4.83 / 选中编队共用集火目标标

日期：2026-07-12

核心变更：

- 当至少 2 个玩家选中机动单位共享同一存活且玩家已知 `attackTarget` 时，在目标位置显示红色 `FOCUS n` 双环 / 十字集火标。
- 节点挂在 `effectsLayer.focusFireMarkerNode`，随 `refreshSelection` / `updateHUD` 刷新；无共用目标时隐藏。
- 只读覆盖，不改变攻击分配、伤害、寻路、AI 或迷雾；单选或未知目标不显示。
- CI air capture 让至少两架 Blue Fighter 共享同一 Red 目标，主截图可验证集火标。
- README、核心 flow、flowchart、测试规范和 v4.83 提示词已同步（实现提交后补了 flow 文档同步提交）。
- 工作区中的 `DesertFrontline.xcodeproj/project.pbxproj` 团队号改动保持未暂存，未进入 v4.83 提交。

验证结果：

- 按人工要求未运行本地测试、本地静态检查、本机 Xcode build、本地模拟器或本地探针；全部验证来自 GitHub Actions 云端 artifact。
- 实现提交：`e207a6bc7667eb3c345d8d2cd55e220ea49f33cb`，commit subject 为 `v4.83: 增加选中编队共用集火目标标`。
- 文档同步提交：`7b44340e567f98a714810f6e7ba23abf0739970d`，commit subject 为 `v4.83: 同步集火目标标文档`。
- GitHub Actions 实现 run：`29166656840`，attempt `1`，conclusion `success`。
- artifact：`desert-frontline-ci-v4.83-main-e207a6bc7667-run29166656840-attempt1`，缓存于 `/private/tmp/desert-frontline-c-review-29166656840/`。
- manifest 记录 `branch=main`、`commitSha=e207a6bc7667eb3c345d8d2cd55e220ea49f33cb`、`runId=29166656840`、`version=v4.83`，build、static checks、project lint、simulator launch 均为 success。
- JUnit 记录 4 项 CI 检查、0 失败、1 skipped；skipped 仅表示当前没有 XCTest target。
- generic iOS device build 和 simulator build 均包含 `** BUILD SUCCEEDED **`；八次启动 PID `14217`、`15428`、`16197`、`16225`、`16701`、`16846`、`17067`、`17645` 等待后均仍存活，App 日志未命中启动崩溃、数组越界、未捕获异常或异常退出关键字。
- 1206x2622 云端截图为真实战场而非黑屏或白屏；相对 v4.82 baseline 差分热区约 0.73%，空战区域红色样本显著增加，符合共用集火标与额外攻击意图线叠加；command marker 探针继续可用。
- 源码审阅确认 `refreshFocusFireMarker` 只统计玩家选中机动单位、要求目标已知且 count>=2，不改战斗结算。

遗留事项：

- 云端冻结截图证明多选集火标与启动稳定性，但不能覆盖真实切换目标、目标死亡 / 迷雾切换、陆海混选和长时间性能，仍需人工真机玩法检查。
- 当前没有独立 XCTest target，共用目标统计主要由源码边界、云端 build 与差分截图覆盖。
- 下一轮可继续增强海空战斗细节，例如舰炮方位扇区、爆炸分层或编队集火 HUD 摘要，并保持单一可云端验证增量。
### v4.84 / 选中舰炮射程圈

日期：2026-07-12

核心变更：

- 选中玩家存活且 operational 的 Battleship / Coastal Battery 时，实体 `navalGunRangeNode` 显示基于 `attackRange` 的暖色等距压缩射程椭圆。
- 取消选中即隐藏；与护航半径环、声呐圈、防空威胁圈分离，只读不改射程、伤害、AI 或迷雾。
- CI air capture 额外把玩家 Battleship 加入选中集合，使主截图可同时保留空战证据与舰炮射程圈。
- README、核心 flow、flowchart、测试规范和 v4.84 提示词已同步。
- 工作区中的 `DesertFrontline.xcodeproj/project.pbxproj` 团队号改动保持未暂存，未进入 v4.84 提交。

验证结果：

- 按人工要求未运行本地测试、本地静态检查、本机 Xcode build、本地模拟器或本地探针；全部验证来自 GitHub Actions 云端 artifact。
- 实现提交：`853ebf4b39143714efbcf67800dcc28282ce74d3`，commit subject 为 `v4.84: 增加选中舰炮射程圈`。
- GitHub Actions run：`29166894912`，attempt `1`，conclusion `success`。
- artifact：`desert-frontline-ci-v4.84-main-853ebf4b3914-run29166894912-attempt1`，缓存于 `/private/tmp/desert-frontline-c-review-29166894912/`。
- manifest 记录 `branch=main`、`commitSha=853ebf4b39143714efbcf67800dcc28282ce74d3`、`runId=29166894912`、`version=v4.84`，build、static checks、project lint、simulator launch 均为 success。
- JUnit 记录 4 项 CI 检查、0 失败、1 skipped；skipped 仅表示当前没有 XCTest target。
- generic iOS device build 和 simulator build 均包含 `** BUILD SUCCEEDED **`；八次启动 PID `6582`、`8057`、`8692`、`9286`、`9834`、`10370`、`10579`、`11296` 等待后均仍存活，App 日志未命中启动崩溃、数组越界、未捕获异常或异常退出关键字。
- 1206x2622 云端截图为真实战场而非黑屏或白屏；相对 v4.83 baseline 差分热区约 0.68%，下半幅暖橙色样本显著增加，符合舰炮射程圈叠加；空战意图线、集火标、伤害飘字与 command marker 探针继续可用。
- 源码审阅确认 `shouldShowNavalGunRange` 仅对玩家选中 operational BB/CB 生效。

遗留事项：

- 云端冻结截图证明选中舰炮射程圈与启动稳定性，但不能覆盖真实旋转朝向扇区、岸防炮单独选中、雾内目标切换和长时间性能，仍需人工真机玩法检查。
- 当前没有独立 XCTest target，显示过滤主要由源码边界、云端 build 与差分截图覆盖。
- 下一轮可继续增强海空细节，例如爆炸分层、舰艏朝向射击弧或编队集火 HUD 摘要，并保持单一可云端验证增量。
### v4.85 / 分层爆炸与集火摘要

日期：2026-07-12

核心变更：

- `explode` 改为烟尘底环、火核、亮芯、冲击环和确定性碎片点的分层短动画；支持 CI `persistent` 冻结。
- 多选共享玩家已知攻击目标时，选择信息面板增加只读 `FOCUS n Tgt <shortCode>` 摘要，与战场集火标共用 `sharedFocusFireTarget`。
- CI air capture 在敌机附近显示 persistent 分层爆炸样本。
- 不修改伤害、击杀结算、寻路、AI 或迷雾。
- README、核心 flow、flowchart、测试规范和 v4.85 提示词已同步。
- 工作区中的 `DesertFrontline.xcodeproj/project.pbxproj` 团队号改动保持未暂存，未进入 v4.85 提交。

验证结果：

- 按人工要求未运行本地测试、本地静态检查、本机 Xcode build、本地模拟器或本地探针；全部验证来自 GitHub Actions 云端 artifact。
- 实现提交：`9b6b1bcb771830b485f50c22ab30342d2f1aeae6`，commit subject 为 `v4.85: 增强分层爆炸与集火摘要`。
- GitHub Actions run：`29167897282`，attempt `1`，conclusion `success`。
- artifact：`desert-frontline-ci-v4.85-main-9b6b1bcb7718-run29167897282-attempt1`，缓存于 `/private/tmp/desert-frontline-c-review-29167897282/`。
- manifest 记录 `branch=main`、`commitSha=9b6b1bcb771830b485f50c22ab30342d2f1aeae6`、`runId=29167897282`、`version=v4.85`，build、static checks、project lint、simulator launch 均为 success。
- JUnit 记录 4 项 CI 检查、0 失败、1 skipped；skipped 仅表示当前没有 XCTest target。
- generic iOS device build 和 simulator build 均包含 `** BUILD SUCCEEDED **`；八次启动 PID `4808`、`5243`、`5775`、`6808`、`7167`、`7527`、`7718`、`7790` 等待后均仍存活，App 日志未命中启动崩溃、数组越界、未捕获异常或异常退出关键字。
- 1206x2622 云端截图为真实战场而非黑屏或白屏；相对 v4.84 baseline 差分热区约 0.68%，橙色 / 亮核样本增加，符合分层爆炸叠加；既有意图线、集火标、伤害飘字、舰炮圈与 command marker 继续可用。
- 源码审阅确认爆炸只改视觉，集火摘要与战场标共用同一过滤边界。

遗留事项：

- 云端冻结截图证明分层爆炸与 FOCUS 摘要的启动稳定性，但不能覆盖真实连杀、重叠爆炸性能和面板文案在所有多选组合下的优先级，仍需人工真机玩法检查。
- 当前没有独立 XCTest target，摘要优先级主要由源码边界、云端 build 与差分截图覆盖。
- 下一轮可继续增强海空细节，例如舰艏朝向射击弧、爆炸声画同步或小地图集火脉冲，并保持单一可云端验证增量。

### v4.86 / 坦克模型与地面战云端探针

日期：2026-07-13

核心变更：

- 参考 Desert Stormfront 官方 trailer、TouchGameplay 长玩法视频和 Noble Master 公开截图中的俯视装甲单位轮廓，在原 Tank gameplay footprint 内加入双侧履带、负重轮、车体前装甲、炮塔环、舱盖、Blue / Red 阵营化光学件、炮盾、炮管和制退器。
- 所有新几何继续位于 `GameEntity` 的既有 `base` 子树，随实体移动、镜像、迷雾和销毁；坦克 HP、速度、射程、伤害、冷却、碰撞、AI、寻路、生产和任务均未改变。
- 新增 `DESERT_CI_CAMERA_FOCUS=land` 分流，只在 `DESERT_CI_CAPTURE_MODE=1` 时编排 Blue / Red Tank 对峙和 persistent 爆炸样本；普通开局、默认镜头和实时循环不变。
- GitHub Actions simulator launch probe 从八次扩展到九次，新增 `simulator-land-combat.png`，沿用每次启动解析 PID、等待截图和存活检查，并写入 artifact manifest。
- README、核心 flow、flowchart、测试规范和 v4.86 提示词已同步。
- 工作区中的 `DesertFrontline.xcodeproj/project.pbxproj` 团队号改动保持未暂存，未进入 v4.86 提交。

验证结果：

- 按人工要求未运行本地 Xcode build、本地 simulator 或本地玩法探针；提交前只运行 `git diff --check`、workflow YAML 解析和 `plutil -lint` 轻量检查，均通过。
- 初始实现提交：`876226e175bad711709d2f49012ee5663170cd9f`；首次 run `29218727539` 的静态检查 / project lint 成功，但 device 与 simulator build 因两处不存在的 `UIColor.lighter(by:)` 编译失败，artifact 已下载到 `/private/tmp/desert-frontline-c-review-29218727539/` 并据实核对，没有计为成功。
- 修复提交：`ca94f91b91124997324edded4c05c7f6650ec993`，commit subject 为 `v4.86: 修复坦克高光颜色编译`，改为复用项目已有 `darker(by:)` 颜色 API。
- GitHub Actions run：`29218807347`，attempt `1`，conclusion `success`，总耗时约 6 分 22 秒。
- artifact：`desert-frontline-ci-v4.86-main-ca94f91b9112-run29218807347-attempt1`，缓存于 `/private/tmp/desert-frontline-c-review-29218807347/`，目录约 11 MB。
- manifest 记录 `branch=main`、`commitSha=ca94f91b91124997324edded4c05c7f6650ec993`、`runId=29218807347`、`version=v4.86`，build、static checks、project lint、simulator launch 均为 success。
- JUnit 记录 4 项 CI 检查、0 失败、1 skipped；skipped 仅表示当前没有 XCTest target。generic iOS device build 和 simulator build 均包含 `** BUILD SUCCEEDED **`。
- 九次 simulator launch 的 PID 均在截图后存活；1206x2622 `simulator-land-combat.png` 显示 Blue / Red 共 4 辆 Tank、双方阵营标识、履带 / 负重轮、分层炮塔、长炮管、光学件和中央爆炸样本，画面不是黑屏或白屏；原八张 air / HUD / command 截图也全部存在。

遗留事项：

- 云端冻结截图能证明模型轮廓、阵营差异、截图产物和启动稳定性，但不能覆盖真实行进镜像、炮塔独立旋转、密集坦克交战、缩放或真机性能，仍需人工玩法检查。
- 当前没有独立 XCTest target；下一轮可继续细化 Artillery / Humvee 地面模型、地貌层次或海空交战效果，但仍应保持单一、可云端验收的增量。

### v4.87 / 火炮模型与炮口反馈

日期：2026-07-13

核心变更：

- 本项目参考对象经人工再次确认固定为百度百科词条 `沙漠风暴Desert Stormfront`（lemma id `4042982`）所述 Noble Master Games 现代中东沙漠 RTS；官方 Noble Master trailer 与 TouchGameplay 15 分钟实机视频对应同一游戏，不与其他同名“Desert Storm”作品混用。
- Artillery 在原 gameplay footprint 与朝向语义内增加履带、负重轮、后部稳定铲、装甲战斗室、炮座、炮盾、舱盖、Blue / Red 阵营化光学件、分段长炮管和制退器。
- Artillery 通过原 `fire(...)` 合法开火时，玩家炮位或玩家已知敌方炮位显示短促炮口焰、亮芯、烟团和贴地尘环；玩家未知敌方炮位不创建该效果，不泄露迷雾位置。
- `showProjectile(...)` 增加默认关闭的 `persistent` 参数，普通弹丸生命周期不变；CI land capture 才冻结 Artillery 炮线、炮口焰和烟尘样本。
- `DESERT_CI_CAMERA_FOCUS=land` 样例扩展为 Blue / Red Tank 与 Artillery 对峙，继续生成同一 `simulator-land-combat.png`，九次启动总数、普通开局、AI、数值和战斗结算均未改变。
- README、核心 flow、flowchart、测试规范和 v4.87 提示词已同步。
- 工作区中的 `DesertFrontline.xcodeproj/project.pbxproj` 团队号改动保持未暂存，未进入 v4.87 提交。

验证结果：

- 按人工要求未运行本地 Xcode build、本地 simulator 或本地玩法探针；提交前只运行 `git diff --check` 轻量检查并通过。
- 实现提交：`1b305c7c7d9c7fe3240ac84f8bd3c25dff78a9f6`，commit subject 为 `v4.87: 细化火炮模型与炮口反馈`。
- GitHub Actions run：`29219647569`，attempt `1`，conclusion `success`，总耗时约 6 分 9 秒。
- artifact：`desert-frontline-ci-v4.87-main-1b305c7c7d9c-run29219647569-attempt1`，缓存于 `/private/tmp/desert-frontline-c-review-29219647569/`，目录约 11 MB。
- manifest 记录 `branch=main`、`commitSha=1b305c7c7d9c7fe3240ac84f8bd3c25dff78a9f6`、`runId=29219647569`、`version=v4.87`，build、static checks、project lint、simulator launch 均为 success。
- JUnit 记录 4 项 CI 检查、0 失败、1 skipped；skipped 仅表示当前没有 XCTest target。generic iOS device build 和 simulator build 均包含 `** BUILD SUCCEEDED **`，九次 simulator launch PID 均在截图后存活。
- 九张截图均为 1206x2622 PNG。`simulator-land-combat.png` 显示双方 Tank / Artillery、Artillery 履带底盘 / 战斗室 / 长炮管、persistent 炮口亮焰 / 烟团 / 炮线和中央爆炸，画面不是黑屏或白屏；SHA-256 为 `28ac552b3ab522d8349559a6e7946b1538f4c4b555a1e3b19388c6721e6570d3`。
- 源码审阅确认普通 `showProjectile(...)` 调用继续使用 `persistent=false`，炮口反馈仅对玩家单位或玩家已知敌方 Artillery 生效，未改伤害、射程、结构倍率、目标过滤或 AI。

遗留事项：

- 云端冻结截图能证明模型、炮口反馈、炮线和启动稳定性，但不能覆盖真实连续齐射、敌方炮位进出迷雾、快速镜像、密集烟尘或真机性能，仍需人工玩法检查。
- 当前没有独立 XCTest target；下一轮可继续按已确认的 Desert Stormfront 单位与任务范围细化 Humvee / Mechanic、地图随机化表现、护航任务或海空交战，但应保持单一可验收增量。

### v4.88 / 悍马模型与沙地扬尘

日期：2026-07-13

核心变更：

- 参考对象继续固定为[百度百科 lemma id `4042982`](https://baike.baidu.com/item/%E6%B2%99%E6%BC%A0%E9%A3%8E%E6%9A%B4Desert%20Stormfront/4042982)所述 Noble Master Games《沙漠风暴 Desert Stormfront》；词条明确列出悍马、坦克、火炮、机械师、直升机、飞机、舰船和潜艇等现代陆海空单位，不与其他同名作品混用。
- Humvee 在原 gameplay footprint 内增加四个可见车轮、前后装甲、引擎盖、装甲座舱、Blue / Red 阵营化风挡、车顶枪座 / 枪管、前灯、保险杠和天线，未修改数值、碰撞、生产或 AI。
- 所有机动陆军实体持有预创建的 `landDustNode`，由双胎迹 / 履带印和三组确定性尘团组成；`updateMovement(...)` 按实际方向与镜像更新，只在 sand / oil 移动时显示，在 road / water / ridge、停止或无效位置时隐藏。
- 扬尘节点属于实体子树，随实体移动、迷雾隐藏和销毁，不按帧创建独立 `effectsLayer` 残留，未知敌方单位不会通过尘迹泄露位置。
- CI land capture 增加 Blue / Red Humvee 并用 capture-only `forceVisible` 冻结方向化扬尘，同时保留 Tank / Artillery、炮口亮焰、炮线和中央爆炸证据；普通开局不走该参数。
- README、核心 flow、flowchart、测试规范和 v4.88 提示词已同步。
- 工作区中的 `DesertFrontline.xcodeproj/project.pbxproj` 团队号改动保持未暂存，未进入 v4.88 提交。

验证结果：

- 按人工要求未运行本地 Xcode build、本地 simulator 或本地玩法探针；提交前只运行 `git diff --check` / `git diff --cached --check` 轻量检查并通过。
- 实现提交：`3f026ffbb5d125b11dea558b1cae6e8f882cb161`，commit subject 为 `v4.88: 细化悍马模型与沙地扬尘`。
- GitHub Actions run：`29220792975`，attempt `1`，conclusion `success`，总耗时 6 分 54 秒。
- artifact：`desert-frontline-ci-v4.88-main-3f026ffbb5d1-run29220792975-attempt1`，缓存于 `/private/tmp/desert-frontline-c-review-29220792975/`，未加密且约 11.5 MB。
- manifest 记录 `branch=main`、`commitSha=3f026ffbb5d125b11dea558b1cae6e8f882cb161`、`runId=29220792975`、`version=v4.88`，build、static checks、project lint、simulator launch 均为 success。
- JUnit 记录 4 项 CI 检查、0 失败、1 skipped；skipped 仅表示当前没有 XCTest target。generic iOS device build 和 simulator build 均包含 `** BUILD SUCCEEDED **`。
- 九次 simulator launch PID `6372`、`8017`、`8685`、`9237`、`10262`、`10551`、`10853`、`11165`、`11572` 均在截图后存活；九张原始截图均为 1206x2622 PNG。
- `simulator-land-combat.png` 显示双方 Humvee 四轮 / 风挡 / 枪座、Blue / Red 阵营标识和方向化胎迹 / 尘团，并保留双方 Tank / Artillery、选择态、炮线和中央爆炸；关键战斗证据没有被单排 HUD 或信息面板完全遮挡，画面不是黑屏或白屏。原图 SHA-256 为 `446b3d3a65fd73d15d0dad962b9601ab72d5bb86aa04dab619307a3ee9a25df9`。
- 源码审阅确认 `configureLandDustNode(...)` 每个实体只在 `configureEntityNode(...)` 调用一次，移动更新只调用一次 `updateLandDust(...)`，`animateIdle(...)` 会隐藏节点，capture-only 强制显示不进入普通启动。

遗留事项：

- 云端冻结截图能证明模型、方向化尘迹、迷雾所有权设计和启动稳定性，但不能覆盖真实连续转向、道路 / 沙地边界切换、密集履带叠加或真机性能，仍需人工玩法检查。
- 当前没有独立 XCTest target；下一轮可继续按已确认的 Desert Stormfront 单位与任务范围细化 Mechanic、地貌层次、护航目标或海空交战反馈，并保持单一、可云端验收的增量。

### v4.89 / 工程车模型与维修链路

日期：2026-07-13

核心变更：

- 参考对象继续固定为百度百科 lemma id `4042982` 所述 Noble Master Games《沙漠风暴 Desert Stormfront》。本轮另核对 Noble Master 官方 press kit `https://www.noblemaster.com/press/sheet.php?p=desert_stormfront`：官方单位表明确包含 Mechanics，页面提供官方 trailer `https://www.youtube.com/watch?v=7oZC6DpIUhQ` 和原始截图；只借鉴其清晰俯视轮廓、阵营标识、低遮挡反馈与紧凑触屏信息层级，不复制原素材或 UI 布局。
- Mechanic 在原 gameplay footprint 内增加四轮、工程底盘、后部工具舱 / 槽位、驾驶舱、Blue / Red 阵营化风挡、警示灯、折叠吊臂 / 吊钩和高对比工具色标；HP、速度、价格、建造时间、占点速率、碰撞和 AI 均未改变。
- 每个 Mechanic 预创建 `mechanicRepairEffectNode`、阵营化外层束、白色核心束和十字目标脉冲。`updateRepair(dt:)` 仍按原规则寻找最近同阵营受损友军、使用 95 范围和每秒 22 HP 维修量，只在实际维修时更新现有 path / position / alpha / scale；无合法目标时隐藏，不按帧创建 SpriteKit 节点。
- 维修束把世界目标转换为考虑 Mechanic `xScale` 的局部坐标并截短到目标 footprint 边缘，双方镜像后仍指向正确目标；玩家链路正常显示，敌方链路要求 Mechanic 和目标都为玩家已知，不能泄露未知目标位置。
- 自动维修链路原有随机单点 spark 被确定性双层束 / 目标十字替代；construction 和 Field Repair 支援的既有 spark 调用保持不变。
- CI land capture 加入 Blue / Red Mechanic、双方受损 Tank、双向维修链路和玩家 Mechanic 既有 95 范围圈，同时保留 Humvee / Tank / Artillery、沙地扬尘、炮口、炮线和中央爆炸证据；普通开局不进入这些临时状态。
- README、核心 flow、flowchart、测试规范和 v4.89 提示词已同步。
- 工作区中的 `DesertFrontline.xcodeproj/project.pbxproj` 团队号改动保持未暂存，未进入 v4.89 提交。

验证结果：

- 按人工要求未运行本地 Xcode build、本地 simulator 或本地玩法探针；提交前只运行 `git diff --check` / `git diff --cached --check` 轻量检查并通过。
- 实现提交：`833e95e42ef10a5cf6bd38a308804f52c816148d`，commit subject 为 `v4.89: 细化工程车与维修链路`。
- 首轮 GitHub Actions run `29226384323` 的静态检查、project lint、device build、simulator build、九次启动和 artifact 上传全部 success；但 Agent C 目视发现蓝方 Mechanic 被顶部任务面板遮挡，红方模型 / 链路清晰，因此该 run 没有计为本轮最终验收通过。
- capture-only 修复提交：`6c789cb9d44f0c3092426444fb2085749ca8318d`，commit subject 为 `v4.89: 修复蓝方工程车探针位置`，只把蓝方 Mechanic 移到受损坦克下侧约 65pt，仍处于真实 95pt 维修范围且避开其他单位与任务面板。
- 最终 GitHub Actions run：`29227065894`，attempt `1`，conclusion `success`，总耗时 10 分 44 秒。
- artifact：`desert-frontline-ci-v4.89-main-6c789cb9d44f-run29227065894-attempt1`，缓存于 `/private/tmp/desert-frontline-c-review-29227065894/`，未加密且约 11.6 MB。
- manifest 记录 `branch=main`、`commitSha=6c789cb9d44f0c3092426444fb2085749ca8318d`、`runId=29227065894`、`version=v4.89`，build、static checks、project lint、simulator launch 均为 success。
- JUnit 记录 4 项 CI 检查、0 失败、1 skipped；skipped 仅表示当前没有 XCTest target。generic iOS device build 和 simulator build 均包含 `** BUILD SUCCEEDED **`。
- 九次 simulator launch PID `11486`、`12613`、`13284`、`14200`、`14779`、`15050`、`15072`、`15733`、`15974` 均在截图后存活；九张原始截图均为 1206x2622 PNG，App 日志未命中启动崩溃、未捕获异常、SIGABRT、watchdog 或异常终止关键字。
- 最终 `simulator-land-combat.png` 显示完整 Blue / Red Mechanic 工程车、阵营风挡 / 工具轮廓、双方受损 Tank、青白 / 红白双层维修束、目标十字和玩家 95 范围圈；Humvee、Tank、Artillery、扬尘、炮线、爆炸与单排 HUD 仍可辨，关键证据未被面板完全遮挡。原图 SHA-256 为 `d5cb78dd566b70b1e31e3417c32c97978b1c6b549a464fc46e791ec3e9ee9c73`。
- 源码审阅确认 `configureMechanicRepairEffectNode(...)` 每个实体只调用一次；普通维修只在原共享 `updateRepair(dt:)` 中刷新一次；land capture 两次额外调用只用于冻结双方维修证据；敌方显示过滤和节点所有权符合现有迷雾边界。

遗留事项：

- 云端冻结截图能证明模型、维修来源 / 目标关系、镜像方向、HUD 层级和启动稳定性，但不能覆盖真实连续目标切换、多台 Mechanic 争抢同一目标、单位快速移动、迷雾边界切换或真机性能，仍需人工玩法检查。
- 当前没有独立 XCTest target；下一轮可继续细化沙漠地貌层次、护航 / 车队任务表达、AA Truck 模型或海空交战反馈，并保持单一、可云端验收的增量。

### v4.90 / 沙漠地貌层次与地图探针

日期：2026-07-13

核心变更：

- 参考对象继续固定为百度百科 lemma id `4042982` 对应的 Noble Master Games《沙漠风暴 Desert Stormfront》，不是其他同名 Desert Storm 游戏。本轮核对 Noble Master 官方 press kit `https://www.noblemaster.com/press/sheet.php?p=desert_stormfront`、官方 trailer `https://www.youtube.com/watch?v=7oZC6DpIUhQ` 和官方 land / coast 原始截图；只借鉴其等距沙漠层次、连续道路、岩柱明暗面、浅水海岸和紧凑触屏战场可读性，不复制原素材或 UI。
- `drawMap()` 的 sand 基础色改为由 tile row / col / `skirmishSeed` 纯整数散列选择的五档小幅暖色变化，并在低密度 tile 上一次性增加半透明沙丘等高线或短风纹；同一 skirmish 每次一致，不使用随机数或按帧动画。
- road 渲染只读四个合法正交邻格，将真实 road 连接映射到等距菱形边中点，叠加深色道路肩、浅色内层路床、转角 / 交叉口中心和方向一致的短标记；未修改道路坐标、路径代价或 1.28 移动倍率。
- ridge 使用确定性尺寸 / 偏移的不规则岩体、落影、暖色亮面和四组碎石替代三块平面三角形；oil 保留中心污渍并增加两层油污环和表面裂纹。所有细节节点只在地图绘制 / 重开时创建，zPosition 低于实体、建筑、雾层与主要反馈。
- `Terrain` case、`buildTerrain()`、skirmish 坐标、移动速度、寻路、建造合法性、基地覆盖、海战路径、小地图、战争迷雾、经济、战斗、AI、任务和胜负均未改变。
- GitHub Actions simulator launch probe 从九次扩展为十次；新增 tactical 页、`DESERT_CI_CAMERA_FOCUS=coast` 的 `simulator-map-terrain.png`，沿用独立 PID 解析、等待、截图和存活检查，并写入 artifact manifest。coast/default capture scene 复用既有玩家海军方向航迹与水面命中样本，普通启动不进入 capture mode。
- README、核心 flow、flowchart、测试规范和 v4.90 提示词已同步。
- 工作区中的 `DesertFrontline.xcodeproj/project.pbxproj` `DEVELOPMENT_TEAM` 人工改动保持未暂存，未进入 v4.90 提交。

验证结果：

- 按人工要求未运行本地 Xcode build、本地 simulator 或本地玩法探针；提交前只运行 `git diff --check`、`git diff --cached --check` 和 workflow YAML 解析，均通过。
- 实现提交：`97dff38c13110397802b945a4f764fab2d68ce24`，commit subject 为 `v4.90: 细化沙漠地貌与地图探针`。
- GitHub Actions run：`29231225809`，attempt `1`，conclusion `success`，总耗时 6 分 17 秒。
- artifact：`desert-frontline-ci-v4.90-main-97dff38c1311-run29231225809-attempt1`，缓存于 `/private/tmp/desert-frontline-c-review-29231225809/`，未加密且约 14 MB。
- manifest 记录 `branch=main`、`commitSha=97dff38c13110397802b945a4f764fab2d68ce24`、`runId=29231225809`、`runAttempt=1`、`version=v4.90`，build、static checks、project lint、simulator launch 均为 success。
- JUnit 记录 4 项 CI 检查、0 失败、1 skipped；skipped 仅表示当前没有 XCTest target。generic iOS device build 与 simulator build 日志都包含 `** BUILD SUCCEEDED **`。
- 十次 simulator launch PID `5941`、`6950`、`7532`、`8116`、`9066`、`9155`、`9442`、`9749`、`10226`、`10390` 均在截图后存活；十张原始截图均为 1206x2622 PNG，App 日志未命中启动崩溃、未捕获异常、SIGABRT、watchdog 或异常终止关键字。
- `simulator-map-terrain.png` 显示可辨但不过度嘈杂的沙地色差 / 弧形风蚀纹，直路、转角和交叉口连续的道路肩 / 路床 / 短标记，oil 污环，已探索边缘 ridge 轮廓，浅水 / 泡沫 / 开阔水面、Shipyard、Carrier / 舰船航迹与水面命中柱；单排 HUD 和信息面板没有完全遮挡主要地图证据，画面不是黑屏或白屏。原图 SHA-256 为 `389f88e26fb2ed571d3b9f792185bbd4f903853fd74c605f0d38a39f2c955623`。
- `simulator-land-combat.png` 仍保留 v4.89 的双方 Mechanic / Humvee / Tank / Artillery、维修链路、扬尘、炮线和爆炸证据，原图 SHA-256 为 `f2138400f25f23a49ba919800299372293c47052ee919f3252330edfc3b90203`，未发现本轮地图渲染导致的可见回归。
- 源码审阅确认 `terrainDetailHash(...)`、`roadConnectionPoints(...)`、`ridgeRockPath(...)` 和 `ridgeFacetPath(...)` 只由 `drawMap()` / `addTerrainDetail(...)` 链路使用；道路 helper 先检查 `isValid` 再读取 terrain，不回写 terrain 或绕过现有规则。

遗留事项：

- 云端冻结截图能证明确定性构图、HUD 层级、海岸 / 地貌证据和启动稳定性，但不能覆盖玩家连续缩放 / 拖动下的细节密度、重开多个 skirmish variant、低端真机节点成本或完整战争迷雾变化，仍需后续人工玩法与性能检查。
- 当前没有独立 XCTest target。下一轮可继续选择一个单一增量，例如细化 AA Truck 防空车辆轮廓与开火反馈、加强海空交战命中反馈，或推进 Desert Stormfront 风格车队 / 护航任务表达，并继续使用最新 `origin/main` artifact 闭环。

### v4.91 / 战斗态势与主目标 UI

日期：2026-07-15

核心变更：

- 参考对象继续固定为百度百科 lemma id `4042982` 对应的 Noble Master Games《沙漠风暴 Desert Stormfront》，并核对 Noble Master 官方 press kit 与 trailer；本轮只借鉴其紧凑触屏信息层级，不复制原素材或 UI 布局。
- 单选作战单位的既有选择面板在存在玩家已知合法目标时显示目标短码、HP / 百分比、距离和武器 ready / reload；多选编队集中显示 Combat、Engaged、Ready、Wounded、Critical、主目标攻击者数、目标 HP / 百分比和最近距离。
- 选择面板底部新增左对齐、按绿 / 黄 / 红分级的主目标生命条；共享集火世界标记升级为 `FOCUS n <code> <hp>%` 和八段耐久条。所有 UI 只读既有 `attackTarget`、`attackTimer`、HP 和 `isKnownToFaction(...)`，不改变伤害、冷却、AI、目标选择、迷雾或操作。
- 新增 capture-only `combat-ui` 陆战场景，冻结四个玩家作战单位攻击 43% HP Tank、其中一单位装填中的状态；GitHub Actions 从十次扩展为十一次独立启动并新增 `simulator-combat-ui.png`。
- 首轮云端截图发现 compact 选择面板最后一行与目标血条相碰；追加修复只把 compact 四行首行上移 2pt、行距从 18pt 调为 16pt，字号、面板宽高、触控区域和非 compact 布局不变。
- README、核心 flow、flowchart、测试规范和 v4.91 提示词已同步；工作区中的 `DesertFrontline.xcodeproj/project.pbxproj` `DEVELOPMENT_TEAM` 人工改动保持未暂存，未进入提交。

验证结果：

- 按人工要求未运行本地 Xcode build、本地 simulator 或本地游戏探针；本机只运行 `git diff --check`、`git diff --cached --check` 和 workflow YAML 解析等轻量检查并通过。
- 实现提交：`06130b6ee48367b06dbdcce0df6545d8347a2b48`，commit subject 为 `v4.91: 强化战斗态势与主目标UI`。对应 run `29397694655` 的构建、十一次启动和 artifact 均 success，但 Agent C 目视发现空军编队第四行被血条部分覆盖，因此未计为最终验收通过。
- 排版修复提交：`7feae4a242930125ee84a86a24d061e9e52a08e8`，commit subject 为 `v4.91: 修复战斗面板信息遮挡`。
- 最终 GitHub Actions run：`29398662256`，attempt `1`，conclusion `success`，job 总耗时 7 分 49 秒；Node 20 action 被 GitHub runner 强制改用 Node 24 的注记不影响项目结果。
- 最终 artifact：`desert-frontline-ci-v4.91-main-7feae4a24293-run29398662256-attempt1`，缓存于 `/private/tmp/desert-frontline-c-review-29398662256/`，未加密且约 16 MB。
- manifest 记录 `branch=main`、`commitSha=7feae4a242930125ee84a86a24d061e9e52a08e8`、`runId=29398662256`、`runAttempt=1`、`version=v4.91`，build、static checks、project lint、simulator launch 均为 success。
- JUnit 记录 4 项 CI 检查、0 失败、1 skipped；skipped 仅表示当前没有 XCTest target。generic iOS device build 与 simulator build 日志都包含 `** BUILD SUCCEEDED **`。
- 十一次 simulator launch PID `6661`、`7405`、`7650`、`8216`、`8389`、`9011`、`9189`、`9630`、`10392`、`11095`、`11757` 均在截图后存活；十一张原始 PNG 均为 1206x2622，App 日志未命中启动崩溃、未捕获异常、SIGABRT、watchdog 或异常终止关键字。
- 最终 `simulator-combat-ui.png` 显示 `5 UNITS | ENG 4`、Combat / HP / Wounded / Critical、`PRIMARY TNK x4 HP 111/260 43%`、`Eng 4/4 Ready 3 D192`、约 43% 橙色目标条，以及世界 `FOCUS 4 TNK 43%` / 八段耐久；Mechanic 维修链路、炮线、爆炸、模型和命令条仍可辨。原图 SHA-256 为 `17cd3a59d57fd4b275f906914b8e4003190957b6cd6a962752f2230bae9eff36`。
- 最终 `simulator-screenshot.png` 的空军交战面板完整显示 `Eng 2/4 Ready 4 D252`，第四行与绿色目标条之间已有清晰间隔，无文字、边框或血条重叠；原图 SHA-256 为 `ec1fe838340903a7468523976f9066894f2b2c92233cd979c2942d76b7a492a6`。`simulator-land-combat.png` 的无主目标四行面板也未出现布局回归。

遗留事项：

- 云端冻结截图能证明交战摘要、主目标条、集火标记、compact 排版和启动稳定性，但不能覆盖目标快速死亡 / 切换、编队频繁增减、战争迷雾边界变化、连续触控或真机性能，仍需后续人工玩法检查。
- 当前没有独立 XCTest target。下一轮继续优先选择一个战斗或 UI 细节增量，可加强命中反馈、选中 / 指令可读性或海空交战信息，但应保持单一、可由最新 `origin/main` artifact 验收的范围。

### v4.92 / 来袭威胁态势 UI

日期：2026-07-18

核心变更：

- 参考对象继续固定为百度百科 lemma id `4042982` 对应的 Noble Master Games《沙漠风暴 Desert Stormfront》。本轮重新核对 Noble Master 官方 press kit、官方 trailer、`screen_dsf_v02_10.png` 海战图和 `screen_dsf_v02_ios_c02_1024x768.png` 移动端图；只借鉴其以战场为主、紧贴单位的高对比生命信息和直接弹道表达，不复制原素材或 UI 布局。
- `refreshIncomingThreatVisuals(for:)` 每次 HUD 刷新只扫描一次 Red 实体，只接受存活、operational、有伤害、玩家已知、真实目标指向当前选中 Blue 实体且可合法攻击的单位，按目标建立 `incomingThreatsByTargetID` 只读快照并按距离 / id 确定性排序。
- 单选单位显示 `INCOMING n <code> Dn`，同时攻击时在 ready / reload 行追加紧凑 `IN` 摘要；多选标题显示来袭攻击者数，第四行用 `In attackerCount/targetCount` 表达攻击者 / 受压目标数量，标题在存在来袭时使用红橙色。
- 每个实体创建时预配置双重红橙方向箭头、白色亮边和 `IN n` 标签；只对当前选中且存在玩家已知来袭者的 Blue 实体显示，指向最近合法攻击者，并用 counter-scale 抵消 `xScale=-1`，不按帧创建 SpriteKit 子节点。
- 小地图对选中且存在同一来袭快照的 Blue 实体增加红橙告警外圈；未知、死亡、未完工、友方或非法攻击者不会进入面板、世界标记或小地图。
- 新增 capture-only `incoming-ui` 陆战场景：两个 Red Tank、Artillery 和 Humvee 共四个已知攻击者锁定 Blue Tank 与 Humvee，Tank 冻结在约 31% Critical HP，并显示敌方炮口 / 炮线；GitHub Actions 从十一次扩展为十二次独立启动并新增 `simulator-incoming-ui.png`。
- README、核心 flow、flowchart、测试规范和 v4.92 提示词已同步；工作区中的 `DesertFrontline.xcodeproj/project.pbxproj` `DEVELOPMENT_TEAM` 人工改动保持未暂存，未进入提交。

验证结果：

- 按人工要求未运行本地 Xcode build、本地 simulator 或本地游戏探针；本机只运行 `git diff --check`、`git diff --cached --check` 和 workflow YAML 解析等轻量检查并通过。
- 实现提交：`6ab1272eb666f8b245b5bd87cda1dd690e412134`，commit subject 为 `v4.92: 增加来袭威胁态势UI`。对应 run `29401711658` 的构建、十二次启动和 artifact 均 success，但 Agent C 目视发现第二个 `IN 1` 目标位于顶部任务面板附近、标签被部分遮挡，因此未计为最终验收通过。
- capture 可见性修复提交：`602e46e5d0a41a54742c69c3b0c9fba2e902383f`，commit subject 为 `v4.92: 修正来袭探针可见性`；只把第四个来袭目标从顶部 Artillery 改为画面左侧 Humvee，并缩短多选标题分隔符，不改变普通玩法、统计或攻击逻辑。
- 最终 GitHub Actions run：`29585132374`，attempt `1`，conclusion `success`，job 总耗时 11 分 26 秒。
- 最终 artifact：`desert-frontline-ci-v4.92-main-602e46e5d0a4-run29585132374-attempt1`，缓存于 `/private/tmp/desert-frontline-c-review-29585132374/`，未加密且约 17 MB。
- manifest 记录 `branch=main`、`commitSha=602e46e5d0a41a54742c69c3b0c9fba2e902383f`、`runId=29585132374`、`runAttempt=1`、`version=v4.92`，build、static checks、project lint、simulator launch 均为 success。
- JUnit 记录 4 项 CI 检查、0 失败、1 skipped；skipped 仅表示当前没有 XCTest target。generic iOS device build 与 simulator build 日志都包含 `** BUILD SUCCEEDED **`。
- 十二次 simulator launch PID `9886`、`10937`、`11530`、`11837`、`12759`、`13319`、`13456`、`13891`、`13967`、`14434`、`15666`、`15761` 均在截图后存活；十二张原始 PNG 均为 1206x2622，App / launch 日志未命中启动崩溃、未捕获异常、SIGABRT、watchdog 或异常终止关键字。
- 最终 `simulator-incoming-ui.png` 完整显示 `5 UNITS | ENG 0 IN 4`、`HP 830/1010 Wnd 1 Crit 1`、`Eng 0/4 Ready 4 In 4/2`，Blue Tank 的 `IN 3` 与 Blue Humvee 的 `IN 1` 标签、朝向右侧已知 Red 威胁的双重箭头、敌方炮线和小地图告警态势均可辨；主要模型、维修链路、任务面板和单排命令条未被反馈完全遮挡。原图 SHA-256 为 `abeba9a65d2fc0677bce68a6b3a29de1e8d57149cba0f5a881ee50e6c0fe8161`。
- `simulator-combat-ui.png` 继续完整显示 v4.91 PRIMARY / FOCUS / 43% 目标条，原图 SHA-256 为 `56b612fefbf7ec87998cbd298f2dcdc663d05d9ae2241f74b6aeffaa3372b279`；`simulator-screenshot.png` 空军面板仍无文字 / 血条重叠，原图 SHA-256 为 `d14d4aa42bc510a767c4a1072adc72f4a2dd49e4b3d8959b8498f733b55a8d56`。
- 源码审阅确认普通 UI helper 只读 `attackTarget` / 已知边界并复用单次快照；唯一新增目标、HP 和 reload 写入受 `DESERT_CI_CAPTURE_MODE=1` 与 `DESERT_CI_COMMAND_MARKER=incoming-ui` 双重限制；重开 skirmish 会清空快照。

遗留事项：

- 云端冻结截图能证明已知攻击者过滤、双目标计数、方向箭头、镜像可读性、compact 面板和启动稳定性，但不能覆盖敌军快速换目标、攻击者进出迷雾、多方向围攻、选中切换或真机性能，仍需后续人工玩法检查。
- 当前没有独立 XCTest target。下一轮可继续选择一个战斗细节增量，例如区分陆地 / 空中 / 海上命中反馈，或继续优化高密度交战中的目标与指令层级；总目标仍未完成。

### v4.93 / 战列舰模型与舰炮齐射

日期：2026-07-18

核心变更：

- 参考对象继续固定为百度百科 lemma id `4042982` 对应的 Noble Master Games《沙漠风暴 Desert Stormfront》，并核对 Noble Master 官方 press kit、官方 trailer 与官方海战截图 `screen_dsf_v02_10.png`；本轮只借鉴清晰舰种轮廓和直接弹道反馈，不复制原素材或 UI。
- Battleship 在原实体树和 gameplay footprint 内增加分层装甲带 / 甲板 / 首尾装甲、两座带座圈 / 炮盾 / 双炮管的主炮、舰桥与阵营舷窗、桅杆 / 雷达、二级炮和救生艇；碰撞、选择、血条、镜像、迷雾和数值不变。
- `fire(attacker:target:)` 对玩家 Battleship / operational Coastal Battery 或玩家已知 Red 炮位调用纯视觉双发舰炮 helper，显示两条紧凑平行炮迹、暖白亮芯、两枚弹体、炮口闪光和烟团；未知 Red 炮位不创建来源反馈。
- Battleship / Coastal Battery 命中玩家或玩家已知水面舰艇时显示主 / 副水柱和舰体闪光 / 火花；Artillery 保留原单水柱，Submarine 保留既有 ASW 反馈。所有普通节点约 0.6 秒内移除，双发视觉不增加第二次伤害，`target.hp` 仍只在原 `fire(...)` 位置写一次。
- 新增 capture-only `naval-salvo` coast 场景：单选 Blue Battleship 锁定约 47% HP Red Battleship，冻结双方航迹、双发齐射、主 / 副水柱和舰体命中，并保留背景 Carrier、射程圈、目标 HP / 距离 / reload 和单排命令条；GitHub Actions 从十二次扩展为十三次独立启动并新增 `simulator-naval-salvo.png`。
- README、核心 flow、flowchart、测试规范和 v4.93 提示词已同步；工作区中的 `DesertFrontline.xcodeproj/project.pbxproj` `DEVELOPMENT_TEAM` 人工改动保持未暂存，未进入提交。

验证结果：

- 按人工要求未运行本地 Xcode build、本地 simulator 或本地游戏探针；本机只运行 `git diff --check`、`git diff --cached --check` 和 workflow YAML 解析等轻量检查并通过。
- 实现提交：`f538aa87922c3e0a61466d08655fe2669eebd280`，commit subject 为 `v4.93: 细化战列舰与舰炮齐射`。
- GitHub Actions run：`29634723959`，attempt `1`，conclusion `success`；artifact 为 `desert-frontline-ci-v4.93-main-f538aa87922c-run29634723959-attempt1`，缓存于 `/private/tmp/desert-frontline-c-review-29634723959/`，未加密且约 18 MB。
- manifest 记录 `branch=main`、`commitSha=f538aa87922c3e0a61466d08655fe2669eebd280`、`runId=29634723959`、`runAttempt=1`、`version=v4.93`，build、static checks、project lint、simulator launch 均为 success。
- JUnit 记录 4 项 CI 检查、0 失败、1 skipped；skipped 仅表示当前没有 XCTest target。generic iOS device build 与 simulator build 日志都包含 `** BUILD SUCCEEDED **`。
- 十三次 simulator launch PID `16945`、`17288`、`18388`、`19165`、`19883`、`20227`、`20590`、`20609`、`21500`、`21733`、`22120`、`22436`、`22496` 均在截图后存活；十三张原始 PNG 均为 1206x2622，App / launch 日志未命中启动崩溃、未捕获异常、SIGABRT、watchdog 或异常终止关键字。
- `simulator-naval-salvo.png` 清楚显示 Blue / Red Battleship 分层舰体、双联装主炮、舰桥 / 舷窗 / 桅杆 / 雷达 / 二级炮 / 救生艇，Blue 双炮迹 / 弹体 / 炮口亮焰、Red 舰体命中与主 / 副水柱，以及 `Tgt BB HP 366/780 47%`、reload、射程圈、双方航迹和单排命令条；原图 SHA-256 为 `8518c962452b69239b6c315249d469e176a84dabafa9d79716e740c963e2dccc`。
- `simulator-map-terrain.png` 保留海岸地貌、舰体、航迹和水柱，SHA-256 为 `d9c0bb228645d5889af3107b158a434e755622cc38b1f58f20368bd0a902fe56`；`simulator-combat-ui.png` 保留 PRIMARY / FOCUS / 43% 战斗面板，SHA-256 为 `a80dd991fdad9022d0369bd04a2f29849944ab31aee780022aa2d701cd8c63f6`；`simulator-screenshot.png` 的空军模型、威胁圈、导弹与 HUD 无回归，SHA-256 为 `5ba3525b711a077666a3555f8f58581b9d51aed4b0a6fbcfd975f21fca13ed3c`。
- 源码审阅确认双发 helper 只创建视觉节点，普通节点均定时清理；`persistent` 只由 capture-only 分支使用；真实伤害写入仍只有一次，新来源反馈继续经过玩家阵营或 `isKnownToFaction(..., observer: .player)` 门槛。

遗留事项：

- 云端冻结截图能证明模型层次、双发炮迹、复合命中、HUD 兼容和启动稳定性，但不能覆盖连续多舰齐射、快速转向、战争迷雾边缘开火、长时间节点压力或真机触控 / 性能，仍需后续人工玩法检查。
- 当前没有独立 XCTest target。下一轮可继续选择一个单一战斗细节增量，例如细化 Coastal Battery 炮座模型、补强舰载机对舰命中或改善高密度海战目标层级；总目标仍未完成。

### v4.94 / 岸防炮模型与海岸交战

日期：2026-07-24

核心变更：

- 参考对象继续固定为百度百科 lemma id `4042982` 对应的 Noble Master Games《沙漠风暴 Desert Stormfront》，并核对 Noble Master 官方 press kit、官方 trailer 与官方海战图 `screen_dsf_v02_10.png` / `screen_dsf_v02_11.png`；本轮只借鉴清晰单位轮廓、紧贴单位的战斗信息和短促直线弹道，不复制原素材或 UI。
- Coastal Battery 在原实体树与 gameplay footprint 内升级为分层混凝土基座 / 炮床、护坡与沙袋、炮塔座圈、炮盾、双长炮管 / 后膛、测距仪与阵营光学件、指挥掩体、弹药箱和通风细节；碰撞、施工、选择、血条、数值、建造和 AI 不变。
- Coastal Battery 继续复用 `showNavalGunSalvo(...)` 双发舰炮链路，炮口距离与新长炮管对齐；新增纯视觉双炮后坐轨迹、炮床冲击环、方向化岸边尘浪和碎屑，普通节点约 0.55 秒后清理。未知 Red 炮位仍由玩家已知 / 可见边界过滤，不通过新反馈泄露位置。
- operational 玩家武器平台现在共享既有 `primaryCombatTarget(...)` 目标信息链路，使单选 Coastal Battery 在真实攻击时显示顶部 `ATK` 摘要、目标生命条、目标 HP / 百分比 / 距离和 ready / reload；未完工结构仍被 `isOperational` 排除，多选、FOCUS、伤害和目标规则不变。
- 新增 capture-only `coastal-battery` coast 场景：单选 Blue Coastal Battery 锁定约 54% HP Red Battleship，冻结双发齐射、双炮后坐、炮床冲击 / 尘浪、舰体命中与主 / 副水柱，并保留射程圈、海岸地貌、背景海军、小地图和单排命令条。
- GitHub Actions simulator launch probe 从十三次扩展为十四次，新增 `simulator-coastal-battery.png` 并写入清理列表与 artifact manifest。README、核心 flow、flowchart、测试规范和 v4.94 提示词已同步。
- 工作区中的 `DesertFrontline.xcodeproj/project.pbxproj` `DEVELOPMENT_TEAM` 人工改动保持未暂存，未进入 v4.94 提交。

验证结果：

- 按人工要求未运行本地 Xcode build、本地 simulator 或本地游戏探针；本机只运行 `git diff --check`、`git diff --cached --check`、workflow YAML 解析和 project plist lint 等轻量检查并通过。
- 实现提交：`babb3d1a075b664886f22b86ed8a54e3c9f3af8c`，commit subject 为 `v4.94: 细化岸防炮与海岸交战`。对应 run `30065491170` 的静态检查、两类 build、十四次启动和 artifact 均 success，但 Agent C 目视发现岸防炮单选面板仍只显示自身信息，没有提示词要求的目标 HP / 距离 / reload，因此未计为最终验收通过。
- 目标态势修复提交：`803c20ab19e390458e04b882fa212a6c29b72acc`，commit subject 为 `v4.94: 补齐岸防目标态势`；只把 `primaryCombatTarget(...)` 的玩家攻击者边界从非结构改为 operational，使已完工武器结构进入既有只读目标 UI。
- 最终 GitHub Actions run：`30066291758`，attempt `1`，conclusion `success`，job 总耗时 6 分 50 秒。
- 最终 artifact：`desert-frontline-ci-v4.94-main-803c20ab19e3-run30066291758-attempt1`，缓存于 `/private/tmp/desert-frontline-c-review-30066291758/`，未加密且约 19.8 MB。
- manifest 记录 `branch=main`、`commitSha=803c20ab19e390458e04b882fa212a6c29b72acc`、`runId=30066291758`、`runAttempt=1`、`version=v4.94`，build、static checks、project lint、simulator launch 均为 success。
- JUnit 记录 4 项 CI 检查、0 失败、1 skipped；skipped 仅表示当前没有 XCTest target。generic iOS device build 与 simulator build 日志都包含 `** BUILD SUCCEEDED **`。
- 十四次 simulator launch PID `7208`、`8055`、`8590`、`9395`、`9734`、`10042`、`10310`、`10632`、`10913`、`11297`、`11592`、`12273`、`12536`、`12858` 均在截图后存活；十四张原始 PNG 均为 1206x2622，App / launch 日志未命中 SIGABRT、watchdog、未捕获异常、fatal error 或崩溃关键字。
- 最终 `simulator-coastal-battery.png` 清楚显示 Blue Coastal Battery 分层炮床、沙袋、掩体 / 弹药细节、双炮管 / 后膛 / 炮盾 / 测距仪，双炮迹 / 弹体 / 炮口亮焰、后坐轨迹 / 尘浪、Red Battleship 舰体命中与主 / 副水柱，以及 `ATK BB 54%`、`Tgt BB HP 421/780 54% D167`、`Reload 0.7s`、目标生命条、射程圈、小地图和单排命令条；原图 SHA-256 为 `086f7fb1c0b1357b8739a731b0d9701e59707525c5c2c458dd9bcf10c222938b`。
- `simulator-naval-salvo.png` 保留 Battleship 模型、双发齐射、复合水面命中与目标面板，SHA-256 为 `a7a0ba4a8e3897b4c18828704e38313a8ec77e55de035cbb62481ad3cf830af3`；截图上方出现 runner 的 Apple Intelligence 系统通知，但未遮挡舰船、齐射、目标面板或命令区，不属于 App 内 UI。`simulator-map-terrain.png`、`simulator-combat-ui.png` 和 `simulator-screenshot.png` 分别为 `2da429ee6ef22dee4aa5225a05026fd533e48375d2e8507eeb3ef8a7e8f8a5b0`、`d4f5a6ea0c0f7ed899da2f510a42c0f83b8c7eafe08c5e7f49dc1c6d67df342a`、`cdde9ccc7daf1f082274468f0fd68fdbe7429a88386a4dd2ec10f22e634b25d6`，地貌、战斗态势与空战证据无明显回归。
- 源码审阅确认后坐 helper 只创建视觉节点且普通节点有定时清理，`persistent` 只由 capture-only 分支使用；真实 `target.hp` 仍只在原 `fire(...)` 位置扣减一次，伤害、射程、冷却、AI、建造、迷雾、声呐和潜艇隐身均未改变。

遗留事项：

- 云端冻结截图能证明岸防模型、后坐 / 尘浪、双发齐射、目标态势 UI、复合水面命中和启动稳定性，但不能覆盖真实连续齐射、不同来袭方向下的炮塔朝向、敌方炮位进出迷雾、密集海战节点压力或真机触控 / 性能，仍需后续人工玩法检查。
- 当前没有独立 XCTest target。下一轮可继续选择一个单一战斗细节增量，例如细化舰载机对舰投弹 / 命中、AA Truck 模型与防空开火，或改善高密度海空战目标层级；总目标仍未完成。

### v4.95 / 舰载机对舰攻击

日期：2026-07-24

核心变更：

- 参考对象继续固定为百度百科 lemma id `4042982` 对应的 Noble Master Games《沙漠风暴 Desert Stormfront》，并重新核对 Noble Master 官方 press kit、官方 trailer 和官方截图目录；本轮借鉴俯视战场、清晰单位轮廓、短促攻击反馈与紧凑触控信息原则，不复制原素材或 UI。
- Carrier 对 surface naval 目标的既有 wing strike 升级为三机错列攻击：三条二次曲线提供可读进场 / 俯冲航线，三架 Fighter 按轻微时间差沿路径朝向飞行，并叠加阵营色航线、低透明烟迹和机尾亮焰。
- 编队前缘释放两枚带弹体、阵营描边、尾焰、亮色弹道和烟迹的反舰弹；surface ship 目标端组合紧凑舰体闪光并继续复用原水面命中，Submarine 只使用水下 / 导弹命中反馈。非海军目标保留原单机普通 strike，不扩大本轮玩法范围。
- Carrier strike 来源继续经过 `attackerKnownToPlayer`，视觉 helper 再检查玩家阵营或起终点可见性；未知 Red Carrier 不通过甲板、航线、编队或弹体泄露位置。所有普通新增节点约 1 秒内清理，`persistent` 只由 capture-only 场景使用。
- `fire(attacker:target:)` 的伤害、射程、冷却、AI、目标、迷雾、声呐和潜艇隐身未改；三机与双弹全部是视觉，`target.hp` 每个 attack cycle 仍只在统一位置扣减一次。
- 新增 capture-only `carrier-strike` coast 场景：单选 Blue Carrier 锁定 42% HP Red Battleship，冻结三机 / 三航线、双反舰弹、舰体闪光、水面命中与伤害飘字，并保留 Carrier 护航圈、目标 HP / 距离 / reload、小地图和单排命令条。
- GitHub Actions simulator launch probe 从十四次扩展为十五次，新增 `simulator-carrier-strike.png` 并写入清理列表与 artifact manifest。README、核心 flow、flowchart、测试规范和 v4.95 提示词已同步。
- 工作区中的 `DesertFrontline.xcodeproj/project.pbxproj` `DEVELOPMENT_TEAM` 人工改动保持未暂存，未进入 v4.95 提交。

验证结果：

- 按人工要求未运行本地 Xcode build、本地 simulator 或本地游戏探针；本机只运行 `git diff --check`、`git diff --cached --check`、workflow YAML 解析和 project plist lint 等轻量检查并通过。
- 实现提交：`4d18a8eac9a1bee851bdb724aa84c77ac3163e7e`，commit subject 为 `v4.95: 细化舰载机对舰攻击`。对应 run `30067591767` 的静态检查、两类 build、十五次启动和 artifact 均 success，但 Agent C 目视发现目标浮点截断显示为 41%，且导弹命中环与舰体闪光叠加后遮挡过多目标模型，因此未计为最终验收通过。
- 可读性修复提交：`9ef6beae30d961bd1bf1ef9c6edc7a747a8538db`，commit subject 为 `v4.95: 调整舰载攻击可读性`；只把 capture 目标冻结值调整为稳定显示 42%，并让 surface ship 使用偏离中心的紧凑舰体闪光，Submarine 保留导弹命中环。
- 最终 GitHub Actions run：`30067968465`，attempt `1`，conclusion `success`，job 总耗时 9 分 33 秒。
- 最终 artifact：`desert-frontline-ci-v4.95-main-9ef6beae30d9-run30067968465-attempt1`，缓存于 `/private/tmp/desert-frontline-c-review-30067968465/`，未加密且约 20 MB。
- manifest 记录 `branch=main`、`commitSha=9ef6beae30d961bd1bf1ef9c6edc7a747a8538db`、`runId=30067968465`、`runAttempt=1`、`version=v4.95`，build、static checks、project lint、simulator launch 均为 success。
- JUnit 记录 4 项 CI 检查、0 失败、1 skipped；skipped 仅表示当前没有 XCTest target。generic iOS device build 与 simulator build 日志都包含 `** BUILD SUCCEEDED **`。
- 十五次 simulator launch PID `12682`、`13912`、`14633`、`15119`、`15256`、`16012`、`16390`、`16834`、`17108`、`17596`、`18265`、`18525`、`18904`、`18991`、`19291` 均在截图后存活；十五张原始 PNG 均为 1206x2622，App / launch 日志未命中 SIGABRT、watchdog、未捕获异常、fatal error 或崩溃关键字。
- 最终 `simulator-carrier-strike.png` 清楚显示 Blue Carrier、三条分离弧形航线、三机错列编队、两枚反舰弹体与尾焰 / 烟迹、Red Battleship 舰体闪光和水面反馈，以及 `ATK BB 42%`、`Tgt BB HP 331/780 42% D261`、`Reload 0.8s`、目标生命条、Carrier 护航圈、小地图和单排命令条；舰体轮廓在命中层下仍可辨，原图 SHA-256 为 `db461a8abcc7e9a6ae8e82950c2555c87d9043b830d12b56b9d2f19c3d2a17a7`。
- `simulator-naval-salvo.png`、`simulator-coastal-battery.png`、`simulator-hud-air.png` 和 `simulator-map-terrain.png` 分别为 `9f55d99f3690e19dd1d4c36efe72c5f1611e0708e085a39ab54e817c2a0a562e`、`7998303065437eaffb74e752a4a5bd0f227e9951e0865bc57bf0217aeadd8425`、`f3bebb667c587d782955730ddd6ab39b5e8f9f735d1ae8f19aa4671766df3d96`、`ea3f90a749d5c9af8f0fb0df33d3a25f0ce46314bf62c763960e622994729b52`，既有舰炮、岸防、空战 HUD 和地貌证据无明显回归。
- 源码审阅确认三条 flight path、三架 craft、两条 missile trail 和两枚 missile 都是短生命周期视觉节点；`persistent` 只由 `prepareCICarrierStrikeCaptureScene()` 使用；非海军 Carrier attack 保留旧分支，真实 `target.hp` 写入仍只有一次。

遗留事项：

- 云端冻结截图能证明三机 / 双弹构图、目标态势、命中层级、HUD 兼容和启动稳定性，但不能覆盖连续多 Carrier 齐射、不同方向进场、战争迷雾边缘开火、密集海空战节点压力或真机触控 / 性能，仍需后续人工玩法检查。
- 当前没有独立 XCTest target。下一轮可继续选择一个单一战斗细节增量，例如细化 AA Truck 模型与防空开火、改善高密度海空战目标层级，或补强 Fighter 对舰攻击反馈；总目标仍未完成。

### v4.96 / 机动防空模型与双弹拦截

日期：2026-07-24

核心变更：

- 参考对象继续固定为百度百科 lemma id `4042982` 对应的 Noble Master Games《沙漠风暴 Desert Stormfront》，并核对 Noble Master 官方 press kit、官方 trailer 与官方截图；本轮只借鉴其小尺寸高对比轮式军车、雷达 / 发射设备、可读弹体、烟迹和短促爆点，不复制原素材或 UI。
- AA Truck 在原 entity footprint、碰撞、选择和血条链路内升级为六轮装甲底盘、分层驾驶舱与阵营风挡、设备舱 / 通风口、雷达桅杆与阵营描边雷达盘、双轨四弹发射架、灯具、保险杠和天线；HP、速度、射程、费用、生产和 AI 均未改变。
- `showProjectile(...)` 对 AA Truck 分流到纯视觉 `showMobileAASalvo(...)`：使用两个法线错位发射点、约 0.055 秒错发的双 guided trail、两枚发光弹体、双发射闪光和短促雷达环 / 扫描线。普通节点约 0.46 秒内清理，`persistent` 只由 capture-only 场景使用。
- 双弹 helper 不调用 `fire`、不写 HP、不创建碰撞或 splash；真实 `target.hp` 仍只在统一 `fire(attacker:target:)` 位置扣减一次。未知 Red AA Truck 由 `attackerKnownToPlayer` 门槛阻止来源视觉，不通过雷达、闪光、烟迹或弹体泄露位置。
- 新增 capture-only `mobile-aa` land 场景：单选 Blue AA Truck 锁定约 46% HP Red Fighter，冻结双弹、雷达跟踪、命中环和伤害飘字，并保留空军投影、目标 HP / 距离 / reload、小地图和单排命令条。
- GitHub Actions simulator launch probe 从十五次扩展为十六次，新增 `simulator-mobile-aa.png` 并写入清理列表与 artifact manifest。README、核心 flow、flowchart、测试规范和 v4.96 提示词已同步。
- 工作区中的 `DesertFrontline.xcodeproj/project.pbxproj` `DEVELOPMENT_TEAM` 人工改动保持未暂存，未进入 v4.96 提交。

验证结果：

- 按人工要求未运行本地 Xcode build、本地 simulator 或本地游戏探针；本机只运行 `git diff --check`、`git diff --cached --check`、workflow YAML 解析和 project plist lint 等轻量检查并通过。
- 实现提交：`6021a90c06ceec9c033f15adcaece8a2c0cb0076`，commit subject 为 `v4.96: 细化机动防空与双弹拦截`。
- GitHub Actions run：`30069453684`，attempt `1`，conclusion `success`，job 总耗时 9 分 33 秒；Node 20 action 被 GitHub runner 强制改用 Node 24 的注记不影响项目结果。
- artifact：`desert-frontline-ci-v4.96-main-6021a90c06ce-run30069453684-attempt1`，缓存于 `/private/tmp/desert-frontline-c-review-30069453684/`，未加密且约 21.9 MB。
- manifest 记录 `branch=main`、`commitSha=6021a90c06ceec9c033f15adcaece8a2c0cb0076`、`runId=30069453684`、`runAttempt=1`、`version=v4.96`，build、static checks、project lint、simulator launch 均为 success。
- JUnit 记录 4 项 CI 检查、0 失败、1 skipped；skipped 仅表示当前没有 XCTest target。generic iOS device build 与 simulator build 日志都包含 `** BUILD SUCCEEDED **`。
- 十六次 simulator launch PID 全部在截图后存活；十六张原始 PNG 均为 1206x2622，App / launch 日志未命中 SIGABRT、watchdog、未捕获异常、fatal error 或崩溃关键字。
- `simulator-mobile-aa.png` 清楚显示 Blue AA Truck 六轮装甲车身、阵营风挡、雷达盘、双轨发射架、两条分离青色烟迹 / 弹道、两枚导弹与发射亮光、Red Fighter 投影 / 命中环 / `-24` 飘字，以及 `ATK JET 46%`、`Tgt JET HP 96/210 46% D202`、`Reload 0.7s`、小地图和单排命令条；原图 SHA-256 为 `0d571cfa87e2eb0b432e8ac6878074c85b540c8e06e822ddbbab0a4d9f1e7983`。
- `simulator-hud-air.png`、`simulator-land-combat.png`、`simulator-carrier-strike.png`、`simulator-map-terrain.png` 和 `simulator-screenshot.png` 分别为 `5a57e37745ce9d6a571d421da79ecd3e7796be84d04c8492ab0320afa04e5679`、`ced88a0c2d3ecc98992e0c7c462cc2a803467b3eec2e2cc2061dc3fbe301e260`、`2e6503f82384d53e68674fc5c95e4ad44895fe50f1de11896a3088e3d73e42d5`、`fd6d68df655d6021dbfdf59832e88a428c15adba88c8c7eb46c6b74ee8997486`、`4515ce0cae5808e7026c560e6bb401f281c14617a5ea3dcf1d20e87607cc7134`，既有空战、陆战、航母、地貌和总览证据无明显回归。
- 源码审阅确认 `showMobileAASalvo(...)` 只创建短生命周期 SpriteKit 视觉节点；`showGuidedMissileTrail(...)` 的新增 delay / color 参数保持默认兼容；capture-only 位置、HP、目标和 reload 写入不会进入普通 App。

遗留事项：

- 云端冻结截图能证明 AA Truck 模型层次、双弹 / 雷达反馈、目标态势、HUD 兼容和启动稳定性，但不能覆盖持续机动时发射点朝向、连续多车齐射、敌方 AA 进出迷雾、密集空战节点压力或真机触控 / 性能，仍需后续人工玩法检查。
- 当前没有独立 XCTest target。下一轮可继续选择一个单一 UI / 战斗细节增量，例如细化 Fighter 对舰攻击、增强直升机火箭齐射，或改善高密度海空战目标层级；总目标仍未完成。

### v4.97 / 战斗机双弹对地对海打击

日期：2026-07-24

核心变更：

- 参考对象继续固定为百度百科 lemma id `4042982` 对应的 Noble Master Games《沙漠风暴 Desert Stormfront》，并核对官方 press kit、trailer 与 `screen_dsf_v02_04.png`；本轮借鉴飞机双弹、可见弹体、短烟迹和不遮满海岸目标的俯视反馈原则，不复制原素材或 UI。
- Fighter 对玩家可见非 Submarine 水面舰艇或建筑合法开火时，由纯视觉 `showFighterSurfaceStrike(...)` 从两个翼下法线错位发射点派发两枚约 0.055 秒错发的导弹；两条轻微分离二次曲线包含短白烟迹、阵营色亮芯、可见弹体 / 尾焰和双发射闪光。
- 水面目标使用紧凑舰体火花与小型近舷水面冲击，建筑目标使用小型闪光、尘环和碎屑；空战继续使用既有 guided missile，Submarine 继续走既有 ASW 链路。
- 新 helper 不调用 `fire`、不写 HP、不创建碰撞或 splash；真实 `target.hp` 每个 attack cycle 仍只在统一位置扣减一次。未知 Red Fighter 不派发新来源视觉，普通新增节点约 0.7 秒内清理，`persistent` 只供 capture-only 场景使用。
- 新增 capture-only `fighter-strike` coast 场景：单选 Blue Fighter 锁定约 48% HP Red Coastal Battery，冻结双曲线、双弹体 / 尾焰、双发射闪光、结构命中和伤害飘字，并保留 Fighter 投影、目标 HP / 距离 / reload、小地图和单排命令条。
- GitHub Actions simulator launch probe 从十六次扩展为十七次，新增 `simulator-fighter-strike.png` 并写入清理列表与 artifact manifest。README、核心 flow、flowchart、测试规范和 v4.97 提示词已同步。
- 工作区中的 `DesertFrontline.xcodeproj/project.pbxproj` `DEVELOPMENT_TEAM` 人工改动保持未暂存，未进入 v4.97 提交。

验证结果：

- 按人工要求未运行本地 Xcode build、本地 simulator 或本地游戏探针；本机只运行 `git diff --check`、`git diff --cached --check`、workflow YAML 解析和 project plist lint 等轻量检查并通过。
- 实现提交：`5582bf79256eaeb5b36edb4baa229f0e0da7dae5`，commit subject 为 `v4.97: 细化战斗机双弹对地对海打击`。
- GitHub Actions run：`30071454089`，attempt `1`，conclusion `success`，job 总耗时 17 分 10 秒；Node 20 action 被 GitHub runner 强制改用 Node 24 的注记不影响项目结果。
- artifact：`desert-frontline-ci-v4.97-main-5582bf79256e-run30071454089-attempt1`，缓存于 `/private/tmp/desert-frontline-c-review-30071454089/`，未加密且约 23.0 MB。
- manifest 记录 `branch=main`、`commitSha=5582bf79256eaeb5b36edb4baa229f0e0da7dae5`、`runId=30071454089`、`runAttempt=1`、`version=v4.97`，build、static checks、project lint、simulator launch 均为 success。
- JUnit 记录 4 项 CI 检查、0 failures、1 skipped；skipped 仅表示当前没有 XCTest target。generic iOS device build 与 simulator build 日志都包含 `** BUILD SUCCEEDED **`。
- 十七次 simulator launch PID 全部在截图后存活；十七张原始 PNG 均为 1206x2622，App / launch 日志未命中 SIGABRT、watchdog、未捕获异常、fatal error 或崩溃关键字。
- `simulator-fighter-strike.png` 清楚显示 Blue Fighter 模型 / 投影、两个翼下发射点、两条分离青色曲线烟迹、两枚不同进度的弹体 / 尾焰、双发射闪光、Red Coastal Battery 紧凑结构命中和 `-42` 飘字，以及 `ATK CB 48%`、`Tgt CB HP 374/780 48% D241`、`Reload 0.6s`、小地图与单排命令条；原图 SHA-256 为 `6c3b446974890eb5beafa1dae2a8c890e4895061e56c407a167d6e7ca833b9f3`。
- `simulator-hud-air.png`、`simulator-mobile-aa.png`、`simulator-carrier-strike.png`、`simulator-map-terrain.png` 和 `simulator-screenshot.png` 分别为 `93e9fa20e24189ac536ce2e45d8871452eff7edd174a9d8cff2d32435364cec9`、`a7b2c20ac7aa2d8e34bb0697ee56db2794dae47f7f7343f248623a6ddbb610c2`、`c91628496ee823817620976882fc72f0cbde0de6b52c20193b2fb3f02d446b14`、`cf6d87ede5956f252b05511ce0792969e801eea5eb85ac022bdb13ebc28dad7c`、`e96cf6a67e409cb882d8301ff3dea20e3ab51c8e1f5f59527466300ac918ddac`，既有空战、防空、航母、地貌和总览证据无明显回归。
- 源码审阅确认普通导弹 / 轨迹 / 发射闪光 / 命中节点均有定时清理，capture-only 位置、HP、目标和 reload 写入不会进入普通 App，伤害、射程、冷却、AI、目标合法性、迷雾、声呐、经济、任务和胜负均未改变。

遗留事项：

- 云端冻结截图能证明 Fighter 双弹构图、目标态势、命中层级、HUD 兼容和启动稳定性，但不能覆盖连续多机齐射、不同来袭方向、移动目标、敌机进出迷雾、密集海空战节点压力或真机触控 / 性能，仍需后续人工玩法检查。
- 当前没有独立 XCTest target。下一轮可继续选择一个单一 UI / 战斗细节增量，例如细化 Helicopter 火箭齐射、优化高密度战斗目标层级，或增强海空单位受击状态；总目标仍未完成。

### v4.98 / 直升机双侧火箭齐射

日期：2026-07-24

核心变更：

- 参考对象继续固定为百度百科 lemma id `4042982` 对应的 Noble Master Games《沙漠风暴 Desert Stormfront》，并核对 Noble Master 官方 press kit、官方 trailer 与 `screen_dsf_v02_13.png`；本轮借鉴 Helicopter 向地面战线发射分离弹药和短白烟点的俯视战斗表达，不复制原素材或 UI。
- Helicopter 对陆地单位、建筑与非 Submarine 水面舰艇合法开火时，使用纯视觉四枚双侧 pod 火箭齐射：四条轻微分离的二次曲线、约 0.045 秒错发、可见弹体 / 尾焰、离散白烟点和双 pod 发射闪光。
- 陆地单位与建筑目标使用三点闪光、尘环和碎屑；水面舰艇使用紧凑舰体火花与近舷水冲击。Submarine 保持既有 tracer 与 ASW 链路，不绕过声呐和潜艇隐身边界。
- 新 helper 只创建视觉节点，不调用 `fire`、不写 HP、不创建碰撞或 splash；真实 `target.hp` 每个 attack cycle 仍只在统一位置扣减一次。普通新增节点约 0.8 秒内清理，`persistent` 只供 capture-only 场景使用。
- 新增 capture-only `helicopter-salvo` land 场景：单选 Blue Helicopter 锁定约 45% HP Red Tank，冻结四枚不同进度火箭、双发射闪光、地面多点命中和伤害飘字，并保留模型投影、武器挂架、目标 HP / 距离 / reload、小地图和单排命令条。
- GitHub Actions simulator launch probe 从十七次扩展为十八次，新增 `simulator-helicopter-salvo.png` 并写入清理列表与 artifact manifest。README、核心 flow、flowchart、测试规范和 v4.98 提示词已同步。
- 工作区中的 `DesertFrontline.xcodeproj/project.pbxproj` `DEVELOPMENT_TEAM` 人工改动保持未暂存，未进入 v4.98 提交。

验证结果：

- 按人工要求未运行本地 Xcode build、本地 simulator 或本地游戏探针；本机只运行 `git diff --check`、`git diff --cached --check`、workflow YAML 解析和 project plist lint 等轻量检查并通过。
- 实现提交：`2c8c45ca8f93aea8e898a74c36d91a4c35a3508a`，commit subject 为 `v4.98: 细化直升机双侧火箭齐射`。对应 run `30073857798` 的静态检查、两类 build、十八次启动和 artifact 均 success，但 Agent C 目视发现 Helicopter 本体和双 pod 被顶部任务面板遮挡，因此未计为最终验收通过。
- 构图修复提交：`ba0048f2b3064fa19c3e53cfd99c579b2f1353b2`，commit subject 为 `v4.98: 调整直升机齐射构图`；只下移 capture-only Helicopter，不改变普通玩法或战斗逻辑。
- 最终 GitHub Actions run：`30074744347`，attempt `1`，conclusion `success`，job 总耗时 17 分 50 秒；Node 20 action 被 GitHub runner 强制改用 Node 24 的注记不影响项目结果。
- 最终 artifact：`desert-frontline-ci-v4.98-main-ba0048f2b306-run30074744347-attempt1`，缓存于 `/private/tmp/desert-frontline-c-review-30074744347/`，未加密且约 24.3 MB。
- manifest 记录 `branch=main`、`commitSha=ba0048f2b3064fa19c3e53cfd99c579b2f1353b2`、`runId=30074744347`、`runAttempt=1`、`version=v4.98`，build、static checks、project lint、simulator launch 均为 success。
- JUnit 记录 4 项 CI 检查、0 failures、1 skipped；skipped 仅表示当前没有 XCTest target。generic iOS device build 与 simulator build 日志都包含 `** BUILD SUCCEEDED **`。
- 十八次 simulator launch PID 全部在截图后存活；十八张原始 PNG 均为 1206x2622，App / launch 日志未命中 SIGABRT、watchdog、未捕获异常、fatal error 或崩溃关键字。
- `simulator-helicopter-salvo.png` 清楚显示 Blue Helicopter 本体、旋翼投影、双侧 weapon pods、四枚不同进度火箭、分离曲线 / 白烟点、双 pod 发射闪光、Red Tank 三点命中与 `-28` 飘字，以及 `ATK TNK 45%`、`Tgt TNK HP 118/260 45% D110`、`Reload 0.6s`、小地图与单排命令条；任务面板不再遮挡主体。原图 SHA-256 为 `33a225f905f0dba4fee558c683c1d1efac682adf48017836423513de74716ff8`。
- `simulator-hud-air.png`、`simulator-fighter-strike.png`、`simulator-mobile-aa.png`、`simulator-carrier-strike.png`、`simulator-map-terrain.png` 和 `simulator-screenshot.png` 分别为 `60dd48ecf131cf536f568b2ffcb46fa68de813e673cfa89937f3dc928ad45b70`、`143cfc082a2cc735166884b54672a35714400d400da0f9d2515412b021c3921f`、`2212322a1351f8d7494fa1f45213c2dabffa3e6ba7662b143d6df12f9c8ec123`、`dadf2b5761abadf69a1edfa36f0970eb446638ec9e4635faae8533efe868e78c`、`1b260678bd500a32a9857475db996fcd11bcf24e605987b4ac9a71f28049e426`、`dbfe58cd1f7bc703108ee17b4dd01a619eb1c7caeea8a2a6e04970595e719f1e`，既有空战、防空、航母、地图和总览证据无明显回归。

遗留事项：

- 云端冻结截图能证明四枚火箭的构图、双 pod 发射、目标态势、命中层级、HUD 兼容和启动稳定性，但不能覆盖连续多机齐射、不同方向接敌、移动目标、敌机进出迷雾、密集战斗节点压力或真机触控 / 性能，仍需后续人工玩法检查。
- 当前没有独立 XCTest target。下一轮可继续选择一个单一 UI / 战斗细节增量，例如增强海空单位受击状态、优化高密度交战目标层级，或细化其他核心单位模型；总目标仍未完成。

### v4.99 / 三域持续受损状态

日期：2026-07-26

核心变更：

- 参考对象继续固定为百度百科 lemma id `4042982` 对应的 Noble Master Games《沙漠风暴 Desert Stormfront》，并核对 Noble Master 官方 press kit、官方 trailer 与 `screen_dsf_v02_10.png`、`screen_dsf_v02_11.png`、`screen_dsf_v02_13.png`；本轮只借鉴短暗烟、小火点和保持单位轮廓清楚的受损反馈原则，不复制原素材或 UI。
- 非结构、非 Submarine 机动实体在创建时预配置实体自有 `damageStateNode`、三段烟、火点与焦痕；HP 不高于 62% 显示 `DMG` 短烟与轻焦痕，不高于 35% 升级为 `CRIT` 浓烟、紧凑火点与更强焦痕。
- Land、Air、Naval 分别使用发动机舱、机尾与舰体偏舷挂点；节点跟随实体移动、镜像、迷雾与销毁。Submarine 继续排除水面烟火，声呐、`revealedUntil` 和隐身链路不变。
- `updateHealthBar(...)` 统一刷新受损状态，真实攻击、支援伤害与维修恢复共享同一阈值；维修越过阈值会自动降级或隐藏。单选 HP 行追加 `DMG` / `CRIT`，多选继续显示 Wounded / Critical 统计。
- 新增 capture-only `damage-state` 场景，同屏冻结 29% HP Tank、32% HP Fighter 与 56% HP Battleship；GitHub Actions 从十八次扩展为十九次独立启动并新增 `simulator-damage-state.png`。
- 首轮截图中 Tank 与 Fighter 被任务面板遮挡；追加修复仅调整 capture-only 三域单位构图，使三种模型、挂点、烟火、投影 / 航迹、生命条与选择圈同时可辨，不改变普通玩法或数值。
- README、核心 flow、flowchart、测试规范和 v4.99 提示词已同步。人工 `project.pbxproj` 签名团队配置与未跟踪的 `md/unity分析/` 报告均保持未暂存，未进入 v4.99 提交。

验证结果：

- 按人工要求未运行本地 Xcode build、本地 simulator 或本地玩法探针；本机只运行 `git diff --check`、`git diff --cached --check`、workflow YAML 解析和 project plist lint 等轻量检查并通过。
- 实现提交：`eb20ca87fbdd700a256e20708836606b2e41c025`，commit subject 为 `v4.99: 增加三域持续受损状态`。对应 run `30077988753` 的静态检查、两类 build、十九次启动和 artifact 均 success，但 Agent C 目视发现 Tank 与 Fighter 被中央任务面板遮挡，因此未计为最终验收通过。
- 构图修复提交：`8620e35a121aba089a07abcda5defd9a0420bf4f`，commit subject 为 `v4.99: 调整受损状态探针构图`；仅修改 `prepareCIDamageStateCaptureScene()` 的三处 capture-only 坐标。
- 最终 GitHub Actions run：`30189565505`，attempt `1`，conclusion `success`，job 总耗时 11 分 15 秒；Node 20 action 被 GitHub runner 强制改用 Node 24 的注记不影响项目结果。
- 最终 artifact：`desert-frontline-ci-v4.99-main-8620e35a121a-run30189565505-attempt1`，artifact ID `8628186924`，缓存于 `/private/tmp/desert-frontline-c-review-30189565505/`，未加密且约 25.4 MB；zip 完整性检查无错误。
- manifest 记录 `branch=main`、`commitSha=8620e35a121aba089a07abcda5defd9a0420bf4f`、`runId=30189565505`、`runAttempt=1`、`version=v4.99`，build、static checks、project lint、simulator launch 均为 success。
- JUnit 记录 4 项 CI 检查、0 failures、1 skipped；skipped 仅表示当前没有 XCTest target。generic iOS device build 与 simulator build 日志都包含 `** BUILD SUCCEEDED **`。
- 十九次 simulator launch 均在截图后存活；十九张原始 PNG 均为 1206x2622，App / launch 日志未命中 SIGABRT、watchdog、未捕获异常、fatal error 或崩溃关键字。
- 最终 `simulator-damage-state.png` 清楚显示 Tank 与 Fighter 的 `CRIT` 火点 / 三段烟、Battleship 的 `DMG` 短烟，以及三域模型、投影 / 航迹、生命条、选择圈、`HP 579/1250 Wnd 3 Crit 2` 多选摘要、小地图和单排命令条；原图 SHA-256 为 `4b07dc7978f463dfce21d620f8070ceb7502cc959f6f9377175fc47787a84d40`。
- `simulator-land-combat.png`、`simulator-hud-air.png`、`simulator-naval-salvo.png`、`simulator-carrier-strike.png`、`simulator-helicopter-salvo.png` 和 `simulator-screenshot.png` 分别为 `a77e5ceb49877fdbfc2136756ae8732af6935e0d18925548711c7ef6a9092105`、`616c6636b4f869c6160f76d592d1a522a27610561f8c601b545dee201c115378`、`b5079f468363109b540071cf333273f677de319510243465fcc05fc5f7ba7a98`、`5273ed3e09484d5d7e5b167d3c957afdd9b5a936fb50e41554e952be66d42022`、`a0c19607a3075e382bfef9b2a929c84c20f97a51f3f37ae5c8b0b6b12fb35636`、`809abed5068620c5fca3580956de5a3939d2591b69d3b960c1f34cf9711b5f1e`，既有陆战、空战 HUD、海战、航母、直升机与总览证据无明显回归。

遗留事项：

- 云端冻结截图能证明三域阈值、挂点、迷雾父子关系、HUD 兼容和启动稳定性，但不能覆盖维修连续越过阈值、快速镜像 / 转向、密集编队烟火叠加、长时间节点压力或真机触控 / 性能，仍需后续人工玩法检查。
- 当前没有独立 XCTest target。下一轮继续选择一个范围有限的 UI 或战斗细节增量，并维持最新 `origin/main` artifact 验收闭环；总目标仍未完成。

### v5.0 / 一键停止与命令撤销反馈

日期：2026-07-26

核心变更：

- 参考对象继续固定为百度百科 lemma id `4042982` 对应的 Noble Master Games《沙漠风暴 Desert Stormfront》，并重新核对 Noble Master 官方 press kit、trailer 与 iOS 官方截图；本轮借鉴其面向 touch-screen players 的集中、高对比上下文命令原则，不复制原素材或 UI。
- TACT 单排命令条在 HOLD 与 AMOV 之间新增红色 `STOP`；subtitle 复用统一 active intent 口径显示选中单位的 `n cmd` 或 `idle`，有可撤销命令时提高边框 / glow，空闲时降低明度。五个页签和原有 G1 / G2 / RLY / HQ 均保留，HUD 现在覆盖 25 个唯一动作，TACT 最多 8 个动作。
- `issueStopOrder(...)` 只处理当前选中的存活玩家机动单位，统一清理 `destination`、`path`、`attackTarget`、`attackMoveDestination`、`holdPosition` 与有效 Carrier guard anchor；选择 ID、HP、攻击计时器、经济、AI、迷雾、任务和胜负不变。
- STOP 选中 Carrier 时会在清理 HOLD 前快照依附 wing，再只解除其 guard anchor；未选中的 wing 保留 ordinary HOLD，不被强行改成移动或攻击。空选择或全 idle 只显示提示，不写玩法状态。
- 成功 STOP 会立即刷新选择、HUD、战斗摘要和命令意图线，并在编队中心显示短时红色 `STOP n` 环 / 暂停符号；顶部消息显示停止数量并复用 `CV guard released n Hn/Jn` 组成反馈。
- 新增 capture-only `stop-command` 场景：先冻结 Blue Tank direct attack、Fighter move、Battleship AMOV、Carrier HOLD 与未选中 Helicopter guard anchor，再调用真实 STOP helper；GitHub Actions 从十九次扩展为二十次独立启动并新增 `simulator-stop-command.png`。
- README、核心 flow、flowchart、测试规范和 v5.0 提示词已同步。人工 `project.pbxproj` 签名团队配置与未跟踪的 `md/unity分析/` 报告均保持未暂存，未进入 v5.0 提交。

验证结果：

- 按人工要求未运行本地 Xcode build、本地 simulator 或本地玩法探针；本机只运行 `git diff --check`、`git diff --cached --check`、workflow YAML 解析和 project plist lint 等轻量检查并通过。
- 实现提交：`e95658f0e6e49e79c5bd3f6d498cd8f131080aba`，commit subject 为 `v5.0: 加入一键停止命令`。
- GitHub Actions run：`30191455541`，attempt `1`，conclusion `success`，job 总耗时 14 分 1 秒；Node 20 action 被 GitHub runner 强制改用 Node 24 的注记不影响项目结果。
- artifact：`desert-frontline-ci-v5.0-main-e95658f0e6e4-run30191455541-attempt1`，artifact ID `8628814299`，缓存于 `/private/tmp/desert-frontline-c-review-30191455541/`，未加密且约 26 MB。
- manifest 记录 `branch=main`、`commitSha=e95658f0e6e49e79c5bd3f6d498cd8f131080aba`、`runId=30191455541`、`runAttempt=1`、`version=v5.0`，build、static checks、project lint、simulator launch 均为 success。
- JUnit 记录 4 项 CI 检查、0 failures、1 skipped；skipped 仅表示当前没有 XCTest target。generic iOS device build 与 simulator build 日志都包含 `** BUILD SUCCEEDED **`。
- 二十次 simulator launch PID `12343`、`13624`、`14558`、`15184`、`15212`、`15725`、`15856`、`16280`、`16907`、`16933`、`17227`、`17573`、`17596`、`18001`、`18229`、`18322`、`19021`、`19211`、`19701`、`19942` 均在截图后存活；二十张原始 PNG 均为 1206x2622，App / launch 日志未命中 SIGABRT、watchdog、未捕获异常、fatal error 或崩溃关键字。
- `simulator-stop-command.png` 清楚显示 TACT 页完整单排的 ARMY / G1 / G2 / HOLD / STOP / AMOV / RLY / HQ、`STOP idle`、四个跨陆空海选中单位、世界 `STOP 4`、四选战斗摘要、小地图与模型；没有残留 move / attack / AMOV / HOLD 命令意图线，主要 HUD 与确认标记无互相遮挡。原图 SHA-256 为 `e2f63aecb5d7e48a163ed9782c8c380846687efadae72dc73fc16a5a0b1d6047`。
- `simulator-screenshot.png`、`simulator-damage-state.png` 和 `simulator-combat-ui.png` 分别为 `5e9d2c789ec17c3905d3ec36823e4436842d3a92f66049b3c42b878e64d0ee34`、`c044f5f8bc6fc1ba07895a79aa53574585e35c304b7bd3c91e4727ee0f899da6`、`5409c0410ac1779e5ae660b3f7386924f66c09223c8b912c335a093a1a07e54d`，既有空战总览、三域受损状态与战斗态势证据无明显回归。

遗留事项：

- 云端冻结截图能证明 STOP 真实 helper 已执行后的跨域选择保持、命令意图清理、按钮状态、Carrier guard release 与布局兼容，但不能覆盖用户连续快速点按、停止后即时重新下令、不同选择规模、真实移动中减速表现或真机触控 / 性能，仍需后续人工玩法检查。
- 当前没有独立 XCTest target。下一轮继续选择一个范围有限的 UI 或战斗细节增量，并维持最新 `origin/main` artifact 验收闭环；总目标仍未完成。

### v5.1 / 视野内目标循环与集火

日期：2026-07-26

核心变更：

- 继续参考 Noble Master Games《沙漠风暴 Desert Stormfront》面向 touch-screen players 的集中、高对比上下文命令原则；TACT 在 STOP 与 AMOV 之间新增红色 `TGT`，五页单排现共 26 个动作，TACT 最多 9 个动作。
- `TGT` 只收集当前相机视野内、存活、玩家已知且至少能被一个选中 operational 作战单位 `canAttack(...)` 的敌军，按到选中编队中心的距离及 entity id 稳定排序；迷雾敌军和未侦测 Submarine 不进入 subtitle、排序、marker 或攻击。
- selection-scoped cursor 支持连续循环，选择变化或直接攻击、MOVE、HOLD、STOP、AMOV、SKRM 后失效。TGT 与地图直接攻击共享攻击执行 helper，只改写能攻击新目标的单位并清理其互斥命令；混编中不兼容的单位保留旧命令。
- TGT subtitle 显示 `select`、`none` 或 `CODE i/n`，可用时提高红色边框 / glow；成功切换显示 `Target i/n` 消息、`ATK i/n CODE` marker、既有 FOCUS / 目标 HP 和命令意图线。
- 新增 capture-only `target-cycle` 场景与 `simulator-target-cycle.png`，GitHub Actions 从二十次扩展为二十一次独立启动。README、核心 flow、flowchart、测试规范和 v5.1 提示词已同步；人工 `project.pbxproj` Team ID 与未跟踪 Unity 报告保持未暂存。

验证结果：

- 按人工要求未运行本地 Xcode build、本地 simulator 或本地玩法探针；本机只运行 `git diff --check`、`git diff --cached --check`、workflow YAML 解析和 project plist lint 并通过。
- 实现提交：`3b3f65b25679947d2591bc7cd599a7fa99626df4`，commit subject 为 `v5.1: 加入视野目标循环集火`。对应 run `30192907061` 的静态检查、两类 build、二十一次启动和 artifact 均 success，但 Agent C 目视发现 capture HP 浮点截断为 56%，未满足冻结截图预期，未计为最终验收通过。
- 探针修复提交：`528c2f88757466fc575bc7950d8e825d926a9100`，commit subject 为 `v5.1: 校准目标循环探针血量`；只调整 capture-only Artillery HP 常量，不改变普通战斗数值。
- 最终 GitHub Actions run：`30193490212`，attempt `1`，conclusion `success`，job 总耗时 8 分 1 秒；Node 20 action 被 runner 强制使用 Node 24 的注记不影响项目结果。
- 最终 artifact：`desert-frontline-ci-v5.1-main-528c2f887574-run30193490212-attempt1`，artifact ID `8629430584`，缓存于 `/private/tmp/desert-frontline-c-review-30193490212/`，未加密且约 27 MB。
- manifest 记录 `branch=main`、`commitSha=528c2f88757466fc575bc7950d8e825d926a9100`、`runId=30193490212`、`runAttempt=1`、`version=v5.1`，build、static checks、project lint、simulator launch 均为 success。JUnit 记录 4 项 CI 检查、0 failures、1 skipped；skipped 仅表示当前没有 XCTest target。
- generic iOS device 与 simulator build 日志均包含 `** BUILD SUCCEEDED **`；二十一次 simulator launch 均在截图后存活，二十一张 PNG 均存在且非空，App / launch 日志的 fatal error、SIGABRT、watchdog、crash、未捕获异常命中为 0。
- 最终 `simulator-target-cycle.png` 为 1206x2622，清楚显示 `TGT ART 2/3`、`ATK 2/3 ART`、`FOCUS 4 ART 57%`、四条红色攻击意图线、目标生命条、四选战斗摘要、小地图与完整九动作 TACT 单排，无按钮文字溢出或 HUD 互相遮挡；原图 SHA-256 为 `d10a7318852de9012d49a4e4c76ac4a8ad38426583b051d47d8f7752fd149521`。

遗留事项：

- 云端冻结截图能证明一次真实 TGT 切换、候选位置反馈、共享攻击 helper、混编 UI 与九动作布局，但不能覆盖连续快速循环、目标动态进出视野 / 迷雾、潜艇侦测边缘、不同混编武器组合或真机触控 / 性能，仍需后续人工玩法检查。
- 当前没有独立 XCTest target。下一轮继续选择一个范围有限的 UI 或战斗细节增量，并维持最新 `origin/main` artifact 验收闭环；总目标仍未完成。

### v5.2 / 友军触屏命中与重叠选择循环

日期：2026-07-26

核心变更：

- 玩家单击友军新增 26pt 屏幕尺度最小命中半径，缩远镜头下的小型单位不再只依赖模型 footprint；精确敌军点击仍优先进入直接攻击，双击己方机动单位仍选择当前视野内同型单位。
- 同一拥挤友军邻域使用最近点击点、候选 ID 顺序和当前单选 ID 维护瞬时 cursor；连续单击按 0.5 世界距离桶与 entity ID 的严格总序循环，并显示 `SEL i/n CODE` 世界反馈。
- 框选、ARMY、控制组召回和 SKRM 会清理 cursor；其余选择变化由 selection-scoped 条件自然失效。该状态不持久化、不供 AI 使用，不改变移动、攻击、迷雾、潜艇侦测、经济或胜负逻辑。
- 新增 capture-only `selection-cycle`：紧邻编排 Blue Humvee / Tank / Artillery，并真实调用友军选择 helper 两次；GitHub Actions 从二十一次扩展为二十二次独立启动并新增 `simulator-selection-cycle.png`。
- README、核心 flow、flowchart、测试规范和 v5.2 提示词已同步。人工 `project.pbxproj` Team ID 与未跟踪 Unity 报告保持未暂存。

验证结果：

- 按人工要求未运行本地 Xcode build、本地 simulator 或本地玩法探针；本机只运行 `git diff --check`、`git diff --cached --check`、workflow YAML 解析和 project plist lint 等轻量检查并通过。
- 实现提交：`7c5e0d030685fcc87007c1823ab6eb628e5e9e59`，commit subject 为 `v5.2: 加入友军重叠选择循环`。对应 run `30194715617` 的静态检查、两类 build、二十二次启动和截图均 success，但 Agent C 代码审查发现原近似距离 comparator 不满足严格弱序，因此未计为最终验收通过。
- 稳定排序修复提交：`bfee039b197204813ae03dd8301a70edcf2d54a0`，commit subject 为 `fix(selection): stabilize candidate ordering`；两处候选排序改为 0.5 世界距离桶与 entity ID 的严格总序，不改变触屏半径、点击优先级或选择循环状态流。
- 修复验证 GitHub Actions run：`30195541683`，attempt `1`，conclusion `success`，job 总耗时约 12 分 7 秒。
- 修复 artifact：`desert-frontline-ci-unversioned-main-bfee039b1972-run30195541683-attempt1`，artifact ID `8630096009`，缓存于 `/private/tmp/desert-frontline-c-review-30195541683/`，未加密且约 27.8 MB。`unversioned` 仅源于修复提交采用 Conventional Commit subject；SHA、run 与内容均对应 v5.2，正式记录提交会重新生成 `version=v5.2` 的最新 artifact。
- manifest 记录 `branch=main`、`commitSha=bfee039b197204813ae03dd8301a70edcf2d54a0`、`runId=30195541683`、`runAttempt=1`，build、static checks、project lint、simulator launch 均为 success。JUnit 记录 4 项 CI 检查、0 failures、1 skipped；skipped 仅表示当前没有 XCTest target。
- generic iOS device 与 simulator build 日志均包含 `** BUILD SUCCEEDED **`；二十二次 simulator launch 均在截图后存活，二十二张 PNG 均为 1206x2622，App / launch 日志未命中 crash、fatal error、SIGABRT、watchdog 或未捕获异常。
- 最终 `simulator-selection-cycle.png` 清楚显示 `SEL 2/3 TNK`、唯一 Tank 青色选择圈、`Tank TNK` 单选面板、相邻 HMV / TNK / ART 三个模型、完整九动作 TACT 单排和小地图，无按钮文字溢出或 HUD 互相遮挡；原图 SHA-256 为 `242a5447d916ed312e942a8262e6f3ec918d3382eee72db84ee4c9dc90338ef5`。

遗留事项：

- 云端冻结截图能证明一次确定性重叠选择循环、屏幕尺度命中逻辑、单选反馈和 HUD 兼容，但不能覆盖连续快速点击、动态编队进出候选邻域、不同缩放级别、友敌贴身混战或真机触控手感，仍需后续人工玩法检查。
- 当前没有独立 XCTest target。下一轮优先考虑敌军触屏命中辅助，继续改善战斗点击手感，并维持最新 `origin/main` artifact 验收闭环；总目标仍未完成。

### v5.3 / 敌军触屏命中辅助

日期：2026-07-26

核心变更：

- 玩家单击未精确命中任何实体时，先在选中作战单位可攻击的敌军中执行 26pt 屏幕尺度辅助命中，再回落到友军选择辅助与地面移动；精确敌军点击仍优先进入既有直接攻击，缩远镜头下点击小型敌机 / 敌车不再误触发移动。
- 辅助候选只收集存活、玩家已知（迷雾与未侦测 Submarine 通过 `isKnownToFaction` 排除）且至少能被一个选中单位 `canAttack(...)` 的敌军，命中半径取 `max(footprint * 0.95, 26pt * cameraScale)`，按 0.5 世界距离桶与 entity ID 的严格总序取最近者。
- 辅助攻击复用 `issueDirectAttackOrder` 共享 helper，仅新增 `TAP CODE` marker 文案覆盖；只改写能攻击该目标的单位并清理互斥命令，混编中不兼容单位保留旧命令。不改变 AI、迷雾、潜艇侦测、经济或胜负逻辑。
- 新增 capture-only `enemy-touch-assist`：两台 Blue AA Truck 与一架 64% HP Red Fighter，precondition 证明点击点严格位于 Fighter 精确 footprint 外、26pt 辅助半径内且 `entity(at:)` 为 nil，再真实调用辅助 helper；GitHub Actions 从二十二次扩展为二十三次独立启动并新增 `simulator-enemy-touch-assist.png`。
- README、核心 flow、flowchart、测试规范和 v5.3 提示词已同步。人工 `project.pbxproj` Team ID 与未跟踪 Unity 报告保持未暂存。

验证结果：

- 按人工要求未运行本地 Xcode build、本地 simulator 或本地玩法探针；本机只运行 `git diff --check`、`git diff --cached --check` 等轻量检查并通过。
- 实现提交：`d94050259a1258f8c2fd360718ad02301076bd8a`，commit subject 为 `v5.3: 加入敌军触屏命中辅助`。
- GitHub Actions run：`30197612826`，attempt `1`，conclusion `success`，job 总耗时约 17 分 33 秒。
- artifact：`desert-frontline-ci-v5.3-main-d94050259a12-run30197612826-attempt1`，artifact ID `8630763291`，缓存于 `/private/tmp/desert-frontline-c-review-30197612826/`，未加密且约 30 MB。
- manifest 记录 `branch=main`、`commitSha=d94050259a1258f8c2fd360718ad02301076bd8a`、`runId=30197612826`、`runAttempt=1`、`version=v5.3`，build、static checks、project lint、simulator launch 均为 success。JUnit 记录 4 项 CI 检查、0 failures、1 skipped；skipped 仅表示当前没有 XCTest target。
- generic iOS device 与 simulator build 日志均包含 `** BUILD SUCCEEDED **`；二十三次 simulator launch 均在截图后 "still running"，二十三张 PNG 均为 1206x2622，App / launch 日志的 crash、fatal error、SIGABRT、watchdog、未捕获异常命中为 0。验收账号确认为 `Altman-sam114`。
- 目视 `simulator-enemy-touch-assist.png`：两台可辨 Blue AA Truck、一架 Red Fighter 与地面投影、两条红色攻击意图线、持久 `ATK TAP JET`、`FOCUS 2 JET 64%` 世界标注与八段目标血条、`2 units selected | FOCUS 2 JET 64%` 摘要、`2 UNITS | ENG 2` 详情面板（`PRIMARY JET x2 HP 134/210 64%`）、完整九动作 TACT 单排（含 `TGT JET 1/1`）与小地图；原图 SHA-256 为 `bef9ac874669bf843bc09dc9c8397afca71b3fa62794861765a751b081f138d9`。
- 代码审查确认：辅助候选过滤尊重迷雾与 `canAttack` 边界、排序满足严格弱序、辅助优先级位于精确命中之后 / 友军辅助之前、攻击执行复用共享 helper。

遗留事项：

- Agent C 目视发现世界空间 FOCUS 标注层级（effectsLayer 190 + marker 20 ≈ 210）低于空军实体（entityLayer 100 + air offset 170 + 位置项 ≈ 334），`FOCUS 2 JET 64%` 文字中段被 Fighter 机身部分遮挡；HUD 摘要行完整可读，不影响本轮验收，但列为下一轮世界标注层级修复的首选增量。
- 云端冻结截图能证明一次真实敌军辅助命中、共享攻击 helper、双单位锁定与 HUD 兼容，但不能覆盖敌友贴身混战的辅助优先级实感、连续快速点击、不同缩放级别或真机触控手感，仍需后续人工玩法检查。
- 当前没有独立 XCTest target。下一轮优先修复世界标注 z 序遮挡并继续朝海战 / 空战 / 地图细节推进；总目标仍未完成。

### v5.4 / 世界标注层级与空中目标可读性

日期：2026-07-26

核心变更：

- `focusFireMarkerNode` zPosition 从 20 提升到 240（初始化与 `refreshFocusFireMarker` 两处一致），全局有效层级约 430，高于空军实体最高约 398、低于 command marker 454+；FOCUS 集火环、十字线、标注文字与八段目标血条不再被任何陆 / 海 / 空实体遮挡。
- 空中目标（`kind.domain == .air`）的 FOCUS 标注文字在既有 `footprint * 0.72 + 12` 基础上额外抬高 14pt，避开机身轮廓；陆 / 海目标保持原有偏移。
- 不改变 FOCUS 候选统计、标注文案、血条配色、攻击 / 选择 / 迷雾行为或任何层级常量；无新增探针，继续复用二十三次 simulator launch。
- `md/flow/flow.md` 世界标注层级描述与 `md/test/test.md` enemy-touch-assist 验收口径已同步；v5.4 提示词入库。人工 `project.pbxproj` Team ID 与未跟踪 Unity 报告保持未暂存。

验证结果：

- 按人工要求未运行本地 Xcode build、本地 simulator 或本地玩法探针；本机只运行 `git diff --check`、`git diff --cached --check` 并通过。
- 实现提交：`bbc625fa436cac50f83884ded161e0c9eb09318e`，commit subject 为 `v5.4: 修复世界标注层级遮挡`。
- GitHub Actions run：`30204805345`，attempt `1`，conclusion `success`，job 总耗时约 11 分 36 秒。
- artifact：`desert-frontline-ci-v5.4-main-bbc625fa436c-run30204805345-attempt1`，artifact ID `8632840499`，缓存于 `/private/tmp/desert-frontline-c-review-30204805345/`，未加密且约 30 MB。
- manifest 记录 `branch=main`、`commitSha=bbc625fa436cac50f83884ded161e0c9eb09318e`、`runId=30204805345`、`runAttempt=1`、`version=v5.4`，build、static checks、project lint、simulator launch 均为 success。JUnit 4 项检查、0 failures、1 skipped（无 XCTest target）。
- generic iOS device 与 simulator build 日志均包含 `** BUILD SUCCEEDED **`；二十三次 simulator launch 均 "still running"，二十三张 PNG 均为 1206x2622，App / launch 日志 crash / fatal error / SIGABRT / watchdog / 未捕获异常命中为 0。验收账号 `Altman-sam114`。
- 目视 `simulator-enemy-touch-assist.png`：`FOCUS 2 JET 64%` 完整可读、浮于 Red Fighter 机身之上，`ATK TAP JET`、八段目标血条、两条攻击意图线、两台 AA Truck、完整九动作 TACT 与小地图均无回归；原图 SHA-256 为 `266c48fc3418bc84ad89c9034027b6268dd66be7a5db072105cbe90f75f90050`。
- 目视 `simulator-target-cycle.png`：`FOCUS 4 ART 57%`、`ATK 2/3 ART`、四条攻击意图线、目标生命条与地面目标标注无回归、无新遮挡；原图 SHA-256 为 `0e37c2a425673784bf424b4dd961b1d38c04445500e101d0e486a4e31f051306`。
- 代码审查确认：两处 zPosition 一致为 240，空中文字偏移只影响 `domain == .air`，无其他行为改动。

遗留事项：

- target-cycle 图中 `FOCUS 4 ART 57%` 与持久 `ATK 2/3 ART` marker 文字纵向间距较近（约一行），极端构图下可能贴边；如后续截图出现叠字再做标注避让，不作为本轮阻塞。
- 已取得真实《Desert Stormfront》五张 1280x800 官方截图（itch.io）作为风格对照：竖直血条塔 + 国旗标识、白色选择圈、红色虚线目标环 + 橙色 V 箭头、青绿水面 + 亮青海岸泡沫、灰白岩石群与中东民居、金色机械风 HUD 与等距斜放小地图。下一轮从中选取一个范围有限的视觉增量（候选：海岸浅水泡沫层次、岩石群 / 民居地物、单位国旗 / 阵营旗标）继续推进海战 / 地图细节；总目标仍未完成。

### v5.5 / 单位阵营旗杆旗标

日期：2026-07-26

核心变更：

- 参考真实《Desert Stormfront》"单位旁竖直旗杆 + 国旗"的识别语言，把 `GameEntity.teamFlag` 从 15x10 纯色矩形升级为旗杆 + 向右飘燕尾旗布造型：旗布为 13x9 燕尾路径并填充 `faction.color`，白描边细化为 0.9；新增浅灰白竖直旗杆（1.6x15 圆角矩形，带黑色细描边）与杆顶小圆头子节点。
- 旗杆 / 杆顶为固定色子节点，`setFaction(...)` 换阵营仍只重设旗布 `fillColor`；挂点、zPosition 22 与迷雾父节点隐藏链路不变，所有单位与建筑通用。
- 不改变血条、label、选择圈、veterancy、capture 布局，不改任何玩法数值、AI、经济、迷雾、胜负；无新增探针，继续复用二十三次 simulator launch。
- `md/flow/flow.md` 新增 teamFlag 视觉描述，`md/test/test.md` land-combat 验收口径加入旗标检查；v5.5 提示词入库。人工 `project.pbxproj` Team ID 与未跟踪 Unity 报告保持未暂存。

验证结果：

- 按人工要求未运行本地 Xcode build、本地 simulator 或本地玩法探针；本机只运行 `git diff --check`、`git diff --cached --check` 并通过。
- 实现提交：`7d58c4381638e1bca3405a83ebe339104b39f781`，commit subject 为 `v5.5: 单位阵营旗杆旗标`。
- GitHub Actions run：`30205617436`。attempt `1` conclusion success，但 Agent C 亮度扫描发现 `simulator-hud-naval.png` 为全白帧（launch log 显示该次进程存活、截图成功，属 simulator 渲染未就绪的瞬时问题，非代码回归），未计为验收通过；随即 `gh run rerun` 触发 attempt `2`，conclusion `success`，job 总耗时约 9 分 30 秒。
- 最终 artifact：`desert-frontline-ci-v5.5-main-7d58c4381638-run30205617436-attempt2`，artifact ID `8633670728`，缓存于 `/private/tmp/desert-frontline-c-review-30205617436-a2/`，未加密约 29 MB。
- manifest 记录 `branch=main`、`commitSha=7d58c4381638e1bca3405a83ebe339104b39f781`、`runId=30205617436`、`runAttempt=2`、`version=v5.5`，build、static checks、project lint、simulator launch 均 success。JUnit 4 项检查、0 failures、1 skipped（无 XCTest target）。
- generic iOS device 与 simulator build 日志均包含 `** BUILD SUCCEEDED **`；attempt 2 二十三次 launch 均 "still running"，二十三张 PNG 均为 1206x2622，逐张亮度扫描无白屏 / 黑屏，App / launch 日志 crash / fatal error / SIGABRT / watchdog / 未捕获异常命中为 0。验收账号 `Altman-sam114`。
- 目视 `simulator-land-combat.png`（SHA-256 `d42f4935f3d5f2f737a3efb67d3fe552b4cf73352f76fdee60e74dc546aeaa9c`）：Blue HMV / TNK / MECH 与 Red TNK / HMV 均可辨旗杆 + 燕尾旗布，蓝 / 红旗布颜色正确，旗标不遮挡血条 / label / 选择圈；`simulator-hud-naval.png`（SHA-256 `290fa2ae568fa3122b40e415426bcaa99aa0517285f15247f3a0010ab7c973e3`）SEA 页 SHIP / SUB / CV 按钮、战场混战、TACTICAL MAP 与四选面板完整；其余截图无布局回归。
- 代码审查确认：仅 `teamFlag` 视觉构造与描边变化，`setFaction` 换色链路完好，无玩法行为改动。

遗留事项：

- attempt 1 出现一次 simulator 全白截图，说明云端截图存在瞬时渲染竞态；后续验收保留逐张亮度扫描步骤，必要时在 workflow 截图前增加短暂等待或重试，但本轮不改 workflow。
- 真实参考图中旗布带国旗图案与随风飘动感，当前为纯色燕尾旗；可作为后续可选增量（如按阵营加简单图案），不阻塞。
- 当前没有独立 XCTest target。下一轮候选增量：海岸浅水泡沫层次、岩石群 / 民居地物细化、或参考图中"红色虚线目标环 + 橙色 V 箭头"的攻击目标标识语言；总目标仍未完成。

### v5.6 / 航母甲板与舰岛细化

日期：2026-07-26

核心变更：

- 参考真实《Desert Stormfront》航母造型，重写 `addNavalUnitBody` 的 `.carrier` 分支：深色甲板边缘 + 蓝灰主甲板 + 斜角跑道区（0.18 zRotation），跑道含四段中线虚线与两端门槛线，甲板后段两个白描边停机位圈。
- 新增右舷舰岛：底座 / 塔楼 / 天线杆分层，塔楼带两个阵营色舷窗（Blue 青色 / Red 橙红，与 Battleship 舷窗语言一致）。
- 所有新增节点为 `base` 静态子节点（zPosition 1-8），不改 footprint、碰撞、选择圈、血条、旗标、镜像与迷雾行为；不改任何玩法数值。
- `md/flow/flow.md` 海军实体树描述与 `md/test/test.md` carrier-strike 验收口径已同步；v5.6 提示词入库。人工 `project.pbxproj` Team ID 与未跟踪 Unity 报告保持未暂存。

验证结果：

- 按人工要求未运行本地 Xcode build、本地 simulator 或本地玩法探针；本机只运行 `git diff --check`、`git diff --cached --check` 并通过。
- 实现提交：`c7441fe4cceee5488ac11dce15a9ad7d7aa7a0d9`，commit subject 为 `v5.6: 航母甲板舰岛细化`。
- GitHub Actions run：`30208452857`，attempt `1`，conclusion `success`，job 总耗时约 10 分 43 秒。
- artifact：`desert-frontline-ci-v5.6-main-c7441fe4ccee-run30208452857-attempt1`，缓存于 `/private/tmp/desert-frontline-c-review-30208452857/`。
- manifest 记录 `branch=main`、`commitSha=c7441fe4cceee5488ac11dce15a9ad7d7aa7a0d9`、`runId=30208452857`、`runAttempt=1`、`version=v5.6`，build、static checks、project lint、simulator launch 均 success。JUnit 4 项检查、0 failures、1 skipped（无 XCTest target）。
- generic iOS device 与 simulator build 日志均含 `** BUILD SUCCEEDED **`；二十三次 launch 均 "still running"，二十三张 PNG 均 1206x2622，逐张亮度扫描无白 / 黑屏，App / launch 日志异常命中为 0。验收账号 `Altman-sam114`。
- 目视 `simulator-carrier-strike.png`（SHA-256 `1bbf893432b07c6d8b43473ee1778c35ed0b6aea2ba4562f89252bd8d2ebd111`）：Blue Carrier 甲板边缘、斜角跑道与中线虚线 / 门槛线、两个停机位圈、右舷舰岛与青色舷窗均可辨；绿色选择圈、蓝旗标、护航圈、三机进场线、反舰弹与 Red Battleship 命中反馈、`Carrier CV` 详情面板与九动作 TACT 均无回归。
- 代码审查确认：仅 `.carrier` 视觉分支变化，无玩法行为改动。

遗留事项：

- 舰载机弹射 / 回收动画仍为纯视觉三机曲线，未与新停机位圈联动；可作后续增量。
- 当前没有独立 XCTest target。下一轮候选增量：海岸浅水泡沫层次（对照参考图亮青海岸线）、Battleship / Submarine 受击细节、或红色虚线目标环攻击标识语言；总目标仍未完成。

### v5.7 / 海岸浅水层次与开阔水面细节

日期：2026-07-28

核心变更：

- 参考《Desert Stormfront》官方截图中的亮青浅滩、白色泡沫边与稀疏水面波纹，在贴岸 water tile 的既有浅水层上增加更亮的内缘浅水菱形，形成由岸线向深水过渡的两级层次。
- 每段岸线沿 wash / foam 线确定性散布 2-3 个白色泡点；开阔水面波纹按 `terrainDetailHash` 改变长度与角度，约半数增加第二条短波纹，减少重复感。
- 新增节点仅在地图构建或 skirmish 重开时创建为 `mapNode` 静态子节点，不进入逐帧 update，不改变 terrain、水域判定、寻路、移动、建造、迷雾、小地图或战斗数值。
- `md/flow/flow.md`、`md/test/test.md` 和 v5.7 提示词已同步；现有 `simulator-map-terrain.png` 继续作为 coast 地貌验收图。人工 `project.pbxproj` Team ID 与未跟踪 Unity 报告保持未暂存。

验证结果：

- 按人工要求未运行本地 Xcode build、本地 simulator 或本地玩法探针；实现阶段只运行 `git diff --check`、`git diff --cached --check` 等轻量检查并通过。
- 实现提交：`dc494dd24bdde9cda567eb1362ca12a9e666e0e8`，commit subject 为 `v5.7: 海岸浅水层次细节`。
- GitHub Actions run：`30209134416`，attempt `1`，conclusion `success`，job 总耗时约 10 分 14 秒。
- artifact：`desert-frontline-ci-v5.7-main-dc494dd24bdd-run30209134416-attempt1`，artifact ID `8634039318`，缓存于 `/private/tmp/desert-frontline-c-review-30209134416/`，未加密且约 30 MB。
- manifest 记录 `branch=main`、`commitSha=dc494dd24bdde9cda567eb1362ca12a9e666e0e8`、`runId=30209134416`、`runAttempt=1`、`version=v5.7`，build、static checks、project lint、simulator launch 均 success。JUnit 4 项检查、0 failures、1 skipped（无 XCTest target）。
- generic iOS device 与 simulator build 日志均含 `** BUILD SUCCEEDED **`；二十三次 launch 均在截图后存活，二十三张 PNG 均为 1206x2622。逐张灰度统计均有正常均值、方差与 0-255 范围，无白 / 黑帧；App / launch 日志未命中 crash、fatal error、SIGABRT、watchdog 或未捕获异常。验收账号为 `Altman-sam114`。
- 目视 `simulator-map-terrain.png`（SHA-256 `527aece812fa2d2f7b3a58a4b01664acb9b911452a80724608ff73d2e58551d8`）：贴岸亮青内缘、外层浅水、连续泡沫线与白色泡点均可辨，开阔水面波纹具有不同长度 / 角度；道路、油井、海军模型 / 航迹 / 水柱、HUD 与小地图无明显回归。
- 代码审查确认：玩法源码只改 `addTerrainDetail` 的 `.water` 静态绘制分支，所有变化由既有确定性哈希驱动，无逐帧状态或外部素材。

遗留事项：

- 两级浅水仍使用 tile 菱形叠加，极长直岸会保留轻微等距格轮廓；后续可在不改变 terrain 语义的前提下评估跨 tile 连续浅滩带，但不作为本轮阻塞。
- 当前没有独立 XCTest target。下一轮候选增量：Battleship / Submarine 受击细节、红色虚线目标环与橙色方向箭头，或岩石群 / 中东民居地物细化；总目标仍未完成。

### v5.8 / 战列舰战损与反潜命中细节

日期：2026-07-28

核心变更：

- Battleship 在既有实体自有 `damageStateNode` 内增加甲板破口 / 撕裂与第二 Critical 热点：HP `<= 62%` 显示轻度破损，HP `<= 35%` 增加第二热点并保留既有浓烟 / 火点；修复越过阈值后仍由 `updateHealthBar(...)` 统一降级或隐藏。
- `showAntiSubmarineHit(...)` 扩展为双层椭圆压力环、浅青水沫 / 小水柱、四个确定性气泡与 `ASW HIT` 组合；普通玩法约 0.6 秒内移除，只从既有 `shouldShowAntiSubmarineHitFeedback(...)` 合法已知门槛进入，不改变伤害、声呐、迷雾或 `revealedUntil`。
- 新增 capture-only `naval-damage`：29% HP Blue Battleship 与 46% HP Red Submarine 保持在 Battleship 既有 230pt 声呐范围和玩家可见 tile 内，经真实 `updateFog(force: true)` / `isKnownToFaction(...)` 校验，不直接写 `revealedUntil`；GitHub Actions 扩展为二十四次独立启动并新增 `simulator-naval-damage.png`。
- workflow 版本提取兼容 `feat(v5.8): ...` 这类 Conventional Commit scope，并继续兼容原 `v5.8: ...` 标题，保证 artifact manifest 版本号稳定。README、核心 flow、flowchart、测试规范和 v5.8 提示词已同步；人工 `project.pbxproj` Team ID 与 Unity 报告保持未暂存。

验证结果：

- 按人工要求未运行本地 Xcode build、本地 simulator 或本地玩法探针；本机只运行 `git diff --check`、`git diff --cached --check`、workflow YAML 解析和 project plist lint 并通过。
- 实现提交：`64d3d402a9674b6bcab5bd1cd6a077b31ae73c0b`，commit subject 为 `feat(v5.8): 细化战列舰战损与反潜命中`；元数据兼容提交：`1438c67909037c263887f9332b3fbeff703af89a`，commit subject 为 `v5.8: 修正云端版本识别`。
- 最终 GitHub Actions run：`30322631618`，attempt `1`，conclusion `success`；Node 20 action 被 runner 强制使用 Node 24 的注记不影响项目结果。
- artifact：`desert-frontline-ci-v5.8-main-1438c6790903-run30322631618-attempt1`，artifact ID `8674692099`，缓存于 `/private/tmp/desert-frontline-c-review-30322631618/`，未加密且约 32 MB。
- manifest 记录 `branch=main`、`commitSha=1438c67909037c263887f9332b3fbeff703af89a`、`runId=30322631618`、`runAttempt=1`、`version=v5.8`，build、static checks、project lint、simulator launch 均 success。JUnit 4 项检查、0 failures、1 skipped（无 XCTest target）。
- generic iOS device 与 simulator build 日志均含 `** BUILD SUCCEEDED **`；二十四次 launch 均在截图后存活，二十四张 PNG 均为 1206x2622，逐张灰度统计无白 / 黑帧；App / launch 日志未命中 crash、fatal error、SIGABRT、watchdog 或未捕获异常。验收账号为 `Altman-sam114`。
- 目视 `simulator-naval-damage.png`（SHA-256 `86eda8b741058da25ff536193191f9888026aa085dffad9dfdb1bb190c5ab134`）：Battleship 甲板破口 / 撕裂、双热点与烟火清楚，Red Submarine 模型 / 血条、双压力环、水沫 / 小水柱、气泡和 `ASW HIT` 完整可辨；目标 HP / 距离 / reload、射程圈、攻击意图、九动作 TACT、小地图和右侧面板无遮挡。
- 回归目视 `simulator-damage-state.png`（SHA-256 `064aeeaef590766fccfc95036fc21e15aa65fa0bac1858c106c5421838273468`）与 `simulator-naval-salvo.png`（SHA-256 `d6fcb192a053f718427f8f1751bce68b78e2e9f8cf44b46b290e829b0db96216`）：三域战损、双发舰炮、主 / 副水柱、模型、HUD 与小地图无明显回归。

遗留事项：

- 云端冻结截图能证明 Battleship 两档节点、合法声呐可见与 ASW 短时组合，但不能覆盖潜艇在声呐边缘进出、连续交火节点清理、多人混战遮挡或真机触控 / 性能，仍需后续人工玩法检查。
- 当前没有独立 XCTest target。下一轮候选增量：红色虚线目标环与橙色方向箭头、Submarine 基础模型细化，或岩石群 / 中东民居地物细化；总目标仍未完成。

### v5.9 / 红色虚线攻击目标环与橙色双 V

日期：2026-08-09

核心变更：

- 参考百度百科 lemma id `4042982` 对应的 Noble Master Games《沙漠风暴 Desert Stormfront》截图语言，将共享 `showAttackTargetMarker(...)` 从红色实心椭圆 / 四角括号 / 中心点重绘为 footprint-aware 红色虚线椭圆目标环，保留低透明内填充与深色底线以适配沙地、水面和单位模型。
- 目标环上缘内侧新增两枚向环中心下指的琥珀色双 V cue，使用深色背线 + 亮色前线提升对比；`ATK JET`、`ATK 2/3 ART`、`ATK TAP JET` 等既有标签移到环下方。双 V 仅是攻击目标识别反馈，不表示移动方向、弹道、目标优先级或新的命令状态。
- 直接点击、`TGT` 目标循环和敌军触屏辅助继续共享同一 helper；`presentCommandMarker(...)` 的普通淡入 / 淡出 / 移除、persistent capture 行为、footprint 限幅、攻击者筛选、迷雾 / 潜艇侦测和所有玩法状态均未改变。未新增第 25 次 launch，继续复用二十四次既有 workflow 探针。
- `README.md`、`md/flow/flow.md`、`md/flow/flowchart.md`、`md/test/test.md` 和 v5.9 提示词已同步；人工 `project.pbxproj` Team ID 与未跟踪 Unity 分析目录保持未暂存。

验证结果：

- 按人工要求未运行本地 Xcode build、本地 simulator 或本地玩法探针；本机只运行 `git diff --check`、`git diff --cached --check` 和 `plutil -lint DesertFrontline.xcodeproj/project.pbxproj` 并通过。
- 初始实现提交：`6b4e33197ae44d5eaeb4391455bc453968c2b5cc`，commit subject 为 `v5.9: 强化攻击目标标识`；对应 run `31290516784` 的 build / launch 均 success，但三张目标截图发现 `ATK ...` 与 FOCUS 分段血条叠字，未计为最终验收通过。
- 追加强化提交：`10b2ff8ec27a11b47aa877e07169197e896c4d08`，commit subject 为 `v5.9: 避让攻击目标集火条`；仅按 FOCUS 条几何计算 `ATK` 标签下移间距，不改攻击或目标状态。
- 最终 GitHub Actions run：`31291536653`，attempt `1`，conclusion `success`，job 总耗时 12 分 30 秒；artifact：`desert-frontline-ci-v5.9-main-10b2ff8ec27a-run31291536653-attempt1`，artifact ID `9031680989`，缓存于 `/private/tmp/desert-frontline-c-review-31291536653/`，未加密约 32 MB。
- manifest 记录 `branch=main`、`commitSha=10b2ff8ec27a11b47aa877e07169197e896c4d08`、`runId=31291536653`、`runAttempt=1`、`version=v5.9`，static checks、project lint、generic iOS build、simulator launch 均为 success。JUnit 4 项检查、0 failures、1 skipped（无 XCTest target）。
- generic iOS device 与 simulator build 日志均包含 `** BUILD SUCCEEDED **`；二十四次 simulator launch 均在截图后 "still running"，二十四张 PNG 均为 1206x2622，亮度 / 方差扫描无白 / 黑帧；严格 crash、fatal error、SIGABRT、watchdog、uncaught exception 关键词命中为 0。验收账号确认为 `Altman-sam114`。
- 目视 `simulator-command-attack-target.png`（SHA-256 `5d24acf61ea55ac98f25fff938a7159e06d0b7319619dbbdde3fa9a86e4c807f`）：Red Fighter 周围红色虚线目标环、橙色双 V 与环下 `ATK JET` 清晰，标签与 FOCUS 八段条有明确间距，模型 / 投影 / 血条 / 旗标、HUD 与小地图无新遮挡。
- 目视 `simulator-target-cycle.png`（SHA-256 `e5ea60ed6284400ffa3485ec1c6ed1afdfee11a1842f153714e457a6f7626a7a`）：Artillery 目标的虚线环、双 V、下置 `ATK 2/3 ART`、`FOCUS 4 ART 57%` 与八段血条完全分离，四条攻击意图线、九动作 TACT 和选择面板同时可读。
- 目视 `simulator-enemy-touch-assist.png`（SHA-256 `a763e5cd6ebd2078c4123c53b97f2a2c4abf30e8daab067596844a819af3e8fc`）：1.58 缩远镜头下 `ATK TAP JET`、虚线环、双 V、`FOCUS 2 JET 64%` 与 Fighter 模型保持清晰且不叠字；其余 21 张 PNG 未见白屏 / 黑屏或布局回归。
- 代码审查确认：本轮只改变 `showAttackTargetMarker(...)` 的绘制节点和标签间距，未修改 `issueDirectAttackOrder(...)`、`attackTarget`、`destination`、伤害 / 冷却、AI、迷雾、sonar 或 `revealedUntil`。

遗留事项：

- 云端冻结截图能证明三条攻击入口共享的新 marker 在 Fighter / Artillery 和缩远镜头下可读，但不能覆盖连续快速点按、不同缩放级别下的极端目标拥挤、真机触控手感或密集交战压力，仍需后续人工玩法检查。
- 当前没有独立 XCTest target。下一轮继续从 Submarine 基础模型、岩石群 / 中东民居地物或海空战细节中选择范围有限的增量；总目标仍未完成。

### v5.10 / 竖直分段耐久塔

日期：2026-08-09

核心变更：

- `GameEntity` 为单位与建筑统一增加一次性创建的六格竖直耐久塔，沿用既有 `hp / maxHP` 比例与 45% 绿 / 红阈值；隐藏旧水平生命条，满血实体完成配置后立即刷新，避免初始空塔。
- 塔继续挂在 `entity.node` 下，随实体镜像、战争迷雾、维修、战损、死亡和 skirmish 重开链路运行；未改变伤害、生产、寻路、目标合法性、潜艇侦测或胜负规则。
- `README.md`、`md/flow/flow.md`、`md/flow/flowchart.md`、`md/test/test.md` 与 v5.10 实现提示词已同步；人工 `project.pbxproj` Team ID 与未跟踪 Unity 分析目录保持未暂存。

验证结果：

- 按人工要求未运行本地 Xcode build、本地 simulator 或本地玩法探针；本机只运行 `git diff --check`，并保留用户未提交改动。
- 实现提交：`0125f3531408c2901de1c4e339ffa1dc86e0eba2`，commit subject 为 `v5.10: 竖直分段耐久塔`。
- 初始 run `31292826614` attempt `1` 的 build / launch 均成功，但 `simulator-combat-ui.png`、`simulator-coastal-battery.png` 近全白且 `simulator-carrier-strike.png` 近全灰，按截图竞态不计为通过；同一 SHA 重新运行 attempt `2`。
- 最终 GitHub Actions run：`31292826614`，attempt `2`，conclusion `success`，job `93194316707` 总耗时 15 分 09 秒；artifact：`desert-frontline-ci-v5.10-main-0125f3531408-run31292826614-attempt2`，artifact ID `9032305172`，缓存于 `/private/tmp/desert-frontline-c-review-31292826614-a2/`，未加密约 32 MB。
- manifest 记录 `branch=main`、`commitSha=0125f3531408c2901de1c4e339ffa1dc86e0eba2`、`runId=31292826614`、`runAttempt=2`、`version=v5.10`；static checks、project lint、generic iOS build、simulator launch 均为 success。JUnit 4 项检查、0 failures、1 skipped（无 XCTest target）。
- 二十四次 simulator launch 均在截图后存活，二十四张 PNG 均为 `1206x2622`；逐张灰度均值约 78.93-117.71、标准差约 60.92-68.71、均含完整 0-255 范围，无白 / 灰空屏。App / launch 日志未命中 crash、fatal error、SIGABRT、watchdog 或未捕获异常。
- 目视 `simulator-land-combat.png`、`simulator-combat-ui.png`、`simulator-target-cycle.png`、`simulator-enemy-touch-assist.png`、`simulator-coastal-battery.png`、`simulator-carrier-strike.png` 与 `simulator-naval-damage.png`：六格竖直塔在满血、受击和陆海空混战画面中可辨，攻击目标环 / FOCUS 条、舰载机、水柱、ASW HIT、HUD 与小地图无新增遮挡；attempt 2 亮度正常。
- 验收账号确认为 `Altman-sam114`；Actions 的 Node 20 deprecation annotation 不影响项目结果。

遗留事项：

- 云端冻结截图覆盖了六格耐久塔的满血 / 受击静态状态与主要陆海空场景，但不能替代真机触控手感、长时间交火压力或性能评估；后续仍需人工玩法检查。
- 当前没有独立 XCTest target。下一轮继续从 Submarine 基础模型、岩石群 / 中东民居地物或海空战细节中选择范围有限的增量；总目标仍未完成。

### v5.11 / 选中战斗面板状态颜色层级

日期：2026-08-09

核心变更：

- `updateSelectionInfoPanel(...)` 为既有四行选中信息建立只读状态色板：自身 HP 复用 `damageStateShortLabel(...)` 的正常 / `DMG` / `CRIT` 阈值，PRIMARY 与底部目标生命条复用 55% / 25% 目标 HP 阈值，`Weapon ready` / `Reload` 只读 `attackTimer`，合法 `INCOMING` / `IN` 红橙优先。
- 每帧先把所有现有行恢复中性浅色，再按单选 / 多选、HP、主目标、武器装填和来袭威胁状态赋色；pending 建造、集结、支援、attack-move、空选择和非战斗摘要不会继承上一选择颜色。没有新增文字、节点、布局、命令或战斗规则。
- `README.md`、`md/flow/flow.md`、`md/flow/flowchart.md`、`md/test/test.md` 与 v5.11 提示词已同步；人工 `project.pbxproj` Team ID 与未跟踪 Unity 分析目录保持未暂存。

验证结果：

- 按人工要求未运行本地 Xcode build、本地 simulator 或本地玩法探针；本机只运行 `git diff --check`、`git diff --cached --check` 和 `plutil -lint DesertFrontline.xcodeproj/project.pbxproj`。
- 实现提交：`eb748562f35265676ae48a7cc89cc0a3bcf8ca99`，commit subject 为 `v5.11: 选中战斗面板状态层级`。
- GitHub Actions run：`31296785116`，attempt `1`，conclusion `success`，job `93203098110`；artifact：`desert-frontline-ci-v5.11-main-eb748562f352-run31296785116-attempt1`，artifact ID `9033370372`，缓存于 `/private/tmp/desert-frontline-c-review-31296785116/`，未加密约 32 MB。
- manifest 记录 `branch=main`、`commitSha=eb748562f35265676ae48a7cc89cc0a3bcf8ca99`、`runId=31296785116`、`runAttempt=1`、`version=v5.11`；static checks、project lint、generic iOS build、simulator launch 均为 success。JUnit 4 项检查、0 failures、1 skipped（无 XCTest target）。
- 二十四次 simulator launch 均在截图后存活，二十四张 PNG 均为 `1206x2622`；逐张灰度均值约 78.89-117.64、标准差约 60.90-71.50、均含正常 0-255 动态范围，无黑 / 白 / 近灰空屏。App / launch 日志未命中 crash、fatal error、SIGABRT、watchdog 或未捕获异常。
- 目视 `simulator-combat-ui.png`、`simulator-incoming-ui.png`、`simulator-target-cycle.png`、`simulator-damage-state.png`、`simulator-naval-damage.png` 与 `simulator-hud-build.png`：多选 HP/Wnd/Crit、PRIMARY、Eng/Rdy、单选目标 / Reload / IN、海空战损与 ASW HIT 的颜色层级清晰，非战斗 HUD 保持中性，未见颜色残留、文字溢出、布局回归或对六格耐久塔 / FOCUS / ATK / 舰炮水柱遮挡。
- 重点截图 SHA-256：`combat-ui` `1a6d85e063b7d65b356bc16bb78aa464945667a8bd31851781bb57cd0698c343`；`incoming-ui` `d8b767edf449e5c23435cf7cec6f8c0121d93bd4d0e9e960fe4525c052230225`；`target-cycle` `b23fac0b81309f92ad06a1ea5200b59d32dc646eba76cd3a33c8e1aec2ca28bd`；`damage-state` `9ae60f14ae5f62a7359291e3d0fd3760a8c0afd7ae20a313bfead9920b4c58aa`；`naval-damage` `834fe52e3fae85092d0719355d1f53bdac5b11175d94fc8a964639e13fa9dc70`。
- 验收账号确认为 `Altman-sam114`；Agent C 代码与 artifact 复核确认颜色 helper 只读既有状态，不写 HP、attackTarget、cooldown 或迷雾集合。

遗留事项：

- 云端冻结截图覆盖了小屏 HUD 的颜色层级和主要陆海空战斗状态，但不能替代真机触控手感、长时间交火压力或性能评估；后续仍需人工玩法检查。
- 当前没有独立 XCTest target。下一轮继续从 Submarine 基础模型、岩石群 / 中东民居地物或海空战细节中选择范围有限的增量；总目标仍未完成。

### v5.12 / 选中单位武器就绪刻度云端验收

日期：2026-08-09

验收结论：

- `GameEntity` 的选中作战单位在既有 `selectionNode` 子树低侧显示四段武器就绪刻度；青绿色表示 ready，琥珀色表示已恢复段，深色槽位表示仍在装填。刻度只读 `attackTimer` 与包含 veterancy multiplier 的 `effectiveAttackCooldown`，不新增战斗状态、命令或攻击执行分支。
- 每帧先隐藏所有实体刻度，再只对玩家、存活、operational、非结构、可攻击且当前选中的实体显示；战争迷雾 / 潜艇隐藏、战损、死亡和 skirmish 重开继续复用现有节点生命周期。建造、支援、集结点和 attack-move pending 均不会遗留旧选择刻度。
- `README.md`、`md/flow/flow.md`、`md/flow/flowchart.md`、`md/test/test.md` 与 v5.12 实现提示词已同步；人工未提交的 `DesertFrontline.xcodeproj/project.pbxproj` Team ID 修改和未跟踪 `md/unity分析/` 保持未触碰。

验证结果：

- 实现提交：`288f3c944c04d12f42c49f57284f429561d2bf81`，commit subject 为 `v5.12: 选中单位武器就绪刻度`。
- GitHub Actions run：`31298881326`，attempt `1`，conclusion `success`；artifact：`desert-frontline-ci-v5.12-main-288f3c944c04-run31298881326-attempt1`，artifact ID `9033996335`，缓存于 `/private/tmp/desert-frontline-c-review-31298881326/`，未加密。官方 ZIP `/private/tmp/desert-frontline-c-review-31298881326/artifact-9033996335.zip` 已执行 `unzip -t`，全部条目通过且压缩数据无错误。
- manifest 与本地 `main`、`origin/main`、Actions head 完全匹配，记录 `branch=main`、`commitSha=288f3c944c04d12f42c49f57284f429561d2bf81`、`runId=31298881326`、`runAttempt=1`、`version=v5.12`；static checks、project lint、generic iOS build、simulator launch 均为 success。JUnit 为 4 项检查、0 failures、1 skipped（当前无 XCTest target），`xcodebuild.log` 含 `BUILD SUCCEEDED`。
- 二十四次 simulator launch 均在截图后存活，二十四张 PNG 均为 `1206x2622`，亮度 / 对比度正常；App / launch 日志未命中 crash、fatal error、SIGABRT、watchdog 或未捕获异常。`simulator-combat-ui.png`、`simulator-target-cycle.png`、`simulator-naval-salvo.png`、`simulator-carrier-strike.png`、`simulator-mobile-aa.png`、`simulator-fighter-strike.png`、`simulator-helicopter-salvo.png`、`simulator-damage-state.png`、`simulator-naval-damage.png`、`simulator-incoming-ui.png` 和 `simulator-enemy-touch-assist.png` 目视确认 ready / reload 刻度清晰，未遮挡模型、舰炮、水柱、ASW HIT、FOCUS / ATK、HUD 或小地图。
- 本轮按规则未运行本地 Xcode build、本地 simulator 或本地玩法探针；只做了代码边界核对、artifact 完整性检查和文档 diff 检查。验收账号确认为 `Altman-sam114`。

遗留事项：

- 云端冻结截图覆盖了主要陆海空单位及 partial / ready 状态，但不能替代真机触控手感、长时间交火压力或性能评估；后续可继续从 Submarine 模型、地物密度或海空战细节中选择范围有限的增量，总目标仍未完成。

### v5.13 / 单选陆空作战射程椭圆云端验收

日期：2026-08-12

验收结论：

- `GameEntity` 为可攻击陆空实体预创建独立的 `landAirCombatRangeNode`，单选 Blue Humvee、Tank、Artillery、Helicopter 或 Fighter 时以既有 `attackRange` 绘制低透明、垂直压缩的等距射程椭圆；节点属于实体树，沿用移动、镜像、战争迷雾、死亡和 skirmish 重开生命周期。
- 多选、空选择、敌军、结构、Mechanic、AA Truck、SAM Site、海军实体、未 operational 实体和 build / rally / support / AMOV pending 均隐藏新圈；Battleship / Coastal Battery 炮圈、防空威胁圈、维修圈和 Carrier 覆盖圈保持独立，射程椭圆只读显示，不参与目标合法性或攻击执行。
- `README.md`、`md/flow/flow.md`、`md/flow/flowchart.md`、`md/test/test.md` 与 v5.13 提示词已同步；人工未提交的 `DesertFrontline.xcodeproj/project.pbxproj` Team ID 修改和未跟踪 `md/unity分析/` 保持未触碰。

验证结果：

- 实现提交：`b8f3a152e246c691e516975f95063e1400cc7012`，commit subject 为 `v5.13: 单选陆空作战射程椭圆`。
- GitHub Actions run：`31301748390`，attempt `1`，conclusion `success`；artifact：`desert-frontline-ci-v5.13-main-b8f3a152e246-run31301748390-attempt1`，artifact ID `9034895597`，缓存于 `/private/tmp/desert-frontline-c-review-31301748390/`，未加密约 32 MB。
- manifest 与本地 `main`、`origin/main`、Actions head 完全匹配，记录 `branch=main`、`commitSha=b8f3a152e246c691e516975f95063e1400cc7012`、`runId=31301748390`、`runAttempt=1`、`version=v5.13`；static checks、project lint、generic iOS build、simulator launch 均为 success。JUnit 为 4 项检查、0 failures、1 skipped（当前无 XCTest target），`xcodebuild.log` 含 `BUILD SUCCEEDED`。
- 二十四次 simulator launch 均完成截图并保持进程存活，二十四张 PNG 均为 `1206x2622`，均有正常动态范围；`DesertFrontline.xcresult`、`simulator-launch.log`、`simulator-app.log` 和失败摘要均已核对，未发现 crash、fatal error、SIGABRT、watchdog 或未捕获异常。
- 重点图 SHA-256：`simulator-land-combat.png` `3a252f2864754c13e5925eb1fcb2c9316daaaee375750ffae639c2988e336de8`；`simulator-combat-ui.png` `525cb3eabf0b99cd13f08325574baedca0317b4e6d53aebf8392a7101f9dd3a1`；`simulator-target-cycle.png` `8366484aa37ff7087a785a252d2a02ef0c8d21691eb618f1681827f936ec6da4`；`simulator-fighter-strike.png` `c2de5d1d6c239b9d6adc9377ff5652ec8fd8cf11afe5b06ff01df73f857c59fb`；`simulator-helicopter-salvo.png` `16b50f560310a4c86b5bd7106e105c17157442da8009c9abb127854a9bc914c5`；`simulator-mobile-aa.png` `42d04073010224329ac1ce1a248f4af005aa1bb7f6b0b57381d5d2b855b5db69`；`simulator-enemy-touch-assist.png` `eefc7ce72d3d3c7d5e8c9327156c3480db8c6651da984bb9463740578e3805aa`；`simulator-naval-salvo.png` `918505fb55c0ae17d4b76e5222948914e50e3b66954d04180f623512efb60bea`；`simulator-carrier-strike.png` `95172eb5e92ee05e26f9e9ee88f4905a8876426aea3209f50ed21116460edb2d`；`simulator-naval-damage.png` `b08dc53b810d5a306b4e9161217675cf81b17d56acc2411ff9bab4684bf68d53`。
- 目视确认 `simulator-selection-cycle.png` 的单 Tank 椭圆与选择圈 / 旗标 / 耐久塔共存；`simulator-fighter-strike.png`、`simulator-helicopter-salvo.png` 的低透明空战椭圆不压住机体、投影、弹体、命中反馈或目标信息；`simulator-mobile-aa.png`、`simulator-enemy-touch-assist.png` 未出现通用陆空圈；`simulator-combat-ui.png`、`simulator-target-cycle.png` 的多选与目标循环未残留新圈；`simulator-naval-salvo.png`、`simulator-carrier-strike.png`、`simulator-naval-damage.png` 的海军圈、炮迹、水柱、舰载机和 ASW 反馈无新增遮挡。
- 本轮按规则未运行本地 Xcode build、本地 simulator 或本地玩法探针；只运行云端 artifact 核对和文档轻量检查。验收账号确认为 `Altman-sam114`。

遗留事项：

- 云端冻结截图覆盖了单选陆空范围提示与主要陆海空回归场景，但不能替代真机触控手感、长时间交火压力或性能评估；总目标仍未完成。下一轮候选为海空单位的读图增量，优先在不增加操作负担的前提下强化航母甲板 / 编队状态或海岸交战信息。

### v5.14 / 航母甲板停机位与舰载机可读性云端验收

日期：2026-08-12

验收结论：

- Carrier 的 `GameEntity` 实体树新增一次性预创建的 `carrierDeckAircraftNode` 与三个固定停机位；每个位包含低透明深色底座、微型舰载机轮廓和可选琥珀队列条。节点属于 Carrier 自身，不进入 `effectsLayer`、HUD 或小地图，沿用实体镜像、移动、迷雾、未完工 / 死亡隐藏和 skirmish 重开生命周期。
- `refreshCarrierDeckAircraftVisuals()` 只读既有 `boundCarrierGuardWing(for:)`、该 Carrier 的 HEL/JET `BuildOrder`、阵营、`isOperational` 和 `isAlive`：绑定 guard wing 的停机位提高阵营亮度，生产队列显示琥珀条，其余保持低透明暗色；没有新增飞机实体、航母容量、队列字段、护航状态或攻击规则。
- 选中 Carrier 的能力行改为紧凑真实文案 `Deck 3PAD H/J`，原有 Rally、Queue、Wing/GW、起飞、三机 strike、生产、AI、迷雾、航迹、战损和胜负链路保持不变。
- `README.md`、`md/flow/flow.md`、`md/flow/flowchart.md`、`md/test/test.md` 与 v5.14 Agent A 提示词已同步；人工未提交的 `DesertFrontline.xcodeproj/project.pbxproj` Team ID 修改和未跟踪 `md/unity分析/` 保持未触碰。

验证结果：

- 实现提交：`caad6fd9f5f9d0cc3c424f0930061cfcbedc1c18`，commit subject 为 `v5.14: 航母甲板停机位与舰载机可读性`。
- GitHub Actions run：`31580224204`，attempt `1`，conclusion `success`；artifact：`desert-frontline-ci-v5.14-main-caad6fd9f5f9-run31580224204-attempt1`，artifact ID `9135272461`，缓存于 `/private/tmp/desert-frontline-c-review-31580224204/`，未加密约 31 MB；官方 API ZIP `/private/tmp/desert-frontline-v5.14-9135272461.zip` 已执行 `unzip -t`，无压缩数据错误。
- manifest 与本地 `main`、`origin/main`、Actions head 完全匹配，记录 `branch=main`、`commitSha=caad6fd9f5f9d0cc3c424f0930061cfcbedc1c18`、`runId=31580224204`、`runAttempt=1`、`version=v5.14`；static checks、project lint、generic iOS build、simulator launch 均为 success。JUnit 为 4 项检查、0 failures、1 skipped（当前无 XCTest target），`xcodebuild.log` 与 simulator build 日志均含 `BUILD SUCCEEDED`。
- 二十四次 simulator launch 均完成截图并保持进程存活，二十四张 PNG 均为 `1206x2622`，均有正常内容；`DesertFrontline.xcresult`、`simulator-launch.log`、`simulator-app.log` 和失败摘要均已核对，未发现 crash、fatal error、SIGABRT、watchdog 或未捕获异常。
- 重点截图 SHA-256：`simulator-carrier-strike.png` `8ec1a44234d8da87fbd7c8cae922ceea648cd4ed5de63070cd0d9f69330aef99`；`simulator-naval-salvo.png` `db6a452eb3420bafcaeb258673ae8e1fb460c6b5ace5417425a8bfeb2ac5034e`；`simulator-naval-damage.png` `38e8feb806e47cf60c951eab252f8c7a2f4b7cde276993e82481f9500014a186`；`simulator-screenshot.png` `113409c30e3208c2debee3b644e5a07f2441a23ed4f2721e336d4eb73cdcec6f`；`simulator-hud-naval.png` `ee584b2117703f8f815a0c0230abd660b7553da95eb097f16263544b0722da7d`；`simulator-map-terrain.png` `19fd4361a8e691feab9119067197ac98871b73ccde78a6016bc4319fb7ebd1d9`。
- 目视确认 `simulator-carrier-strike.png` 的航母甲板、斜角跑道、三处停机位轮廓与三机进场线 / 双反舰弹 / 水面命中共存，未遮挡舰岛或实体耐久塔；`simulator-naval-salvo.png`、`simulator-naval-damage.png` 的舰炮、航迹、战损、潜艇 ASW HIT 与水面反馈保持可读；`simulator-hud-naval.png`、`simulator-screenshot.png` 的单排 HUD / 小地图未见新增溢出或非航母停机位；重点图局部放大也未见停机位层级越界或迷雾泄露。
- 本轮按规则未运行本地 Xcode build、本地 simulator 或本地玩法探针；只运行了 `git diff --check`、`git diff --cached --check`、`plutil -lint DesertFrontline.xcodeproj/project.pbxproj` 和云端 artifact 核对。验收账号确认为 `Altman-sam114`。

遗留事项：

- 云端冻结截图覆盖了航母甲板读图与主要陆海空回归场景，但不能替代真机触控手感、长时间交火压力或性能评估；总目标仍未完成。下一轮候选为海空 / UI 的另一个范围有限增量，继续优先云端探针验证。

### v5.15 / 潜艇模型与声呐接触可读性云端验收

日期：2026-08-12

验收结论：

- Submarine 在原椭圆舰体 / 指挥塔上增加低对比度舰体带、艏部声呐穹顶、双鱼雷口、鞍部舱盖、潜望镜、尾鳍、舵和螺旋桨；细节挂在 `submarineDetailNode` 实体子树，沿用实体镜像、父节点迷雾和死亡清理，不修改 footprint、移动、攻击或伤害。
- `refreshSubmarineContactCueVisuals()` 只更新预创建实体本地环和短标签：选中的玩家潜艇只读 `revealedUntil`、`isCoveredByKnownEnemySonar(...)` 显示 `DETECT` / `SONAR` / `STEALTH`，玩家已知敌方潜艇显示 `CONTACT`；未知敌方或不可见实体隐藏 cue，不新增探测状态、不写入迷雾或 `revealedUntil`。
- `README.md`、`md/flow/flow.md`、`md/flow/flowchart.md`、`md/test/test.md` 与 v5.15 提示词已同步；人工未提交的 `DesertFrontline.xcodeproj/project.pbxproj` Team ID 修改和未跟踪 `md/unity分析/` 保持未触碰。

验证结果：

- 实现提交：`2291f9d0e60c9ac433cff09b81e070f2a27cde92`，commit subject 为 `v5.15: 细化潜艇模型与声呐接触提示`。
- GitHub Actions run：`31591110966`，attempt `1`，conclusion `success`，job `94096027614`；artifact：`desert-frontline-ci-v5.15-main-2291f9d0e60c-run31591110966-attempt1`，artifact ID `9139517169`，缓存于 `/private/tmp/desert-frontline-c-review-31591110966/`，未加密约 32 MB。
- manifest 与本地 `main`、`origin/main`、Actions head 完全匹配，记录 `branch=main`、`commitSha=2291f9d0e60c9ac433cff09b81e070f2a27cde92`、`runId=31591110966`、`runAttempt=1`、`version=v5.15`；static checks、project lint、generic iOS build、simulator launch 均为 success。JUnit 为 4 项检查、0 failures、1 skipped（当前无 XCTest target），`xcodebuild.log` 与 simulator build 日志均含 `BUILD SUCCEEDED`。
- 二十四次 simulator launch 均完成截图并在截图后记录进程仍运行，二十四张 PNG 均为 `1206x2622`，哈希无重复；只读图像扫描的均值范围为 `74.07-110.61`、标准差范围为 `59.71-65.58`，未见黑 / 白 / 近灰空屏。App / launch 日志未命中 crash、fatal error、SIGABRT、watchdog 或未捕获异常；重复的 UIKit SpriteKit focus warning 属于既有系统噪声，不影响 run 结论。
- 重点截图 SHA-256：`simulator-naval-damage.png` `2ffdd3a4d279b07c008e6787cffc4d9fb1eaaa5236eaf9e1ee746db2c8c22102`；`simulator-naval-salvo.png` `1c3fd7f2b4b580a1e29955f67313629626bcb18fa71fcab57bb7c6400b9587ee`；`simulator-carrier-strike.png` `59c9c8f9744d5408b9f5236343926ff8d9fa10e4633d0cc7914b5f21c8efc8aa`；`simulator-map-terrain.png` `c604a1d9c7cee672da1466e4b45e9cea2ef86158456950106234dd923f1df70f`。
- 目视确认 `simulator-naval-damage.png` 的 Red Submarine 艏艉层次、声呐穹顶、潜望镜、鱼雷口、尾舵 / 螺旋桨、低透明航迹、`CONTACT` cue、血条、双压力环、水沫、气泡和 `ASW HIT` 同时可辨，未遮挡 Battleship 战损、目标面板或 HUD；`simulator-naval-salvo.png` 的海战炮迹 / 航迹 / 射程圈与潜艇模型共存；`simulator-carrier-strike.png`、`simulator-map-terrain.png` 未出现潜艇节点或 cue 残留，Carrier 甲板、海岸层次、浅水和小地图无明显回归。
- 代码审阅确认新节点只挂在实体树，cue 刷新只读既有选择、`revealedUntil`、声呐覆盖和 `isKnownToFaction(...)`；没有改变 `fire(...)`、`showAntiSubmarineHit(...)`、`updateFog(...)`、AI、生产或第 25 次截图。按规则未运行本地 Xcode build、本地 simulator 或本地玩法探针。

遗留事项：

- 现有固定 `naval-damage` 证明了已知 Red Submarine 的新模型和 `CONTACT` 可读性，但不能证明选中 Blue Submarine 的三种 cue 在真实触控、声呐边缘进出、长时间隐身 / 暴露转换或密集混战中的体验；这些仍需后续人工玩法检查。
- 当前没有独立 XCTest target；总目标仍未完成。下一轮继续从海空 / UI、海岸地物或地图读图中选择范围有限的增量，并优先复用云端 24 张探针。

### v5.16 / 海空选择面板紧凑适配云端验收

日期：2026-08-12

验收结论：

- `updateSelectionInfoPanel(...)` 仍使用 `singleSelectionInfo(...)` / `groupSelectionInfo(...)` 的原始事实 rows 和既有颜色索引；写入预创建的四/五个行节点时，集中执行海空高频 token 的确定性展示短码（`ASW`、`SON`、`C<n>`、`Ready`、`Rld`、`RLY`、`Q`、`W`、`GW`、`Esc`、`OP`、`AMOV`、`HOLD` 等），不修改状态源、目标血条或命令语义。
- 选择面板记录当前 frame 的文本可用宽度；每次刷新先恢复基准字号和 `xScale`，超宽行再按有界下限做字号 / 水平 fitting。没有新增 label、按钮、滚动、触摸命中区、状态、探针或外部依赖。
- HP、目标类型 / HP / 距离、Ready / Reload、INCOMING / IN、ASW / SON / contact、Carrier deck / queue / wing / guard 和 escort 等既有信息仍沿用原行优先级；v5.15 潜艇模型 / cue、航母停机位、海空攻击反馈和地图层次未改。
- `README.md`、`md/flow/flow.md`、`md/flow/flowchart.md`、`md/test/test.md` 与 v5.16 提示词已同步；人工未提交的 `DesertFrontline.xcodeproj/project.pbxproj` Team ID 修改和未跟踪 `md/unity分析/` 保持未触碰。

验证结果：

- 实现提交：`4ae86702f33857cd6b8b5c8e02586406bf80026c`，commit subject 为 `v5.16: 紧凑海空选择面板`。
- GitHub Actions run：`31594361528`，attempt `1`，conclusion `success`，job `94106271306`；artifact：`desert-frontline-ci-v5.16-main-4ae86702f338-run31594361528-attempt1`，artifact ID `9140773471`，缓存于 `/private/tmp/desert-frontline-c-review-31594361528/`，未加密约 32 MB。
- manifest 与本地 `main`、`origin/main`、Actions head 完全匹配，记录 `branch=main`、`commitSha=4ae86702f33857cd6b8b5c8e02586406bf80026c`、`runId=31594361528`、`runAttempt=1`、`version=v5.16`；static checks、project lint、generic iOS build、simulator launch 均为 success，`xcodebuild.log` 含 `** BUILD SUCCEEDED **`。JUnit 为 4 项检查、0 failures、1 skipped（当前无 XCTest target）。
- 二十四次 simulator launch 均完成截图并在截图后保持进程存活，二十四张 PNG 均为 `1206x2622 RGBA`，哈希无重复；artifact 含 manifest、JUnit、失败摘要、build / launch / app 日志和 `DesertFrontline.xcresult`。日志未发现 crash、fatal error、SIGABRT、watchdog 或未捕获异常；重复的 UIKit / SpriteKit 背景任务、focus 和 drawable warning 属于既有系统噪声，不影响 run 结论。
- 目视确认 `simulator-hud-naval.png`、`simulator-hud-air.png` 的海空页签 / 单排 HUD、`simulator-naval-damage.png` / `simulator-naval-salvo.png` 的 `ASW` / `SON` / `C<n>` / `Rld` / 目标行与潜艇 / 舰炮反馈、`simulator-carrier-strike.png` 的 Carrier 目标 / 装填 / 舰载机反馈、`simulator-fighter-strike.png` / `simulator-helicopter-salvo.png` 的空战模型 / 弹体，以及 `simulator-combat-ui.png` / `simulator-incoming-ui.png` 的颜色、`PRIMARY`、`Eng`、`Ready`、`IN` 行均无新增溢出或遮挡；`simulator-map-terrain.png` 的非选择面板没有错误残留短码。
- 重点截图 SHA-256：`simulator-hud-naval.png` `dec2d33d5b4a8220068fd51837af245de1c768f9558777568e28ef11e409b700`；`simulator-hud-air.png` `b2ccbfb7389b5192dab5ad736b75c397ae6a79359c3110694802d39c5282713a`；`simulator-naval-damage.png` `7ade73ebb70ed55e064bb2c94eced4f68d6565d6059429c1c812dbe11700fefd`；`simulator-naval-salvo.png` `0aee64eefedfc761d121491f916c168f5b49fda38156fe47f24499e5282d2d24`；`simulator-carrier-strike.png` `16d73c0fe54191f992ea9861ac50b61c1aabc7546ff1f54a769f7f07ac866676`；`simulator-fighter-strike.png` `0a75454af04d563e699564d64101e06069fbe178edbc483a3b2a413de894d265`；`simulator-helicopter-salvo.png` `95eaf57206c5a744276eb1da34ca30917389c0c0887cce98b3489a7a53dec2dc`；`simulator-combat-ui.png` `0d40640532f3d180a3d035921dc2ee59db5d65040a837c0255171b57e3a647ab`；`simulator-incoming-ui.png` `4b22397465a315d2f54360659a7376e9867d3edf8e2cf29beb3be8b68ba97c70`；`simulator-map-terrain.png` `8b0d404af900412cef0a7b0aa1203f8b5a1fda8eadade485ffef8d86aab2d134`。
- 本轮按规则未运行本地 Xcode build、本地 simulator 或本地玩法探针；本机只做了 `git diff --check`、`git diff --cached --check`、`plutil -lint DesertFrontline.xcodeproj/project.pbxproj` 和云端 artifact 核对。验收账号确认为 `Altman-sam114`。

遗留事项：

- 现有 24 张固定 capture 证明了已覆盖场景的单行 HUD 可读性与视觉回归，但没有直接覆盖窄于当前固定窗口的尺寸、Carrier 实际 HOLD/GW 与活动 Queue/Wing 全长组合；`carrier-strike` fixture 的目标行会覆盖部分 Queue/Wing 行，因此不能把静态截图宣称为动态护航 / 生产或真实触控验证。
- 当前没有独立 XCTest target；总目标仍未完成。下一轮继续在海空/UI、海岸交战反馈或地图细节中选择范围有限的增量，并优先复用现有云端 24 张探针。

### v5.17 / 小地图海空朝向与交战微标云端验收

日期：2026-08-12

验收结论：

- `minimapBlipNode(for:)` 为海军 / 空军 blip 增加只读的 5pt 级朝向齿：优先读取合法且对玩家已知的攻击目标，其次读取 `attackMoveDestination`、`destination`、`path.last`，没有明确移动意图时回退到既有 `node.xScale` 左右朝向；陆军、建筑和支援节点不新增该微标。
- 选中的 Blue 海军 / 空军在拥有合法且已知 `attackTarget` 时显示短红色目标方向齿；已有 `incomingThreatsByTargetID` 时显示短琥珀来袭方向齿。目标方向再次经过 `isKnownToFaction(...)` 与 `canAttack(...)` 过滤，未知敌方目标、未侦测潜艇和迷雾外信息不通过小地图泄露。
- 微标作为 blip 子节点随 `updateMinimap()` 重建，不新增 `GameEntity` 状态、航向字段、命令、连线或战斗分支；既有小地图域符号、选择框、来袭圈、潜艇侦测、海空 HUD、触控命令、AI、伤害、生产和胜负链路保持不变。
- `README.md`、`md/flow/flow.md`、`md/flow/flowchart.md`、`md/test/test.md` 与 v5.17 实现提示词已同步；人工未提交的 `DesertFrontline.xcodeproj/project.pbxproj` Team ID 修改和未跟踪 `md/unity分析/` 保持未触碰。

验证结果：

- 实现提交：`dc3fe38d84019e184615752cb0ee488e182c201c`，commit subject 为 `v5.17: 小地图海空朝向与交战微标`。
- GitHub Actions run：`31597922012`，attempt `1`，conclusion `success`，job `94117895179`；artifact：`desert-frontline-ci-v5.17-main-dc3fe38d8401-run31597922012-attempt1`，artifact ID `9142273529`，缓存于 `/private/tmp/desert-frontline-c-review-31597922012/`，未加密约 31 MB。
- Agent C 重新下载并核对 artifact：manifest 的 `branch=main`、`commitSha=dc3fe38d84019e184615752cb0ee488e182c201c`、`runId=31597922012`、`runAttempt=1`、`version=v5.17` 与本地 `main`、`origin/main`、Actions head 完全匹配；static checks、project lint、generic iOS build、simulator launch 均为 success，`xcodebuild.log` 含 `** BUILD SUCCEEDED **`。JUnit 为 4 项检查、0 failures、1 skipped（当前无 XCTest target）。
- artifact 含 manifest、JUnit、失败摘要、`DesertFrontline.xcresult`、build / launch / app 日志和 24 张项目专属 PNG；24 次 launch 均写出截图并记录进程仍在运行，24 张 PNG 均为 `1206x2622 RGBA`，哈希无重复。日志未发现 crash、fatal error、SIGABRT、watchdog 或未捕获异常；UIKit / SpriteKit 系统 warning 不改变 run 结论。
- 重点截图 SHA-256：`simulator-hud-naval.png` `678871e70a6b7e32dec4a1e05acf08185cc2c7f11a501c5f43add8e91bafb64c`；`simulator-hud-air.png` `57cfdbe71aa39100a7e7dbe910a84bad8f0d49f14bd5ae58310dbc83031139ba`；`simulator-command-move.png` `b08d22b53dafe1e7e5c841129a572e4ed2b98a78fdf6a07f3d945075419f8857`；`simulator-command-attack-move.png` `6c17444faec114c1e9a6f9c4cddb3ddd51b2a2e81d87d0679ebae701a4dbf7ec`；`simulator-command-attack-target.png` `acc938828a4511fc92f9554ea1425d3c38f28d130413b61adc10dc1c7ecc0594`；`simulator-naval-salvo.png` `9b810febe23b25ef9b201856f586c29d9e776c1b69c3f40cba061f68bbdb43a1`；`simulator-carrier-strike.png` `cfa8d6a60c812c41e19ef8ff7e8c26d5ae42f05a89e762fed5b798e8b4f60d8b`；`simulator-fighter-strike.png` `471011ea864ac21b9b7c1058d19f4480ae4617f4849c3a2dd8314304f44e7615`；`simulator-helicopter-salvo.png` `d9e1c7f159405d1cefce9835a216c7745aadcd0c794d2617093d7181408b1be0`；`simulator-incoming-ui.png` `fd38f3440da7bbd92bb98adf8087c150c6cab7f1611f64e6d19105f7c40a4c46`；`simulator-naval-damage.png` `a9ea83545f85129ed95888c2cad026107ee11390b44a6690a6c3f86a6c97b2a9`；`simulator-stop-command.png` `2559e74384c42c4ee8afc5d0c033d4a64a7d33ebcc325ff0a96cb019c49b1605`；`simulator-target-cycle.png` `1b26126ac10e395c8224ff279ebf26e4d496f709503f84de6c84eaf89d869d4e`；`simulator-map-terrain.png` `da2ce63b1e22ba1cd8b31239314d8c747c9b14a6158b4d295804f5674c9f1c51`；`simulator-hud-build.png` `e60732fc37e1da89ae214147b253b77b16b07a53a79e06e5c0ca5c2c8e084aab`；`simulator-hud-support.png` `30ba0a171fa7e5209c3bb414c9655041dae830cf54e4cd07ef49241f13f53223`。
- 目视确认 `simulator-hud-naval.png` / `simulator-hud-air.png` 的海空域符号和面板、`simulator-command-move.png` / `simulator-command-attack-move.png` / `simulator-command-attack-target.png` 的命令态、`simulator-naval-salvo.png` / `simulator-carrier-strike.png` / `simulator-fighter-strike.png` / `simulator-helicopter-salvo.png` 的海空模型与攻击反馈、`simulator-incoming-ui.png` / `simulator-naval-damage.png` 的来袭与战损，以及 `simulator-stop-command.png` / `simulator-target-cycle.png` 的清理 / 目标循环；未见微标溢出、重复残留、HUD 遮挡或迷雾边界回归。`simulator-map-terrain.png`、`simulator-hud-build.png`、`simulator-hud-support.png` 保持地图、生产和支援页可读。
- 本轮按规则未运行本地 Xcode build、本地 simulator 或本地玩法探针；本机只运行 `git diff --check`、`git diff --cached --check` 和 `plutil -lint DesertFrontline.xcodeproj/project.pbxproj`，云端验收账号确认为 `Altman-sam114`。

遗留事项：

- 云端固定 capture 证明了 24 个冻结场景中的小地图海空微标、HUD 层级、雾边界和启动稳定性，但不能替代真实触控、持续移动中的航向刷新、动态 AI、连续交火、潜艇隐身转换或真机性能评估；这些仍需后续人工玩法检查。
- 当前没有独立 XCTest target；总目标仍未完成。下一轮继续从海空 / UI、海岸交战反馈或地图细节中选择范围有限的增量，并优先复用现有云端 24 张探针。

### v5.18 / 海岸线湿沙唇与礁石边缘微细节云端验收

日期：2026-08-12

验收结论：通过

- 地图构建复用共享四方向岸线边表，在水邻 `.sand` / `.oil` 陆地格内侧增加低对比湿沙唇与稀疏高光，在水邻 `.ridge` 增加短暗色礁石轮廓 / 少量碎片；`.road` 不增加陆地侧装饰。新增节点只挂 `mapNode`，沿用 `terrainDetailHash(for:)` 和既有 `fogLayer`，不进入实体、效果、HUD、小地图或每帧更新。
- `TerrainEdge` 统一保存岸线边信息，`shorelineSegments(for:)` 与新增陆地侧岸线绘制复用同一边表；Terrain、碰撞、路径、登陆、建造、AI、战斗、生产、迷雾和胜负链路保持不变。
- `README.md`、`md/flow/flow.md`、`md/flow/flowchart.md`、`md/test/test.md` 与 v5.18 Agent A 提示词已同步；人工未提交的 `DesertFrontline.xcodeproj/project.pbxproj` Team ID 修改和未跟踪 `md/unity分析/` 保持未触碰。

验证结果：

- 实现提交：`6ae2c94ef77a5dc64afd9e7abaaee72e5bd7f812`，commit subject 为 `v5.18: 海岸线湿沙唇与礁石边缘微细节`。
- GitHub Actions run：`31608996561`，attempt `1`，conclusion `success`，job `94155198880`；artifact：`desert-frontline-ci-v5.18-main-6ae2c94ef77a-run31608996561-attempt1`，artifact ID `9146867302`，缓存于 `/private/tmp/desert-frontline-c-review-31608996561/`，官方 ZIP `/private/tmp/desert-frontline-v5.18-9146867302.zip` 已通过 `unzip -t`。
- Agent C 重新核对 artifact：manifest 的 `branch=main`、`commitSha=6ae2c94ef77a5dc64afd9e7abaaee72e5bd7f812`、`runId=31608996561`、`runAttempt=1`、`version=v5.18` 与本地 `main`、`origin/main`、Actions head 完全匹配；static checks、project lint、generic iOS build、simulator launch 全部 success，`xcodebuild.log` 含 `** BUILD SUCCEEDED **`。JUnit 为 4 项检查、0 failures、1 skipped（当前无 XCTest target），必需日志、`ci-failure-summary.md` 和 `DesertFrontline.xcresult` 均存在。
- 24 次 simulator launch、截图和截图后 PID 存活均成功；24 张 PNG 均为 `1206x2622 RGBA`，SHA-256 无重复。日志未发现 crash、fatal error、SIGABRT 或 watchdog。
- 目视确认 `simulator-map-terrain.png` 的水侧浅水 / wash / foam 与陆地湿沙唇连续，Ridge 礁石稀疏且不成黑带；`simulator-coastal-battery.png`、`simulator-naval-salvo.png`、`simulator-carrier-strike.png`、`simulator-fighter-strike.png`、`simulator-naval-damage.png` 的岸防炮、舰船、航母、空袭、战损、ASW HIT、水沫、气泡、HUD 与迷雾边界均未被遮挡或污染。正常的 `RegisterExecutionPolicyException`、UIKit focus 和无 AppIntents 依赖提示不影响结论。
- 本轮按规则未运行本地 Xcode build、本地 simulator 或本地玩法探针；本机只做了工作树与 artifact 核对，验收账号为 `Altman-sam114`。

遗留事项：

- 云端固定 capture 证明了静态岸线几何、层级、fog 覆盖、启动存活和 generic build，但不能替代真实触控、动态移动、海陆通行、连续战斗、全部 seed 或长时间性能评估；当前没有独立 XCTest target。
- 总目标仍未完成。下一轮继续从海空 / UI、海岸交战反馈或地图细节中选择范围有限的增量，并优先复用现有云端 24 张探针。

### v5.19 / 海空交战反馈层级云端验收

日期：2026-08-13

验收结论：通过

- `GameScene.swift` 为既有世界 FOCUS / ATK marker 集中定义有限的 effects-layer z 序：FOCUS 使用 `worldCombatFocusMarkerZ = 244`，直接攻击 marker 使用 `worldCombatAttackMarkerZ = 270`；未新增战斗状态或改变攻击、输入、AI、生产、迷雾、任务和胜负链路。
- FOCUS caption 按空军 / 海军 / 陆地目标使用确定性 lift，八段目标生命条固定下移；`ATK <shortCode>` 文案继续位于目标环下方并进一步与 FOCUS 生命段分带。同一目标同时存在 FOCUS / ATK 时不依赖创建时序，保留既有红色虚线环、橙色双 V cue、目标合法性和 marker 清理链路。
- `README.md`、`md/flow/flow.md`、`md/flow/flowchart.md`、`md/test/test.md` 与 v5.19 提示词已同步；人工未提交的 `DesertFrontline.xcodeproj/project.pbxproj` Team ID 修改和未跟踪 `md/unity分析/` 保持未触碰。

验证结果：

- 实现提交：`cf8d0500f75df0e680f9806e99fb9fcaa5b6f177`，commit subject 为 `v5.19: 海空交战反馈层级`。
- GitHub Actions run：`31617746743`，attempt `1`，conclusion `success`，job `94184685725`；artifact：`desert-frontline-ci-v5.19-main-cf8d0500f75d-run31617746743-attempt1`，artifact ID `9150289697`，缓存于 `/private/tmp/desert-frontline-c-review-31617746743/`。官方 ZIP `/private/tmp/desert-frontline-v5.19-9150289697.zip` 已由主线程下载并通过 `unzip -t`。
- Agent C 核对确认 manifest 的 `branch=main`、`commitSha=cf8d0500f75df0e680f9806e99fb9fcaa5b6f177`、`runId=31617746743`、`runAttempt=1`、`version=v5.19` 与本地 `main`、`origin/main`、Actions head 完全匹配；static checks、project lint、generic iOS build、simulator launch 全部 success。JUnit 为 4 项检查、0 failures、1 skipped（当前无 XCTest target），必需日志、failure summary 和 `DesertFrontline.xcresult` 均存在。
- 24 次 launch、截图和截图后 PID 存活均成功；24 张 PNG 均为 `1206x2622`、8-bit RGBA，SHA-256 无重复。`xcodebuild.log` 与 simulator build 均含 `** BUILD SUCCEEDED **`；未发现 crash、fatal error、SIGABRT、watchdog 或异常终止。
- 目视确认 `simulator-enemy-touch-assist.png` 的 `FOCUS 2 JET 64%`、红色目标环、橙色 cue、两条攻击意图线与 Fighter 模型共存；`simulator-naval-salvo.png`、`simulator-carrier-strike.png`、`simulator-fighter-strike.png`、`simulator-helicopter-salvo.png`、`simulator-naval-damage.png` 的舰炮、航迹、弹体、舰载机、空海模型、ASW HIT、水沫、战损与 FOCUS / ATK 标注均保持可读；`simulator-combat-ui.png` 的 FOCUS、目标血条、HUD、小地图和交战模型无新增遮挡。未见迷雾或未侦测潜艇信息泄露。
- 本轮按规则未运行本地 Xcode build、本地 simulator 或本地玩法探针；本机只运行 `git diff --check`、`git diff --cached --check`、artifact 核对和官方 ZIP 完整性检查，验收账号为 `Altman-sam114`。Agent C 复核时 GitHub API 曾触发配额限制，无法再次下载 ZIP；主线程已保留并核对指定未加密 ZIP，未将此环境限制伪装成源码失败。

遗留事项：

- 云端固定 capture 证明了静态 FOCUS / ATK 层级、海空模型共存、启动存活和 generic build，但不能替代真实触控、动态移动中的 marker 更新、连续交火、全部 seed 或真机性能评估；当前没有独立 XCTest target。
- 总目标仍未完成。下一轮继续从海空 / UI、海岸交战反馈或地图细节中选择范围有限的增量，并优先复用现有云端 24 张探针。

### v5.20 / 任务目标进度带与阶段可读性云端验收

日期：2026-08-13

验收结论：通过

- `GameScene.swift` 在既有任务面板内增加固定六阶段进度带和五条连接线。节点状态直接读取 `completedMissionStages` 与 `activeMissionStage()`：已完成为青绿色、当前阶段为金色、未开始为低透明度中性色；任务规则、完成条件、奖励、任务顺序、战争迷雾、胜负和 `SKRM` 重开重置均未改变。
- 任务面板高度与标题 / 详情布局同步调整，compact HUD 和标准 HUD 都在面板内部使用稳定坐标；进度带只作为 HUD 读图反馈，不增加按钮、任务字段、地图目标、外部依赖或新的探针。
- `README.md`、`md/flow/flow.md`、`md/flow/flowchart.md`、`md/test/test.md` 与 v5.20 Agent A 提示词已同步；人工未提交的 `DesertFrontline.xcodeproj/project.pbxproj` Team ID 修改和未跟踪 `md/unity分析/` 保持未触碰。

验证结果：

- 实现提交：`bbc6dcbb74379d17a8b6e1f9f14fb62674800b91`，commit subject 为 `v5.20: 增加任务阶段进度带`。
- GitHub Actions run：`31626189475`，attempt `1`，conclusion `success`，job `94213034223`；artifact：`desert-frontline-ci-v5.20-main-bbc6dcbb7437-run31626189475-attempt1`，artifact ID `9153628482`，缓存于 `/private/tmp/desert-frontline-c-review-31626189475/`。完整 ZIP `/private/tmp/desert-frontline-c-review-31626189475/artifact-9153628482.zip` 已通过 `unzip -t`，SHA-256 为 `57cf3adea6b3d96ac95121f93a065b7b7f48a4defd27ea7f7730e6ce35517884`。
- Agent C 核对确认 manifest 的 `branch=main`、`commitSha=bbc6dcbb74379d17a8b6e1f9f14fb62674800b91`、`runId=31626189475`、`runAttempt=1`、`version=v5.20` 与本地 `main`、`origin/main`、Actions head 完全匹配；static checks、project lint、generic iOS build、simulator launch 全部 success。JUnit 为 4 项检查、0 failures、1 skipped（当前无 XCTest target），必需 `xcodebuild.log`、`ci-failure-summary.md`、`simulator-launch.log`、`simulator-app.log` 和 `DesertFrontline.xcresult` 均存在。
- artifact 含 24 张项目专属 PNG，全部为 `1206x2622`、8-bit RGBA，ZIP 压缩数据无错误；未发现 crash、fatal error、SIGABRT、watchdog 或异常终止。代表性截图 `simulator-screenshot.png`、`simulator-map-terrain.png`、`simulator-hud-build.png`、`simulator-hud-support.png` 目视确认六个进度节点和五条连接线位于任务面板底部，不遮挡标题、详情、资源 / 状态面板、小地图、命令条或海空 / 战斗模型；其余截图未见任务带污染既有视觉反馈。
- 本轮按规则未运行本地 Xcode build、本地 simulator 或本地玩法探针；本机只运行 `git diff --check`、暂存内容检查、远端同步、artifact 完整性核对和截图目视复核，验收账号确认为 `Altman-sam114`。

遗留事项：

- 云端固定 capture 证明了当前 24 个场景中的任务面板几何、颜色层级、启动存活和 generic build，但不能替代真实动态任务推进、重开后的连续交互、窄窗口布局、真机触控或长时间性能评估；固定截图也未覆盖每个阶段逐一完成后的动态过渡。
- 当前没有独立 XCTest target；总目标仍未完成。下一轮继续从海空 / UI、海岸炮击反馈或地图细节中选择范围有限的增量，并优先复用现有云端 24 张探针。

### v5.21 / 海军炮击与命中反馈细化云端验收

日期：2026-08-13

验收结论：通过

- `GameScene.swift` 在既有 `fire(attacker:target:)` 视觉路径中传递攻击者来袭方向；Battleship / Coastal Battery 的 `showNavalGunSalvo(...)` 增加第二炮线约 `0.045s` 的纯视觉错列，`showNavalSalvoImpact(...)` 按来袭方向错位主 / 次水柱并旋转水面椭圆。普通效果仍按原生命周期清理，`persistent=true` 仅用于 capture 且立即生成完整静态效果。
- `target.hp`、伤害、射程、冷却、AI、生产、战争迷雾、潜艇侦测、ASW 和胜负链路保持不变；未传 attacker 位置的 CI helper 继续使用既有 entity-id fallback。`README.md`、`md/flow/flow.md`、`md/flow/flowchart.md`、`md/test/test.md` 与 v5.21 实现提示词已同步；人工未提交的 `DesertFrontline.xcodeproj/project.pbxproj` Team ID 修改和未跟踪 `md/unity分析/` 保持未触碰。

验证结果：

- 实现提交：`40951310ec34f8f9eeed2724c1357ce44462b05b`，commit subject 为 `v5.21: 海军炮击与命中反馈细化`。
- GitHub Actions run：`31634631117`，attempt `1`，conclusion `success`，job `94241717838`；artifact：`desert-frontline-ci-v5.21-main-40951310ec34-run31634631117-attempt1`，artifact ID `9157054516`，缓存于 `/private/tmp/desert-frontline-c-review-31634631117/`。未加密 ZIP `/private/tmp/desert-frontline-c-review-31634631117/artifact-9157054516.zip` 的 SHA-256 为 `64a84d6cfe3a0a87adc02bc64ab6a506c5baf52ee9d26ad98d4f21ea297bdcdb`，`unzip -t` 通过，包含 40 个文件。
- Agent C 核对确认 manifest 的 `branch=main`、`commitSha=40951310ec34f8f9eeed2724c1357ce44462b05b`、`runId=31634631117`、`runAttempt=1`、`version=v5.21` 与本地 `main`、`origin/main`、Actions head 完全匹配；static checks、project lint、generic iOS build、simulator launch 均为 success，`xcodebuild.log` 含 `** BUILD SUCCEEDED **`。JUnit 为 4 项检查、0 failures、1 skipped（当前无 XCTest target），`ci-failure-summary.md`、`simulator-launch.log`、`simulator-app.log` 和 `DesertFrontline.xcresult` 均存在。
- artifact 含 24 张项目专属 PNG，全部为 `1206x2622`、8-bit RGBA，压缩数据完整；24 次 launch 均完成截图并在截图后确认进程存活。日志未发现 crash、fatal error、SIGABRT、watchdog 或异常终止，重复的 UIKit / SpriteKit 系统 warning 不改变 run 结论。
- 目视确认 `simulator-naval-salvo.png` 的 Blue Battleship 双炮线、短暂错列、双炮口闪光 / 烟团、两枚弹体、方向化主 / 次水柱、舰体命中和目标 HP / 距离 / reload 同时可读；`simulator-coastal-battery.png` 的岸防炮双线、后坐、岸边尘浪、方向化水柱与舰体命中不遮挡海岸、舰体或 HUD。`simulator-naval-damage.png`、`simulator-carrier-strike.png`、`simulator-fighter-strike.png`、`simulator-helicopter-salvo.png` 的战损、Submarine / ASW HIT、航母 / 空袭和其他海空反馈保持可读；其余 20 张 PNG 未见炮弹、水柱、烟团残留、HUD 溢出或迷雾边界回归。
- 本轮按规则未运行本地 Xcode build、本地 simulator 或本地玩法探针；本机只运行了 artifact / ZIP 完整性核对和文档轻量检查，验收账号确认为 `Altman-sam114`。

遗留事项：

- 云端固定 capture 证明了双炮线错列、来袭方向化水面命中几何、启动存活和 generic build，但不能替代真实触控、动态连续交火、全部地图 seed、真机性能或水柱时序体验；当前没有独立 XCTest target。
- 总目标仍未完成。下一轮继续从海空 / UI、海岸交战反馈或地图细节中选择范围有限的增量，并优先复用现有云端 24 张探针。

### v5.22 / 航母反舰水面溅射回响云端验收

日期：2026-08-13

验收结论：通过

- Carrier 对水面目标的既有 `fire(...) -> launchCarrierWing(...) -> showCarrierStrikeImpact(...)` 视觉链现在统一组合 `showNavalWaterImpact(...)` 与 `showNavalHullStrike(...)`：主溅射按来袭方向靠近命中舷侧，较小近失回响沿来袭方向 / 法线有限错位；三机 strike、两枚反舰弹、舰体闪光 / 火花和伤害飘字继续共存。
- `persistent=true` 只服务固定 capture，立即构成完整静态效果；普通模式沿既有 helper 的 wait / fade / remove 生命周期清理。`prepareCICarrierStrikeCaptureScene()` 已删除重复的手动水柱来源，只保留一次统一 Carrier strike 入口。
- HP、伤害、射程、冷却、AI、生产、Carrier guard、移动、任务、胜负、战争迷雾、潜艇侦测和 ASW 均未改变；潜艇目标继续走非水面命中分支。`README.md`、`md/flow/flow.md`、`md/flow/flowchart.md`、`md/test/test.md` 与 v5.22 提示词已同步；人工未提交的 `DesertFrontline.xcodeproj/project.pbxproj` Team ID 修改和未跟踪 `md/unity分析/` 保持未触碰。

验证结果：

- 实现提交：`484bc78abb4dcbe64e020c5dc850688a6de1ec68`，commit subject 为 `v5.22: 航母反舰水面溅射回响`；本记录所在的后续 `main` 文档提交负责触发日志闭环 run，其准确 SHA 以 Git 历史和该 run manifest 为准。
- GitHub Actions run：`31642541579`，attempt `1`，conclusion `success`，job `94268334379`；artifact：`desert-frontline-ci-v5.22-main-484bc78abb4d-run31642541579-attempt1`，artifact ID `9159725271`，缓存于 `/private/tmp/desert-frontline-c-review-31642541579/`。未加密 ZIP `/private/tmp/desert-frontline-c-review-31642541579/artifact-9159725271.zip` 的 SHA-256 为 `ac00c7890849aeef25a347fef60bedfa8bdd77e25291082bb0c91c51d7ecd06e`，`unzip -t` 通过。
- Agent C 核对确认 manifest 的 `branch=main`、`commitSha=484bc78abb4dcbe64e020c5dc850688a6de1ec68`、`runId=31642541579`、`runAttempt=1`、`version=v5.22` 与本地 `main`、`origin/main`、Actions head 完全匹配；static checks、project lint、generic iOS build、simulator launch 全部 success，`xcodebuild.log` 含 `** BUILD SUCCEEDED **`。JUnit 为 4 项检查、0 failures、1 skipped（当前无 XCTest target），必需日志、失败摘要和 `DesertFrontline.xcresult` 均存在。
- 24 次 simulator launch 均完成截图并在截图后确认进程存活；24 张 PNG 全部为 `1206x2622`、8-bit RGBA。日志未发现 crash、fatal error、SIGABRT、watchdog 或异常终止；UIKit / SpriteKit 系统 warning 不改变 run 结论。
- 重点截图 SHA-256：`simulator-carrier-strike.png` `7d78f43c260b69cfb3fb12f59726a89eb52205767bec95aabf8509b98bf0d686`；`simulator-naval-salvo.png` `7511db81048a58dd86c9dfff203f4b7f1ac288d37c315435d47fc68c28b08e1f`；`simulator-coastal-battery.png` `38807184c56d65709b8e118f38a03bddcb34c2cc514547f040c72dfc257350f8`；`simulator-fighter-strike.png` `563737e5ef51e6587a8266900283388f2145965746b200a2c5deb3632fd65881`；`simulator-helicopter-salvo.png` `204c079095c52fbf6bb1a3eb21098905dc79fe1d3ec38e32220a7430cf02c1f2`；`simulator-naval-damage.png` `704757d530aaa4931b3d6ff4590c908d03dc6ea239f6c8a738e2243fa5f5af0f`。
- 目视确认 `simulator-carrier-strike.png` 中三架错列舰载机、两枚反舰弹及烟迹、紧凑主溅射、较小近失回响、舰体命中、伤害飘字、目标 HP / 距离 / reload、Carrier 甲板、护航圈、HUD 和小地图同时可读，没有旧 fixture 叠加的重复大水柱。`simulator-naval-salvo.png`、`simulator-coastal-battery.png` 的 v5.21 双炮线、方向化水柱和岸防尘浪无回归；`simulator-fighter-strike.png`、`simulator-helicopter-salvo.png`、`simulator-naval-damage.png` 未受 Carrier 专属回响污染。
- 本轮按规则未运行本地 Xcode build、本地 simulator、`simctl` 或本地玩法探针；本机只做了 artifact / ZIP 完整性、日志、截图和文档轻量核对，验收账号确认为 `Altman-sam114`。

遗留事项：

- 云端固定 capture 证明了静态 Carrier 水面命中构图、24 个场景的视觉回归、启动存活和 generic build，但不能替代真实触控、普通模式动画时序、连续交火、全部地图 seed 或真机性能；当前没有独立 XCTest target。
- 总目标仍未完成。下一轮继续从海空 / UI、海岸交战反馈或地图细节中选择范围有限的增量，并优先复用现有云端 24 张探针。

### v5.23 / 直升机旋翼下洗沙尘视觉反馈云端验收

日期：2026-08-20

验收结论：通过

- `GameScene.swift` 将旋翼下洗效果严格收口到 `showHelicopterRocketSalvo(...)`：仅当直升机执行火箭齐射且当前地形为 `.sand` 或 `.oil` 时，在创建火箭轨迹前生成低透明沙尘环 / 尘流；`.rock`、`.ridge`、`.road`、`.water` 等地形不生成该反馈。`showMobileAASalvo(...)` 不再调用 rotor-wash，避免移动防空炮误显示直升机尘土。
- `persistent=true` 的 capture 路径立即构成完整下洗构图；普通 root 沿既有短时效果生命周期约 `0.52s` 后统一移除。下洗只属于视觉层，不改变直升机火箭的伤害、HP、射程、冷却、AI、移动、生产、战争迷雾、任务、胜负或重开 skirmish 状态流。
- 修复提交仅调整 `DesertFrontline/GameScene.swift` 的下洗入口和生命周期；`README.md`、`md/flow/flow.md`、`md/flow/flowchart.md`、`md/test/test.md` 与 v5.23 Agent A 提示词已同步；人工未提交的 `DesertFrontline.xcodeproj/project.pbxproj` Team ID 修改和未跟踪 `md/unity分析/` 保持未触碰。

验证结果：

- 实现提交：`e30e4911d50337b8720dfb262a338a73b1a31e19`，commit subject 为 `v5.23: 修正旋翼下洗入口`。此前 `1bdf1be` 曾把下洗调用错误放入移动防空齐射入口，已由本提交修正；最终唯一调用点为直升机火箭齐射。
- GitHub Actions run：`32235247875`，attempt `1`，conclusion `success`，job `96013635802`；artifact ID `9359069772`，artifact 名称为 `desert-frontline-ci-v5.23-main-e30e4911d503-run32235247875-attempt1`，缓存于 `/private/tmp/desert-frontline-c-review-32235247875/`。未加密 ZIP `/private/tmp/desert-frontline-c-review-32235247875/artifact-9359069772.zip` 的 SHA-256 为 `6b324668cce80a98aebc68a5054c46594ebc0767392aec1c7315cd51699369db`，`unzip -t` 通过。
- Agent C 核对确认 manifest 的 `branch=main`、`commitSha=e30e4911d50337b8720dfb262a338a73b1a31e19`、`runId=32235247875`、`runAttempt=1`、`version=v5.23` 与本地 `main`、`origin/main`、Actions head 完全匹配；static checks、project lint、generic iOS build、simulator launch 全部 success，`xcodebuild.log` 含 `** BUILD SUCCEEDED **`。JUnit 为 4 项检查、0 failures、1 skipped（当前无 XCTest target），必需的 `ci-artifact-manifest.json`、`ci-failure-summary.md`、`xcodebuild.log`、`simulator-launch.log`、`simulator-app.log` 和 `DesertFrontline.xcresult` 均存在。
- artifact 含 24 张项目专属 PNG；24 次 launch 均完成截图并在截图后确认进程存活，24 张 PNG 全部为 `1206x2622`、8-bit RGBA，ZIP 压缩数据完整。关键截图哈希：`simulator-helicopter-salvo.png` 为 `484f7e37aad0fcd64ec50173c8abb1bb1da3d3199a73a59b3457aac083d538c1`，`simulator-fighter-strike.png` 为 `c83973ba3e7b7bea06b1306d8349008cef5d5ba898f07df4b051f686ae3b7cd5`，`simulator-mobile-aa.png` 为 `1fdcb123fb472e4ff92077fe0d54bf008c9fcf9f7b6b378d3960e312efcfca23`，`simulator-damage-state.png` 为 `27e6aae6191fb34a24ee1539b22dbe6b814b31e4a0768df043446a62d67ac25f`，`simulator-map-terrain.png` 为 `f5102ce1553b134f0ded11801e21caf097da3fae6bb451b63a144b354307e785`，`simulator-naval-salvo.png` 为 `825047d48ca4dca353470570fdf48c9fc6527023afb8791ef95bc2e0bb5ed7ee`。
- 目视确认 `simulator-helicopter-salvo.png` 及放大图 `/private/tmp/desert-frontline-c-review-32235247875/helicopter-center.png` 可见直升机、旋翼、双火箭轨迹、命中、HUD 与低透明旋翼下洗沙尘环 / 尘流；沙尘未遮挡主体。`simulator-mobile-aa.png` 未出现 rotor-wash，`simulator-fighter-strike.png`、`simulator-map-terrain.png`、`simulator-naval-salvo.png` 与 `simulator-damage-state.png` 未见下洗效果污染或既有海空 / 地图 / 战损反馈回归。
- 本轮按规则未运行本地 Xcode build、本地 simulator、`simctl` 或本地玩法探针；本机只做了工作树、artifact、日志、PNG、官方 ZIP 完整性和目视复核，验收账号确认为 `Altman-sam114`。正常的 UIKit focus、无 AppIntents 依赖等系统提示不影响结论。

遗留事项：

- 云端固定 capture 证明了 `.sand` / `.oil` 下洗静态构图、AA 隔离、24 个场景的视觉回归、启动存活和 generic build，但不能替代真实触控、普通模式动画时序、动态地形变化、连续交火、全部地图 seed 或真机性能评估；当前没有独立 XCTest target。
- 本记录提交后还需核对该日志提交对应的最新 `origin/main` Actions artifact，确认文档闭环；总目标仍未完成。下一轮继续从海空 / UI、海岸交战反馈或地图细节中选择范围有限的增量，并优先复用现有云端 24 张探针。

### v5.24 / 海面舰船艏波与分层尾流云端验收

日期：2026-08-20

验收结论：通过

- `GameScene.swift` 在既有实体自有 `navalWakeNode` 内一次性预创建海军纯视觉层：Battleship 使用较窄、较锐的艏部 V 形浅水冲洗与中等长度近 / 远段尾流，Carrier 使用较宽、较长的同层级尾流；两者都保留亮色泡沫边和固定数量错列舰艉推进器扰流。Submarine 只保留低透明艏部 / 尾流扰动，不新增明亮或长距离隐身提示。
- `updateNavalWake(for:direction:)` 仍只按实际移动方向旋转实体子节点、更新既有透明度脉冲并显示，`animateIdle(_:,dt:)` 停止时隐藏；未新增运行态状态、每帧节点分配、`effectsLayer` 节点、移动 / 战斗 / AI / 触摸 / HUD / fog / 声呐 / ASW / 任务 / 胜负逻辑。README、`md/flow/flow.md`、`md/flow/flowchart.md`、`md/test/test.md` 已同步；人工未提交的 `DesertFrontline.xcodeproj/project.pbxproj` Team ID 修改、未跟踪 `md/unity分析/` 与提示词保持未触碰。

验证结果：

- 实现提交：`10fae82dd91e18fa6424e2f96ac0d2bf996ade48`，commit subject 为 `v5.24: 增加海面舰船艏波与分层尾流`。
- GitHub Actions run：`32280885837`，attempt `1`，conclusion `success`，job `96159141209`；artifact：`desert-frontline-ci-v5.24-main-10fae82dd91e-run32280885837-attempt1`，artifact ID `9376036274`，缓存于 `/private/tmp/desert-frontline-c-review-32280885837/`。原始 ZIP `/private/tmp/desert-frontline-c-review-32280885837/desert-frontline-v5.24-artifact.zip` 的 SHA-256 为 `0904fe75f82f4bcd55bc71e04ff5cd2f713fb257ebeda136b307c2a76acf22c3`，大小 `32896003` bytes，`unzip -t` 通过。
- Agent C 核对确认 manifest 的 `branch=main`、`commitSha=10fae82dd91e18fa6424e2f96ac0d2bf996ade48`、`runId=32280885837`、`runAttempt=1`、`version=v5.24`、`destination=generic/platform=iOS` 与本地 `main`、`origin/main`、Actions head 完全匹配；static checks、project lint、generic iOS build、simulator launch 全部 success，`xcodebuild.log` 含 `** BUILD SUCCEEDED **`。JUnit 为 4 项检查、0 failures、1 skipped（当前无 XCTest target），`ci-artifact-manifest.json`、`ci-failure-summary.md`、`xcodebuild.log`、`simulator-launch.log`、`simulator-app.log` 和 `DesertFrontline.xcresult` 均存在。
- artifact 含 24 张项目专属 PNG，24 次 launch 均完成截图并在截图后确认进程存活；全部 PNG 为 `1206x2622`、8-bit RGBA，24 个 SHA-256 均唯一。日志未发现 crash、fatal error、SIGABRT、watchdog 或异常终止；UIKit focus / AppIntents 缺失等系统提示不影响结论。
- 目视确认 `simulator-map-terrain.png`、`simulator-naval-salvo.png`、`simulator-carrier-strike.png`、`simulator-coastal-battery.png` 和 `simulator-naval-damage.png` 中艏波、近 / 远段尾流、泡沫边和舰艉扰流与舰体、双炮线、航母甲板 / strike、岸防反馈、ASW HIT、Submarine 低透明细节和 HUD / 小地图同时可读；没有看到新航迹遮挡舰体或泄露未知潜艇位置。固定 capture 只证明静态构图、层级、generic build 和启动存活，不外推普通模式连续航行时序、真实触控或长时间性能。
- 本轮按规则未运行本地 Xcode build、本地 simulator、`simctl` 或本地玩法探针；本机只运行了工作树 / diff 轻量检查、准确 artifact 下载、ZIP / manifest / JUnit / 日志 / PNG 核对和重点截图目视复核，验收账号确认为 `Altman-sam114`。

遗留事项：

- 本记录提交后还需核对该日志提交对应的最新 `origin/main` Actions artifact，确认文档闭环；总目标仍未完成。下一轮继续从海空 / UI、海岸交战反馈或地图细节中选择范围有限的增量，并优先复用现有云端 24 张探针。

### v5.25 / 航母对空拦截反馈云端验收

日期：2026-08-20

验收结论：通过

- `GameScene.swift` 在共享 `fire(attacker:target:)` 已接受攻击路径中增加 Carrier -> `.air` 的纯视觉分支：玩家已知 Carrier 先显示 `CV INTERCEPT` 甲板脉冲，再复用既有舰载战斗机飞行和 `showGuidedMissileTrail(...)` 生成短时拦截光迹；后续既有 `showAirMissileImpact(...)` 入口扩展到 Carrier，显示空中命中环。`attackerKnownToPlayer` 与目标 `target.faction == .player || isKnownToFaction(target, observer: .player)` 门槛保持来源 / 目标认知边界，未知敌方 Carrier 或未知空中目标不会通过该分支泄露。
- 新分支只创建 `effectsLayer` 的短生命周期节点：甲板脉冲、舰载机、光迹 / 弹体和空中命中环分别沿现有 helper 的 fade / remove 链清理；没有新增实体、永久舰载机、每帧战斗循环或平行攻击入口。`restartSkirmish()` 仍通过 `effectsLayer.removeAllChildren()` 清理效果。
- `EntityKind.canAttack` 中 Carrier 的空中目标能力、`updateCombat` 的目标合法性 / 认知 / 射程 / 冷却和 `fire` 的伤害结算保持原状；`target.hp`、伤害倍数、攻击计时、AI 选敌 / 护航、生产、战争迷雾、胜负、重开和潜艇隐身 / 声呐链路没有被视觉分支改写。`README.md`、`md/flow/flow.md` 和 `md/flow/flowchart.md` 已同步，未增加第 25 个探针或外部素材。

验证结果：

- 实现提交：`91a15d45e476707eb8b7142469e173539c1f65e2`，commit subject 为 `v5.25: 增加航母对空拦截反馈`。验收时本地 `main`、`origin/main`、GitHub `main` 和 Actions head 均为该 SHA；活动 GitHub 账号确认为 `Altman-sam114`。
- 实现 GitHub Actions run：`32288555289`，attempt `1`，job `96183794080`，结论 `success`；run head 为 `91a15d45e476707eb8b7142469e173539c1f65e2`。artifact ID `9379213570`，名称 `desert-frontline-ci-v5.25-main-91a15d45e476-run32288555289-attempt1`，缓存于 `/private/tmp/desert-frontline-c-review-32288555289/`，未加密且保留未删除。
- 官方 artifact ZIP `/private/tmp/desert-frontline-c-review-32288555289/desert-frontline-ci-v5.25-main-91a15d45e476-run32288555289-attempt1.zip` 大小 `32977859` bytes；GitHub API digest 与本地 SHA-256 均为 `c723034581592ee65ea879dbbe51648338552ebad0ab5151a3a1b5bd02b5ca78`。`unzip -t` 通过，ZIP 共 40 个条目且压缩数据无错误；manifest 报告文件 27 项全部存在，包含 `DesertFrontline.xcresult`、build / launch / app 日志和失败摘要。
- manifest 与本地 `main`、`origin/main`、Actions head 完全匹配，记录 `branch=main`、`commitSha=91a15d45e476707eb8b7142469e173539c1f65e2`、`runId=32288555289`、`runAttempt=1`、`version=v5.25`、`destination=generic/platform=iOS`；static checks、project lint、generic iOS build、simulator launch 全部为 `success`。JUnit 为 4 项 CI 检查、0 failures、1 skipped；唯一 skipped 是当前项目没有 XCTest target。`xcodebuild.log` 含 `** BUILD SUCCEEDED **`，project lint 为 `OK`，静态检查无输出即通过。
- simulator launch log 记录 24 次独立启动、24 个截图路径和 24 次截图后进程仍存活；app / launch 日志未发现 crash、fatal error、SIGABRT、watchdog、未捕获异常或进程提前退出。日志中的 UIKit / SpriteKit focus、background assertion、drawable 和网络系统提示属于云端运行时噪声，不构成 App 崩溃。
- manifest 与解压目录均核对出同一组 24 张项目 PNG；ZIP 也含 24 个 PNG 条目。全部文件均为 `1206x2622`、`8-bit/color RGBA`、`non-interlaced`，24 张均通过 `sips` 解码检查。SHA-256 如下：`simulator-carrier-strike.png` `975ccb2745b9865c453c308a771e5835d4c6c0245c52c47cbfcb2ed06cb52fc2`；`simulator-coastal-battery.png` `13cf12c8db539f1eafedc780c31a6fffe761fe959c5855ee78b9ee3a9deb543f`；`simulator-combat-ui.png` `d32ac6862e94f21208568d3f35612550ed8c145b63c83cac62f9a398abd82dd6`；`simulator-command-attack-move.png` `6b14e6442bde714b30d85d67f8051db2169cca56b7e72f67d9bbb0bbfbe9eac1`；`simulator-command-attack-target.png` `b2f477d1a6139dbeb8d6af3c1fb56a26533a35e954aae3d201d62d7f4063f7b0`；`simulator-command-move.png` `b5e58ee7adee11eb6c06811140896cfae4393354d0f3e366982e0aa61bcc0759`；`simulator-damage-state.png` `754b9af756671d5193245bfadec456ecb5da601156a1c3090c9798c37f604f0f`；`simulator-enemy-touch-assist.png` `d2cc697d11584f4bca6cd8eb2717c6674c882f8293bce88cf410bc07fc6eb7d4`；`simulator-fighter-strike.png` `e726da98838104d0978135e0e9686ce70ba999e5afc321efcf466b14d2ba606c`；`simulator-helicopter-salvo.png` `20018bc418e73617daedd255540af3ee7a056c361fe78bd9a579f9facf63488d`；`simulator-hud-air.png` `796b8d2ea5a214e590654ce507746ebbeb5c2f292e1a0b76e98a6bc5654b0b6e`；`simulator-hud-build.png` `697b1f4d1cfbd86511b6e7a24bb7c24712bce1de90992cf8c6f17580820e31f7`；`simulator-hud-naval.png` `f507317e361672153a733093e034c7232ec4ea08492a37b6498d7a6cc6343943`；`simulator-hud-support.png` `a491d08c8ccef2fdd2a649a3385cc4cb9f18ec9a4e4dacd7199997874d157eb0`；`simulator-incoming-ui.png` `993480250e0fa921cc18a9b17a6764c2418154b3e9b394a41f213aba0641e2d6`；`simulator-land-combat.png` `6aea6e2cb02fdc98c2cbe631894b05ce70af32639c19245952d46883791d22d2`；`simulator-map-terrain.png` `3b5a0f8ad2478fd8110c094bf6718437b8c56f72903bbabdd0839b6f54f2a008`；`simulator-mobile-aa.png` `2ab91e274b70835be93df76e948c09629450f5fd02aa5019bdade1a342efd033`；`simulator-naval-damage.png` `e745678fa555c07c5919d8f7de4b4ffe7088fe601bf3f1b0eeacbee2d807dcc3`；`simulator-naval-salvo.png` `e00550d813c5ac94e55cf5c16b7633f23a7fe6c7d8e5bcfd80fa1f8934186ae7`；`simulator-screenshot.png` `d9470b8a7f1abd0b75074904a194b32b16d7edde0f46a9e86f695eb42ee509fb`；`simulator-selection-cycle.png` `73cf54214176152d7650901ed971c7819586b72e7062a6750baf763cb76cf847`；`simulator-stop-command.png` `5c1fbb5114d4f2372ad9c756630d3cf25e0befa29e025e765eca998279beafc1`；`simulator-target-cycle.png` `908086e6c315d9ec4250798ebc9031323080cf40483aed541bac07bd0d5f18b7`.
- 重点目视核对：`simulator-carrier-strike.png` 仅作为 Carrier -> sea 的三机 / 反舰弹 / 舰体命中基线；`simulator-mobile-aa.png` 显示 mobile AA -> air 的双弹 / 空战命中对照。两图的舰载机、导弹 / 光迹、命中环、舰体 / Fighter、目标面板、HUD 和小地图均可读，未见 v5.25 新分支造成的回归。
- 证据边界：当前固定 24 张 PNG 没有唯一、可追溯的 Carrier -> air 连续动态或真实触控场景；因此本轮不能把 `simulator-carrier-strike.png` 或 `simulator-mobile-aa.png` 冒充 Carrier -> air 直接动态证据。云端 generic build、静态截图、launch/PID 和日志只能证明构建、包完整性、启动稳定性及已有海战 / mobile-AA 空战基线；Carrier -> air 普通模式连续动画时序、真实手指命中、目标移动、重开后的动态清理、真机性能和全部设备表现仍未直接验证。
- 本轮按规则未运行本地 `xcodebuild`、Simulator、`simctl` 或本地玩法探针；只做了云端结果包核对、源码边界审阅、`git diff --check` 和文档检查。用户保留的 `DesertFrontline.xcodeproj/project.pbxproj` Team ID 改动、`md/unity分析/`、v5.23 / v5.24 / v5.25 未跟踪提示词均未触碰。

遗留事项：

- 日志提交后仍需下载并核对该日志提交对应的最新 `origin/main` Actions artifact，确认正式文档闭环；总目标仍未完成。下一轮可在 Agent X 判断后从海空 / UI、Carrier 对空独立 capture、海岸交战反馈或地图细节中选择一个范围有限的增量，并继续优先复用现有 24 张探针。

### v5.26 / 命令条 HUD 命中隔离云端验收

日期：2026-08-20

验收结论：通过

- `GameScene.swift` 将命令条当前可见页签 / 动作的视觉 frame 与语义 hit frame 分离：页签和当前页动作按既有页面 / action 顺序生成独立命中区，宽高至少 `44pt`，以正的 `hitGap` 保持互不重叠；视觉 `SKShapeNode` 尺寸、标题、subtitle、颜色和页面映射不变。
- `hudCommandStripFrame` 仅覆盖底部命令条实际行及其端部安全范围；`touchesBegan(...)` 保持多指 -> 页签 -> 当前页动作 -> 命令条 gap inert -> minimap -> 世界的顺序。gap 分支清理本次触摸起点和相机 / minimap 状态后早退，不调用命令、地图、移动 / 攻击 / 建造 / 支援逻辑，也不清除 pending。
- `HudAction`、`HudPage`、`HudPage.actions`、`handleHudPage(...)` / `handleHudAction(...)`、pending 状态、世界 `26pt` 辅助命中、`touchesMoved` / `touchesEnded`、AI、战争迷雾、战斗、生产、重开和胜负均未被改写。`README.md`、`md/flow/flow.md`、`md/flow/flowchart.md` 已同步；未增加第 25 个探针或外部素材。

验证结果：

- 实现提交：`6577f675ce2138e891fdbf6e80ce9fb3bd88085a`，commit subject 为 `v5.26: 命令条 HUD 命中隔离`。验收时本地 `main`、`origin/main`、GitHub `main` 和 Actions head 均为该 SHA；活动 GitHub 账号确认为 `Altman-sam114`。
- 实现 GitHub Actions run：`32295392725`，attempt `1`，job `96205402358`，结论 `success`；artifact ID `9381433495`，名称 `desert-frontline-ci-v5.26-main-6577f675ce21-run32295392725-attempt1`，缓存于 `/private/tmp/desert-frontline-c-review-32295392725/`，未加密且保留未删除。
- 官方 artifact ZIP `/private/tmp/desert-frontline-c-review-32295392725/artifact-9381433495.zip` 大小 `32867019` bytes；GitHub API digest 与本地 SHA-256 均为 `c4b911f96b3cef49a84a5b0b2629cda56f66c4420870796baaad9ed0702dd87c`。`unzip -tq` 通过，ZIP 共 40 个条目且压缩数据无错误；manifest 报告文件全部存在。
- manifest 与本地 `main`、`origin/main`、Actions head 完全匹配，记录 `branch=main`、`commitSha=6577f675ce2138e891fdbf6e80ce9fb3bd88085a`、`runId=32295392725`、`runAttempt=1`、`version=v5.26`、`destination=generic/platform=iOS`；static checks、project lint、generic iOS build、simulator launch 全部为 `success`。JUnit 为 4 项 CI 检查、0 failures、1 skipped；唯一 skipped 是当前项目没有 XCTest target。`xcodebuild.log` 含 `** BUILD SUCCEEDED **`，project lint 为 `OK`，静态检查无输出即通过。
- simulator launch log 记录 24 次独立启动、24 个截图路径和 24 次截图后对应 PID 仍存活；app / launch 日志未发现 crash、fatal error、SIGABRT、watchdog、未捕获异常或进程提前退出。重复的 UIKit / SpriteKit focus、drawable、background 和 `getpwuid_r` 系统提示不构成 App 崩溃。
- manifest、解压目录和 ZIP 均核对出同一组 24 张项目 PNG；全部为 `1206x2622`、`8-bit/color RGBA`、`non-interlaced`，通过 PNG 结构 / 解码检查，且每张均位于对应 launch 截图后 PID 存活记录之后。SHA-256 如下：`simulator-carrier-strike.png` `fb30e5561ec3a56088e9520c4d7e967b5634d1084c1d3dc5c756ae75ff6417a0`；`simulator-coastal-battery.png` `b0ecf4528554ad5f5e7a45a413e591b65fa3374471c28ff5568cb50ddbfdcbf0`；`simulator-combat-ui.png` `70131420a310d87a816289033cdaed4c18618e233f4ed8239c133c46222db4db`；`simulator-command-attack-move.png` `6b28b90456b27e3fc69a3c6a94efe02d1988c0ac8c0f02f09e6b13ffac6c8150`；`simulator-command-attack-target.png` `76e08af5893cf9011813934f7ad781c858191b6f429b5f212cf998bb586a5b41`；`simulator-command-move.png` `fc3b0aac8fd0b37e4d88368b0c7be46f0ab867b58fc8ea85575961ba557d7c28`；`simulator-damage-state.png` `98a7b81f61ebc8bed5a949212631252888395fd04623c05b496c21d4c17fd892`；`simulator-enemy-touch-assist.png` `4337be2b2bd80d0231397d2aeef2da8bf3fa174673dd6ac7e7f03ca1552cf10d`；`simulator-fighter-strike.png` `a513b472bcf0e315b87c02749d32466ca2c250dad25458f3c6ca851466c3053d`；`simulator-helicopter-salvo.png` `e258b66b09aeb0b28bcec12b79364d98ad0ae20fe761a87ce9721e2ec4b6340d`；`simulator-hud-air.png` `1bea1fc392a862016d1df3564312858eb46261324376c1ae8fa0d0b96af09ac2`；`simulator-hud-build.png` `91b744f6bc7546089249edd7150d14244853b96a4d520b4e449beff765ab5219`；`simulator-hud-naval.png` `645dfb5b1fcc3ddc3433083519d2b4073fdb2205c52438eb35286d6888e8b8ac`；`simulator-hud-support.png` `bac0a759ecdd740e786a04c44c4fb7a2bbb360280dfe29cd90e53690f753dd4a`；`simulator-incoming-ui.png` `d3bfe9a3a802ba609de0ae27ad014185e09c4e37991c8220edf463c08863f77e`；`simulator-land-combat.png` `dab6d0af9c7aa7eebee59d286953e6d7420f372f0549b895dfbcb9af16308805`；`simulator-map-terrain.png` `290f234e59e6a15e76e1ab12146da71b7d4b1a3afc8a429ef41ec9efa931ea40`；`simulator-mobile-aa.png` `857c10d042d8df54baf2138111560065bd4163f1eb935dafc2a0058eae419ed4`；`simulator-naval-damage.png` `7bcfbb5c0f10429dbfb5314a356b9982898c6f895c6d1902dc3c8d8294fd61c0`；`simulator-naval-salvo.png` `777483736f85a14ca92963b9d2f73a30bcc9585ca50a9b0077c13b527416b7f7`；`simulator-screenshot.png` `8936db670d5eba1fb850d0eedb267201ef83ec4726ef4225bd50994bff2f8183`；`simulator-selection-cycle.png` `b9dc458b4f880738ac8b96abf615c11a0b6d224bb10df6d412aee225ee5c81ed`；`simulator-stop-command.png` `d138434180161187fce0cd7e8df9a8ebc93d8eabae5bc5846b14d31ee63c17f9`；`simulator-target-cycle.png` `9459da96c00ad57b6f1c61c12d67dfd436e3fa76c8edc7091ecd33ddb2ce1887`。
- 目视核对 `simulator-screenshot.png`、`simulator-hud-air.png`、`simulator-hud-support.png` 和 `simulator-map-terrain.png` 的单排页签 / 动作、视觉间隙、页面高亮、任务 / 选择面板、小地图和地图构图；未见命令条裁切、视觉按钮放大、HUD 遮挡或既有场景污染。其余 20 张 PNG 完成文件名、解码、尺寸 / 格式、manifest 归属和截图后 PID 关联核对。
- 证据边界：固定 24 张 PNG、云端 generic build、静态截图、launch/PID、JUnit、日志和 result bundle 只能证明构建、包完整性、启动稳定性及固定窗口的静态 HUD / 世界回归；不能证明真实手指命中率、gap 误触已由 CI 直接证明、任意窄屏 / 短高度、多指手势、连续交互、长时间运行、真机触控手感或设备性能。
- 本轮按规则未运行本地 `xcodebuild`、Simulator、`simctl` 或本地 UI / 玩法探针；只做了云端结果包核对、源码边界审阅、artifact ZIP 完整性、PNG 解码 / 目视复核、`git diff --check` 和文档检查。用户保留的 `DesertFrontline.xcodeproj/project.pbxproj` Team ID 改动、`md/unity分析/`、v5.23 / v5.24 / v5.25 / v5.26 未跟踪提示词均未触碰。

遗留事项：

- 日志提交后仍需下载并核对该日志提交对应的最新 `origin/main` Actions artifact，确认正式文档闭环；真实触控、gap 误触、任意窄屏 / 短高度、多指和长时间动态行为仍需后续人工设备或模拟器检查。
- 当前没有独立 XCTest target；总目标仍未完成。下一轮可在 Agent X 判断后从海空 / UI、造船厂 / Carrier 模型、海岸地物或地图细节中选择一个范围有限的增量，并继续优先复用现有 24 张探针。

### v5.27 / 沙地沿岸潮痕与漂砾微层云端验收

日期：2026-08-20

验收结论：通过

- `GameScene.swift` 只在 `addLandShorelineDetails(for:terrain:at:)` 的 `.sand` 分支增加潮痕与漂砾：真实四方向 `landShorelineEdges(for:)` 经过 `terrainDetailHash(for:)`、`skirmishSeed` 和 `edge.index` 的确定性门槛，每个 sand tile 最多一条短平行潮痕和一个小型漂砾；潮痕端点、stroke 和漂砾的内缩 / 局部偏移均留在当前 tile 内，低对比、低密度且不形成连续边框。新节点只进入 `mapNode`，低于 scenery 并自然受 `fogLayer` 覆盖，由 `drawMap()` / `restartSkirmish()` 既有清理和重建路径管理。
- `.oil` 的湿沙唇 / 高光、`.ridge` 的暗礁线 / 碎片以及道路无陆地岸线装饰的既有行为保持不变；没有改动 `Terrain`、`isPassable`、`isCoastal`、寻路、AI、实体、战斗、生产、触摸、HUD、小地图、战争迷雾、胜负、任务、重开玩法状态或 CI workflow。
- `README.md`、`md/flow/flow.md`、`md/flow/flowchart.md`、`md/test/test.md` 只同步了静态地图事实、一次性 `mapNode` 数据流和复用 24 张 PNG 的验收边界；未将固定截图扩大为所有 seed、动态重开、实时移动、真实触控、AI 或性能证据。

验证结果：

- 实现提交：`5b13332e56057c237042ded5f0b9c15044c3f8e0`，commit subject 为 `v5.27: 沙地沿岸潮痕与漂砾微层`。验收时本地 `main`、`origin/main`、GitHub `main` 和实现 run head 均为该 SHA；活动 GitHub 账号确认为 `Altman-sam114`。
- 实现 GitHub Actions run：`32302550177`，attempt `1`，job `96228164164`，conclusion `success`；artifact ID `9383897635`，名称 `desert-frontline-ci-v5.27-main-5b13332e5605-run32302550177-attempt1`，缓存于 `/private/tmp/desert-frontline-c-review-32302550177/`，未加密且保留未删除。
- 官方 artifact ZIP `/private/tmp/desert-frontline-c-review-32302550177/desert-frontline-ci-v5.27-run32302550177-attempt1.zip` 大小 `32880765` bytes；GitHub API digest 与本地 SHA-256 均为 `bfbb07b74260ae9f9846f49f4572cc2f89a9dd3adf1b07e7b2cf16faedc55866`。`unzip -t`、ZIP CRC 和逐条压缩数据检查通过，ZIP 共 40 个条目且无错误。
- manifest 与本地 `main`、`origin/main`、GitHub Actions head 完全匹配，记录 `branch=main`、`commitSha=5b13332e56057c237042ded5f0b9c15044c3f8e0`、`runId=32302550177`、`runAttempt=1`、`version=v5.27`、`destination=generic/platform=iOS`；`staticChecksOutcome`、`projectLintOutcome`、`buildOutcome`、`simulatorLaunchOutcome` 均为 `success`，`testOutcome=skipped` 仅因当前项目没有 XCTest target。`xcodebuild.log` 含 `** BUILD SUCCEEDED **`，`project-lint.log` 为 `OK`，`static-checks.log` 为空但对应静态检查 step 与 manifest 均成功；`ci-failure-summary.md`、`simulator-launch.log`、`simulator-app.log` 和 `DesertFrontline.xcresult` 均来自同一 run，xcresult `Info.plist` 可读且 lint 通过。
- simulator launch log 记录 24 次独立启动、24 个截图路径和 24 次截图后对应 PID 仍存活；app / launch 日志未发现 crash、fatal error、SIGABRT、watchdog、未捕获异常或进程提前退出。重复的 UIKit / SpriteKit focus、drawable、background、XCTTargetBootstrap 与 `getpwuid_r` 系统提示不构成 App 崩溃。
- manifest、解压目录和 ZIP 均核对出同一组 24 张 PNG：`simulator-screenshot.png`、`simulator-hud-build.png`、`simulator-hud-air.png`、`simulator-hud-naval.png`、`simulator-hud-support.png`、`simulator-command-move.png`、`simulator-command-attack-move.png`、`simulator-command-attack-target.png`、`simulator-land-combat.png`、`simulator-map-terrain.png`、`simulator-combat-ui.png`、`simulator-incoming-ui.png`、`simulator-naval-salvo.png`、`simulator-coastal-battery.png`、`simulator-carrier-strike.png`、`simulator-mobile-aa.png`、`simulator-fighter-strike.png`、`simulator-helicopter-salvo.png`、`simulator-damage-state.png`、`simulator-stop-command.png`、`simulator-target-cycle.png`、`simulator-selection-cycle.png`、`simulator-enemy-touch-assist.png`、`simulator-naval-damage.png`。全部成功解码为 `1206x2622`、RGBA、非空 PNG；ZIP 内逐图解码和 CRC 检查均通过，且每张均能关联到对应截图后 PID 记录。
- 重点目视核对 `simulator-map-terrain.png`：真实水邻 sand tile 的潮痕为低密度、短小、断续、沿岸平行线，漂砾小且靠近湿边，没有跨接缝、侵入水侧、道路或形成连续边框；浅水 / wash / foam、沙丘、油田、Ridge、道路、scenery、海岸和小地图仍清晰。`simulator-coastal-battery.png`、`simulator-naval-salvo.png`、`simulator-carrier-strike.png`、`simulator-naval-damage.png` 中岸防炮、舰体、舰炮 / 舰载机、命中反馈、战损、Submarine / ASW HIT、水沫和迷雾边界优先可读；其余 20 张 PNG 的 HUD、生产、支援、陆空模型、命令 marker 和非海岸地图没有新装饰污染。
- 本轮按规则未运行本地 `xcodebuild`、Simulator、`simctl` 或本地探针；只做了文档必需的 `git diff --check`、云端结果包核对、源码边界审阅、artifact ZIP 完整性、PNG 解码 / 目视复核和 `xcresult` 元数据检查。用户保留的 `DesertFrontline.xcodeproj/project.pbxproj` Team ID 改动、`md/unity分析/`、v5.23 / v5.24 / v5.25 / v5.26 / v5.27 未跟踪提示词均未触碰。

证据边界与遗留事项：

- 固定 24 张 PNG、云端 generic iOS build、静态截图、launch/PID、JUnit、日志、manifest、ZIP 和 result bundle 只能证明本次 commit 的 artifact 完整性、构建 / 启动稳定性及固定窗口的静态地图层级与回归；不能证明所有 `skirmishSeed` 的分布、动态 `SKRM` 重开、实时移动、真实触控、AI、连续战斗、海陆通行或真机长期性能。
- 日志提交后仍需下载并核对该日志提交对应的最新 `origin/main` Actions artifact，完成正式日志闭环；当前没有独立 XCTest target，总目标仍未完成。

### v5.27 / 日志闭环版本元数据修正

日期：2026-08-20

- 上一日志提交 `1a75a12227665280be451894903ca54aa8d4a4dc` 的内容和实现验收记录保持不变，但其 subject 为 `docs: record v5.27 cloud acceptance`，CI 按 subject 冒号前缀生成的日志 artifact manifest 因此记录为 `version=unversioned`，不满足 v5.27 闭环门槛。
- 本次仅追加这条真实元数据说明并以 `v5.27:` 开头提交，未修改 `GameScene.swift`、实现文档、CI workflow 或用户工作树文件；新的准确 Actions artifact 仍须在 push 后按同一 run 核对，核对完成前不宣称日志闭环通过。

### v5.28 / 造船厂坞区模型细化云端验收

日期：2026-08-20

验收结论：通过

- `GameScene.swift` 只在 `addStructureBody(for:to:)` 的 `.shipyard` 分支，在既有 dock / crane 内增加两条短内轨、三处低矮龙骨支架、一段窄内侧码头边缘和三个小系泊标记。几何全部直接挂在既有实体 `base`，使用静态 SpriteKit shape 和既有颜色；没有新增状态、helper、动画、随机、每帧创建、效果层或外部素材，也没有改变 `EntityKind.shipyard.footprint`、碰撞、施工、生产、rally、AI、海岸合法性、fog、死亡或 `SKRM` 重开链路。
- `README.md`、`md/flow/flow.md`、`md/flow/flowchart.md`、`md/test/test.md` 与 v5.28 提示词已同步；用户未提交的 `DesertFrontline.xcodeproj/project.pbxproj` Team ID 修改、`md/unity分析/` 和 v5.23–v5.28 未跟踪提示词均保持未触碰。

验证结果：

- 实现提交：`0e5cb6c621d1cd93cfd8224b4ba32d20c07fca2e`，commit subject 为 `v5.28: 造船厂坞区模型细化`；验收时本地 `main`、`origin/main`、GitHub `main` 和 Actions head 均为该 SHA，活动账号为 `Altman-sam114`。
- 首次 run `32310608461` attempt `1` 的 artifact `9386508101` 未被接受：其 `simulator-land-combat.png` 只有 `68332` bytes，目视为白底加顶部黑色胶囊，没有地图、单位或战斗 HUD；同一 artifact 的其他截图正常。对比 v5.27 日志闭环 run `32305507552` 中另一张首发截图也出现过 `67 KB` 白屏，且 v5.28 Swift diff 只涉及 Shipyard 分支，因此判定为单张云端 capture 时序波动，不把它冒充视觉通过。
- 同一 commit 重跑后的准确 Actions run：`32310608461`、attempt `2`、job `96259174161`，conclusion `success`；artifact ID `9387320732`，名称 `desert-frontline-ci-v5.28-main-0e5cb6c621d1-run32310608461-attempt2`，缓存于 `/private/tmp/desert-frontline-c-review-32310608461/attempt2/`。官方未加密 ZIP `/private/tmp/desert-frontline-c-review-32310608461/attempt2/artifact-9387320732.zip` 大小 `32928714` bytes，SHA-256 为 `250f5cbd24b841a1f554145fe1e1cd1d64a66d38e0b900678cac92a921ee41c1`，`unzip -t` 通过并含 40 个文件。
- attempt 2 manifest 与 `main`、`origin/main`、Actions head 完全匹配，记录 `branch=main`、`commitSha=0e5cb6c621d1cd93cfd8224b4ba32d20c07fca2e`、`runId=32310608461`、`runAttempt=2`、`version=v5.28`、`destination=generic/platform=iOS`；static checks、project lint、generic iOS build、simulator launch 全部为 `success`。JUnit 为 4 项 CI 检查、0 failures、1 skipped；唯一 skipped 是当前项目没有 XCTest target。`xcodebuild.log` 含 `** BUILD SUCCEEDED **`，project lint 为 `OK`，`ci-failure-summary.md`、`simulator-launch.log`、`simulator-app.log` 和 `DesertFrontline.xcresult` 均来自同一 attempt。
- simulator launch log 记录 24 次独立启动、24 张截图及截图后 PID 仍存活；app / launch 日志未发现 crash、fatal error、SIGABRT、watchdog、未捕获异常或进程提前退出。重复的 UIKit / SpriteKit focus 与 `getpwuid_r` 系统提示不构成 App 崩溃。
- manifest、解压目录和 ZIP 均核对出同一组 24 张 PNG；全部为 `1206x2622`、`8-bit/color RGBA`、`non-interlaced`，24 个 SHA-256 均唯一，文件大小范围为 `1092072–1613083` bytes。哈希如下：`simulator-carrier-strike.png` `a3a8bcf33c6b90802cc69c8f1b55d0501d81b8e55a050899d6018fae425f456e`；`simulator-coastal-battery.png` `40122676c903ad695650921d412d26a837b4150f9224c4fd90e6598ee8e99e81`；`simulator-combat-ui.png` `d301443d99e10011f5572b6666366665fee8b8d662c6a3eace32a01d195389b9`；`simulator-command-attack-move.png` `ba3c7c448cb7232079e5afa4a7f63f3048062dfef6e12c33c72b018ef7faa8f3`；`simulator-command-attack-target.png` `f35ce3eaa9614e814397b918947dd95fb12281137ac57f06363b5a5c900f1d45`；`simulator-command-move.png` `980ee17e93f58767b3815792f682dcf656db8724cd5902ba1874f6b956fd66d9`；`simulator-damage-state.png` `1bf32f0ec507fc140db6774e3389e35980691da26ef227bb715663c358e7013c`；`simulator-enemy-touch-assist.png` `d3ca9726fd6dbc6288598be9e74ca3a6dd615127b666acb4a9d7ae2e58d435a7`；`simulator-fighter-strike.png` `794aa006555d710a7adb59c71cedd3c173e2cfecc1b93f06b5e7dceba38136a4`；`simulator-helicopter-salvo.png` `e72ffcf3cb182a8438535cbf40e64c93425645f4a380be19893be4717b78bc1e`；`simulator-hud-air.png` `93a20eaa0e9ce3228532126e4a610e2a0e1c17650a5076c611c9d976aefa00fd`；`simulator-hud-build.png` `3d9fa017b345a08aadd15b4f947fa3ef447a55fb091a36f28cbfdfedda580e2c`；`simulator-hud-naval.png` `71c2b4f64f975dd361722ce4cb332ecacdd6e2c84acc848869933788bc4f755b`；`simulator-hud-support.png` `2d01bfd867ac9edf015c57133dcac577c7360d7b477062e19aaacc6dc3006b16`；`simulator-incoming-ui.png` `59f19bb7889ca4017ed61b28788f7937b5498575bc36d13250166461fb8179bc`；`simulator-land-combat.png` `b1df8b608f08c5f83911cb462c2b512783cfd57f8a98c14e82026956376b8ccf`；`simulator-map-terrain.png` `080dcf0b34313b18b7183c565068275024a0dc70a5c900868a2603ce6b0c2899`；`simulator-mobile-aa.png` `a855328023eb1d79071da3b08f6d81b2c3025650aebe297e8b92d5e421f50130`；`simulator-naval-damage.png` `5f2bb0b882fb7332eb6194eb885c80c03db1f25c30ec75f0b97d8b8767d7b7c2`；`simulator-naval-salvo.png` `aea4c357772db20bf50d6415c684b537b7d0508b45f8624f6b132c1f3cd536b7`；`simulator-screenshot.png` `96b2faad0d8005a5c9b7d0a155b7706aa5c40be7247af8a044773f63b028bfb5`；`simulator-selection-cycle.png` `b5ee0584c67ebcd97fd62bbfb9a4a9502c4c2af4b11cb17bdf5595373a4f8264`；`simulator-stop-command.png` `672c0176db9ac0b03eca47ba177228cade0976fdebc8ee6fead633997c61806d`；`simulator-target-cycle.png` `f8ace9a4988067f2b0b83388c1e6b7386b326148ecac0b0d124b41c7a78f4f17`。
- 目视确认 attempt 2 的 `simulator-land-combat.png` 已恢复完整陆战地图、单位、交战线、HUD 和小地图；`simulator-coastal-battery.png` 为主 Shipyard 证据，放大核对可见两条内轨、三处支架、窄内侧码头边缘和三个系泊点，均低对比且留在原 dock / crane 包络内。`simulator-map-terrain.png` 未见 Shipyard 污染浅水、泡沫、道路、地形或小地图；`simulator-naval-salvo.png`、`simulator-carrier-strike.png`、`simulator-naval-damage.png`、`simulator-hud-build.png` 与其余 20 张 PNG 未见海战、战损、HUD、迷雾或非 Shipyard 场景回归。
- 本轮按规则未运行本地 `xcodebuild`、Simulator、`simctl` 或本地玩法探针；本机只运行了 artifact 完整性、PNG 解码 / 哈希、源码边界审阅、`git diff --check` 和云端证据核对。

证据边界与遗留事项：

- attempt 2 的固定 24 张 PNG、generic build、launch/PID、JUnit、manifest、日志、ZIP 和 result bundle 证明了本次 commit 的静态模型层级、构建、artifact 完整性与启动稳定性；不能外推真实生产队列、rally、施工进度、fog 进出、实体死亡、`SKRM` 动态重建、真实触控、全部 seed、连续海战或真机性能。
- 首次 attempt 1 白屏 artifact 保留在 `/private/tmp/desert-frontline-c-review-32310608461/`，未用于验收；后续若需修改 CI capture 时序，应另立范围明确的测试维护任务。总目标仍未完成，下一轮从海空 / UI、Carrier / Shipyard 模型、海岸交战反馈或地图细节中选择一个有限增量，并继续优先复用现有 24 张探针。

### v5.29 / 航母飞行甲板作业细节云端验收

日期：2026-08-23

验收结论：通过

- `GameScene.swift` 只在 `.carrier` 模型分支的既有飞行甲板内增加两条 `34 x 0.7`、旋转 `0.18`、`zPosition=4` 的低对比作业轨，以及一段 `0.9 x 6.1`、同角度同层级的安全 / 拦阻边线；三段静态几何直接挂在实体 `base`，没有新增弹射、拦阻或甲板作业玩法状态。
- 既有动态甲板仍只有三个停机位，`carrierDeckAircraftNode.zPosition=6`，继续高于新增静态线；没有增加第四停机位、飞机、生产队列、动画、随机、每帧分配或外部素材，也没有改变 Carrier footprint、移动、攻击、生产、护航、AI、HUD、fog、死亡和 `SKRM` 重开链路。
- `README.md`、`md/flow/flow.md`、`md/flow/flowchart.md`、`md/test/test.md` 与 v5.29 提示词已同步；用户未提交的 `DesertFrontline.xcodeproj/project.pbxproj` Team ID 修改、`md/unity分析/` 和 v5.23–v5.29 未跟踪提示词均保持未触碰。

验证结果：

- 实现提交：`049fc1c457525b2b4688c689cbc3c5daa66cd6d0`，commit subject 为 `v5.29: 航母飞行甲板作业细节`；验收时本地 `main`、`origin/main`、GitHub `main` 和 Actions head 均为该 SHA，活动 GitHub 账号确认为 `Altman-sam114`。
- GitHub Actions run：`32440095791`，attempt `1`，job `96648898277`，conclusion `success`；artifact ID `9432296797`，名称 `desert-frontline-ci-v5.29-main-049fc1c45752-run32440095791-attempt1`，API 大小 `32950354` bytes，缓存于 `/private/tmp/desert-frontline-c-review-32440095791/` 并保留未删除。官方未加密 ZIP `/private/tmp/desert-frontline-c-review-32440095791/artifact-9432296797.zip` 的 GitHub API digest 与本地 SHA-256 均为 `cea2b1e46fd365d951e2a04addb0c3b36626435ede08a363c42bdead4c0ee2c7`；`unzip -t` 通过，共 40 个条目。
- manifest 与 `main`、`origin/main`、Actions head 完全匹配，记录 `branch=main`、`commitSha=049fc1c457525b2b4688c689cbc3c5daa66cd6d0`、`runId=32440095791`、`runAttempt=1`、`version=v5.29`、`destination=generic/platform=iOS`；static checks、project lint、generic iOS build、simulator launch 均为 `success`，`xcodebuild.log` 含 `** BUILD SUCCEEDED **`。JUnit 记录 4 项 CI 检查、0 failures、1 skipped；唯一 skipped 是当前项目没有 XCTest target，manifest 因此准确记录 `testOutcome=skipped`。必需日志、失败摘要和 `DesertFrontline.xcresult` 均存在。
- simulator launch log 记录 24 次独立启动、24 张截图以及每次截图后对应 PID 仍存活；24 张 PNG 全部为 `1206x2622`、8-bit RGBA，24 个 SHA-256 均唯一，文件大小范围为 `1092517–1613375` bytes，未见白屏、空图或明显视觉回归。app / launch 日志虽含既有 UIKit focus Error 级噪声、`SKView: no drawables`、AppIntents metadata warning 与 `getpwuid_r` 提示，但未发现 crash、fatal error、SIGABRT、watchdog 或进程提前退出。
- 主证据 `simulator-carrier-strike.png` 的 SHA-256 为 `781b232d725f39d69d3858998d0965a9aeec69c63e800ddef926a55c86c7a0a5`；目视确认新增双作业轨和安全 / 拦阻边线保持在飞行甲板包络内，不遮挡三个动态停机位、舰载机、反舰导弹、烟迹、水面命中、舰体、护航圈或 HUD。`simulator-coastal-battery.png`、`simulator-naval-salvo.png`、`simulator-naval-damage.png`、`simulator-hud-naval.png` 及其余 19 张截图未见 Carrier 细节污染海战、岸防、地图、HUD、陆战、空战、命令 marker 或 fog 层级。
- 本轮按规则未运行本地 `xcodebuild`、Simulator、`simctl` 或本地玩法探针；本机只做了源码边界审阅、Git 同步、文档轻量检查、官方 artifact / ZIP 完整性、日志、PNG 解码 / 哈希和截图目视复核。

证据边界与遗留事项：

- 固定 24 张 PNG、generic iOS build、launch/PID、JUnit、manifest、日志、ZIP 和 result bundle 只能证明本次实现提交的静态模型层级、构建、artifact 完整性与固定场景启动稳定性；不能证明真实触控、动态生产 / 队列、fog 进出、实体死亡、`SKRM` 重开、连续战斗、Reduce Motion、全部 seed 或真机长期性能。
- 本记录提交并 push 后仍须下载并核对该日志提交对应的最新 `origin/main` v5.29 Actions artifact；第二个 artifact 通过前不宣称 v5.29 正式闭环完成。当前没有独立 XCTest target，总目标仍未完成。

### v5.30 / 战斗机对空双导弹反馈云端验收

日期：2026-08-23

验收结论：实现提交通过；正式日志闭环待本记录提交后的第二个 artifact 复核

- `GameScene.swift` 将 Fighter -> `.air` 的来源视觉收口到窄 helper `showFighterAirMissileSalvo(...)`：从两个对称翼下点调用两次既有 `showGuidedMissileTrail(...)`，第二枚纯视觉导弹延迟 `0.055s`；`prepareCIAirCaptureScene()` 复用同一 helper 的 `persistent=true` 路径，一次生成完整双轨 / 双弹固定构图。
- 运行时同时要求 `attackerKnownToPlayer` 成立，且空中目标为玩家单位或通过 `isKnownToFaction(..., observer: .player)` 对玩家已知；任一 fog 认知门槛失败均不创建 Fighter 对空来源轨迹，也不会回落到 generic 单弹。未知 Red Fighter 不会通过弹体或烟 / 光轨泄露来源。
- 双导弹只增加视觉节点，不调用 `fire(...)`、不写 HP 或创建第二命中；统一攻击链仍只执行一次 `target.hp -=`、最多一次 damage floater、一次 `showAirMissileImpact(...)` 以及一次击杀 / XP 判定。底层 `showProjectile(...)`、`showGuidedMissileTrail(...)` 和 SAM Site、AA Truck、Carrier intercept、Fighter 对水面 / 建筑 / Submarine、Helicopter 路径均未修改。
- 实现提交同步更新了 `README.md`、`md/flow/flow.md`、`md/flow/flowchart.md` 和 `md/test/test.md`；用户未提交的 `DesertFrontline.xcodeproj/project.pbxproj` Team ID 修改、`md/unity分析/` 和 v5.23–v5.30 未跟踪提示词均保持未触碰。

验证结果：

- 实现提交：`fb52f048c4a41779cf59eeb05e99a66c36dc2249`，commit subject 为 `v5.30: 战斗机对空双导弹反馈`；验收时本地 `main`、`origin/main`、GitHub `main` 和 Actions head 均为该 SHA，run actor / triggering actor 与活动 GitHub 账号均为 `Altman-sam114`。
- GitHub Actions run：`32630247908`，attempt `1`，job `97171830219`，conclusion `success`；artifact ID `9491038664`，名称 `desert-frontline-ci-v5.30-main-fb52f048c4a4-run32630247908-attempt1`，API 大小 `33119247` bytes。解压内容缓存于 `/private/tmp/desert-frontline-c-review-32630247908/extracted/`，官方未加密 ZIP 保留于 `/private/tmp/desert-frontline-c-review-32630247908/artifact-9491038664.zip`；GitHub API digest 与本地 ZIP SHA-256 均为 `70d247348d7aa0641704c9e176beb46d921800ff50145a6dbd4eb924bcf67b9d`，`unzip -t` 通过，共 40 个条目，artifact 未删除。
- manifest 与 `main`、`origin/main`、Actions head 完全匹配，记录 `branch=main`、`commitSha=fb52f048c4a41779cf59eeb05e99a66c36dc2249`、`runId=32630247908`、`runAttempt=1`、`version=v5.30`、`destination=generic/platform=iOS`；static checks、project lint、generic iOS build、simulator launch 均为 `success`，`xcodebuild.log` 含 `** BUILD SUCCEEDED **`。JUnit 准确记录 4 项 CI 检查、0 failures，另有一个 `xctest` testcase 因当前无 XCTest target skipped，manifest 因此记录 `testOutcome=skipped`，不将其表述为“全部测试通过”。
- `ci-artifact-manifest.json`、`junit.xml`、`ci-failure-summary.md`、`xcodebuild.log`、`simulator-launch.log`、`simulator-app.log` 和 `DesertFrontline.xcresult` 均存在；result bundle 约 `40K`，`Info.plist` 可读且 lint 通过，根数据文件非空。验收机没有可用的 `xcresulttool`，因此未对 result bundle 做本地语义展开；该环境限制不改变云端 build、manifest、JUnit 和日志事实。
- simulator launch log 记录 24 次独立启动、24 张截图以及每次截图后对应 PID 仍存活。24 张 PNG 全部为 `1206x2622`、8-bit RGBA，24 个 SHA-256 均唯一，文件大小范围为 `1092432–1635494` bytes；逐张目视未见白屏、空图或明显回归。
- 主证据 `simulator-hud-air.png`、`simulator-screenshot.png`、`simulator-command-move.png`、`simulator-command-attack-move.png` 和 `simulator-command-attack-target.png` 均可辨认 Blue Fighter -> Red Fighter 的两个分离翼下发射点、两条 guided trail 与两枚白色弹体，同时只显示一组同心 air impact、一个 `-24` 伤害飘字和单个既有爆炸样本；Fighter / Helicopter、投影、FOCUS / ATK、耐久塔、选择面板、HUD 和小地图仍可读。
- `simulator-fighter-strike.png` 保持 Fighter -> structure 的既有双曲线 surface strike；`simulator-mobile-aa.png`、`simulator-carrier-strike.png`、`simulator-naval-salvo.png`、`simulator-coastal-battery.png`、`simulator-naval-damage.png` 以及其余截图未见 Fighter-air 双弹污染 AA Truck、Carrier、SAM、海战、岸防、Submarine / ASW、Helicopter、陆战、地图、HUD 或 fog 层级。
- app / launch 日志含既有系统噪声：14 条 UIKit `focusItemsInRect` Error 级提示、18 条 SpriteKit `SKView: no drawables available` 提示，以及 AppIntents metadata warning 和 `getpwuid_r` 提示；未发现 crash、fatal error、SIGABRT、watchdog、未捕获异常、进程提前退出或截图后 PID 失活。
- 本轮按规则未运行本地 `xcodebuild`、Simulator、`simctl` 或本地玩法探针；只进行了实际 commit diff、云端 run / artifact、官方 ZIP、manifest、JUnit、build / launch / app 日志、result bundle 结构、24 PNG 解码 / 哈希 / 目视和文档轻量检查。

证据边界与遗留事项：

- 固定 `persistent` PNG、generic iOS build、launch/PID、JUnit、manifest、日志、ZIP 和 result bundle 只能证明本次实现提交的构建、artifact 完整性、固定窗口静态双弹构图与启动稳定性；不能证明普通节点的运行时清理、真实 `0.055s` 错发时序、未知 Red Fighter 动态 fog 进出、Reduce Motion、真实触控、连续密集空战、全部动态战斗状态或真机性能。
- 本记录提交并 push 后仍须下载并核对该日志提交对应的最新 `origin/main` v5.30 Actions artifact，确认新 run head、manifest、build、JUnit、ZIP、24 张 PNG、24 次 launch / PID 和日志仍通过；第二个 artifact 验收通过前不得宣称 v5.30 正式闭环完成。当前没有独立 XCTest target，总目标仍未完成。

### v5.31 / 潜艇鱼雷航迹与水面命中反馈云端验收

日期：2026-08-23

验收结论：实现提交及云端 artifact 通过；本条记录作为正式日志 closure。

- 实现提交：`721ae75ed9dd199f97963cd440dcf84c67682d3a`，commit subject 为 `v5.31: 潜艇鱼雷航迹与水面命中反馈`；验收确认活动 GitHub 账号为 `Altman-sam114`，分支为 `main`，远端为 `origin/main`。
- GitHub Actions run：`32641810996`，attempt `1`，job `97199945266`，head 为实现 SHA，conclusion `success`。artifact ID：`9493924850`；名称：`desert-frontline-ci-v5.31-main-721ae75ed9dd-run32641810996-attempt1`；缓存路径：`/private/tmp/desert-frontline-c-review-32641810996/`。GitHub API digest 与官方 ZIP 本地 SHA-256 均为 `09d41afdf5d64a2d67ecb8089ff983d2a5f5700fe483070293feda1299d64b65`；ZIP `unzip -t` 通过，artifact 保留未删除。
- `ci-artifact-manifest.json` 准确记录 `version=v5.31`、`branch=main`、实现 `commitSha`、`runId=32641810996`、`runAttempt=1`、`destination=generic/platform=iOS`；static checks、project lint、generic iOS build、simulator launch 均为 `success`，`xcodebuild.log` 含 `** BUILD SUCCEEDED **`。JUnit 为 4 项 CI 检查、0 failures，XCTest 因项目无 XCTest target 准确记录为 skipped；failure summary、build / launch / app logs 与 `DesertFrontline.xcresult` 均存在。
- simulator launch artifact 记录 24 次独立启动及每次截图后的 PID 存活检查。24 张 PNG 均为 `1206x2622`、原始 IHDR color type `6`（8-bit RGBA），24 个 SHA-256 均唯一且文件非空；固定截图未见白屏、空图或系统通知遮挡。
- 主图 `simulator-naval-damage.png` 目视确认 Red Sub -> Blue BB 单鱼雷、短窄低透明扰流 / 气泡、一次方向化水面命中与舰体命中，同时保留 Blue BB 战损、玩家已知 Red Sub `CONTACT` 及 Blue BB -> Red Sub `ASW HIT`。`simulator-naval-salvo.png`、`simulator-carrier-strike.png`、`simulator-coastal-battery.png`、`simulator-fighter-strike.png`、`simulator-helicopter-salvo.png` 及其余截图未见鱼雷污染。
- 源码边界审阅确认 `Submarine -> naval` 视觉分支受攻击者 / 目标玩家认知门槛约束，未知潜艇不回落 generic tracer；fixture 通过既有 sonar / fog / `isKnownToFaction(...)` 合法性确认且不手写 `revealedUntil`。水面舰使用一次 `showNavalWaterImpact` 与一次 `showNavalHullStrike`，sub-vs-sub 不进入水面舰反馈；统一攻击链仍只有一次 HP、damage floater、impact 与 kill-XP 结算。

证据边界与遗留事项：

- 固定 24 张 PNG、generic iOS build、launch/PID、JUnit、manifest、日志、ZIP 和 result bundle 只能证明本次实现的静态 capture、构建、artifact 完整性与固定场景启动稳定性；不能证明普通运行时节点清理、动态 sonar / fog 进出、真实触控、连续海战、实体死亡 / 重开 skirmish、Reduce Motion、全部 seed 或真机长期性能。
- 本轮未运行本地 `xcodebuild`、Simulator、`simctl` 或玩法探针；除本条 `update_log.md` closure 外未修改 GameScene、README、flow、flowchart、test、workflow、prompt、project.pbxproj 或 `md/unity分析/`。

### v5.32 / 选中海军艏向航向箭头云端验收

日期：2026-08-24

验收结论：实现提交及云端修复 artifact 通过；本条记录作为正式日志 closure。

- 实现提交：`56fce6be78958182b36a587e88f54f2c20bda1a5`，commit subject 为 `v5.32: 选中海军艏向航向箭头`；修复提交：`bc07c58dd58ba5efd7c5b49a92fcf868a429fd13`，commit subject 为 `v5.32: 修复云端探针系统通知遮挡`。验收确认本地 `main`、`origin/main` 和目标 Actions run head 均为修复 SHA，活动 GitHub 账号为 `Altman-sam114`。
- GitHub Actions run：`32652066664`，attempt `1`，head 为 `bc07c58dd58ba5efd7c5b49a92fcf868a429fd13`，conclusion `success`。artifact ID：`9496584116`；名称：`desert-frontline-ci-v5.32-main-bc07c58dd58b-run32652066664-attempt1`；缓存路径：`/private/tmp/desert-frontline-c-review-32652066664/`。官方未加密 ZIP `/private/tmp/desert-frontline-c-review-32652066664/artifact-9496584116.zip` 的 SHA-256 为 `c9b06b5a946dd4b052dc48ecff366fb7419a69b55751541333431e3dee9dcf85`；`unzip -t` 通过。
- `ci-artifact-manifest.json` 准确记录 `version=v5.32`、`branch=main`、`commitSha=bc07c58dd58ba5efd7c5b49a92fcf868a429fd13`、`runId=32652066664`、`runAttempt=1`、`destination=generic/platform=iOS`；static checks、project lint、generic iOS build、simulator launch 均为 `success`，`xcodebuild.log` 含 `** BUILD SUCCEEDED **`。JUnit 为 4 项 CI 检查、0 failures，XCTest 因项目无 XCTest target 准确记录为 skipped；failure summary、build / launch / app logs 与 `DesertFrontline.xcresult` 均存在。
- simulator launch log 记录先预热并等待首启系统通知消退，再执行正式 24 次截图探针。24 张 PNG 均为 `1206x2622`、原始 IHDR color type `6`（8-bit RGBA），24 个 SHA-256 均唯一且文件非空。重点 `simulator-coastal-battery.png` 单独目视确认不再出现 `Ready for Apple Intelligence` 系统通知；24 图 contact sheet 总览未见系统通知、弹窗、白屏、黑屏或明显遮挡。
- 源码边界审阅确认 v5.32 的艏向箭头只挂在选中 Blue `.battleship`、`.carrier`、`.submarine` 的实体节点上，按移动方向更新并在停止时保留最近航向；箭头为低对比只读视觉，不改变移动、攻击、生产、AI、fog、sonar、`revealedUntil`、潜艇侦测、命令或胜负规则。

证据边界与遗留事项：

- 固定 24 张 PNG、generic iOS build、launch/PID、JUnit、manifest、日志、ZIP 和 result bundle 只能证明本次实现及 CI 通知遮挡修复的构建、artifact 完整性、固定场景启动稳定性与截图无遮挡；不能证明真实触控、动态航向连续变化、全部 fog / sonar 转换、连续海战、实体死亡 / 重开 skirmish、全部 seed 或真机长期性能。
- 本轮未运行本地 `xcodebuild`、Simulator、`simctl` 或玩法探针；除本条 `update_log.md` closure 外未修改 GameScene、README、flow、flowchart、test、workflow、prompt、project.pbxproj 或 `md/unity分析/`。

### v5.34 / 战场 HUD 视觉指挥台重构

日期：2026-09-26

核心变更：

- 以 `HUDPalette` 统一 SpriteKit HUD 的深色玻璃底、沙金任务强调、青色海空/地图信息和红橙告警色。
- `layoutHUD()` 重排顶部资源条、消息胶囊、任务进度卡、部队状态卡、小地图、选择信息卡和底部 command dock；按钮与页签增加统一圆角、细描边和顶部高光，保持视觉 frame 与语义 hit frame 分离。
- `HudPage` / `HudAction`、pending 高亮、生产/支援/AI/重开、选择、战斗、迷雾、小地图命中和所有玩法状态未改变；不引入外部素材或依赖。
- `.github/workflows/ci-results.yml` 对首启系统迁移导致的模拟器预热退出增加最多 3 次、每次间隔 20 秒的有限重试，仍只在同一 24 张截图完整通过时接受云端探针。

关键文件：

- `DesertFrontline/GameScene.swift`
- `README.md`
- `md/flow/flow.md`
- `md/flow/flowchart.md`
- `md/test/test.md`
- `md/prompt/v5（视觉指挥台）/v5.34（全面重构战场HUD视觉）.md`

验证结果：

- 本轮按用户要求未运行本地 Xcode、Simulator、simctl 或本地探针；push 后以最新 GitHub Actions generic iOS build、simulator launch 和 24 张 PNG 结果包验收。
- 日志 closure 待 Agent C 核对本轮 commit 对应的 run、manifest、JUnit、xcodebuild.log、failure summary、xcresult 和所有 PNG 后补充。

遗留事项：

- 固定云端截图不能证明真实手指触控、任意窗口比例、动态长时间战斗、Reduce Motion 或真机性能；后续可继续从海空单位卡片、地图镜头和战斗特效中选择单一视觉增量。

### v5.41 / 战术小地图方向提示（待云端验收）

在小地图加入静态北向箭头、N 标识和 TAP TO FOCUS 说明，帮助玩家快速读取方向与镜头操作。只影响 HUD 视觉节点。

### v5.42 / 战术小地图缩放读数（待云端验收）

小地图底部显示当前镜头倍率，帮助单手缩放后确认视野尺度；只读复用 cameraRig.xScale。

### v5.43 / 模拟器截图 I/O 限时修复（待云端验收）

v5.42 的 run `36284839704` 中 generic build、static checks、project lint 成功；第 16 张截图的 `simctl io` 在 60 秒 watchdog 超时。将截图 I/O 限时提高到 180 秒、启动提高到 120 秒，保持其他命令 60 秒和结果包留证。

### v5.44 / 战术小地图域图例（待云端验收）

加入 L/A/S 彩色图例，帮助单手操作时快速辨认陆、空、水面海军 blip；不改变 minimap 数据流。

### v5.45 / 战术小地图域图例文字（待云端验收）

将小地图域图例从单字母改为 LAND/AIR/SEA，改善新玩家可读性，不改变地图数据流。

### v5.46 / 战术小地图手势提示（待云端验收）

在倍率栏提示 PINCH 与 TAP FOCUS，降低缩放和聚焦操作发现成本。

### v5.47 / 战术小地图缩放标签（待云端验收）

在小地图减号/加号上方显示 ZOOM，降低单手缩放操作的发现成本。

### v5.48 / 战区状态 LIVE 指示（待云端验收）

在战区状态卡加入绿色 LIVE 指示点，强化地图连接状态的视觉可读性。

### v5.49 / 命令栏导航与动作区视觉分隔

日期：2026-09-27

- 在底部单排命令栏的页签与上下文动作按钮之间增加低对比青色分隔线，强化 `TACT / BUILD / AIR / SEA / SUP` 导航与当前页命令的阅读层级。
- 分隔线只属于 HUD 渲染，不改变按钮 hit frame、命令路由、pending 状态、迷雾或战斗逻辑。
- 本轮等待 GitHub Actions generic iOS build、模拟器启动探针和 24 张截图 artifact 验收。


### v5.54 / 正向截图与 HUD 迷雾隔离正式验收

日期：2026-10-22

- 实现 main commit `29b43d674cee6c17f6535d61c2971c8dace91961`；v5.53 因正式截图倒置180度与 fog 遮 HUD 未通过 C，未计成功轮次。v5.54 把 HUD 根提升至 z10000，portrait 采用有界270度规范化、native landscape不变，并由同一入口执行真实sips角点回归。
- C 已下载并独立核对最新 run `39802364105` attempt1：artifact `desert-frontline-ci-v5.54-main-29b43d674cee-run39802364105-attempt1`，ID `12438051136`，未加密ZIP 30,444,103 bytes、46 entries、CRC通过；SHA256/API digest `ad2f1bc1f2fff6c2dbc5ba8010b2835fd82f2b6733bd26d24b766f43f0b92305`。缓存保留在 `/private/tmp/desert-frontline-c-review-39802364105/`。
- 身份/manifest/JUnit/log/xcresult、26项调度/证据/规范化回归、24项raw/角度/final PNG哈希与真实PID核对通过；全部正式PNG无需二次旋转，底部命令栏正向、HUD不再受fog遮挡，世界迷雾仍在。JUnit 6case / 0failure / 1真实跳过XCTest。独立5项watchdog检查通过。C结论通过，无C补代码提交。
- generic build 39.1s、sim SDK build 33.623s；首bootstatus在240.656s超时，同一设备shutdown/retry后75.490s成功；prewarm launch7.510s/既有通知等待90.100s。attack-move截图109.670s、naval42.058s、mobile-AA39.709s；work1065.448/1080s仅余14.552s，cleanup28.109s，总1093.558s。未见cleanup warning；证据指向hosted启动/I/O抖动，不是已证实的编译卡死，也不代表流水线始终快速稳定。
- 这份通过结论只覆盖v5.54该SHA/run，不替代下一版验收。没有在本机编译、运行或测试，也没有新增设备/外部依赖。

### v5.55 / 战场优先 HUD 与安全区重排（C不通过：安装超时，视觉未验收）

日期：2026-10-22

- 将原先底部五页与动作同排、巨型金币/资源卡、THEATER/LIVE装饰重排为36pt顶栏、左五页轨、底部当前动作收口dock、有界任务/消息、统一选择/队列与右侧分带小地图。compact选择限宽340pt、大屏420pt，AIR/SEA不再留下全宽空dock；使用克制石墨灰/沙金与内置字体层级，不引入素材。
- `GameView.swift` 被动读取真实UIWindow safeAreaInsets；`GameScene.swift` 的生产HUDLayout统一框、route与地图正逆投影，44pt交互目标和静态面板/rail/dock gap inert，保留双指优先、全部26动作、五页、费用/来源、队列、目标血条与pending高亮、z10000。未改经济/AI/移动/战斗/迷雾/潜艇规则或地图/单位模型。
- 同一成功prewarm内运行生产同源Swift 25尺寸/页矩阵，恢复实际场景后输出hud-layout-contract.json。CI只做schema/身份/完整性验证而不复算几何；报告含实际窗口inset、生产框、九类断言与面板面积比例，并进入runner/metadata、manifest、JUnit和最终gate。缺失/失败留证并保持原24图与全部等待/预算；新增11项负例，不本机运行回归。
- 关键文件：GameScene.swift、GameView.swift、ci/simulator_probe.py、ci/package_results.py、ci/check_probe_runner.py、README、flow/flowchart、test和本轮版本提示词。用户pbxproj两行Team ID与既有未跟踪内容未动、未提交。
- 本机仅做Python AST与git diff --check等静态检查；本轮generic iOS build、实际25组合结果、24正式PNG与视觉效果待最新云端结果包由C验收，不提前写通过。契约不是多尺寸真实触摸/截图认证；hosted boot/I/O与14.552s历史余量风险仍在。
- 这是总目标的首个实质界面空间重构增量，不是完全复刻或总目标完成。后续地图材质/海岸、单位模型及陆海空打击视觉仍需独立真正重做，不能用微装饰或本轮UI取代。
- C实际复核：main `68dbd229c85ca21a114d79994c209f428a5b5b30`，run `39814471623` attempt1 completed/failure；artifact ID `12442980498`，`desert-frontline-ci-v5.55-main-68dbd229c85c-run39814471623-attempt1`，官方未加密ZIP 76,945 bytes/22 entries、CRC通过，API digest/SHA256 `3bc339747ef50dc79cd7c615938bbc33ba85efa514efbdf676bff6bbe5e8c9a2`，缓存 `/private/tmp/desert-frontline-c-review-39814471623/` 保留。
- generic build48.1s、sim SDK build36.488s成功，37项回归和独立5项watchdog检查通过；bootstatus首240.740s超时，同设备第二次96.910s成功。install在work t396.661s开始，原60s cap耗时60.619s返回124，工作余量683.339降至622.720s，并非1080s总预算耗尽或编译卡死。work457.296s、cleanup8.184s、总465.479s，所选设备shutdown成功。
- prewarm=[]、24项not_run、0正式PNG、无HUD报告；JUnit7case/3failure/1skip，不能判为HUD断言失败，也无视觉通过结论。API的continue-on-error step conclusion为success，metadata真实outcome为failure且最终gate红。旧watchdog有TERM/KILL/wait尝试但无实际结构化回执，不能称系统安装服务/全部子进程已清理。C已退B聚焦安装可靠性，不继续地图升级。

### v5.56 / 云端安装限时与单设备有界恢复（C不通过：语义画面异常与回执fixture失败）

日期：2026-10-22

- 只改CI安装链，不改Swift/HUD/地图/单位。install专属180s cap，最多两次同UDID/App；只有真实CLI回执完整的watchdog124或窄白名单明确暂态诊断才能进行一次同设备60s bootstatus后重试，永久/未知/取消/收尾不明直接失败，第二次失败不循环。
- 准入固定557s，恢复前617s并在恢复后重查557s，保留95s prewarm/settle、24 wait合计100s与180s命令运行余量和2sCLI收尾。1080s work/90s cleanup/21m step/45m job及原24探针、顺序、等待、HUD25、270/0规范化均保留。该运行保留不是最坏I/O完成保证；服务端安装可能在CLI退出后仍有延迟，不能以重试承诺hosted持续稳定。
- run_bounded新增兼容可选实际receipt；installation schema1保存身份、预算准入、attempt/recovery、正常exit0或失败/取消、TERM/KILL发送结果与leader reap、耗时及独立输出bytes/SHA。finally原子留证，runner/metadata分别要求成功安装并复核自洽性，manifest与JUnit单列安装（8case含1真实跳过XCTest）；CLI回执不等于系统服务或所有后代已停止。
- 保留原37项与独立5项watchdog，新增12个安装策略方法及2个真实短CLI回执方法，AST声明总数51；含fake时钟/命令、永久/未知/取消/收尾错误、两阶段预算不足、metadata不被HUD/PNG覆盖等负例。结构化fixtures均明确为synthetic schema而非模拟器证据。实际数量/结果待新run，不预填通过。
- 关键文件：`ci/run_bounded.py`、`ci/simulator_probe.py`、`ci/check_probe_runner.py`、`ci/package_results.py`、README、flow/flowchart、test与v5.56提示词。仅做本机AST、文本与git diff --check，不运行本机测试/build/sips/模拟器，不改设备或服务。用户两行Team ID与既有未跟踪资料保留、排除提交。
- C已核对main `258cfdede7577d029c9988abfc16bf0973f19e1f`、run `39820022963` attempt1 completed/failure。artifact ID `12445905723`，`desert-frontline-ci-v5.56-main-258cfdede757-run39820022963-attempt1`，未加密ZIP 12,769,953 bytes/41 entries、CRC通过，API digest/SHA256 `e96b0681a2f46c3f8c69f66d08284a80c6e87c68721e53cacde2aa3aca06e905`，缓存 `/private/tmp/desert-frontline-c-review-39820022963/` 保留。
- generic build42.0s、sim SDK build37.149s成功；安装一次正常exit0，CLI37.750s/外层38.339s，余量706.135降至667.796s，无恢复/重试，不能再归因为install60s或Swift编译卡死。prewarm PID12254在90.203s后活跃；get_app_container cap15s超时16.016s使正式HUD报告未收集，不能推断App未写或HUD25断言失败。
- 18/24完成，damage-state launch在实际cap57.424s超时62.737s，后5项not_run；work1082.250s/cleanup68.640s/总1150.890s。C逐张看官方18图：14张无HUD，只有naval-salvo/coastal-battery/carrier-strike/fighter-strike有新HUD；前8个air-focus图同SHA，land-combat/combat-ui/incoming-ui同SHA，总9种SHA，跨focus镜头有变化。不能断言18图或整个App全冻结，也不能把PID和有效PNG当就绪。
- 原51回归50pass/1fail，独立5项watchdog通过。真实timeout fixture TERM sent后leader=-15，KILL EPERM，cleanup=failure，生产validator准确拒绝；JUnit8case/4failure/1准确XCTest skip。app log与device-state均0byte，三项cleanup均124，不能称无崩溃或设备已关闭。v5.55/v5.56均不计成功，尚无新HUD视觉验收通过，X退回B聚焦场景/直接留证与fixture意图，不进入地图升级。

### v5.57 / 场景就绪与云端直接留证修复（C不通过：启动后安装预算准入不足）

日期：2026-10-22

- 只做初始化/HUD生命周期局部保护、直接阶段trace、语义就绪与HUD25可靠读取、真实timeout fixture修正；不重做地图/单位/玩法，不宣称完全复刻。初始化期间因terrain非空就重建HUD是源码风险，不是已证明的v5.56根因。
- SwiftUI尺寸与真实UIWindow inset合并去重排队，初始化结束后在update统一应用；layout非重入，HUD25内部尺寸不成为外部pending，恢复后再处理真实窗口变化。正常游戏不写CI trace/report。
- 每次prewarm/正式launch独立nonce和直接stdout/stderr，绑定当前SHA/run/attempt/version/PID/probe/UDID及实际monotonic时间。真实生产阶段、地图实体/七面板五页动作文本/迷雾、分支实体与命令事实/相机、恢复检查和两个稳定didFinishUpdate帧构成ready；后续几何重建使旧ready失效。前5页final PNG同SHA即保留图/trace早停，不要求24全unique，也不把CPU证据或hash唯一当GPU视觉通过。
- 报告写Documents固定nonce子目录，runner从当前所选设备dataPath读取，核对当前容器自身bundle metadata、非symlink/越界、最多1MiB、身份与bytes/SHA；不依赖get_app_container，不扫描其他容器。prewarm terminate后及各截图/PID后冻结latest-ready trace snapshot供metadata二验，直接live文件继续作为诊断；后续stderr正常追加不误伤snapshot，篡改/新几何/新ready不冒绿。
- 原1080s工作/90s收尾/21m step/45m job、v5.56安装策略、24定义/顺序/独立launch、90s通知与5ssettle、8s/4s最小等待、HUD25生产同源/九类/恢复、PID/raw270/final链全部保留。正式就绪窗口从launch返回起最多30s且共享原deadline，不追加launch；失败后余项not_run。
- 真实timeout fixture改为忽略TERM、先输出armed、cap2s后真实KILL/reap，保留EPERM与收尾不明拒绝。原51方法名和独立5项watchdog保留，新增13项协议/路径/hash/metadata/早停/fake-clock负例，AST声明64项；正常JUnit9case含1个真实XCTest skip，manifest新增sceneReadinessOutcome。实际数量/结果待本轮Actions，不预填通过。
- 关键文件：GameView.swift、GameScene.swift、ci/scene_evidence.py、ci/simulator_probe.py、ci/package_results.py、ci/check_probe_runner.py及README/flow/flowchart/test/本轮提示词。只做本机AST/文本与diff静态检查，不运行测试/build/sips/模拟器；用户两行Team ID和既有未跟踪资料排除提交。C须下载最新官方ZIP核对trace/两帧/HUD25与全部24张正式图；未知根因、选项/路径环境支持与视觉结果仍待云端证据，不另做状态空提交。
- C已独立核对main `93045f74343311bc8b93ea20a03e052c04372818`、run `39835681113` attempt1 completed/failure；官方artifact ID `12451416596`，`desert-frontline-ci-v5.57-main-93045f743433-run39835681113-attempt1`，未加密ZIP 79,557 bytes/22 entries/CRC通过，API digest/SHA256 `e14708f0fdce1e4b60bc66874b310fcc3c678d9dad14ed4049d63d93ce7b037a`，缓存 `/private/tmp/desert-frontline-c-review-39835681113/` 保留。
- 两build成功（generic64.2s、sim SDK70.156s）、64回归和独立5项watchdog通过；真实timeout fixture已armed、TERM/KILL sent、leader=-9/reaped，耗时2.573917s。首bootstatus240.696s超时，最后为Status2/非terminal Data Migration/CoreLocationMigrator；主动shutdown7.573s、再次boot9.751s、第二bootstatus195.137s后成功。install-admission:1余量537.151810s低于557s，差19.848190s；attempts空，未执行install/prewarm/App/help launch/trace/HUD25，24项not_run/0PNG，不是scene断言失败或Swift编译卡死，也不能证明v5.57运行修复或v5.55视觉。
- work543.427s/cleanup74.494s/总617.921s；app log/device-state诊断均124且0byte，最终所选设备shutdown exit0。JUnit9case/5failure/1准确XCTest skip；API continue-on-error的绿色conclusion不替代真实outcome。C退回启动预算修复，v5.55至v5.57均不计成功，不进入地图/模型升级。

### v5.58 / 保留迁移进度的同设备启动续等（C不通过：help解析误拒绝真实接口）

日期：2026-10-22

- 仅调整CI启动重试，不改Swift/HUD/地图/单位/玩法。单次云端cap10s保存bootstatus help及真实回执，严格确认monitor与-b选项语义；正式至多两次等待均不带-b，仅一次初始boot，中间无shutdown/reboot。正常初始exit0或精确already-Booted真实正常非零才可监控，不把正退出码数值本身当信号。
- 只有首轮真实watchdog124、owned CLI完整TERM/KILL/reap且无错误、最后完整非terminal迁移/System App等待，才单次cap10s查询fresh所选runtime/唯一UDID/available/Booted/dataPath后续等。未知/永久/取消/收尾不明/坏状态、第二次失败立即停止；不支持或不明help fail closed。Booted不等于ready，最终仍须正常bootstatus exit0；CLI回收不保证系统迁移进展或所有服务已停。
- 每条启动命令实际cap重新受`remaining-557-2`限制，557完整安装保留和本CLI2s分别保留、只扣一次；state后再算续等cap，不重置deadline、不扩1080/90s与step/job时限。原安装557/617准入/恢复、24定义/顺序/全部等待、prewarm90+5、v5.57 scene/HUD25/PID/raw270/final门槛及watchdog保持；调度/收尾超出保留仍准确失败。
- boot schema1/policy记录绑定run/SHA/attempt/version与同设备身份的commands/admissions、实际argv/原文hash/CLI回执、最后等待分类、fresh状态、monotonic起止/remaining/requested/effective cap，finally原子落盘。runner/metadata独立验证boot，manifest新增simulatorBootOutcome，JUnit10case含1准确XCTest skip，失败摘要显示实际决策和预算，不用后续完整HUD/24PNG覆盖坏boot。
- 保留64方法名和独立5项watchdog、真实armed2s fixture，新增19项fake-clock/CLI启动策略及gate方法，AST声明总83。仅本机AST/文本/diff检查，未执行任何本机测试/CI脚本/build/设备命令；实际执行及App/HUD25/24正式PNG仍待最新Actions和C下载验收，不预写通过或另造状态空commit。
- 关键文件：ci/simulator_probe.py、ci/package_results.py、ci/check_probe_runner.py及README/flow/flowchart/test/本轮提示词。用户Team ID两行及既有未跟踪资料保留排除。收益仅为不主动打断同设备启动、减少重启命令；17.324s历史命令成本小于19.848190s缺口，help/state还增加开销，是否更快/保住准入及视觉正确只能由本轮官方artifact判定，不称根治或完全复刻。
- C核对最新main `ccdff57c5505840dadaf038b6176ca4a636c9c88`、run `39841781150` attempt1 completed/failure；官方artifact ID `12452729094`，`desert-frontline-ci-v5.58-main-ccdff57c5505-run39841781150-attempt1`，未加密ZIP 89,324 bytes/23 entries/CRC通过，API digest/SHA256 `349bb5707a19bca86b60be77044ccce017e4f31c8bc287a0832f909c2929d8b9`，缓存 `/private/tmp/desert-frontline-c-review-39841781150/` 保留。
- generic步骤44s与sim SDK阶段37.066s成功，83实际方法日志与报告/独立5项watchdog通过，真实armed2s fixture TERM/KILL sent、leader=-9/reaped。help CLI正常exit0/reaped、cap10s，CLI0.237573s/外层0.246439s，结束余量1036.388986s；源码硬认旧标题和[-b]，误拒绝真实`Checks device boot status.`、`Usage ... [-bcd]`及默认monitor-until-complete正文。这是源码兼容问题，不是编译、迁移超时或预算不足；初始boot/两次monitor/安装/launch help/prewarm/App/scene/HUD25均未执行，24项not_run/0PNG，不能证明快路径、真实续等或v5.55视觉。
- work43.619s/cleanup0.792s/总44.411s；诊断/收尾149分别为设备未boot/已Shutdown，所选设备状态快照Shutdown，不称本轮成功shutdown或App崩溃。JUnit实际10case/6failure/1准确XCTest skip；C不通过，不新增C提交。83方法里的旧help只有合成最小文本，未覆盖真实接口；后续只修该helper与fixture，不扩大gate/预算/架构。

### v5.59 / 云端bootstatus帮助语义兼容（C不通过：真实boot CLI回收未确认）

日期：2026-10-22

- 仅修改`boot_monitor_semantics`：以明确默认monitor-until-complete正文及唯一条件-b定义为必要语义，不再要求标题或精确[-b]列表，支持已取得的[-bcd]原文与合理CRLF/空白/换行；缺失、含糊、重复冲突、自动/默认boot声明及错误仍fail closed。四键语义结构与全部原receipt/metadata/gate/argv/调度/预算/安装/scene/Swift/探针/workflow不变，不启用-b/-c/-d。
- 新增官方442-byte TXT fixture，源为run39841781150/artifact12452729094/commit ccdff57，SHA256 `1bb8a0fabb52cfad5e7cdb4e93b7f1b22bc643c8cb875d2f3fd15bf70085e5eb`，测试入口记录来源并核对长度/hash；它是历史解析输入而非本轮设备证据。旧最小BOOT_HELP明确为synthetic，正例补完整监控正文、原最小标题文本改作负例，保留标题/usage/-b两种措辞覆盖，不宣称未经验证的旧Xcode兼容。
- 官方原文末尾两个LF原样保留；X批准根`.gitattributes`只对该精确TXT路径设置`whitespace=-blank-at-eof`，不改全局或其他路径规则，C须核对属性范围与原文hash。此为存储保真窄例外，不放宽任何生产验证门槛。
- 原83方法名和独立5项watchdog保留，新增4项针对help的原文/变体/负例/原metadata重验方法，AST声明总87。只做本机AST/YAML/文本/diff静态检查，未执行或导入CI脚本/测试/build/设备工具；实际回归、真实help与boot/install、scene/HUD25/24原图仍待最新Actions及C独立验收，不预写通过，不造状态空commit。
- 关键文件：ci/simulator_probe.py局部函数、ci/check_probe_runner.py、ci/fixtures/bootstatus-help-run39841781150.txt、.gitattributes及必要文档/本轮提示词。Team ID两行及旧未跟踪资料保留排除。风险仍为后续真实bootstatus/迁移/安装/呈现尚无本轮新证据；本修复不等于启动加速或视觉已通过，新失败须交X，不继续扩修。
- C核对最新main `6d98f5b76c5eddef2f4fe4aa446b0c62ce48ee1f`、run `39845000713` attempt1 completed/failure；官方artifact ID `12455790304`，`desert-frontline-ci-v5.59-main-6d98f5b76c5e-run39845000713-attempt1`，未加密ZIP95,839 bytes/25 entries/CRC通过，API digest/SHA256 `461dd72c8c1fa0986670b55cba4b6ca029fc16f55916adcf6a9e7c9b7b376610`，缓存 `/private/tmp/desert-frontline-c-review-39845000713/` 保留。
- 两build成功（generic watchdog41.8s、sim SDK32.802s），87实际方法和5watchdog通过；真实help442byte/正常receipt已过，一次boot正常exit0，wait1超时240.744873s/外层240.933053s，TERM sent、KILL真实EPERM、leader=-15/reaped，cleanup=failure准确阻止续等。末原文Status2/非terminal CoreLocationMigrator，迁移03:56，余797.410136s，不是help或557预算问题；未查fresh state/第二wait/安装/App，24not_run/0PNG，无scene/HUD25。work282.642/cleanup14.657/总297.299s，所选设备最终shutdown exit0；JUnit10case/6failure/1准确skip。不能断言zombie根因或系统服务已停；C只读无提交，不计成功。

### v5.60 / CLI回收后只读组消失证据（C不通过：中间fresh状态RPC超时）

日期：2026-10-22

- X否决pre-KILL poll/reap后再向数字PGID发信号的复用风险，采用非破坏性只读证据：保留TERM/0.5s/KILL/最多1s wait顺序，入口一次性guard及已有returncode非None失败，不在reap后发任何非零信号。查询/留证异常保守失败，取消传播保持。
- 仅TERM sent、KILL error+数值EPERM、leader真实reap/-SIGTERM后，一次killpg原PGID signal0得到真实ESRCH才记新group_absent_after_reap；原KILL错误/errno不改名，schema1小型postReapGroupCheck由原共享validator窄校验，原success路径不变。依据Darwin signal0不发信号/ESRCH不存在；只证明该瞬间组不存在，不证实EPERM根因、KILL成功、escaped后代或系统服务停止。
- 保留原87方法完整源码和独立5watchdog，新增8方法AST声明95：无注入真实TERM-normal/同组TERM忽略child、注入KILL错误但真实查询、query取消/正常wait后输出异常、fake查询/未reap等负例与metadata窄证据篡改。真实fixture先ready再绑定自有Popen计时，以stdout EOF/信号顺序留证；注入与synthetic明确分层。所有实际执行待Actions，只做本机AST/文本/diff静态检查，不运行本机测试/CI脚本/build/设备工具。
- 关键文件：ci/run_bounded.py、ci/simulator_probe.py仅cli_receipt_complete及errno导入、ci/check_probe_runner.py、README/flow/flowchart/test和本轮提示词。boot help/调度/分类/state/caps/557/617/deadline/install/scene/HUD25/Swift/24探针/workflow均冻结，用户Team ID和既有未跟踪资料保留排除。
- 本轮仍须最新官方ZIP全链与24原图由C独立验收，不把新回执、单测或旧图当App/视觉通过；真实原生EPERM与续等若未发生明确仅相应fixture覆盖。不称根治云端卡死或总目标完成。
- C核对最新main `820dcac741495b25a181456cb696dcef8284bdff`、run `39849692612` attempt1 completed/failure；官方artifact ID `12457755281`，名称 `desert-frontline-ci-v5.60-main-820dcac74149-run39849692612-attempt1`，未加密ZIP99,827 bytes/26 entries/CRC通过，API digest/SHA256 `406289fbd10f7cc76abfa22bd1a2bbdb0942c7942256e1c443296639dca9cc22`，缓存 `/private/tmp/desert-frontline-c-review-39849692612/` 保留。C只读无提交，不计成功轮次。
- generic watchdog34.1s与sim SDK阶段38.721s成功，95个不同实际方法逐项日志/报告及5watchdog通过。无注入TERM-normal fixture及生产wait1/state均真实出现KILL EPERM后reap/-15与signal0 ESRCH，新窄终态已实际覆盖；同组忽略TERM child走原TERM/KILL sent成功链。显式错误注入/真实query和synthetic负例另标，不把这些回执说成KILL成功、zombie根因或系统服务已停。
- help442-byte/正常receipt已过，一次boot正常exit0；wait1 cap240s超时，CLI240.869365s/外层241.883055s、cleanup0.718803s，末Status4/isTerminalNO/Elapsed04:01、System App，分类eligible，余789.498054s。fresh list cap10s超时，CLI10.756445s/外层14.729584s、cleanup0.709018s、0-byte输出，余761.367230s，准确state_failed/boot-state，不是预算不足或Swift编译卡死。后诊断list0.810s成功/Booted不能倒填此前fresh gate。
- 未发wait2/install/launch help/prewarm，没有App PID/directtrace/snapshot/两帧/fixture/HUD25，24not_run/0PNG；88-byte app诊断不是无崩溃证明。work318.696/cleanup16.105/总334.801s，最终所选设备shutdown正常exit0；JUnit10case/6failure/1准确XCTest skip，C整体不通过，视觉与总目标未完成。

### v5.61 / 同设备纯监控直接续等（C不通过：HUD25匿名标签越界）

日期：2026-10-22

- X审核A安全评估后授权：只移除两次monitor之间的fresh list RPC，不延长10s/cap或补造Booted。官方已核help明确默认monitor到完成且可在boot前安全调用、-b才auto-boot；正式两次仍无-b/-c/-d。承认失去一次runtime/dataPath/available/Booted fresh观测，初选身份不是续等实时状态；后诊断不倒填，不承诺迁移或第二monitor更快。
- boot schema1/policy改为`same-device-monitor-continuation-v2`，只允help/initial/wait1或再接wait2的3/4角色。仍一次initial boot；只有首wait真实watchdog124、完整owned-group receipt及已知非terminal Migration/System App末wait才直接申请wait2；原deadline在dispatch前重算完整557+2，预算不足只留denied admission，不制造第二command。最终仍须真实正常exit0，取消/未知/收尾不明/第二失败即停，无重启或第三wait。
- runner/metadata保留身份、阶段/admission、argv、输出bytes/SHA、回执/分类/决策、cap/时序独立核验；拒绝旧policy、state角色/多余RPC及boot根/command伪造selectedState。删除已无调用的boot_selected_state和测试boot_state_text、去掉失效摘要展示；初始设备选择与最终diagnostic list/shutdown保持，不另建gate或框架。
- 按提示词重写9方法、1项receipt测试仅fixture受影响，声明仍95（34/12/24/9/13/3），旧fresh JSON gate明确取消而非虚称覆盖。新负例覆盖旧policy/5角色/中间list/伪造观测/身份、完成文本但非正常receipt，fake clock模拟wait1后开销验证动态cap/准入拒绝；其余86方法完整源码及独立5watchdog保留，含post-reap方法的19负例。真实与注入标记不改，执行结果待Actions。
- 冻结run_bounded及receipt/help/分类/执行预算helper、所有Swift/工程、安装557/617/恢复、1080/90与全部cap/step/job、prewarm90+5、24定义/顺序/等待、scene/snapshot/两帧/fixture/HUD25/PNG/双PID和workflow。只做本机AST/文本/hash/diff静态检查，未导入或执行CI脚本/测试/build/sips/游戏/设备命令；用户Team ID及原未跟踪资料排除保留。
- 关键文件：ci/simulator_probe.py、ci/check_probe_runner.py、ci/package_results.py仅摘要展示、README/flow/flowchart/test、本文与v5.61提示词。须一次main有效commit/push后，由C下载最新官方未加密ZIP核对双build、95实际方法/5watchdog、完整boot/install/App/scene/HUD25/24原图并目视；快路径通过不等于真实wait2覆盖，缺证仍不通过。不称UI已验收、全面复刻或总目标完成。

C复核：实现 `625e8fd65431ae2c8890cc4316c3a7eb783d8a0b` 与最新main、run `39853761823` attempt1及manifest/summary一致，run completed/failure。官方artifact ID `12460670020`，名称 `desert-frontline-ci-v5.61-main-625e8fd65431-run39853761823-attempt1`，ZIP107,036 bytes/32条目/CRC完整，SHA-256/API digest `8aac15cb1637504f5651a8e22197b9e7385e95980b9985c60bfe6828eaec99a0`；缓存 `/private/tmp/desert-frontline-c-review-39853761823/` 保留。

- generic35.2s、sim SDK34.232s、95不同实际方法及独立5watchdog全部通过；真实首monitor正常exit0并完整回收，约121.875s CLI/124.097s外层，未执行wait2。一次install正常exit0约22.183s；prewarm1 launch超时，prewarm2成功，PID14500/独立nonce绑定trace，90s等待后仍存活，生产阶段和两稳定帧真实到达。只覆盖本run快路径，不以此次成功证明直接续等分支或启动提速。
- 真实HUD报告44,132 bytes、SHA-256 `b7aeed3bd2d180a800e57e2dbc821db0b46179a8910ea4c6bdf8f69edcbd104f` 与prewarm描述符/身份一致；`stateRestored=true`，25组合恰好都只有`labels=false, failures=["labels:button"]`、其他八类true。C不通过，准确失败于hud-contract-read-and-validate；24正式项全not_run、0PNG，不能目视验收。匿名标签尚不能定位字体/设备/字形根因，也不是恢复失败或已证明编译卡死。
- X只读该run直接trace：初始化end0.474s、HUD契约start2.387s→written8.337s约5.95s、ready8.999s；这是阶段elapsed边界，不把约96s launch RPC当作场景计算耗时。后续缺24正式场景导致完整性错误不证明真实nonce重复；未封存live stderr后追加不冒充snapshot篡改。UI整体重构、v5.55布局和小屏占屏仍未验收。

### v5.62 / HUD标签边界与幂等拟合（C不通过：原生单行截尾失效）

日期：2026-10-22

- 按X批准的A提示词仅修注册HUD标签拟合：原文保留在`label.text`，native单行tail截尾，不建source/output缓存、不删字符；每次base字号/固定slot锚点重算，再按真实父局部bbox水平边/中心与垂直中心对齐。最多3次frame读取、2次字号调整和1次位置纠正；原font family/floor/slots/0.5容差/scale行为、26动作/5页/hit框不变。给动作/页签title/subtitle稳定唯一name，不再匿名button。
- 同源HUD25保留25×9和原选择行/重建/状态检查，原labels类加入normal/long1/short/long2/restored/rebuilt各两次生产fit，比较完整source、真实bbox/position/font/scale、父/祖先坐标、可见性、精确幂等与base恢复，非空宽高必须finite且正；往返/重建按ID对比。实际窗口原态/恢复双fit并入原stateRestored，不残留压力文本。
- X在B静态审阅期批准窄语义澄清并补入A提示词：stateRestored严格加入actual两阶段身份/source/appearance/parent/幂等与完整sameFit/reference恢复，不把baseline自身的bbox/包含/字号不合法误称恢复失败；actualLabelAudit所有失败仍独立使顶层passed/status及正式validator失败，原25×9/actual门槛、ciHUDRestored/ready和runner生命周期不变。不是放宽bbox换绿。
- schema1报告局部增labelAudit/actualLabelAudit的完整阶段计数及最多8条可定位失败，64标签/16祖先上界、有效UTF-8前缀≤96 bytes及原文完整hash/bytes、完整失败/省略计数；保留1MiB报告与producer<8000/reader8192/trace总额，不往beacon塞快照。Python只验协议完整性，不复制字形/字体/几何。
- 原95方法完整正文和独立5watchdog源码保留；hud_fixture仅增明确synthetic审计计数，新增2个必要schema/外层假绿负例方法，通过原validator/validate_results/metadata拒绝而不改变boot/install/scene门槛。静态声明97（36/12/24/9/13/3），不是已执行通过；双build、97+5、真实HUD25和全部24正向PNG须等本轮一次main push后的最新官方artifact与C逐张核对。
- 关键文件：GameScene.swift局部fitter/标签name/一次性契约、ci/simulator_probe.py仅HUD validator、ci/check_probe_runner.py仅fixture/新增审计负例及必要README/flow/flowchart/test/本文与v5.62提示词。玩法/地图/模型/输入、生命周期、boot/receipt/安装/预算/等待、探针/规范化/watchdog/workflow均冻结；用户Team ID及旧未跟踪资料保留排除。本机仅Git/AST/文本/hash/diff，未导入或运行任何CI/测试/build/Swift编译/设备工具。

遗留：native单行截尾实际bbox和渲染未获本轮云端证据；若不符准确失败交X，不偷换缓存/字体/几何或扩大预算。667×375 TACT约70.7% HUD占屏、整体UI美观/手感、地图/模型/陆海空深度及全面复刻仍未完成，标签合框不代表总目标完成。

C复核（2026-10-23）：main/origin/main `161d8a50628b86832c1d934eaa1bbbc839e4b137` 与run `39862237947` attempt1及manifest/summary一致。官方artifact `12463470079`，`desert-frontline-ci-v5.62-main-161d8a50628b-run39862237947-attempt1`，ZIP135427 bytes/30entries/CRC通过，API digest/SHA256 `4cd9e2064b758a003b0e23e53c4539d37dcdb34a4d998618d31df5d144bdb20e`，缓存 `/private/tmp/desert-frontline-c-review-39862237947/` 保留。

- generic63.6s与sim SDK53.754s成功，97实际回归与独立5watchdog通过；一次boot monitor正常exit0，外层127.135s，一次install正常exit0外层93.380s。prewarm PID12785/独立nonce/生产阶段/两稳定帧到达，没有执行第二monitor，不冒称续等覆盖。
- 真实HUD报告323147 bytes、stateRestored=true；25组合的long1/long2所有注册标签均超宽，典型Menlo字号8的1577px bbox对184.5px slot，preferredMaxLayoutWidth虽设置但未限制单行。TACT正常/恢复/重建及actual两阶段selected另有321px bbox对320px slot。全部短串base恢复与幂等不代表合框；C不通过于hud-contract-read-and-validate，24not_run/0PNG，JUnit10case/4failure/1准确XCTest skip。
- 无正式图不能判断重构美观；没有证据支持本轮编译卡死。此处是可定位实际渲染测量反例，X批准新一轮显式源/显示分离与实测截尾方案，不能在旧轮偷偷更换算法或放宽bbox门槛。当前执行者按用户要求串行执行A/B/C职责，未声称三个独立Agent交叉审查。

### v5.63 / 显式HUD原文与实测截尾（文字技术项通过，C整体不通过：截图缺层/重复）

日期：2026-10-23。

- X批准v5.63 A提示词，以HUDTextLabel.sourceText显式保存完整输入，所有注册标签生产写入、追加和消息恢复使用源文；text仅显示。每次fit从source/base/固定anchor重算，最多两次比例缩字，仍超框则至多256个完整Character与ellipsis做9次实测二分，按真实父局部bbox对齐。保留原font/floor/slot/0.5容差/scale，不再依赖已失败native单行截尾，不建源/输出猜测缓存或额外测量节点。
- 原HUD25六阶段双fit及actual恢复保留；snapshot与sameFit同时比较source/display，新增完整displayValidCount及truncatedCount，long须实际截尾、short不得截尾，源文/字号恢复仍严格。失败有界详情同时留source/display前缀与完整bytes/hash；原1MiB、beacon/trace上限和ready语义不改。Python只做协议校验；原97方法仅两个审计负例增加subtests，5watchdog保持，实际执行待最新Actions。
- 关键文件：GameScene.swift局部HUD文本、ci/simulator_probe.py仅HUD validator、ci/check_probe_runner.py仅synthetic HUD fixture/审计负例、README/flow/flowchart/test/本文与v5.63提示词。所有玩法、地图/模型、输入/几何、生命周期、启动/安装/预算/等待、24探针及workflow冻结；用户Team ID及旧未跟踪资料保留排除。本机仅Git/文本/AST/hash/diff，不运行测试、CI脚本、Swift编译或设备工具。
- 百度再次返回安全验证页，未绕过；Apple官方App Store Search API确认Desert Stormfront的沙漠石油、基地/机场/船厂、陆海空潜艇、战争迷雾及AI玩法形态，未新增第三方素材或宣称完全复制。整体UI占屏/美观、地图和模型重构仍待后续有限轮次，不能把本修复称为总目标完成。

C复核：本地/远端main `cc0981b7e467c38d38749d1d254a59f8f456917a`、run `39884193841` attempt1与manifest/summary/报告一致；官方artifact `12472202523`，`desert-frontline-ci-v5.63-main-cc0981b7e467-run39884193841-attempt1`，ZIP1415214 bytes/40entries/CRC通过，digest/SHA256 `e847a44de9a679f3ea33de2b17a2ecdc09be1917b24f577e76eb753f4576d97d`，缓存 `/private/tmp/desert-frontline-c-review-39884193841/` 保留。

- generic33.5s、sim SDK29.062s、97不同实际方法与5watchdog通过；一次monitor115.185s、一次install21.946s正常exit0。真实HUD报告147711 bytes，SHA256 `3cf58ee9122d6690dca6800e108ddd502f94c28b104fb62e7057cef9ca619efd`，25×9全true，所有六阶段与actual两阶段零失败、stateRestored=true，长串实际截尾/短串base恢复和source/display幂等通过。这是文字修复本run真实技术证据，不等于全部画面通过。
- 正式TACT PID10436、BUILD PID10597，独立nonce/阶段/两帧/实际页/实体及7面板事实都到达ready；但两张raw SHA均 `85d33d17076b5b9d2f0f657de849afddfae9d84cd172b134bf68ae9ca21fae5d`，final均 `9b09bb42224df93b5c5f0e68c3fbb97d07b42055e86a011b629269f40cec62f0`。两原图目视只有地形，没有HUD/部队/fog。第二图失败于重复PNG，1完成/1失败/22未运行；JUnit10case/3failure/1准确skip。不能把摘要nonce泛化错误误说成真实nonce重复，也不能将无drawable单次警告证明为唯一根因。
- work307.836s/cleanup7.831s，所选设备shutdown正常；预算尚多，不是Swift编译卡死或时间不够。X退B，仅排查宿主自动剔除，不跳过重复图gate、不开始新美术扩展、不以原文合框宣称UI验收成功。

### v5.64 / 宿主自动剔除与实际渲染配置（C视觉不通过）

日期：2026-10-23。

- GameView既有SpriteView显式options空集：关闭自动节点剔除、保留同z兄弟顺序；普通App与CI共用同一场景/SceneHolder/安全区队列。Apple公开文档确认默认含shouldCullNonVisibleNodes且允许关闭；仅为v5.63缺层假设的窄修复/诊断，不宣称根因已证实。离屏节点处理成本与真机帧率仍待后续性能证据。
- GameScene原hud ready检查增加实际SKView两个false，额外renderConfiguration记录真实配置；scene_evidence共享validator严格核对字段/布尔值，不以配置替代GPU图像。原97方法保持，新增1个synthetic协议负例方法涵盖缺/坏/开启剔除或乱序及metadata假绿，声明98+5，仅云端执行。
- 不改文字算法/HUD25、布局/输入/模型/地图/玩法、boot/install/receipt/预算/等待、24项/重复图早停/规范化/workflow。关键文件GameView/GameScene局部ready、ci/scene_evidence.py、ci/check_probe_runner.py和必要文档/提示词；用户Team ID与旧未跟踪资料排除保留，本机仅Git/AST/文本/diff。须最新main官方完整artifact与24原图C目视才能接受；总目标和约70.7%小屏HUD占屏仍未完成。

C复核（2026-10-24）：run `39885456455` attempt1 / main `917c38b453e6ba319c2b53c5a032ef31aee9e637` completed/failure。官方artifact `12473065771` ZIP173165 bytes，SHA256 `010cbe4472d3c33b6943dc28abf1f2df71951786473a7a556c6747afdd2827a4` 与API digest一致，CRC正常，缓存 `/private/tmp/desert-frontline-c-review-39885456455/` 保留。双build、98回归+5watchdog、boot/install/HUD25通过；两个正式launch的实际配置均false、身份/阶段/两帧不同，但TACT/BUILD图同SHA且近乎全黑、只见边缘地图。1完成/1失败/22not_run，JUnit10/3fail/1准确skip，整体不通过。实际nonce不同，不把完整性泛化诊断当成nonce根因；关闭剔除未解决，不计成功轮次。

### v5.65 / 相机挂载次序与实际投影（技术项通过，C视觉不通过）

日期：2026-10-24。

- 按Apple官方camera示例修正为相机先进入scene再指定scene.camera，外部几何安全点完成后重绑同一cameraRig；不替换宿主/场景、不调z/迷雾/玩法。仅为有限渲染修复假设，不能预先宣称根因。
- ready/pending记录实际scene-camera-host绑定、相机/HUD原点view投影和屏内可见玩家机动单位；绑定true、两点距中心<1pt、单位数正并入原geometry检查，runner/metadata共同核对。新增1项synthetic负例方法，声明99+5watchdog；原24图、HUD25、预算/等待/设备/规范化不变。
- 本机只做Git/AST/文本/diff静态检查；无测试/构建/Simulator/simctl/sips。须最新main的官方artifact完整核对及全部24正向PNG目视；CPU投影不能替代GPU画面，全面UI/模型重构仍未完成。

C复核（2026-10-24）：实现SHA `8f9645b3b46558543d9238594a0e2adfeff5eab2` 与本地/远端main、run `40053446630` attempt1的head/manifest一致，run completed/failure。官方artifact `12544671757`，名称 `desert-frontline-ci-v5.65-main-8f9645b3b465-run40053446630-attempt1`，ZIP176761 bytes、SHA256 `a69590a5f1288e7fd99a1be3190d51b37d2ca8b258d8fc93f5f43c74ab0c01a0` 与API digest一致，ZIP全项CRC正常；缓存 `/private/tmp/desert-frontline-c-review-40053446630/` 保留。

- generic build43.3s、sim SDK33.565s，99回归（36/12/24/9/15/3）零失败/错误，原独立5watchdog通过；boot首monitor108.237s、安装、实际HUD25与stateRestored通过。总job8分14秒，不是Swift编译卡死。
- 三个真实launch的host/scene/camera绑定均true；camera/HUD原点实际投影均(436.9999694824219,201)、view874×402，屏内可见玩家机动单位6。相机次序/投影技术项合格，但不能证明GPU画面；该改动没有解决截图故障。
- 目视两张官方PNG仍近乎全黑、顶部仅少量地图；两图68330 bytes，SHA256均 `218f100a6b8d532f83cd529c5d1cd5c9b64dd3a77aec192afd1fc3a960efca6f`。准确停止在probe:build:normalized-image-check，原始error为Distinct first-five HUD pages produced an identical PNG；1完成/1失败/22not_run。三个nonce实际不同，摘要的Every launch must have a distinct nonce是未执行项完整性泛化诊断，不是nonce重复根因。JUnit10/3fail/1准确skip；C整体不通过，不计成功轮次。
- 本地`gh run watch`已等到云端结束，监控收尾脚本使用zsh只读变量status报错；随后直接用GitHub API核对最终run、steps与官方artifact，不能把这个本机监控脚本错误当成云端build失败。所有本机静态diff/AST检查通过，无本机测试或设备运行。

X结论：按连续同类渲染失败停止自动提交循环，未宣称总目标完成。下一有限方案可隔离SpriteView宿主、显式管理同一SKView/场景的呈现生命周期，仍只云端验证；该方案尚未实施，需要人工确认重新进入一轮。C失败结论文档留在工作区未提交/未推送，避免为同一失败代码再触发一次无有效修复的云端run；用户原有签名Team ID与未跟踪资料保持不变。

### v5.66 / 显式SKView宿主与呈现生命周期（技术项通过，C视觉不通过）

日期：2026-10-24。

- 目标续行只做一次有界宿主隔离轮次，不重复旧版本/相机微调，不把v5.65失败计成功。GameSurface UIViewRepresentable用单一GameRenderView: SKView挂载原SceneHolder.scene；60FPS、触控、剔除/顺序配置不变。去掉并行GeometryReader和背景观察UIView，真实SKView.bounds/UIWindow inset为唯一外部几何源。
- 窗口/布局/inset回调只合并排队，离开布局栈且窗口/尺寸有效后同步几何，当前scene不是目标时才present；拆卸清空目标并present nil，排队回调不能复活。GameScene.didMove对已初始化场景只排队几何/失效ready，不重复addChild或重置玩法，SKRM原路径不变。
- 原ready.renderConfiguration记录实际viewClass，runner/metadata要求GameRenderView与两个false；原负例扩充字段/类型/旧宿主subtests，保持99方法+5watchdog，不虚增测试数。所有24项、HUD25、预算/等待/boot/install/receipt/旋转与workflow冻结。
- 承接前轮三份未提交C结论文档，用户Team ID和未跟踪资料排除保留；本机仅Git/AST/文本/diff。最新main云端双build和全部24原图C复核前，不宣称GPU修复、UI已重构或总目标完成；同因失败即停止本轮，不循环换宿主试到绿。

C复核（2026-10-24）：本地/远端main `f17bc25c79db7fdffcad87bb47af3377cbaa7c5e` 与run `40054833004` attempt1及manifest一致，run completed/failure，job8分21秒。官方artifact `12544714262`、`desert-frontline-ci-v5.66-main-f17bc25c79db-run40054833004-attempt1`，ZIP178864 bytes、SHA256 `6c79e88319f86544f3ebce44fa9c847593d22aa6ad555c5da5f46acba24e967c` 与API digest一致，全项CRC正常；缓存 `/private/tmp/desert-frontline-c-review-40054833004/` 保留。

- generic45.7s、sim SDK31.082s，99实际方法（36/12/24/9/15/3）零失败/错误，独立5watchdog通过；boot首monitor98.004959s、安装、真实HUD25与stateRestored通过。不是Swift编译卡死；本次monitor未出现第二次续等，不能据此证明该分支动态覆盖。
- prewarm/TACT/BUILD三个真实launch的实际viewClass均GameRenderView，culling/order均false；camera/scene/host绑定true，两投影均(436.9999694824219,201)、屏内可见玩家机动单位6，host替换和CPU检查实际生效，不是旧binary或仅文字配置。
- 逐张目视两张已产生的正式PNG仍近乎全黑/顶部少量地图；两图68330 bytes、SHA256 `218f100a6b8d532f83cd529c5d1cd5c9b64dd3a77aec192afd1fc3a960efca6f`，逐字节同于v5.65两图。准确停止在probe:build:normalized-image-check，原error为Distinct first-five HUD pages produced an identical PNG；1完成/1失败/22not_run。三个实际nonce不同，缺后项的完整性泛化nonce诊断不是重复nonce根因。JUnit10/3fail/1准确skip，C整体不通过，不计成功轮次。
- work363.585s、cleanup10.802s、总374.387s，正式执行有余量；本轮没有延时/重跑/换设备/改门槛。本机只静态diff/AST和官方包/公开文档读取，未执行测试/构建/设备命令，未启动Agent；Team ID及旧未跟踪资料保持。

X结论：显式宿主替换不足以解决渲染故障，停止本轮云端提交，不再重复宿主/相机参数实验，不开始美术扩展。下一调查需对相同生产节点做屏幕与有界离屏渲染的差分留证；Apple公开SKView.texture(from:crop:)定义crop为节点坐标，允许渲染节点子树，此处仅查明API语义，尚未实施诊断或据此确定根因。C失败结论文档留工作区未提交，避免无修复再次触发相同CI；总目标保持未完成。

### v5.67 / 生产场景离屏差分留证（诊断技术项通过，C整体不通过）

日期：2026-10-24。

- 停止宿主/相机猜测，新增一次有界诊断，不宣称黑屏已修复。仅原prewarm在HUD25恢复/两稳定帧ready后异步一次导出生产worldNode和hudNode；按节点坐标crop，不移动/隐藏/重挂节点、不改变玩法、camera/fog/z/布局。原始透明PNG不旋转/合成，crop≤2048×1536/2M平方点，Retina PNG≤4096×3072/8M像素/8MiB。
- 两图写当前App Documents/DesertCI/nonce，直接trace事件留实际crop/尺寸/bytes/SHA、几何版本、核心事实指纹前后/相等性、窗口状态、耗时与错误。runner在原HUD收集后、terminate前安全读取并归档两个diagnostic PNG和JSON；沿用设备dataPath/当前bundle容器metadata/nonce/无符号链接/hash约束，HUD wrapper仍1MiB，仅两个PNG增加8MiB文件白名单。
- 诊断非gate，不能代替24正式屏幕图或令黑屏/重复通过。收集错误留证但不挡正式探针，取消和原总deadline继续传播；package仅索引/状态/摘要，不改原JUnit10、正式readiness/HUD25/24定义/PID/nonce/snapshot/预算/等待/boot/install/receipt/规范化/workflow。普通App和正式24launch不执行导出。
- 原路径测试扩充三个文件名，新增一个synthetic收集/负路径方法，声明100（36/12/24/9/16/3）+原独立5watchdog，仅云端执行。关键文件GameScene局部CI、四个CI脚本/共享读取helper、必要文档和本轮A提示词；承接v5.66未提交C文档，用户Team ID和旧未跟踪资料排除保留。本机只Git/AST/文本/diff，无测试/编译/设备运行/子Agent。
- 最新main官方包的身份/digest/CRC、双build/100+5、原正式证据及新trace/两PNG差分须经C实际复核；diagnostic collected只是字节收集，不认证GPU屏幕、完整运行态、美术或总目标。若新证据不能指导下一动作停止，不盲目继续。

C复核（2026-10-24）：本地/远端main39e51a7fe773ca61a1e2fd7577d6d2413e860d88与run40056829746/attempt1及manifest一致，completed/failure。官方artifact12546082201，desert-frontline-ci-v5.67-main-39e51a7fe773-run40056829746-attempt1，ZIP2055391 bytes、SHA256/API digest90a99bb0742c0adf2ca3fefbbb2ba36f065763b822f15e53e2e2fb181756e94e、全项CRC通过；缓存/private/tmp/desert-frontline-c-review-40056829746/保留。

- 双build、100实际回归+独立5watchdog、boot/install/HUD25与真实恢复通过。正式TACT/BUILD仍近乎全黑且同历史SHA218f100a6b8d532f83cd529c5d1cd5c9b64dd3a77aec192afd1fc3a960efca6f；1完成/1失败/22未运行，JUnit10/3fail/1准确skip，C整体不通过。
- 新诊断world/hud原图均2622×1206，分别1497599/436105 bytes，world确有地图/部队/战斗/迷雾，HUD完整可读；1.773s、无错误，核心事实前后hash均aceb87d02ed247ef018ee2a183525545e8d8344970cace6c5986188ec618999b。sourceEvent与封存trace、prewarm PID8004/nonce0be1ede548dc473981a0271ac91f2cbd/revision103及文件hash一致；真实窗口key/可见/前台、view未暂停。
- X仅据这一新差分证据批准有限world视口修复方向，不以离屏图代替屏幕，不宣称Apple私有根因或美术重构完成。不开子Agent，A/B/C串行职责不冒称独立交叉审查。

### v5.68 / 单一世界视口投影（技术项通过，C整体不通过）

日期：2026-10-24。

- 逻辑cameraRig改为SKNode，native camera nil、scene中心anchor、HUD直接挂scene；同一生产helper对world做逆倍率/负相机位移，仅变化时写节点，普通游戏与CI共用。几何/updateHUD/触摸收尾统一应用，pan/pinch以HUD稳定坐标度量并只乘一次逻辑scale；世界选择/命令仍取world坐标。
- 原HUD25的roundTrip类每case增加三倍率真实节点正逆换算，共75样本，严格留cameraProjectionSamples=3；恢复检查新增两轴scale、world变换及父关系/native camera状态。原九类/标签/26动作/5页/玩法/地图模型/fog/sonar保持。
- ready与共享validator使用world-node-affine-v1并严格核对实际绑定/矩阵与logical camera，旧协议与坏矩阵不能假绿。原100方法仅扩充schema负例，独立5watchdog保留；24正式PNG/等待/预算/设备/boot/install/receipt/规范化/重复图gate及非gate诊断均不改。
- 关键文件为GameScene局部视口/输入度量/契约/ready、scene_evidence/simulator_probe/check_probe_runner与本轮提示词和必要文档。本机只Git/AST/文本/diff，无测试/编译/设备工具/子Agent；保留并排除Team ID与旧未跟踪资料。须最新main官方云端双build/100+5/真实HUD25/全部24正向PNG经C验收才可接受本修复；75节点样本不是真实触控或多尺寸截图，UI全面美术/模型/地图重构与总目标仍未完成。

C复核（2026-10-24）：本地/远端main974622eb3640ae7ec0969ebc1b6d5e4dec1ba3b5与run40058443505/attempt1及manifest/summary一致，completed/failure、job10分9秒。官方artifact12546497692，desert-frontline-ci-v5.68-main-974622eb3640-run40058443505-attempt1，ZIP676034 bytes/43项，SHA256/API digest62295e429ad1a95d57f5f2f1138263ce1f588d92c67e7f9281f8f2bab320159c、全项CRC正常，缓存/private/tmp/desert-frontline-c-review-40058443505/保留。

- generic step48s与sim SDK39.693s成功，100实际方法（36/12/24/9/16/3）和独立5watchdog通过，boot首monitor200.787569s、一次install成功；未覆盖真实第二monitor。HUD148412 bytes、SHA7c1e3567a1b0efccd1fe3fdbe7d89e240ded5b5ccc36bab0d59c0f15fa5781b5与身份/descriptor一致，25×9/75节点样本/actual恢复及label审计零失败。
- 三个实际launch都已使用world-node-affine-v1、四绑定true/native camera nil、world(-43,666.5)/scale1匹配logical(43,-666.5)/scale1，两view中心(437,201)、屏内玩家单位6；这些CPU技术证据不修复GPU画面。两正式PNG仍68330 bytes/同历史SHA218f100a6b8d532f83cd529c5d1cd5c9b64dd3a77aec192afd1fc3a960efca6f，逐张目视黑屏。准确失败于第二页重复图，1完成/1失败/22未运行，JUnit10/3fail/1准确skip；实际nonce都不同，泛化完整性诊断不充当nonce根因。
- 诊断HUD436027 bytes仍可读，world152297 bytes变成大面积琥珀色形状，已不具前轮世界构图；两图2622×1206，sourceEvent与冻结prewarm trace、nonce/PID/hash/CRC相符。导出3.099749s、核心事实hash前后相同不等于图像正确或证明全部状态无回归。不能以旧world图替本轮诊断、不能把collected视为验收通过。
- work469.423s/cleanup10.226s、总479.649s，预算仍充足，不是Swift编译卡死。X按同类视觉连续失败规则停止自动试错提交；本修复不计成功，全面UI/地图/模型/陆海空重构总目标未完成。C结论留本地文档未提交/推送，避免仅为失败文字再触发同一代码CI；用户Team ID与旧未跟踪资料原样保留。本机只有Git/AST/文本/官方artifact读取与CRC/hash核对，无本机测试/构建/设备操作，无子Agent。


### v5.69 / 小地图直接有界绘制（待云端/C复核）

日期：2026-10-25。

- 用户续行后重新同步最新main并下载v5.68官方包，digest/CRC与历史记录相符；确认最近失败不是Swift编译卡死，而是正式屏幕黑屏重复。v5.54→v5.55新增的SKCropNode小地图是新的有限修复假设，不先宣称私有根因。百度搜索本次正常返回Desert Stormfront对应结果，未下载/运行第三方游戏或引入素材。
- 生产小地图改用普通SKNode直接绘制；真实符号包围框夹入内容带、camera box求交；世界/小地图正逆映射、点击、zoom、fog/sonar和命令保持。HUD25原bands类增加实际容器与子图元边界断言，原100方法+独立5watchdog和24正式probe/gate/预算/等待不改。
- 关键文件：GameScene局部小地图/契约，README/flow/flowchart/test/本日志及v5.69 A提示词。承接v5.68未提交C结论；原签名Team ID与旧未跟踪资料保留排除。未执行本机测试/编译/Simulator/设备命令，未开子Agent。
- 等待最新main官方artifact实测；全面UI/地图/模型/陆海空重构与总目标仍未完成，不能以本次改动或CPU契约当视觉通过。

### v6.0 / 战场视觉与操作布局重构（待云端验收）

日期：2026-10-28。

- 接续用户已有十种原创生成兵模与资源半成品，按 kind 共享至多384px纹理、裁透明边距，生产按钮复用肖像；实体 ready 验证实际挂载并记录尺寸。保留统一移动/战斗/生产、迷雾/声呐、死亡与重开链路，不搬运商业素材。
- HUD 改为深海蓝/沙金、28pt资源栏、底部横向分类与当前动作 dock；任务/小地图缩小，状态改为小阵营点/水平六格生命条，短码只随选中显示。25组合同新增小屏面积与战场中心留白。
- HQ/工厂/机场/船坞及村落改为共用等距顶面/立面体块；基础地形使用最多25种确定性细粒材质缓存，消除粗格线，沿岸泡沫收敛；不改地形或碰撞语义。
- 补齐原 workflow 引用但不存在的资源 checker，source 与实际 App bundle 均检查，增加6项直接正负例并归档资源报告；保留原24探针。v5.69 实际 work1039.732s接近1080s上限，采用1440s工作/90s清理/27min step，job55min保证metadata/upload有余量，不把延时当成编译修复。
- 已核验 v5.69 run40165304151/attempt1/main699e172 原包：artifact12588462536，digest/CRC一致，双构建/24图/JUnit10零失败1准确skip；小屏战术HUD占屏70.7%。它是旧版基线，不证明本轮实现。
- 本机只静态 diff/AST/JSON/YAML/plist；新实现尚未云端构建/截图。内置生图4次503，用户要求调查后发现成功项目与本会话服务路由不同；未擅自切换会话、全局配置或收费API。详见美术说明与work.md。
- 本轮关键文件：GameScene、Art、工程Resources、check_unit_art、workflow/runner/package和对应说明。总目标仍未完成：真实原生效果、易用性、进一步地图/兵模质量、动态海空表现与完整对局尚需逐步验证，不能以一次构建/固定截图冒充全面复刻。

### v6.1 / 紧凑选择文字实际边界修复（待云端验收）

日期：2026-10-28。

- v6.0精确7ba2ab3的run40699552229/attempt1官方包已核验：artifact12821393791，ZIP153519bytes，SHA256/API digest09b7b672f3e0bf77a34a63d6f8283b521b45cb52fffe245070e0fd5fea4e34a3、全项CRC通过。双构建与十种source/bundle资源、5+100+6脚本方法通过；失败在HUD合同15个小屏case的selection row文字边界，stateRestored=true，0/24正式截图，JUnit10/4fail/1准确skip，不计视觉成功。
- fitSelectionInfoRow改由HUDLayout行slot统一约束宽高，重置基准后按真实glyph框拟合/定位，不仅按typographic center或字宽；原容差、25矩阵和24探针不变，增加每行slot/bounds/font/scale原始证据。没有放宽gate或用旧图填缺项。
- 正常Git HTTPS在TLS握手失败，未冒称push成功；使用Altman-sam114认证的GitHub官方Git Data API逐对象验证，证明parent roundtrip、24blob、tree与精确7ba2ab3相同后force=false快进main；GitHub真实触发push事件。没有改全局配置、关闭证书校验、用其他SSH账号或重写历史。发布回执保存在本机临时证据目录。
- 关键文件GameScene及本日志/工作台；本机仅静态检查与Git/API操作，未本机编译、运行或测试。新行拟合尚待云端；全面视觉、真实触控及完整对局目标仍未完成。

### v6.2 / 云端 launch help 瞬时超时的有界恢复（待云端验收）

日期：2026-10-28。

- v6.1正常Git push成功，main精确8898d790e430cdd56f3cd98d87626f0218b41b99，run40704352161/attempt1失败。官方artifact12822649332，ZIP121271bytes，SHA256/API digest为1e39b3bc7c794845446fff1ac4a38c2ecba4abfe19d12fd7659ba09c61bb27d8，CRC及身份一致；generic/simulator均BUILD SUCCEEDED，源和随包十种资源检查通过。
- 准确故障是安装成功后，只读`simctl help launch`在原10s上限空输出超时124；boot167s、install35s均正常，App尚未启动。HUD缺报告、0/24正式截图、JUnit10/4fail/1skip；本次不能判断v6.1文字修复效果，也不是Swift编译卡死。
- 保持每次10s上限和原stdout/stderr能力检查，只有watchdog明确timeout且完整进程组清理receipt通过时重试一次；非超时、取消、缺失回收、能力不足、预算不足或第二次失败立即停止。两次原始日志与receipt分别保存，不覆盖失败证据，现有共享预算、boot/install、HUD25和24PNG gate不改。
- 新增9项直接云端正负方法，调用生产query/command，覆盖正常、一次恢复、二次失败、信号/永久失败、缺失回收、取消、不支持选项及预留预算；是synthetic CLI合同，不冒充真实设备结果。仅本机diff/AST静态检查，实际构建/恢复/画面须新SHA云端包复核。
- 内置生图第5次仍报gpt-image-2/team通道503；再次核对其他项目确用同一内置工具成功，无另装生图插件或CLI路径。供应路由差异只是候选原因，未验证切换能解决；不改全局设置、不借其他聊天生成、不转收费API。全面美术和交互目标继续进行。

v6.2 官方复核（2026-10-29）：main `99276c262481e9c8b40b37f6461e92c59be2546a`，run `40706434687` / attempt1，artifact `12825476491`，ZIP55117259bytes /159项未加密，SHA256 `c706d16f002db28b68a56be7f86c203458b54fe19403320ac5506baf6db59d6c` 与官方digest一致、CRC正常；缓存 `/private/tmp/desert-frontline-review-40706434687-attempt1/official/`。

- generic iOS 与 simulator均真实BUILD SUCCEEDED；JUnit10/0failure/1准确XCTest skip；109 runner方法、5watchdog及6资源正负例通过，十种source/bundle资产事实一致。
- HUD25×9全true，实际文字审计零失败、stateRestored=true；24/24正式独立截图/nonce/PID/原生PNG技术完整性通过。work1088.252s/cleanup20.968s；launch help首查成功，新增重试路径的证据是云端synthetic边界，不冒充本run真实超时恢复。
- 已查看相关正式战术/生产/陆海空/地形画面，贴图和HUD实际呈现，不再黑屏/缺层；但命令图标黑色低对比、道路整格灰底、浅水菱形框和植被简单仍须改进。此轮是构建/布局/资源与固定画面基线，不等于全面美术、真实触摸、完整对局或性能通过。

### v6.3 / 图标可读性与沙漠海岸材质精修（待云端验收）

日期：2026-10-29。

- 根据v6.2正式PNG修复系统图标：UIGraphicsImageRenderer先把白色符号真实栅格化为纹理，再由SpriteKit染青，避免直接使用延迟tint符号导致黑色图标。命中框、布局、26动作、5页和互斥pending均不改。
- 道路/岩脊复用沙地底色，减少平铺灰色菱形；原对角道路仅在无正交中介时补顶点连接，孤立路保留短段，地形/移动/寻路不变。基础表面纹理最多15变体，只在首次使用时缓存。
- 海岸只在真实邻陆边叠加宽浅水、冲洗与断续细泡沫，不再整格浅水菱形；减弱开阔水纹并保持成对波纹同向。棕榈改为曲线树干/叶片、叶脉/明暗和软影，村落与设施共享门洞、凹入屋顶、通风口及窗框，仍只在map/实体创建时挂节点并受原fog覆盖。
- 新增生图第7次原创HQ仍503（gpt-image-2/team），无新PNG，不冒称旧素材为新生成；百度桌面检索本轮正常返回游戏条目，参考现有游戏截图的紧凑命令区/自然沙地/陆海空形态，不搬运商业资产。
- 所选baseline=diff/文档链接；direct=精确新SHA双构建、HUD25与原24正式截图/资源合同，现有固定入口不可切分，不加无关探针、不调预算/门槛；本机不构建/运行/测试，不启动子智能体。关键文件GameScene、README、flow/图示、美术说明、日志与work；现有Team ID与文档流程整理不混入提交。

v6.3 官方复核（2026-10-29）：main `a0f41ccfb9044428262cb6a481faaa2dca293622` / run `40805991371`，两次attempt均保留原包，均不计总CI通过。

- attempt1：artifact12868697108 /532409bytes，digest `e3c42c45ab5c5f8cd43a93166e1f470bd96c58c7ea07f6767bd66ad5795d64d0`，36项未加密/CRC正常；双构建、资源、HUD25成功，原60s prewarm terminate超时，后续simctl log/list/shutdown亦超时，0/24正式图，JUnit10/3failure/1skip。未将缺图泛化nonce错误当作nonce实际重复，未改预算或App。
- 依据App已ready且多项simctl服务命令超时，只做一次同SHA有界重跑。attempt2：artifact12872633543 /53879938bytes，digest `6cf22410d7a1de38abd4ccd01344426922e82480fac6082e45127a1f79f62af9`，159项未加密/CRC正常；双构建、脚本、资源、HUD25/恢复、24独立正式PNG与scene ready通过，实际画面图标已染青、道路/海岸/棕榈精修生效。
- attempt2最终失败于boot evidence严格相等比较：实际monotonic相减序列化`1440.0000000000002`与配置1440不相等，真实boot命令均正常exit0、24图完整，但JUnit10/3failure/1skip。不能因画面完整就掩盖证据门禁失败；停止无修复重跑，直接修生产序列化。
- 两包分别缓存 `/private/tmp/desert-frontline-review-40805991371-attempt1/official/` 和 `/private/tmp/desert-frontline-review-40805991371-attempt2/official/`。本机只读证据/Git/静态检查，未执行本机测试或模拟器操作。

### v6.4 / 启动预算证据浮点序列化修复

日期：2026-10-29。

- `Runner.boot_device` 的 `deadlineAfterSeconds` 与其他时间字段统一保留6位小数，避免绝对monotonic时间相减的亚微秒舍入噪声破坏原严格预算合同。`validate_boot` 的精确预算检查、独立命令/receipt/hash/身份和deadline校验均不改，不重置/延长真实deadline。
- 新增1项云端synthetic直接方法，调用生产boot/保存/metadata：非二进制时钟原点复现旧实现的预算差异，验证序列化/原deadline不变；真实deadline增减1ms仍被严格拒绝。不是本机测试，也不冒充真实设备证据。
- GameScene/美术/操作保持v6.3不变；仅runner、直接回归、日志/work。所选baseline为diff和两个Python AST，direct为云端新边界与真实完整证据链；不加无关玩法、不降gate、不再盲目重跑。
- 生图：内置通道累计7次503；另通过公开[FLUX Space](https://huggingface.co/spaces/black-forest-labs/flux-3-image-klein)匿名实际生成沙地候选，seed55337666，页面标1024而DOM图像自然尺寸2048，均原样记录。原图导出未成功（CLI403/浏览器下载未触发），模型许可`flux-kommunity-license`正文需认证，尚未接入App；不以页面截图裁切伪造原图、不借其他聊天、不支付或下载运行模型。成功页面与exact prompt/source回执留在 `/private/tmp/desert-image-candidates-20261029/`。


v6.4 官方复核（2026-11-06补齐）：main `a53d342798892e2b9a0a7dfbc29ffc7e3b8dc665` / run `40819582266` / attempt1，artifact `12874910247`，53,881,516 bytes / 158项未加密，SHA256 `9dda0f1ffd7b5b69ab3cb6313de15772eae7ff1ece208e647442c919778ddf0a` 与API一致，CRC与身份正常。缓存 `/private/tmp/desert-frontline-review-40819582266-attempt1/official/`。

- generic与simulator真实BUILD SUCCEEDED；110 runner方法、5 watchdog与6资源正负例通过；JUnit10/0failure/1准确XCTest skip，十种source/bundle事实相同。HUD25成功、stateRestored=true，24/24独立原生图完整。work798.709s/cleanup38.861s，严格boot预算门禁通过，未改validator阈值。
- 目视战术/生产/陆战/海岸/航母图：图标正常、兵模落地、道路海岸改善；选择卡仍遮挡战斗，几何建筑/岩石/村落与车辆风格不一致。云端修复通过不等于完整复刻、真实触摸或长期性能验收。

### v6.5 / 统一设施与环境美术、压低战斗信息卡

日期：2026-11-06。

- 本轮内置image_gen实际成功生成十类设施、三类环境图，另对工厂做一次同工具编辑；选定13张RGBA原图逐字节复制到项目和用户指定目录，完整提示词与来源见 `md/art/v6.5-generation-prompts.json`。既有十种车辆/海空单位继续复用，当前23资源清单/source/bundle合同同步扩展；不再沿用旧503作为当前结论。
- 十类设施进入原实体贴图/生命条/施工/迷雾链路，建筑锚点对齐原tile；岩石、棕榈、村落只替换原mapNode环境入口，不改变地形、道路、寻路、海岸或经济/战斗。384px共享缓存，不创建逐帧美术节点。
- 小屏选择卡92pt降为64pt，四项事实双列、队列移至标题右侧，原44pt控件/26动作/5页不变；生产HUD契约新增事实槽互不重叠检查，原文字拟合、恢复与失败gate不放宽。
- 百度移动站查询真实返回200与Desert Stormfront/Noble Master相关条目；只用于参考定位，不采用下载站关于更新或玩法的未核实宣传。未下载商业素材或引入第三方运行依赖。
- 选定baseline=diff/相关JSON、Python AST与文档链接；direct=云端generic/simulator构建、23资源随包检查、HUD25与原24正式截图（现有入口不可切分）。不本机构建/运行/测试，不启动子智能体；工程Team ID及原有无关文档整理不混入提交。

- 为让新HQ/工厂/机场有正式屏幕证据，将原build探针从重复air构图改为base焦点，仍为24项、原page/marker/等待/完整性门槛不变；GameScene仅CI分支选择原始HQ与基地相机，fixture事实要求四类初始设施实际挂图。ci/probes.json纳入本轮编辑和JSON静态检查，不新增探针或改验证器。

v6.5 官方复核（2026-11-09）：main `d2a339633d0e6a1609a860b85466853ff1835232` / run `42168783661` / attempt1，artifact `13480423270`，62,752,584 bytes / 158项未加密，SHA256 `7bc066814158f02aabf6c083dfa8197b01221eacca203f6e49bc511793e62c99` 与API digest一致，CRC、branch/SHA/run/attempt、PNG及直接trace摘要均一致。原包缓存 `/private/tmp/desert-frontline-review-42168783661-attempt1/official/`，只读复核记录为同级 `review.json`。

- generic及simulator日志均真实`BUILD SUCCEEDED`，分别约35s /34.960s；110 runner方法、5 watchdog与6资源正负例通过。JUnit10项、0failure、1项准确XCTest skip；source与实际bundle的23资源逐项一致。
- HUD25组合九类检查全通过，实际文字审计0失败，`stateRestored=true`；24/24正式图、独立PID/nonce、20种实体及3种环境真实挂载通过。work636.890s /cleanup10.764s，总模拟器阶段约10分48秒；本次正常首次boot96.161s、安装71.857s，没有编译卡死证据。
- 已逐张目视24张正式原图：HQ/工厂/机场/船厂、岩石/村落/棕榈与陆海空兵模正确呈现，64pt选择卡有效。但常驻顶部说明、密集底部区和小地图冗余边带仍占战场，构成下一轮HUD改进依据。双方向静态兵模、真实触控、完整对局和长期性能的证据边界不变，不将固定图说成完整复刻或发行品质验收。

### v6.6 / 摘要选择卡与按需详情（技术通过，文字可读性待修）

日期：2026-11-09。

- 根据v6.5正式24图目视，默认小屏选择卡64→44pt、分类区52→44pt、动作dock60→56pt、任务40→32pt，小地图去掉20pt重复边带；所有命令、分类、缩放及新Info/Close命中仍至少44pt。
- 默认卡改为单位/数量、HP和当前动作/威胁摘要，Info通过生产HUDRoute展开100pt五项事实及完整队列，Close收起；平板对应52/156pt。生产中顶栏保留全局队列数；状态仍来自既有GameEntity/BuildOrder，未建立第二份玩法。切页和详情保留pending，SKRM收起详情。
- 短提示的文字、面板/阴影/边光共享单调时钟期限，3.2s后0.45s内完全淡出，隐形时触摸归还world；HUD重建不重置提示期限，胜负提示常驻。
- 原25尺寸/页面、九类检查与文字审计保留；每组合新增展开→收起两次生产路由、五事实槽互不重叠、文字边界、pending/队列/选择、中心留白、精确恢复与隐形提示穿透。renderer与runner/metadata协议同步，新增一个直接synthetic方法含14种假绿拒绝；原生selection-cycle固定图另要求展开详情，仍是原24图。
- 本机仅diff、相关Python AST与文档链接静态检查；未执行本机测试、构建、App或设备操作。新实现尚待精确SHA云端双构建/合同及正式图，不先宣称画面、真实触控或完整对局通过。未改workflow、runner预算、设备策略、美术资源与玩法。

v6.6 官方复核（2026-11-09）：main `f7c9b54b8a2dd97f0889632e343278e2f6c13d95`，run `42574668725` / attempt1 / artifact `13655636333`，65,045,228bytes /159项未加密，SHA256 `772c83bb55ac89ee8dc7f733b0f3828c665c8de2263ad5a6d9bc5d5cb6e601a8` 与API一致、CRC/身份/实际PNG与trace摘要一致。缓存 `/private/tmp/desert-frontline-review-42574668725-attempt1/official/` 与同级review.json。

- 双构建真实成功（generic61s），111 runner方法、5watchdog、6资源方法通过；JUnit10/0fail/1准确XCTest skip，23source/bundle一致，HUD25及50详情状态/隐形提示路由通过并恢复，24/24独立正式图完整。
- 实际`launch-output-options`首次10s查询超时124，回执确认reaped且进程组已不存在，按原有一次重试在0.805s内成功；不是Swift编译失败，不取消/放宽gate。本轮提供v6.2有界恢复的真实动态证据。首次boot138.475s正常，work789.309s/cleanup15.084s。
- 24图已逐张目视：默认44pt卡与展开详情正确、提示面板完全消失，Orders页HUD面积在667/852/874三小屏分别约44.75%/35.11%/33.68%。但任务正文显示为`Ho…`，部分默认帮助/idle摘要也过度截断；9/10pt文字槽对实际字形高度不足，合法ellipsis和合框检查不能保证完整传达短信息。保留技术成功结论，视觉可读性须下一轮扩大必要字槽并加正常短文本完整显示检查，不能把绿色CI当作已满足易用性目标。

### v6.7 / 关键文字完整显示与海空战自然特效（素材已由v6.8复核）

日期：2026-11-09。

- 针对v6.6实际Ho…和Read…，小屏目标卡32→36pt，任务正文与默认摘要字槽增至12pt；目标、默认指令必须完整显示原sourceText，25组合报告增加essentialText且ready同步门禁。海岸目标文字压缩表述但保留进度/SY/SON/CB/奖励，未改任务规则。
- 内置image_gen两次成功生成水柱及火焰烟尘，原RGBA逐字节保存Art/Effects与用户指定目录；完整提示词、原生成文件/来源/尺寸/摘要见md/art/v6.7-generation-prompts.json。清单/source/bundle覆盖25资源，未脚本抠图或引入商业素材/外部依赖。
- showArtworkImpact复用原384px解码/裁边及缓存，原水柱/舰体命中/反潜喷溅/陆空爆炸入口使用自然位图并有界清理；保留原fog、已知目标、发射延迟与单次伤害。舰载机三机编队、发射/拦截复用现有飞机纹理；收细六处炮弹/导弹/火箭轨迹、烟尾与光晕，潜艇接触标签抵消水平镜像。
- 相关固定图的fixture要求实际水柱/火焰挂载及三架纹理舰载机；原25HUD/50详情/24原图保持，直接协议负例增加三类关键文本假绿拒绝（仍1方法，合17分例）。不改workflow、超时预算、设备策略或玩法。
- 本机仅diff、相关Python AST/JSON与文档静态检查；尚待精确新SHA云端双构建、25资源alpha/随包、关键文本/25HUD/50详情/24原生图及目视，不提前宣称画面或真实交互验收。


v6.7 官方失败复核（2026-11-09）：main `2a2235bad2b05b252479101de0cf11dedabb6b06` / run `42578898847` / attempt1 / artifact `13656407685`，142,799bytes /33项未加密，SHA256 `ea13e9678c2ee812acec95dedb041b305ed81e6c0b5905fd28904ffdaa892007` 与API一致、ZIP CRC/身份正确。缓存 `/private/tmp/desert-frontline-review-42578898847-attempt1/official/`。

- generic和simulator均真实`BUILD SUCCEEDED`，111 runner方法通过；模拟器boot40.553s、安装成功，work194.121s/cleanup5.935s。失败是`hud-contract-read-and-validate`，不是Swift编译卡死；JUnit10/4failure/1准确XCTest skip，24正式图全部未运行，不能以旧图替代。
- HUD恢复true，25组合中375/393/402高小屏的air/rally与naval/attack-move共6组selected全文false；任务标题/正文已完整，新增门槛正确拦截。原因是pending长句还追加防空摘要，后续修复应缩短操作指令、保留命令标题和必要事实，不放宽gate。

### v6.8 / 待命指令可读性修复（云端通过）

日期：2026-11-09。

- 四类pending摘要改成简短的下一步操作，原命令/设施/支援名称仍由卡片标题说明；pending不再拼接选中空军的防空摘要，详情和战场提示沿用原事实。未改选择、pending互斥、触摸路由、AI、战斗或SKRM。
- 保留关键全文与全部原HUD/资源/正式图gate；精确SHA的双构建、25HUD/50详情/24截图及v6.7特效目视已复核，详见下方官方记录。
- 内置image_gen两次生成/编辑八方向坦克候选并保存用户目录及完整提示词；首图方向重复且底色alpha非零，第二次已改为八个不同朝向及alpha0背景。运行时图集、锚点和转向尚未实现/验证，本轮不纳入游戏或宣称八方向已完成。


v6.8 官方复核（2026-11-09）：main `2d3e98f776c5bf5f59c5a0e49e6264f86fc0892f` / run `42581147286` / attempt1 / artifact `13657901898`，65,241,140bytes /158项未加密，SHA256 `85ce88236614f60b94b25ff659871fdd79b65212bbaf217e0998b7c1d3132d45` 与API一致、ZIP CRC/branch/SHA/run/attempt及正式PNG/直接trace摘要一致。缓存 `/private/tmp/desert-frontline-review-42581147286-attempt1/official/`，只读复核与逐图备注见同级 `review.json`。

- generic和simulator均真实`BUILD SUCCEEDED`，111 runner方法、5watchdog及6资源方法通过；JUnit10/0failure/1准确XCTest skip。25资源source/bundle逐项一致，25HUD关键全文全真、50详情状态和原状态恢复通过；24/24正式图独立PID/nonce且完整，没有失败stage，work711.025s/cleanup10.082s。
- 已逐张目视24张原图：任务正文及默认摘要完整，白水/火焰烟尘、三架纹理舰载机和正向CONTACT实际显示。v6.7新增美术在本SHA获得正式画面证据，未以其失败run或旧包代替。
- 仍有明确画面债：陆战炮击和常驻命令线较粗、海军尾流/射程圈较几何，部分固定指令marker被HUD遮挡。技术通过与本轮修复成立，整体精细度、物理触控、完整对局和长期性能仍未达到总目标，不将绿色CI冒称完整复刻或发行品质。

### v6.9 / 坦克八方向实体美术（云端通过）

日期：2026-11-09。

- 两次内置image_gen生成/修正同一坦克8向图集，原RGBA原字节保留用户指定目录与Art/Directions；拒绝首图非透明背景和重复朝向，选定图/完整提示词/来源摘要见md/art/v6.9-*。不脚本抠图、重绘或借用商业素材。
- 同一GameEntity.artworkNode使用八个共享UV格和统一74世界格/地面pivot，1536px整图解码、每格384px；只读原移动/合法目标决定视角，轻微迟滞防边界抖动并补偿sprite父镜像，停止保留末向。玩家/AI同一链路，原单幅仍作头像/缺图兜底，其他九类机动单位仍两向；不新增玩法或伤害状态。
- 清单/source/bundle增加图集，八格要求透明、非空、不同alpha摘要；云端同一生产函数检查八向×两父镜像及精确恢复，ready与runner/metadata拒绝缺格、重复索引、错镜像、假true、未恢复或兜底。原HUD25/详情50/24正式图与所有原门槛不变。
- 本机仅做diff、AST/JSON、文档和原字节静态检查；双构建、26资源、八向合同及正式图已由下方精确SHA复核，真实触控/完整对局与全军方向仍不在该证据范围。


v6.9 官方复核（2026-11-09）：main `b096db605b190119cc9acc05e48b194d6ac68310` / run `42584596625` / attempt1 / artifact `13659925122`，65,229,344bytes /158项未加密，SHA256 `e50d417d9a9e327c132e769d8b3802822988293ac53a2e3dd478f1677e745a4c` 与API一致，ZIP CRC、身份、PNG/直接trace摘要正确。缓存 `/private/tmp/desert-frontline-review-42584596625-attempt1/official/` 与同级review.json。

- 双构建真实成功（generic31s），112 runner方法/5watchdog/7资源方法通过；JUnit10/0failure/1准确XCTest skip；26资源source/bundle逐项一致，八格透明与不同alpha摘要通过。HUD25关键全文、50详情状态、恢复和原24正式图通过；work774.075s/cleanup11.548s，无失败stage。
- 已逐张目视全部24张正式原图：坦克在基地、陆战、战损与选择中呈现实际不同侧/斜向视图、比例和底部锚点，无整底色或相邻格串入；全24launch的八向×两父镜像CPU case、精确恢复及实际pose为真。该证据不是八张独立原生方向图、真实移动对局、履带动画或全军八向完成。
- 下一轮明确改进：炮击/指令叠层过粗，海军尾流较几何，部分固定marker在HUD后；源码还确认commandIntentNode未补偿父镜像且每帧重建节点，focusFireMarker在SKRM的effectsLayer.removeAllChildren后未重挂。只按这些实际问题继续，不重跑已验收SHA。


### v6.10 / 战斗叠层清理与镜像指令修复（云端已复核）

日期：2026-11-09。

- 据v6.8/v6.9正式图，将普通贯穿全屏粗炮线替换为短暖色弹迹，0.09…0.28s视觉飞行后淡出；既有fire/伤害/导弹/火箭/海军齐射入口不改，不新增命中回调。命令虚线、端点和范围圈降低遮挡（防空威胁警示强度保留），海军泡沫改为低对比断续泡沫线，原方向/镜像/显隐和迷雾保持。
- 指令提示预建三节点、集火预建四节点复用，取消选择只隐藏，避免原每帧创建一批SKNode。commandIntent端点改由SpriteKit从entityLayer转换到本地，修正父镜像导致的方向错误；focus根被SKRM清除后在原刷新入口重挂。集火改为空心括线、紧凑标签和细HP条，仍读同一合法目标和HP。
- 云端同一生产入口检查两种父镜像的真实端点、节点身份复用、根重挂和原指令/战斗/选择恢复；ready/runner/metadata共同校验有符号坐标与完整证据，增加12类直接拒绝负例。原HUD25/详情50/24图和26资源/坦克8向门槛不放宽。
- 本机只做静态检查；新SHA云端双构建、直接合同与正式画面待验证，不宣称真实触控、完整SKRM、长期FPS或整体高档品质已验收。固定command marker被HUD遮挡问题保留后续处理。
- 空军候选另有4次内置生成/编辑，银白稿有边缘残片，哑光石墨灰加边距稿较干净；原图和完整提示词保留用户目录v6.10-candidates，未接入本轮游戏。

- 正式 `main` SHA `90aaaf93e557930510aa8a389fa618afab72649e`，run `42589790371` / attempt1 / artifact `13662086373`；原ZIP 64,648,183bytes、159项未加密，SHA256 `32abd88cee00825cfcde06c04677ba1ced2286f0bbcf4e55c09a977c7bed93ec` 与API一致，CRC与身份通过。证据 `/private/tmp/desert-frontline-review-42589790371-attempt1/{ci-results.zip,official/,review.json}`。
- generic约41s，generic/simulator均真实 `BUILD SUCCEEDED`；113 runner方法通过，JUnit10项/0failure/1准确XCTest skip；26资源source/bundle一致，25HUD与恢复、24正式图和两镜像端点/节点复用/根重挂/状态恢复均通过。work1041.926s / cleanup14.502s，boot等待156.608s，未发生构建卡死。
- 全24原生PNG逐张目视：陆战短弹迹与海军低对比尾流改善，没有黑屏或图集实底；三种固定命令标记仍被底栏遮挡，窄体标题与密集边框仍需优化。尚不覆盖真实物理触控、完整对局与长期性能。

### v6.11 / 空军八方向与 HUD 层次调整（云端已复核）

日期：2026-11-09。

- 选用前轮4次内置生成/编辑后的战斗机图集；本轮直升机经3次内置生成/编辑，修正格边距、彩色碎片与金色边线，最终原RGBA复制仓库及用户指定目录。完整提示词和摘要见 `md/art/v6.11-generation-prompts.json` 与 `md/art/v6.11-air-directions.md`，没有外部商业素材或脚本重绘。
- 两机型共享原图集解码与玩家/AI姿态入口，固定格/高度、停止保留朝向并抵消父镜像；只读移动或合法已知攻击目标，不改阴影/选择/战损/迷雾/死亡/SKRM、飞行或伤害数值。临时渲染样本仅供缺该机型的云端fixture检查，不入实体表/场景，并与实际entity明确区分。
- HUD标题改正常宽度Avenir Next，面板改石墨色与柔边，当前分类用金色底线，pending保留金色边/底线，STOP/Target可用状态改细青色底线；原44pt命中/布局/完整文字/路由保持。固定命令图的MOVE/AMOV位置与ATK目标布局调整，新增真实节点含caption屏内无遮挡合同，不改玩家实际命令位置。
- 本机仅静态检查，3Python AST、28资源路径/digest、文档链接和diff通过；新ready静态估算低于原8000bytes门槛。新SHA双构建、28资源/两空军八向两镜像与恢复、25HUD/50详情/24正式图尚待云端，不宣称完整复刻、真实触控或全军方向/动画完成。

- 正式main `38bd6ef9f14fb923568509d2169237dae67a920e`，run `42638430426` / attempt1 / artifact `13686675379`；ZIP63,926,872bytes、158项未加密，SHA256 `31aa6f08d483e6fca0f9ec0557d5b8758f6f1bb2d84fe7c4285bf7885448beba`与API一致，CRC/身份/直接trace与PNG摘要通过。证据 `/private/tmp/desert-frontline-review-42638430426-attempt1/{ci-results.zip,official/,review.json}`。
- generic约57s，generic/simulator均真实BUILD SUCCEEDED；115runner、5watchdog、7资源方法通过，JUnit10/0failure/1准确XCTest skip；28source/bundle资源逐项一致，两机型八向×两父镜像/几何/恢复及存活实际姿态全真，subject准确区分缺fighter场景的detached-renderer。25HUD/50详情/恢复与三个commandUnobscured通过，ready实际最大6548bytes，原8000门槛未变；work1067.846s / cleanup10.735s，无失败stage。
- 全24原生PNG已逐张目视：正常宽度标题与细状态线清晰，MOVE/AMOV/ATK含caption完整露出；两空军侧/斜视图比例可读，无实底或邻格串图。未覆盖每个方向的独立原生截图、真实物理触控、完整对局、独立旋翼动画或长期性能；其余七类机动单位仍两向镜像，地图迷雾格线仍较明显。


### v6.12 / 战列舰八方向与迷雾格边（云端已复核）

日期：2026-11-09。

- 战列舰经3次内置生成/编辑，选石墨灰水线/透明/带边距稿，原RGBA与完整提示词见md/art/v6.12-*和用户指定目录；source/bundle新增至29资源、四图集。
- 共享原八向迟滞/镜像补偿与合法目标读法，舰体固定世界格160/中心锚点/高度8；不改海战规则、主炮执行、AI、声呐、迷雾、碰撞、尾流或SKRM。新增云端战列舰八向两镜像/几何/恢复与实际姿态，保留既有坦克/两空军合同。
- fog形状去掉原1pt重叠，精确共享边并关闭形状抗锯齿，以消除重复alpha格线；原可见性集合与0/0.48/0.86透明度不变。云端新增实际path/位置、栅格设置和alpha匹配证据，实际消线与无裂缝仍待原生PNG核实；不先称高档地图完成。

- 正式main `706c23443629243e8d095a14dd01e886a4632bb6`，run `42643835030` / attempt1 / artifact `13688292104`；原ZIP63,654,864bytes、159项未加密，SHA256 `f3a444b50e4ea393bfabc27a7e8c90fa4eb1bc84081e064afac6a53dc52352f7` 与API一致；CRC/身份/manifest/JUnit/直接trace与24原图摘要核验通过。证据 `/private/tmp/desert-frontline-review-42643835030-attempt1/{ci-results.zip,official/,review.json}`。
- generic约61s，generic/simulator均真实BUILD SUCCEEDED；117runner、5watchdog、7资源方法通过，JUnit10/0failure/1准确XCTest skip；29source/bundle资源逐项一致，战列舰/坦克/两空军八向两父镜像/几何/恢复及实际姿态、720迷雾节点path/位置/raster/alpha、25HUD/50详情/恢复和24正式图全部通过；ready实际最大7373bytes，8000门槛不变。work1201.339s / cleanup24.359s在原预算内。
- 本run保留一次可恢复阶段失败：boot-wait:1在CoreLocation数据迁移等待240.746s后exit124，owned CLI已reap，TERM后post-reap进程组检查确认absent；既有同设备纯监控续等40.348s后正常exit0并Finished。四角色/help/initial/wait1/wait2、同UDID、cap/预算/CLI回执和原始日志已复核；监控之间没有重启/换设备，不把该记录抹成“无失败stage”。最终boot、所有探针和整体gate成功，慢启动仍是已知云端环境风险，非Swift编译卡死。
- 全24原生PNG已逐张目视：战列舰侧/斜向自然比例和固定锚点可读，无实底或邻格串图；既有坦克/空军/HUD/战损和命令图正常。原迷雾深色叠格线明显减少，样本0.6/1.0缩放未见明显内部裂缝；地图外缘细线和阶梯式可见边界仍需美术优化。并不证明全部八向独立原生截图、真实触控、完整对局、连续缩放/长期性能或整体完整复刻。
- 验收后的README/flow事实纠错、美术状态和本条结论留作本地文档补记，不为纯文档再次触发固定全套CI；原有工程Team ID与文档整理保留。


### v6.13 / 航母潜艇八方向与完整海军共享入口（实现待云端）

日期：2026-11-10。

- 内置生图5次：航母2稿、潜艇3稿，重点修正格边距与边缘碎片；选定原始透明RGBA复制仓库及用户指定目录1，完整提示词见md/art/v6.13-generation-prompts.json。31资源/六图集，未使用外部商业素材或脚本绘图。
- 三类海军统一load/refresh/audit入口，保留战列舰160世界格，航母176/潜艇116，中心锚点/高度8；共享只读目的地/已知目标的八向迟滞与父镜像补偿。实时航母护航/队列cue移到选中舰体下方信息行，继续原数据/显隐生命周期，不把固定角度线框叠到转向甲板。
- 云端海军证据用每舰每检查逐方向bit mask，完整255表示实际八向均通过；正/负镜像、两次几何、精确恢复/存活实际姿态和缺实体的detached-renderer均明确记录。parser补三舰缺项/缺位/布尔/溢出/未恢复负例，原8000bytes门槛和24正式探针保持。
- 本机仅静态：3Python AST、2JSON、31资源路径/digest、28文档链接/围栏与git diff --check通过；以前轮ready结构估算新payload最大7115/8000bytes。尚待精确SHA云端双构建、31source/bundle、三舰方向合同及24正式原图逐张验收，不能以静态检查替代。
- 四类陆军多方向、独立炮塔/旋翼/螺旋桨动画、自然地图边界、真实触控/完整对局/长期性能及整体复刻仍未完成。前轮慢启动是CoreLocation数据迁移，现有有界同设备续等已实测恢复；本轮不盲改工作流或放宽预算。


### v6.14 / 同场景截图恢复与HUD材质打磨（待云端）

- 最新v6.13的generic与sim双build均成功，run42651313363失败点为MOVE正式截图CLI超时，只有5/24图。保留原失败证据，不将此称为Swift编译死锁。
- 截图首次45秒，仅在owned CLI超时且完整回收后同设备/PID/nonce/ready重读一次；原180秒截图总预算及1440秒work不增加。独立候选隔离迟到旧输出；metadata复核原始日志、身份、时限、回收与rawImage，manifest保留日志和失败候选。新增超时恢复、场景变化、取消/非超时/回收失败、摘要篡改及独立metadata负例。
- HUD分类去重副标题、提高命令文字、柔化石墨面板并突出Advance/可用Target；沙地/海面细纹烘焙到既有材质缓存，无逐帧成本或玩法改动。
- 内置imagegen已8次尝试四类陆军八向，侦察车修正了斜向，但透明输出彩边/维修车白底尚未达到接入要求。候选保存用户指定目录1，提示词md/art/v6.14-generation-prompts.json；未把候选冒称正式兵模。进一步图像处理等待用户选择，代码/云端工作继续。
- 本机仅AST/文本/diff检查；云端及24正式PNG尚待精确SHA验证，完整复刻与整体高档品质仍未完成。


### v6.15 / 单标题分类的真实节点与证据同步（待云端）

- v6.14 run42687256502/attempt1精确SHA 2afc543899625e705850c0618f236d9deeb67164 已下载并核对原包：artifact13705878046，159283bytes，SHA256 924520411a108386b78df5c260007a79332e6ae758d26021b21424076b6fbaea，33项且未加密。双BUILD SUCCEEDED、121脚本回归与31source/bundle通过；正式0/24。
- 实际失败为新增单标题分类与原两行就绪检查未同步：HUD contract producer成功且恢复，essentialText/模型/地图/迷雾/投影均通过，hud=false导致prewarm就绪超时。另launch-help首次60秒超时后原同条件恢复成功。work464.096s、cleanup21.302s，不是编译卡死或截图恢复失败（后者尚未执行）。
- 删除分类空副标题节点及其审计注册；就绪按分类/命令真实节点名字检查精确title或title+subtitle、非空白、显隐与alpha。新增hudText policy与实际计数，parser拒绝缺分类/缺命令状态/隐藏/旧结构/数值冒充；审计要求分类title和命令两行，新增缺标题与旧subtitle负例。预算、资源、24图和其他门槛不变。
- 修复为本次UI改动的直接后续，将重新等待main精确SHA云端与原图，不回退本机运行。


### v6.16 / 合并HUD文字规则并补失败定位（待云端）

- v6.15 run42689909487/attempt1原包160855bytes、artifact13707117889、SHA256 baac3cd41dcf71887ce3d40aa09f541de28986fdedca2e868fa266f32d9736de，精确SHA40be549283a9057c4ebdbf78ff359aa88e6bc842已核对。双build、122脚本回归、31source/bundle通过；正式0/24，work511.049s/cleanup47.714s。首boot-wait超时后同设备恢复成功，最终失败仍为prewarm readiness。
- 原生hud已true；HUD producer stateRestored=false。源码审计另有expectedIDs仍强制五个已删除的分类subtitle，这是确定存在的必败条件；不能将未采集的报告冒称审计通过。
- 将就绪检查与Swift文字审计合并到同一hudControlTextIDs/expectedHUDControlTextIDs规则，完整保留命令两行、分类单标题、精确ID/非空白/可见/数量以及恢复/布局全部门槛。补有界失败诊断，输出首个文字问题与前三个失败case，避免只看到超时；不是通过证据。
- 再次按main精确SHA云端复核，不本机测试；若仍失败以新增原始诊断决定下一步，不盲放宽合同或预算。


### v6.17 / 修正短命令状态文字高度（待云端）

- v6.16 main5f352e242244d45fcf3229c8093c98ec91cffdea / run42692732568/attempt1/artifact13709850480，原包75499021bytes/185项，SHA256 2fd0c88b9da5c6ea7ff1d8e9e5a65d3fedcb8769b694abd5e96de41fa2a5643c；身份、未加密/CRC/digest、manifest、JUnit10/0failure/1准确XCTest skip、双build、122回归、31source=bundle、25HUD/50详情、24正式PNG已复核。ready最大7207/8000，work1065.386/cleanup12.474。
- 真实AMOV截图首命令45秒上限超时，owned CLI已reap并以signal0确认进程组不存在（KILL原生EPERM按既有合同核对）；同设备/PID/nonce/ready第二次exit0，原始PNG和日志摘要均绑定，总170.258748s<180，无重启/换设备/替代图像。另boot-wait与launch-help各有原有有界恢复；保留三条失败stage，不冒称零失败stage。
- 24原始PNG已逐张目视：未见黑屏/缺层/系统通知；三个命令无遮挡、海空与三舰图集正常。但guard/push短词因8pt字仍用10pt高槽而被省略，不能以绿色CI冒称UI全部验收。
- 将命令副标题槽高度10→12、中心不变；ready与Swift审计共用shortCommandCaptionComplete，要求8字符以内命令状态完整显示。长动态文案保留既有前缀省略；不改路由、玩法、资源或预算。将用新SHA复核原链路与原图。


### v6.17 / 最终云端与原图验收

日期：2026-11-10。

- main/origin/main精确实现SHA为44f4e6573a07c58ed1f22b3c514127a61a1bff51，run42697509272/attempt1/artifact13711272053；原始ZIP 75588935bytes/182项，SHA256 d2e10bbc6e24a2fc5d2f2ffae54d896679026aa5a93ab5b68914288f90c18c8c。官方digest、未加密/CRC、branch/SHA/run/attempt/version、manifest、JUnit和原日志已核对。
- generic设备与sim双BUILD SUCCEEDED（generic52s），122脚本合同0failure/0error；31资源source/bundle与项目清单一致。25 HUD尺寸/页面与50详情状态、实际文字审计/恢复、六类八向与镜像/几何/恢复、720迷雾、叠层及24独立场景/PID/nonce/PNG均通过。JUnit10/0failure/1准确XCTest skip；当前无XCTest target，不能称XCTest或真实触控通过。
- 本run全部24截图均首次成功，无失败stage；ready最大7202/8000bytes，work861.156s、cleanup19.402s。前轮v6.16真实AMOV截图超时恢复证据仍完整保留（170.258748/180s），本轮不重复注入故障或冒用旧截图。
- 全部24官方原图逐张目视完成：guard/push短状态已完整；五页分类/生产价格/任务与选择事实可读，三个固定指令无遮挡，详情展开正常；空军、坦克、三舰方向与水柱/战损图层可见，未见黑屏/缺层/系统通知遮挡。图片不是全方向逐帧、实际手势、完整对局或长期FPS证据。
- 原包/official/review在/private/tmp/desert-frontline-review-42697509272-attempt1/；前轮通过和两轮失败包均保留。命令入口为现有workflow的generic xcodebuild、ci脚本回归、simulator_probe与package_results；本机只Git/diff/AST/JSON/资源元数据/链接和官方包只读复核，未本机编译、运行App/模拟器、simctl或CI测试，未开子智能体。
- 总目标仍有四类陆军候选清理/接入、独立动画、自然地图/迷雾边缘、真实触控/完整SKRM/长期性能与整体复刻。内置生图8稿及提示词已保存目录1和md/art；前三类彩边、维修白底，均不接入。工具外图像处理选择尚未收到明确回复，未绕过生图工具约束做脚本抠图。
- 验收补记/README事实修正/美术状态与工作台留本地，不为纯文档再次触发固定全套CI；原有文档整理、工程Team ID两行与未跟踪历史归档保留，未混入本轮实现。

## v6.18 陆军方向美术与生产预览（云端验收通过）

- 接续44f4e65，本轮内置生图8次，新增侦察/火炮/防空/维修四张4×2透明图集；火炮留白/炮口、防空与维修白底碎片经模型编辑修正，源文件保存用户指定目录。完整提示词见md/art/v6.18-generation-prompts.json，未使用其他图片编辑工具。
- GameScene复用原方向函数/实体状态，固定格/锚点、抵消父镜像；生产按钮使用同缓存SE模型。ci增加35项source/bundle和32视角×两镜像/几何/恢复、实际姿态与生产预览检查，ready保持原8000字节上限。未改workflow预算/门槛。
- 新任务现场核对最新两次run已success，无当前挂起run；此前卡死修复沿用44f4e65链路，本轮仍需新SHA构建与原生包确认。百度不可访问，查阅官方App Store的沙漠陆海空与油田争夺设计，仅作为参考。
- 本机仅静态检查；未运行本机build/模拟器/探针/回归，未开子智能体。完整复刻、地图继续细化、独立动画、真实触控和长期性能仍未完成。

- 精确验收：main/56f76493c3e95e64c704af6690a95f24ef5f6476，run42731402355/attempt1，artifact13724179997；未加密ZIP74360375bytes/182项，SHA256 a10af095d8873bcc62007a8c02686cf040aa199e227ead2383d5477be4590a39。身份、官方摘要、manifest/JUnit/双build/日志/35资源source=bundle已复核。124脚本合同、25HUD/50详情态、24正式原图通过；ready最大7446/8000，work330.664s/cleanup3.291s，全部截图首试成功，无失败stage。JUnit10项/0failure/1准确XCTest skip（无target）。
- 全24原图逐张目视，四类新陆军及生产预览清晰，无明显白底/炮管裁切/缺层/文字挡住三命令marker。战争迷雾仍有硬菱形轮廓，继续v6.19只向已明亮区域添加羽化暗边。证据/private/tmp/desert-frontline-review-42731402355-attempt1/；只读复核脚本/private/tmp/desert-review-v6.18.py。没有将云端耗时改善归因于未测优化，generic build约20秒，当前无编译卡死。

## v6.19 迷雾内侧羽化（待云端验收）

- 依据v6.18全部24原图的硬菱形雾边，GameScene加入四邻内侧黑色羽化：边界alpha补偿、smoothstep衰减、四边max、精确菱形fillTexture裁切；0/.48/.86基础雾和visible/explored/supportReveal/known/潜艇侦测保持原链路。缓存最多95张小遮罩，每tile最多一个可复用节点，SKRM经drawMap清空节点/key。
- 新增实际几何/mask/黑色像素/预算/敌军隐藏合同与直接负例，ready预算仍8000，旧JSON估算新字段最大7587字节，不能作为当前运行证据。本机仅diff/AST/链接；未本机build、App/模拟器、探针/CI回归，未开子智能体。
- 首轮方案由sprite改为精确菱形SKShapeNode fillTexture裁切，避免线性采样越界叠黑；未添加外部依赖或素材。下一步云端双build/正式探针与精确包原图。


## v6.20 连续沙海地表与指挥面板（实现待云端）

日期：2026-11-10。

- 以另一进程已独立提交的e82f7d1为最新基线，保留迷雾改动；本轮仅独立地表/HUD与对应资源/合同。原工作区文档整理、工程Team ID与历史归档保留。
- 内置imagegen两次选定原创细沙和深青海面，1254×1254 RGB原图逐字节复制用户目录1和Art/Terrain，完整提示词md/art/terrain-material-prompts-20261110.json。没有脚本修图或外部商业素材。
- 世界坐标单画布取代720张独立菱形底材，镜像重复和真实陆水掩模；浅滩/碎浪一次烘焙，重开重建。HUD深蓝石墨渐层、资源分隔、金色主操作与卡片侧线沿原五页/44pt/路由。
- 新增显式RGB材质格式/五filter与负例、37项source/bundle；原生紧凑terrainSurface数组及八项实际节点/像素/覆盖/快照检查，保留原8000字节与云端预算/完整截图门槛。
- 本机仅静态检查，尚待精确SHA双构建与官方trace/24原图；不宣称完整复刻、长期性能或真实触控通过。


## v6.21 迷雾浮点审计与资源统计优化（待云端）

- v6.19精确SHAe82f7d1/run42733988703/attempt1，原ZIP174705bytes、artifact13727255341、digest c801673ab7d37c705afdc8897181a69f2b4fe47fbe879ec725dc2cbfed08b378已核对：双build、124runner/35资源完成；workflow static 3分钟超时，原生仅featherGeometry=false，正式0/24。原包和原始诊断保留，不冒称编译卡死或验收通过。
- 用白色RGBA/零alpha语义替代UIColor对象色彩空间相等，深度比较误差<0.001（保留0.1层间距）；位置/path/raster/transform/texture/可见性等合同保持。新增逐字段实际几何、实际/预期深度与旧严格比较诊断，以新云端证据确认具体失败项，不仅据推测宣称修复通过。
- PNG alpha计数与主体边界改用byte table的C层translate/count/find，五filter复原、CRC、阈值、资源报告格式与source/bundle一致性不变。新增跨8/9、31/32、199/200阈值的五filter精确计数和边界合同；不增加workflow预算、不削减测试。
- v6.20 run42735577098已通过static约111秒、generic约38秒，模拟器仍运行；新地表原生结果待收取。本文修复另用新SHA完整云端与官方包验证，本机只AST/diff，未编译/运行/回归。


## v6.21 最终云端复核

- main精确SHA fc877dd9ef9fde96d4fd9902ae088fdf82a7bd05，run42736566132/attempt1/artifact13728062908；ZIP81078196bytes/183项，digest1059c4423528389d99cfb553d1230464c2e9b52355d6691851bf9d371484441b。未加密/CRC、branch/SHA/run/attempt/version、manifest/JUnit/双build/原日志与PNG摘要已复核，证据/private/tmp/desert-frontline-review-42736566132-attempt1/。
- 125脚本合同与10资源方法、37source=bundle、25HUD/50详情及恢复、连续地表3483×1742/720格/33岸/两材质mask255、单位/迷雾合同、24正式独立PNG通过；ready最大7648/8000，work976.794/cleanup10.878。JUnit10/0failure/1准确XCTest skip。37项资源报告与优化前v6.20精确一致。
- 原生几何诊断确认旧严格比较两项均false：depth1036.6500244140625 vs1036.65，UIColor对象比较不同；RGBA/零alpha语义与0.001深度检查均true。不是Swift编译死锁。保留一次Build screenshot首超时、完整owned CLI回收、同设备/PID/nonce/ready恢复，总169.185466/180秒成功，不冒称零失败stage。
- 全24官方原图逐张目视：连续细沙/深青海面、分层HUD与文字、命令marker、陆海空模型/战损/水柱完整，无黑屏/缺层/系统通知；仍有细亮雾格边线、硬岸线轮廓和简陋环境小物。未覆盖真实触控、完整对局/SKRM或长期FPS，整体复刻未完成。

## v6.22 石墨灰坦克与雾形描边（待云端）

- 两次内置模型编辑选定石墨灰坦克八向与同风格SE单图，原样复制用户目录1与项目；提示词和实际逐格边界见md/art/v6.22-generation-prompts.json。去除旧铜黄/红色彩边，运行时74世界格/锚点/八向/迟滞/镜像/数值保留，陆军生产预览高度统一30。
- 根据v6.21正式图的细亮雾格边线，将基础雾与羽化shape默认描边宽度显式设0，并使原生raster合同严格要求该属性；不改原path/alpha/集合或隐藏逻辑。实际细线变化待同run正式图，不先称已消线。
- 本机仅diff/AST/JSON/资源元数据/摘要与文档链接，未编译/运行/测试或开子智能体。新SHA双构建、37资源、HUD/坦克方向/雾层与24正式图待云端复核。


## v6.22 正式云端复核

- main/aa96cab01d39d13cb48c44f15f0b55439f527909，run42739748062/attempt1/artifact13729337812；未加密ZIP80732902bytes/182项，官方digest22b5ed34c53e3368ce6d9cfe383ac195fc108d3395ec89369488ef0af9bd6a4e，身份/CRC/manifest/JUnit/双build/日志与37source=bundle均已核对。125脚本合同、10资源方法、25HUD/50详情、全部单位/迷雾/地表合同和24独立原图通过；work813.89/cleanup12.223，ready最大7642/8000，全部截图首试成功，无失败stage。JUnit10/0failure/1准确XCTest skip。
- 全24官方PNG逐张目视：灰坦克材质一致，雾格细线减轻，未见黑屏/缺模型/系统通知。地图边界仍呈格状；道路、灌木、水池、农田、残骸和旗台的几何占位仍明显，未达到整体高档或完整复刻。证据/private/tmp/desert-frontline-review-42739748062-attempt1/。

## v6.23 环境美术与战术命令分组（实现待云端）

- 重新访问百度失败，参考NobleMaster官方itch资料；内置imagegen生成4张原创透明灌木/泉水/农田/装甲残骸，原样保存目录1与项目，提示词/摘要见md/art/v6.23-generation-prompts.json。没有脚本修图、外部游戏资产或新增依赖。
- 同一GameScene将道路一次烘焙到真实land掩模，加入细粒/裂纹/褪色线；减弱海岸平行硬色带，四类场景替换平面占位，旗台与文字层级细化。战术九动作按3/4/2分组并突出Advance，保持原布局/命中来源、44pt和pending。未改玩家/AI执行、单位数值、视野/合法目标、经济/任务/胜负或SKRM入口。
- 原生环境证据改为实际子树挂图/纹理身份/有限几何与七位mask，source/bundle增至41；直接负例与现有25HUD/50详情、全24原生入口关联验收。预算/重试/设备策略未改，不凭绿状态声明云端异常彻底消失。
- 本机仅Git/diff、AST/JSON/资源元数据/摘要与文档链接检查；双build与正式包待新SHA云端，未本机编译/运行/测试，未开子智能体。完整复刻、独立旋翼/炮塔/履带动画、自然地图拓扑、真实触控/完整对局/长期FPS仍未完成。


## v6.23 正式云端复核

- main精确SHA773368d54eb9196809943527bb014dfe676953b3，run42766647722/attempt1/artifact13740194319；未加密ZIP82516314bytes/183项，官方digest2280be756c6b1bc9b62f5b1c165d1c21a7ea0c643d95c2466588d4a5df5b70cc。branch/SHA/run/attempt/version、ZIP CRC/摘要、manifest/JUnit、双build/原日志与24PNG摘要均已复核。原包与review在/private/tmp/desert-frontline-review-42766647722-attempt1/。
- generic与simulator双BUILD SUCCEEDED，实际57.8s/59.2s；126脚本合同0failure/0error、10资源方法、41source=bundle、原25HUD/50详情及恢复、全部方向/迷雾/地表合同、24独立场景/PID/nonce/PNG通过。环境实际counts=[10,16,7,28,4,3,3]/纹理7/mask127；旧37项资源报告与v6.22精确相同，4项新资源真实挂图。ready最大7522/8000，work863.123/cleanup10.752。JUnit10/0failure/1准确XCTest skip，无XCTest target。
- 保留一次真实attack-target截图首超时（124，stage56.313s）和同设备/PID/nonce/ready恢复成功，capture总128.215935/180s；不能称零失败阶段或消灭所有云端抖动。static约163s，官方日志表明37项scheduler套件66.585s，合成脚本全部约125.71s，source检查约22.35s；主要增耗是调度/日志/命令等待，不能归咎新4图或Swift编译。boot138.573s、首场景90.141s。没有改预算、重试、设备或失败gate。
- 全24官方原图逐张目视完成：四类环境透明/尺度正常，未见白底/裁模；道路连贯、细线与颗粒可见，三组指令/金色Advance深字清晰；五页、三命令marker、陆海空/战损/水柱/选择详情完整，无黑屏/缺层/系统通知。岸线平行色带减弱，但真实地形边界仍是明显折线，不称自然海岸目标已达成。HUD仍占底部两排，需继续整合。
- 本机仅Git/diff、AST/JSON、资源元数据/摘要、链接与官方包只读复核；未本机编译、运行App/模拟器、simctl或CI/玩法测试，未开子智能体。真实触控、完整对局/SKRM、长期FPS、独立旋翼/炮塔/履带动画与完整复刻未覆盖。README/验收补记留本地，不为纯文档重触发固定全套CI。
- 等待期间独立内置生图补给堆场候选已保存目录1/v6.24-supply-cache.png及md/art/v6.24-generation-prompts.json，尚未复制Art或修改manifest/运行时，不能算已接入。开发者公开IndieDB原图仅只读布局参考，未下载商业资产进项目。


## v6.24 边缘指挥界面（实现待云端）

- 接续已正式验收773368d，重新核对main/远端和最新3个成功run，保留旧文档/Team ID/归档及补给候选。上一轮目标轮为有效progress；持续全目标仍未完成。
- HUDLayout将五分类改为左侧56/68pt竖栏、金色竖向当前页指示；选择摘要/详情放到顶部任务与小地图之间，上沿/Info固定，展开向下。消息沿实际选择卡避让；底部单排保留当前页全部动作与3/4/2战术分组，旧第二排大部分区域归还world。未新增菜单状态或改变原命令、pending、玩家/AI、地图/迷雾/经济/胜负/资源。
- 保留25HUD/50详情，新增实际空出区域与3点consumeHUDTouch状态不变证据，ready纳入当前布局检查；runner/metadata共享edge-console-v1严格协议，摘要/展开/收起的缺失/数值冒充/失败/非法框等直接负例保持顶层假绿拒绝。没有删gate、加预算、改重试或选择其他本地设备。
- 本机仅diff、相关Python AST和文档链接，未本机编译/App/模拟器/simctl/CI回归。正式双build、原生路由/文字、24PNG与真实效果待新SHA云端；真实UITouch/长期FPS/完整复刻不在这些证据范围内。


## v6.24 正式云端未通过

- main/8dcd48ba32379f25e7e91db4cb055add5aa785e7，run42773703513/attempt1/artifact13743517258；未加密ZIP549204bytes/36项，digest b82f9526cf9b36b6c8c92d0a07d1791114d9bdb5927f1885513e071d2014c51e。branch/SHA/run/attempt/CRC/摘要、manifest/JUnit/日志已核对；原包/private/tmp/desert-frontline-review-42773703513-attempt1/。
- generic约53s/sim56.961s双build、127脚本0failure/0error、41source=bundle、真实HUD25组/50详情/75份edge-console-v1与225程序化透传通过；HUD173913bytes。失败在之后的prewarm-terminate独立CLI等待60s，stage62.592s后124；24正式项全部not_run，无正式截图，界面效果仍未验收。JUnit10/3failure/1skip；metadata因未启动空nonce又报重复nonce，不能当作实际同nonce复用。boot164.027/install59.361/预热minimum90.075秒。不是Swift编译或HUD合同失败。

## v6.25 预热归档消除重复退出（实现待云端）

- 从上述直接证据修复：archive_prewarm先验证HUD/归档诊断/冻结当前ready，去掉单独simctl terminate与5秒settle。snapshot本来支持存活App，正式capture也如此；原每场景launch --terminate-running-process仍负责新进程和新nonce。没有降低ready、PNG、24集合或改预算/设备/重试；未回滚HUD。
- 场景gate优先拒绝未成功项并显示原failureStage，再检查nonce；直接合成回归覆盖预热归档、快照后live追加与新nonce、坏HUD/失效ready/deadline停止、未运行误诊及假绿nonce拒绝。本机只做相关AST/diff/链接；修复与新布局均待新SHA双build和全24原图正式复核。


## v6.25 正式云端复核与界面收口

- main/0ef25424a4edebe25d70ec88edd002675c4f36db，run42776041813/attempt1/artifact13745476584。未加密ZIP82314713bytes/183项，digest417d905cc0baab732d0f8d62610630188bd03fad7c48a75013820ec902f78182；branch/SHA/run/attempt/version/CRC/摘要、manifest/JUnit/双build/原日志已核对。包、逐图review在/private/tmp/desert-frontline-review-42776041813-attempt1/；只读复核脚本/private/tmp/desert-review-v6.25.py。
- generic约42秒、sim44.392秒双BUILD SUCCEEDED；130脚本0failure/0error、10资源方法、41source=bundle且逐项与v6.23相同。25HUD/50详情及恢复、75份edge-console-v1/225次程序化透传、全部单位/迷雾/地表合同与24独立场景/PID/nonce/PNG通过。HUD173913bytes，ready最大7516/8000，scenery七类counts=[10,16,7,28,4,3,3]/mask127。JUnit10/0failure/1准确XCTest skip，无XCTest target。
- 真实prewarm-trace-snapshot在07:41:36 UTC用0.05秒完成，随后全部24正式capture成功；没有单独prewarm-terminate/settle，证明本次消除了旧重复退出阻塞。不是删除失败gate或沿用旧包。
- 保留一次coastal-battery真实截图首超时124（stage58.977s），完整回收owned CLI后原设备/PID/nonce/ready内恢复，总177.011995/180秒。work1250.998/1440、cleanup25.207/90，native步骤约21分17秒；boot138.960/install38.134/预热minimum90.115，24正式launch累计172.822秒、25次截图CLI累计488.687秒。云端CLI/截图抖动仍明显，不能称全部云端慢或超时已消失。完整job日志的合成负例与真实native阶段已分开读取，不把合成240秒超时当成本轮设备故障。
- 全24官方原图逐张目视：左侧五分类/顶部选择摘要/展开详情与固定Info-Close/底部单排文字清楚，原三命令marker无遮挡，陆海空/战损/水柱/目标与选择提示层级保留，无缺图层、App黑屏或临时系统通知。手机横屏硬件开孔仍正常出现在左边缘。
- 已发现固定fighter-strike取景的战斗机被顶部卡部分遮挡；其他空军图可见完整战机，不能把这张图当作无遮挡攻击机兵模证明。下一有限改动应调整该场景取景并加对应可见性检查，再继续自然岸线和独立动画。当前coast仍明显折角，完整复刻未完成。
- README同步已经验收的分类/选择/Info/命令操作，flow/图清理旧横栏、terminate前与settle引用；这些验收补记留本地，不另push触发固定完整CI。未本机编译、App/模拟器/simctl或CI测试，未开子智能体；真实UITouch、完整对局/SKRM和长期FPS未覆盖。


## v6.26 平滑海岸与空袭画面（实现待云端）

日期：2026-11-12。

- 接续main/0ef2542，fetch与安全pull无远端增量，保留旧文档/Team ID/归档。重新下载v6.25 artifact13745476584，82314713bytes/183项，官方摘要/未加密/CRC/身份/manifest/JUnit/双build与24图齐全；原图确认fighter-strike飞机被顶部卡遮挡。旧日志已记录过全24目视，本轮重点重看直接相关原图，不拿旧包验收新实现。
- 同一GameScene连接真实水格闭合轮廓，内部岸顶点有限曲线化、直线段最多1.8世界单位微起伏，保留地图外边/端点；水面/湿沙/浅滩/浪线/道路裁切同源。仍一次烘焙；terrain、导航、玩家/AI、视野、经济与胜负读取原状态。ready升级rounded-coast-v2，保留八项并增加完整有界轮廓与每格五点分类检查。
- 固定fighter-strike重排飞机和相机，完整飞机格/炮台兵模框各扩4pt后与全部七HUD面板/安全区比较；ready保存实际矩形供runner/metadata直接复核。新增直接正负例，旧海岸合同不得冒充通过。
- 内置imagegen实际调用4次：2版旋翼盘不合格，仅留目录1/v6.26-candidates；选定石墨灰八向和匹配单幅，原样复制用户目录1与项目。图集1774×887 RGBA/最小格边距43px，预览1254×1254 RGBA。提示词/摘要见md/art/v6.26-generation-prompts.json，无脚本修图。旋翼仍为静态方向模型，不称已完成独立动画。
- 本机仅Git/diff、AST/JSON/资源元数据/摘要与链接检查；云端精确SHA双build/41source=bundle/原HUD/海岸与空袭合同/全部24原图仍待验证。未本机编译、App/模拟器/simctl或CI测试，未开子智能体。未宣称高档品质或完整复刻已完成。


## v6.26 云端合同通过但海军截图受系统通知遮挡

- main/b750ae93fcb4b088d12afe94f15a70ddf90f5d80，run43218559244/attempt1/artifact13945758481；未加密ZIP82182774bytes/183项，官方digest90ae8c1ecc6ca412796252eeed9655c1ef1a2ca7995ae33707989d73161c0a19。身份/CRC/摘要/manifest/JUnit/双build/日志/131脚本/41source=bundle/原HUD/全部24图摘要与trace已核对；证据/private/tmp/desert-frontline-review-43218559244-attempt1/。
- generic约47秒、sim47.494秒；地表实际[rounded-coast-v2,3483,1742,720,33,2,1,32,3600,511]，fighter完整模型框与目标均避开7面板，max ready7646。work926.158/cleanup17.569；保留move截图首超时124、stage60.521秒和同场景恢复总116.428074/180秒，不称零失败stage。
- 目视8图已确认海岸圆滑、fighter完整露出、直升机石墨材质；naval正式PNG却被Ready for Apple Intelligence系统横幅遮挡，当前包画面验收失败，不称全24通过。其余16张不扩查旧失败包，后续用新SHA全24重新验收。JUnit10/0failure/1准确XCTest skip不能替代此目视失败。

## v6.27 已知系统通知的有界采集恢复（实现待云端）

- 保留App/素材/玩法；只修采集假绿缺口。云端编译系统Vision helper，顶部ROI读取原生PNG并绑定图摘要/方向；识别已见Apple Intelligence横幅，报告原始文字/几何。两份v6.26官方PNG逐字节作为有来源的污染/清晰fixture，云端再旋转成portrait，共4例先检检测器，不冒称当前玩法。
- 成功I/O必须OCR clear才晋升正式图。首图已知通知可保留污染候选、同设备/PID/nonce/ready内等6秒重读；旧超时恢复保留，共用原180秒/最多2次。OCR失败、普通错误、取消、变更场景、预算不足或第二次通知停止。metadata独立核对报告/日志/CLI回执/原图摘要并重算状态；未遮通知、修图、放宽预算或重启设备。
- 本机仅AST/JSON/元数据/diff与文档链接；待精确新SHA云端generic/sim双build、检测器4例、134脚本、41source=bundle、原HUD和全部24正式PNG目视。完整复刻、独立动画、真实触控/完整对局/SKRM与长期FPS仍未完成。


## v6.27 正式云端与全部原图复核

- main/58c8171ea449b6d3212d76ebdf1da41eea7e5ba9，run43224313262/attempt1/artifact13948570104。未加密ZIP88580899bytes/242项，官方digest3d10796726d9b2c50459223d0879e624fb88a4b247ccddd9dfb989f429ad716e；branch/SHA/run/attempt/CRC/摘要、manifest/JUnit/双build/日志已核对。证据/private/tmp/desert-frontline-review-43224313262-attempt1/，只读审计/private/tmp/desert-review-v6.27.py。资源manifest仍v6.26/41项，与新CI版本不是同一版本字段。
- generic约25秒，模拟器BUILD SUCCEEDED，134脚本回归与10资源方法、41source=bundle、25HUD/50详情、75份edge-console/225程序化透传和24独立PID/nonce/原生PNG/trace通过。JUnit10/0failure/1准确XCTest skip，无XCTest target；ready最大7645/8000，实际海岸[rounded-coast-v2,3483,1742,720,33,2,1,32,3600,511]。native约350秒，work346.080/cleanup3.866秒，无失败stage；不把本次更快等同于云端抖动永久消失。
- 真实Vision helper编译5.837秒，四个有来源的历史污染/清晰/横竖向fixture均识别正确；当前24张全部首图clear。当前run未触发真实通知重读，不能宣称原生恢复路径已经实遇；恢复路由/预算/拒绝由直接合成回归覆盖。
- 全24官方原图逐张目视完成：无系统通知、App黑屏、缺世界层或实底贴图；海岸曲线连续、fighter-strike飞机及炮台避开HUD、石墨直升机完整可见，Info/Close详情、五分类、停止/集火/触控辅助文字可读。画面验收通过本轮有限目标；教学提示、过亮指令圈和部分背景单位仍可能受HUD遮挡，不能泛称全部兵模无遮挡。
- v6.26生图4次/选入2份正式验收，原图与拒绝候选保留用户目录1；独立动画、真实UITouch、完整对局/SKRM、长期FPS、战役/多人及完整复刻仍未完成。不本机编译/运行/测试，不开子智能体。


## v6.28 指令确认与启动战场留白（实现待云端）

- 接续已正式验收58c8171并fetch/pull确认main无增量。根据同SHA全24原图继续减少场景上方重复教学条与过亮确认圈；基本指令仍在空选择摘要中，启动不再覆盖fixture/实际消息。命令成功/失败和警告沿原3.2+0.45秒时钟、透明背景同步与world透传链路。
- MOVE/AMOV/ATK/STOP/SEL确认沿原effectsLayer、落点、footprint与约0.68秒生命周期；统一HUD柔青/金/珊瑚、1.35pt细线、开放中心且无光晕，AMOV去重双环、ATK去掉重复双V。caption改Avenir Next和局部测量的小深色字底，真实累积框仍进入三指令安全区/HUD避让合同。没有改输入路由、订单、选择、玩家/AI、HP/伤害、迷雾或重置状态。
- 本机只静态diff/JSON/文档链接，不新增镜像绘制实现的测试。现有25HUD/50详情、75/225路由/消息透传、三指令可见性和24原生图直接验证；当前workflow无定向入口，共享默认消息和确认影响全部场景，沿原完整集合。云端精确SHA双build/134脚本/41资源及全24PNG尚待验证，不预先宣称画面已通过。


## v6.28 正式云端失败：原生截图OCR超时

- main/c1f11342c4be5e95bfabd5e21583289491cff7d1，run43229788988/attempt1/artifact13951400125；未加密ZIP11427265bytes/55项，官方digestf4f41fac9d680fe17451c72c092352a7eabd971e4887818c349a8fdc3bfea9a5。CRC/身份/manifest/JUnit/双BUILD SUCCEEDED/134脚本0失败/41source=bundle/25HUD+50详情已核对；包/private/tmp/desert-frontline-review-43229788988-attempt1/，review-failure.json保留失败。
- generic约52秒、sim50.831秒，boot-wait125.994/install99.550/预热minimum90.147秒。首正式tactical场景实际ready通过，原PNG3799139bytes/1206×2622/SHAfecf31cf3a927d600933a97e0df9d1de127f85e06750bb68b9e58a3ceca747bc已生成，I/O16.146秒成功；随后probe:tactical:screenshot:visibility用满15秒退出124（stage16.129秒），原候选与日志保留，work484.390/cleanup34.480秒。0正式完成/1失败/23未运行，JUnit10/3failure/1准确XCTest skip，未称UI全图验收或编译失败。
- 原始portrait候选已目视：启动重复教学条确已消失、世界/HUD存在，没有Apple通知；不是正式24场景证据。四个旧Vision真实fixture均通过1.182…1.948秒；实际App并发运行后的首图OCR慢，证据还不能断言GPU竞争是唯一根因。
- 下一有限修复v6.29：ImageIO仅在内存生成最长1280px分析图、Vision fast并指定CPU；原PNG/摘要不改。报告写明实际分析尺寸/设置，runner/metadata严格验证新policy。保存helper阶段耗时和失败回执/日志，并将本次慢PNG作为有来源的历史清晰fixture，云端两方向重放；不加15秒/180秒预算、不放宽空OCR/污染/场景身份门槛或退回本机。


## v6.29 有界CPU截图检测（实现待云端）

- 以c1f1134/run43229788988首张原生OCR15秒超时为直接依据；不回滚已通过双build/HUD的UI，也不增预算。helper改为ImageIO内存最长1280px分析图、Vision fast且CPU-only，记录实际尺寸/请求设置与阶段耗时，仍绑定未修改原PNG摘要/宽高。system-banner-ocr-v2由runner/metadata共享严格验证；空OCR、污染和所有原失败/取消/场景身份门槛保留。GPU竞争只是待复核的可能原因，不写成已证实根因。
- 本次3799139bytes原始portrait慢图逐字节加入capture-slow-clear.png，来源覆写明确指向v6.28失败run/artifact/SHA；既有两图不变。prepare按三份来源逐一横/竖重放共6例，case唯一且按实际原方向决定sips90/270，仅检测器使用。它们都不是当前v6.29正式玩法截图。
- inspection即使抛错，也把同一mutable descriptor内的owned CLI回执和原日志保存到attempt/manifest；新增直接合成回归验证超时停在单次、保留原候选/receipt/log与包装失败，扩展严格analysis缺项/类型/超量/比例/GPU/等级负例。预期135脚本；本机不执行测试/Swift/OCR，只静态解析与diff/链接。
- 待精确新SHA云端generic/sim、6份真实检测器样本、全部24正式图与前一轮UI样式目视。检测设置遵循Apple ImageIO/Vision官方文档，CPU-only旧API的SDK弃用提示不等于本轮构建失败；实际编译以云端日志为准。


### v6.29 云端复核 / 2026-11-14

- 精确SHA `4eb37707d865496672f8d4272f59e366fc70e69a`，run `43234123592` attempt1，artifact `13952772605` 官方ZIP39074280bytes/104项，SHA256 `4472a9bd384a41067b3eb7d96fe05981f83b8c57f2d209404f722bf740ab5f18`，未加密/CRC与manifest身份已核对。证据 `/private/tmp/desert-frontline-review-43234123592-attempt1/official/`。
- generic/sim双build成功、25HUD通过、6历史真实Vision样本0.295…1.158秒；正式5/24成功，move失败、18未运行，JUnit10/4failure/1明确XCTest skip。support实际遇到已知系统通知，原场景6秒后第二次截图clear，这是本次真实重读证据；不能据此宣称其余场景通过。
- 两个静态失败来自新增用例：失败截图记录没有接入summary，导致包装找不到日志；比例负例把原本为1的高度又设1，未造成变异。move首截图CLI45秒超时且确认回收，第二次I/O101.874秒成功后只余1.152秒给OCR，helper停在read-start，总178.720/180秒。这次是预算被I/O消耗，不是Swift编译卡死，也不能将其描述为再次完整15秒OCR失败。

### v6.30 / 防空兵模与战场警示、云端截图预算修复

日期：2026-11-14

- 两次内置imagegen生成防空车八向与匹配单幅，原始PNG保留用户目录1；按坦克格位校正车身方向，加入细装甲接缝、雷达网格和浅沙磨损。未用脚本修图，96世界格/原锚点/1536px整图缓存不变。资源来源和完整提示词见[美术说明](md/art/v6.30-air-defense-art.md)。
- 既有已知防空威胁改为两层紧凑珊瑚细箭头与无填充细射程圈；incoming双箭头/数量保留，统一深色字底并去除glow。不改玩家/AI、合法目标、迷雾、经济、生产或SKRM状态流。
- 修正两个失败用例；I/O在原180秒与全局deadline内预留25秒，完整15秒检测额度，剩余不足时清楚停止并留证。补两个直接时间/收尾回归及1秒额度拒绝，保留原24图和全部身份/gate，不加总体预算。
- 本机仅运行git diff --check、2Python AST/2JSON、2原图逐字节/摘要、4新增本地链接与图围栏检查，全部通过；没有本机编译/运行/模拟器/OCR/CI回归。
- 已提交推送main `47228f257b2661a9da11618baaf62bfc01ad44d8`；精确run `43568730502` attempt1 / artifact `14104210718` 成功，官方未加密ZIP93290138bytes/247项，digest `835dbc9ea3d11ccbc4c85f03b9a13978e3f1ad50638a120c1ec07d44e502810f`，身份/CRC/manifest/JUnit10-0failure-1准确XCTest skip/日志核对。云端执行现有workflow的generic iOS build与simulator probe（含sim build）；generic约20秒、sim build19.011秒、native工作362.500/cleanup6.573秒，无失败stage。原Node运行时弃用/arm64排队提示不归因于游戏编译。
- `python3 ci/check_probe_runner.py`实际137方法成功，`python3 ci/check_unit_art.py --self-test`10方法成功，source与实际App bundle41份资源摘要一致；25HUD/50详情/75边缘+225程序化透传、八向/镜像/迷雾/地表/指令可见性与8000字节行预算保留，最长ready7863字节。6历史真实Vision样本0.163…0.323秒，24当前原生PNG均首图clear，截图加OCR各0.656…2.362秒，没有实际触发慢重读；预留预算/超慢收尾分支是直接合成回归，不能冒称本轮真实慢重读实遇。
- 同一模型已逐张目视全24正式PNG：新AA的实际侧面/生产SE格、紧凑防空警示、incoming字底、五页HUD、MOVE/AMOV/ATK/STOP/SEL确认、陆战/海空/战损均可辨，无系统通知覆盖。v6.28指令外观在本次精确SHA得到完整画面复核。只读审计 `/private/tmp/desert-review-v6.30.py`，包与审计JSON在 `/private/tmp/desert-frontline-review-43568730502-attempt1/`；审计没有导入或执行CI代码，另行逐张目视。
- 已验收本次有限增量；完整复刻、独立动画、实际UITouch、完整对局/SKRM与长期性能仍未完成。原生图暴露的陆军影子/贴地感、地图场景与实体深度、过强炮口/AA青色十字/声呐叠层以及部分固定fixture跨域摆放继续作为下一步，不把静态CPU合同或fixture画面当成寻路合法性/完整玩法证明。文档收尾保留本地，不因其额外push重跑游戏。


### v6.31 / 陆军接触影与武器闪光整理

日期：2026-11-14

- 基于v6.30精确原生图的硬椭圆/悬浮感与过强AA十字/火炮菱形/声呐圈，沿现有GameScene实现：五类陆军40格解码时缓存真实alpha下部接触边界，共享64px柔影，每实体一个节点随原方向入口调整并补偿父镜像。兵模位置、大小、锚点及实体玩法坐标不变；旧硬影只对该真实图集陆军隐藏，建筑/海空原链路保留。
- 缩小AA实际开火雷达与扫线、以短暖尾焰替代大十字，火炮/海军炮口变短窄闪与淡烟，声呐命中改细圈/小泡/深色字牌。原弹道/两弹/错时/可见性/清理与命中结算不变，未增加检测或伤害。没有修改生图PNG、工程设置、workflow或引入依赖。
- 直接原生验证80种方向/父镜像姿态、像素透明/暗心、节点与纹理复用/旧影隐藏/精确恢复，新增紧凑soft-contact-v1/4095门槛与协议/包装负例（预期138脚本方法）；全部原方向/HUD/迷雾/地表/24正式图及预算保留。
- 当前实现待精确新SHA云端双build/相关合同和24正式PNG复核；本机只做静态检查。地图/建筑跨层遮挡、真实触控、完整对局/SKRM与长期性能仍是后续工作，不能以本次阴影或固定截图代替。

### 2026-11-20 v6.32–v6.33 素材与云端证据

- 内置生图替换侦察车、火炮与航母的八方向透明图集，保持原接入格位；原图和完整提示词分别见 `md/art/v6.32-scout-art.md` 与 `md/art/v6.33-artwork.md`。实际游戏画面仍待本版本完整云端截图验收。
- v6.31 的预热失败来自接触影几何验收；v6.32 加入亚像素容差后预热和前八场景通过，地战 fixture 的镜像同步问题随后在 v6.33 修正，尚未取得该地战截图验证。
- v6.33 SHA `8acf12a22afabc560445fdb869e11f2fb9b6d2b0` 两次云端 generic/simulator build 通过，但 run `44672899545` 的 attempt 1、2 均在截图可见性检测超时，分别完成 0/24 和 1/24 场景；不能将构建成功等同于完整验收。官方包摘要与调查路径见 `work.md`，需要后续解决云端截图识别延迟并复核新图。
