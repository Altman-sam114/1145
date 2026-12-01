# 测试规范

本文只描述可复用的验证选择与证据要求；单次版本、run、测试数量和结论写入 [update_log.md](../../update_log.md)。每次实现先按本轮编辑范围选验证，并记录在 [work.md](../../work.md)。

## 1. 执行边界

- 默认云端编译、运行和测试。本机仅做 Git、文本、Markdown 链接、AST/JSON/YAML 解析及按需工程格式检查，不运行 Xcode/Swift 编译、App、模拟器、`simctl`、玩法探针或 CI 回归。
- 只有用户特别要求本机验证时才执行对应项目；本机模拟器只能使用现有 `FAC4325D-7B12-430E-BE25-FBE5B741F02F`，不得创建或选择其他设备。云端不受该 UDID 限制。
- 以本轮编辑记录和实际调用链确定范围，不因工作区已有修改、其他会话或累计未推送提交扩大测试。
- 不测试无关 CI 内容，不为小改动默认跑全量截图、所有脚本回归或完整 skirmish；保留与改动确有依赖的必要关联验证。
- 纯 Markdown 任务不需要 Xcode build、模拟器、玩法探针或 CI；工作台清理、验收日志补写也不应单独触发重编译。
- 不伪造 `GITHUB_ACTIONS=true` 在本机绕过 cloud-only 限制，不把静态解析说成运行测试。

## 2. 按范围选择：baseline + direct + optional

### baseline：最低必要验证

- 所有任务：`git diff --check`，审查本轮 diff 和未跟踪文件。
- 文档任务：补查 Markdown 本地链接、引用路径、流程与规范一致性；到此即可，不启动 CI。
- Swift、工程配置、构建资源或 App 入口变更：最低获得本轮实现 SHA 的云端 generic iOS device build。它证明能构建，不证明玩法、画面或性能正确。

### direct：直接相关及必要关联链路

| 本轮改动 | 所选 direct 验证 | 不应顺带执行 |
| --- | --- | --- |
| 仅 Markdown | 链接/路径、规则一致性、历史入口隔离 | 游戏构建、模拟器、CI 脚本回归 |
| 战斗、移动、经济、生产、AI、迷雾或任务 | 改动链路的正常/失败边界，相关玩家与 AI 共用逻辑、HUD 投影和重开重置 | 未受影响兵种、全部历史玩法和 CI 调度器自测 |
| HUD、触摸、相机、小地图或渲染宿主 | 相关页面/场景的真实云端画面、生产布局/路由契约；交互变化补对应操作证据 | 不相关模型、全部战斗特效和 watchdog/安装策略回归 |
| 工程或随包资源 | 工程格式、云端构建、相关资源加载/入口启动 | 无关玩法或素材场景 |
| CI workflow、watchdog、runner 或证据协议 | 所改配置解析、相应正负路径和真实集成结果 | 与改动无关的全部测试套件或全部游戏截图 |

选择时写清“改了什么 → 为什么可能影响此链路 → 哪项证据能验证”，不能只因文件同属 `GameScene.swift` 或 `ci/` 就扩为全套。比如仅 HUD 配色无需额外验证 boot 恢复策略；修改超时回收则必须保留相关取消/清理负路径，不能只做成功构建。

现有截图场景可从 [ci/probes.json](../../ci/probes.json) 定位；CI 回归实现见 [ci/check_probe_runner.py](../../ci/check_probe_runner.py) 与 [ci/check_watchdog.py](../../ci/check_watchdog.py)。它们是可复用验证能力，不是每次修改都必须运行的清单；实际入口能否选择子集见第 4 节。

### optional：有具体理由才扩大

发布前、共享底层大幅改动、多系统联动、有新风险证据或用户要求时，才扩大到受影响系统的回归或完整 skirmish。先在 `work.md` 写明理由、范围和预算；没有理由则不执行。完整对局、真机手感与长期性能不能由固定截图替代。

## 3. 本机静态轻量检查

所有任务至少执行：

```sh
git diff --check
```

仅本轮确实修改工程文件时补充：

```sh
plutil -lint DesertFrontline.xcodeproj/project.pbxproj
```

仅本轮确实修改 workflow 时补充 YAML 解析：

```sh
ruby -e 'require "yaml"; YAML.load_file(".github/workflows/ci-results.yml"); puts "yaml ok"'
```

修改 Python/JSON 时可只对相关文件做 AST/JSON 解析，不 import 或执行 cloud-only 测试脚本。文档链接检查只读本地文件，不为检查文档下载安装依赖或运行项目。

## 4. 现有云端能力与入口限制

实际配置以 [.github/workflows/ci-results.yml](../../.github/workflows/ci-results.yml) 和 [ci/](../../ci/) 为准：

- 当前 workflow 对 `main` 的 push 自动触发，也有 `workflow_dispatch`；没有文档路径过滤、validation profile 或按 changed-files 选择测试的输入。
- 现有流程固定执行脚本回归、工程格式检查、generic iOS device build、模拟器构建/启动/截图、metadata 和结果包上传；手动触发同样不能仅靠参数选择子集。
- [ci/simulator_probe.py](../../ci/simulator_probe.py) 按 `ci/probes.json` 的完整清单执行，目前是 24 项正式独立截图，prewarm 另计；runner 和 metadata 都校验该完整集合。仅删清单项或跳过结果不能形成合法的定向验证。
- 因此，本规范的“只测相关内容”是执行约束，**不是已实现按改动自动裁剪 CI 的声明**。纯文档不为验证而 push/dispatch，避免启动无关完整链路。
- 实现任务需要云端验证时，push/dispatch 前先确认实际入口与所选集合匹配；没有可用定向入口时，将缺口写入 `work.md`。只在确有必要且不与已有改动冲突时补最小定向支持，否则明确报告验证入口受限，不能静默改跑无关全套、跳过必需验证或退回本机。
- 不为文档任务顺手改 CI，不通过关闭失败 gate、放宽合同、伪造 skipped 或减少必需证据来凑成功。若另行调整 CI 范围，执行器、汇总、manifest/JUnit 和失败留证必须同步反映真实选择。

### 云端 generic iOS device build

以下命令供云端执行，**不是默认本机命令**；实际 watchdog 和预算以 workflow/脚本为准：

```sh
/Applications/Xcode.app/Contents/Developer/usr/bin/xcodebuild \
  -project DesertFrontline.xcodeproj \
  -scheme DesertFrontline \
  -configuration Debug \
  -sdk iphoneos \
  -destination 'generic/platform=iOS' \
  -derivedDataPath .derivedData-ci \
  -resultBundlePath ci-results/DesertFrontline.xcresult \
  CODE_SIGNING_ALLOWED=NO \
  build
```

成功需命令真实退出成功、构建日志含 `** BUILD SUCCEEDED **`，并与结果包身份一致。静态检查通过、`continue-on-error` 步骤显示绿色或只有 `xcresult` 文件都不足以证明成功。

## 5. 云端执行与结果包复核

同一模型负责实现和证据复核，不另做角色交接。Git 同步、提交范围和分支安全遵守 [AGENTS.md](../../AGENTS.md)。

1. 确认本轮范围、所选验证和入口；需要推送时先核对 `main`、预期 `origin/main`、账号 `Altman-sam114` 与待推送提交，排除原有无关修改。
2. 推送后记录完整实现 SHA，找到与该 SHA 对应的 run/attempt，等待结束；只读 `gh` 状态和下载云端产物不等于本机运行测试。
3. 下载已确认 run 的必要未加密结果包，默认缓存到 `/private/tmp/desert-frontline-review-<run_id>-attempt<attempt>/`。不要默认下载历史包或自动删除用户可能还要看的证据。
4. 核对 GitHub run 与 `ci-artifact-manifest.json` 的 branch、commitSha、runId、runAttempt、version；执行范围以实际 workflow/报告为准，不虚构尚不存在的 profile 字段。有官方 digest/ZIP 时核对摘要和完整性；所验实现必须与预期 `origin/main` 一致，远端已有其他代码时不能冒称其也通过。
5. 读取 `junit.xml`、`xcodebuild.log`、`ci-failure-summary.md` 和相关原生结果，核对真实 outcome、失败/跳过/未运行项，不只看 run conclusion。
6. 按 direct 范围检查实际行为或官方图像，并记录证据边界；必要项未通过就修复或报告受阻，不宣称任务验收完成。

只读查询/下载示例（仅需要云端验证时使用）：

```sh
gh auth status
gh run list --branch main --commit <implementation_sha> --limit 5
gh run view <run_id> --json headSha,headBranch,status,conclusion,attempt,workflowName
gh run download <run_id> --name <artifact_name> \
  --dir /private/tmp/desert-frontline-review-<run_id>-attempt<attempt>/
```

若本机 `gh` 版本不支持上述字段，使用该版本帮助或 GitHub API 只读查询实际 run attempt，不猜值。账号/网络/权限/artifact 不可用时明确记录阻塞，不伪造成功，也不擅自切换账号。

### 结果包与证据边界

- 共通证据：manifest、JUnit/测试摘要、构建与相关检查日志、失败摘要、原生 `xcresult`。相关模拟器运行还核对 `simulator-probe-summary.json`、`probes.json`、直接 trace、HUD 报告、PNG 和对应日志。
- 证据必须来自同一 SHA/run/attempt，保持 PID、probe、nonce、设备、路径、bytes/SHA 和执行时序一致；不要用旧产物补未运行项。
- 当前无独立 XCTest target，`testOutcome`/JUnit 对 XCTest 应准确为 skipped，不写成“单元测试全部通过”。Python 的 synthetic/fake-command 合同回归也不是真实玩法测试。
- HUD 契约检查生产布局/路由、文字拟合、坐标换算及恢复；它是 CPU/节点证据，不证明 GPU 呈现、真实触摸或任意尺寸画面。
- 选用当前完整截图入口时，仍须满足其完整清单、独立启动/PID、最新就绪、图像校验、方向和重复图保护，并查看实际官方 PNG。不能因想缩范围就把缺图、黑屏、缺层、重复或错方向解释成通过。
- 离屏 `diagnostic-world.png` / `diagnostic-hud.png` 与诊断 JSON 只是非 gate 差分证据，不能代替正式屏幕图或证明渲染已修复。
- 不上传 DerivedData、完整缓存、大数据集、无关截图/视频或重复压缩包。下载前核对目标，下载后按需检查大小，只保留必要证据。

## 6. 失败处理与任务收口

- 区分编译错误、云端排队、runtime/设备启动、安装、App 就绪、截图和真实玩法失败；没有 App 运行证据就不能归因为 HUD/玩法断言，更不能把慢 boot 说成 Swift 编译卡死。
- 根据原始日志和阶段耗时决定下一步；有源码性能证据才优化对应代码，不通过盲目延时、重复推送或无关重构掩盖基础设施失败。
- 默认在 `main` 追加有针对性的修复，不回滚用户改动、不换本机测试；同因连续失败且无新证据时停止试错并更新工作台。
- 现有预算、有限重试、同设备恢复、取消/进程组回收和失败上传的语义以源码为准；不是本轮目标时不调整这些机制。
- 报告具体命令、范围、结果和未覆盖项。所选必需验证未完成时保留 `work.md` 的剩余计划与原因；完成后按入口规则将必要结论落入日志，再清空工作台任务内容。
- 文档收尾不替已经验证的实现重新背书，也不为刷新“最新 run”重复构建相同代码。用户明确要求推送纯文档时，需如实说明当前自动触发限制；未调整 workflow 就不能保证它不会启动旧完整流程。

## 原创单位资源验证

空军方向资源沿用坦克逐格透明/不同alpha门槛，source/bundle增加fighter/helicopter图集；ready的airDirections需两机型各8项、两父镜像、固定几何、准确恢复与实际存活实体posesValid。subject明确区分实际entity与该场景缺此机型时未入场的detached-renderer，后者不证明实际飞行。三个固定命令截图另要求真实marker含caption累积框在安全区内且不与可见HUD面板相交；缺失、数值代替布尔、未恢复或错误subject均拒绝。CPU合同仍不能替代原生PNG目视和真实操作。

资源或加载链路改变时，云端执行 `python3 ci/check_unit_art.py --self-test` 和 source 校验；App 构建后执行 `python3 ci/check_unit_art.py --bundle <actual_app_path>`，同一 SHA/run/attempt 的 `unit-art-source.json`、`unit-art-bundle.json` 与 bundle 日志纳入原结果包。历史清单文件名保留，实际覆盖十种机动单位、十类设施、三类环境与两类战斗特效资源；校验精确目录/文件名、字节数/SHA256、RGBA8、PNG CRC/scanline、透明角点/面积及主体范围。正负例覆盖五种 PNG filter、空白/实底、CRC、截断、错误色型与尾随数据。只在云端运行，不在本机 import 或执行 checker。

纹理存在、alpha 和 hash 正确不等于画面美观；兵模/HUD/地形改造仍须核对 ready 中的实际贴图挂载和官方原生 PNG。HUD 契约新增小屏面积与战场中心留白，原 25 组尺寸/页面、路由、恢复与 24 张正式截图仍保留。

选择摘要/详情改变时，每个原HUD组合还必须通过生产`consumeHUDTouch`完成展开、收起，记录两态`disclosure`：44pt控件、五行实际文字框与事实槽不重叠、选择/队列/pending不变、战场中心可路由及恢复。短提示文字与背景透明后应归还world路由。runner与metadata要求完整两态和明确的`toastPassthrough`，相关负例即使顶层success也必须拒绝。当前原生`selection-cycle`固定图还要求详情实际展开；这些CPU路由调用仍不是真实UITouch或完整对局证据。

正常任务标题、任务正文与默认选择指令必须完整显示，HUD报告逐case记录`essentialText`三项为真；ready也检查实际正常文本，不以合法ellipsis冒充可读。新效果资源并入同一source/bundle清单，沿用原RGBA/alpha/CRC/摘要门槛；相关海空固定图的fixture还要求水柱/火焰节点、三架纹理舰载机与潜艇接触文字正向。资源与CPU门槛通过后仍须逐张检查正式PNG。

当前有界预算以 workflow/runner 为准：1440s 共享工作、至多90s清理、27min模拟器 step，job55min；static step3min容纳直接相关资源检查。该预算是为完整原生证据预留收尾，不代表慢 build 的根因已确定，也不替代 watchdog 的原退出/取消回收语义。

坦克八向图集改变时，source/bundle按当前manifest复核全部资源与该图集，保留原逐文件CRC/RGBA/摘要；4×2每格另验透明角点/面积、非空与不同alpha摘要。整图最多1536px解码，每格384px，不能套用普通单图裁边。ready保留八向×两父镜像的生产函数结果、精确恢复与实际posesValid，runner/metadata拒绝缺格/重复索引/错镜像/假true或未恢复。正式图仍检查地面战斗、选择、战损与基地，方向CPU合同不等于完整对局或物理触控。

指令/集火叠层改变时，tacticalOverlays原生trace必须记录正负父镜像的实际/预期世界端点（有符号、有限、误差小于0.01），每实体三节点与共享四节点身份复用、focus根重挂、指令/战斗/选择恢复；runner/metadata拒绝缺项、假true、错镜像、错坐标、非有限值与节点增生。正式图验证短炮击/细意图/空心集火与海军泡沫清晰度；五种指令确认检查完整深色字底、细线无光晕、颜色/文字语义及实际模型可读，启动不重复显示教学横幅，实际消息仍正常淡出/透传。CPU重挂合同不等于完整SKRM对局、物理触控或长期FPS证据，固定marker被HUD遮挡的剩余问题仍须单独处理。


战列舰图集沿用同一逐格资源与八向/两父镜像/几何/恢复合同，ready增加battleshipDirections，实际存活舰体的正确UV、固定格和父镜像另行核对。共享朝向入口变更时保留原坦克和空军直接合同，不以新舰体替代既有门槛。

迷雾绘制变更时检查原可见性/探索集合与敌军过滤链路；cloud ready的fogSurface核对实际节点path边界和位置、非重叠栅格设置、与原集合一致的alpha以及节点数。缺项、数值代替布尔或几何/alpha错误均拒绝；是否出现裂缝、黑线、缺层需查看同run原生PNG，CPU证据不能代替最终呈现。

截图命令采用同场景有界恢复：首次最多45秒，仅在owned CLI超时且确认进程组清理后，或首图Vision确认已知通知并等待6秒后，可在原180秒总体预算内重读一次。两次使用独立nonce/attempt文件，同设备/PID/nonce/ready不变；App退出、ready改变、普通错误、取消、不完整回收或坏PNG均停止。runner与metadata独立验证screenCapture身份、时限、原始日志摘要、CLI回收和最终rawImage一致，失败候选留证；这不是重启设备或替换截图。

HUD分类使用单标题时，原生ready的hudText必须为single-title-tabs-v1，精确5个分类文字和每命令2个文字，全部非空/可见、名称匹配。生产节点删除空副标题，文字审计只注册分类title与命令title/subtitle；缺分类、缺命令状态、旧subtitle、布尔冒充数量或隐藏均拒绝，原25布局/两态/文字拟合恢复与正式PNG门槛不变。

常用命令状态（source不超过8字符）必须完整显示；原生ready与各HUD审计阶段的displayValidCount同时检查源文字与显示文字相等，不能把guard/push等短词省略视为正常。长动态状态仍允许合法前缀省略。字槽调整后核对原25组布局/恢复和24正式PNG，避免仅依靠合法省略的计数通过。

陆军八向改动时，source/bundle逐文件和逐格覆盖侦察/火炮/防空/维修图集。ready的groundDirections严格核对四种samples，每种为[纹理数8,正父镜像mask255,负父镜像mask255,几何mask255,实际实体1/未入场样本0]，拒绝缺种类、缺方向位、溢出、布尔或浮点冒充、非法subject、未恢复/兜底/错误生产预览。stateRestored/posesValid/previewsValid必须为true；既有坦克/海空合同、行预算和正式图门槛保留。实际原生图检查地战、防空、战损和Build/Air按钮模型及文字，不以32视角CPU检查冒称32张实际操作截图。

迷雾内侧羽化变更时，inward-feather-fog-v1保留基础雾格sharedEdges/rasterEdges/opacity，另要求featherGeometry/featherMasks/featherPixels/featherBounded/enemyVisibility严格为true，核对真实节点位置/精确菱形裁切/纹理身份、黑色RGBA像素的外部透明与alpha上限、节点缓存预算及原known规则对应的敌军隐藏。featherCounts严格为三个整数[已建节点,活动节点,纹理数]，0<活动≤已建≤tileCount，0<纹理≤95；拒绝缺项、布尔冒充、超量、空羽化及检查失败。静态像素/节点合同不能证明雾边美观或长期FPS，须复核同SHA原生地图/地战/海空/缩放图，不放宽基础雾或可见性规则。


连续地表改动须核对两项显式RGB8材质与原RGBA兵模的独立格式合同，当前manifest全部source/bundle资源的CRC/尺寸/摘要，保留五类PNG filter正例及损坏/单色/格式负例。ready的terrainSurface为10项数组：rounded-coast-v2、实际像素宽高、真实格数、岸数、材质2、闭合轮廓数、曲线顶点数、每格五点的采样数、九项mask511；逐项拒绝布尔/浮点冒充、缺项、旧7项合同、超4096px/比例错误、格/岸数错误、缺材质、空/越界轮廓与曲线、采样数错误或mask缺位/溢出。原生mask取实际地表节点/纹理/几何、有界材质解码、烘焙alpha中心与共享边/透明角、陆水掩模、当前地形快照和岸线，另要求真实闭合曲线完整有界、全部格中心及四个内部偏移点陆水分类一致，不用文件存在替代真实挂载。原25HUD/50详情、单位/迷雾合同与24正式PNG保留；共享渲染变更按原生地图、五页、陆海空图逐张确认接缝、层级与文字。CPU/像素合同不代替实际GPU、触控或长期性能。


雾层栅格样式改变时，原生基础雾rasterEdges与羽化几何raster还检查实际lineWidth=0，保留精确path/位置、颜色语义、深度误差、alpha、纹理/像素/边缘组合及原可见性门槛；正式图按固定1.0和0.6相机样本查看雾格细线，不能把属性检查等同于细线已消失。坦克换图沿用原八向/镜像/几何/恢复与逐格alpha合同，并核对Build页生产图和地战/战损原生PNG的完整模型与一致材质。


新增场景素材沿原RGBA/透明/CRC/摘要门槛，source/bundle现在覆盖七类Scenery。`artwork.scenery`必须是scenery-v1，纹理数严格整数7、七项正整数挂图计数且不超过4×真实tile数、七位mask严格127；拒绝缺项/实底兜底/未挂图/布尔冒充/错维数/多余位或字段。mask逐种来自实际map子树的纹理身份、384px解码预算与有限几何/宽高比检查。保留8000字节ready预算与原全部方向/迷雾/地表合同。道路/岸线/旗点/HUD分组改变后，以同SHA正式地图/基地/五页/陆海空/选择图检查层级、接缝、细节与主操作文字；原25布局/50详情及44pt/路由/恢复仍必须通过，CPU/像素合同不代替实际触控或长期FPS。


边缘HUD布局使用`edge-console-v1`合同：原25组与50详情态各自提供edgeConsole，corridor为有限有效矩形且高≥44，passThroughSamples严格整数3，verticalPages/topSelection/commandCorridor三项严格true；拒绝缺项、旧策略、错类型、布尔或浮点冒充计数、失败/额外检查和多余字段。原生实际验证完整矩形不与任一HUD面板相交，并通过consumeHUDTouch三点证明world透传且选择/队列/pending不变；ready也检查当前布局。Python只验来自Swift的证据与身份，不重新实现布局。直接负例覆盖摘要/展开/收起及包装失败，保留原44pt/文字拟合/恢复/三marker和24PNG门槛；不将这些CPU调用冒称真实触控注入。


预热收尾不单独terminate：HUD验证和可选诊断之后，按原snapshot协议冻结仍存活App的当前ready字节；正式场景维持原`launch --terminate-running-process`、独立nonce/PID和24图。直接回归覆盖活体快照/下一nonce/后续live追加、坏HUD/几何失效/耗尽deadline停止、不运行记录优先报告原failureStage，以及虚报success仍受nonce门槛拒绝。真实云端需看到prewarm-trace-snapshot及正式场景完成；只有预热或HUD通过不能称24图已通过。不加预算、不重启设备、不放松ready/PNG/gate。


固定fighter-strike取景必须同时保留fighterTarget/impactArt与fighterUnobscured/targetUnobscured。原生使用完整图集格/目标兵模框并扩4pt，转换到真实HUD后与七面板/安全区比较；fixtureFraming以fighter-framing-v1保存safe/art/panels矩形，runner和metadata直接复核两兵模均在安全区内且与每个面板不交。负例覆盖缺项/旧policy/错类型/布尔或非有限坐标/空框/屏外/各面板遮挡及数值假true。正式PNG仍须目视确认飞机、炮台、攻击特效和HUD完整；该合同不等于真实触控或长期性能。


截图可见性采用same-scene-visible-screenshot-180-once-v2：全部成功截图必须有system-banner-ocr-v2、系统Vision引擎、原图bytes/SHA/宽高、正确方向/顶部ROI、非空有界OCR文字与几何、正常退出回收回执和原始日志。runner/metadata从识别文字独立推导clear/obstructed，拒绝缺报告、摘要变化、旧策略、空文字、非有限/布尔数值、方向错误或假clear。仅首图明确识别Apple Intelligence通知且原设备/PID/nonce/ready仍有效时可等6秒重读一次，保留污染候选与报告；两次总预算180秒、最多2次不变，不能再叠加第三次超时恢复。第二次通知、OCR错误/超时、普通I/O失败、取消、场景变化或剩余不足停止。既有owned-CLI超时恢复与负例保留。analysis必须是thumbnail-cpu-fast-v1、最大边1280、有限正整数尺寸且比例与原图一致、CPU严格true、fast等级；缺项/旧policy/浮点或布尔冒充尺寸/错误上限/全图GPU/缩放或比例不符均拒绝。helper阶段计时与失败partial回执/原始日志保留在对应attempt和manifest；检测15秒上限不变。

真实云端在同一runner准备阶段编译Vision helper，按来源清单检查历史污染/清晰PNG和实际超时候选，并在云端旋转为另一方向，逐份横/竖两态重放，保存visibility-fixtures.json/实际OCR报告/日志；这些是历史检测器fixture，不是当前玩法证据。全部当前24图仍须逐张目视，未知系统浮层不由该窄OCR门槛保证。相关Python回归只验证schema/路由/预算/拒绝与包装负例，不能冒充Vision执行；本机不编译helper或运行OCR。


截图I/O必须在原180秒及全局deadline内预留25秒，检测正常准入使用完整15秒额度；剩余不足17秒时停止并留证，不用过短OCR超时替代明确预算不足。定向云端回归覆盖第一次CLI超时后慢重读、局部/全局deadline、完整OCR与超慢PNG bookkeeping停止，metadata拒绝1秒额度。失败留证用例把实际记录接入summary后检查manifest；比例负例使用明确错误比例的有界1280×600分析尺寸对应2000×1000原图，不能把原2×1的高度再次设1当作变异。所有这些用例只在云端运行。防空警示样式与AA换图仍按原方向/镜像/资源和迷雾合同，目视同SHA的tactical/air/mobile-aa/incoming等正式图，静态合同不证明美观或真实触控。


陆军接触影变化时，保留原兵模八向/镜像/固定几何和资源合同；同一原生fixture另验证五类陆军×八向×正负父镜像共80姿态、共享64px纹理透明角/非空暗心、每实体一个阴影节点、旧硬影隐藏及精确恢复。`artwork.groundContact`必须为两项数组`[soft-contact-v1,4095]`，12位语义见flow；缺位/溢出、缺项/多项、旧policy、错误类型/布尔或浮点冒充整数均拒绝，metadata须独立复核，虚报success不能通过。保持8000字节ready行预算，不增新场景或以CPU几何代替原生画面；正式地战、生产/选择、防空/0.6缩放、海空及战损图逐张核对贴地、阴影强度和模型/字牌可读。特效样式变化保留原两弹/水柱/火烟和已知规则，云端图只证明固定时刻呈现，不证明触控、完整对局或长期FPS。
