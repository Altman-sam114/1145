# 项目流程图

本文用 Mermaid 图把 `md/flow/flow.md` 的核心逻辑可视化。每张图前都有中文读图说明，便于人工快速检查当前项目运行链路。

当前版本视觉增量：实体配置阶段创建小阵营点和六格水平生命条，为单选 Blue 陆空作战单位预创建由既有 `attackRange` 驱动的低透明等距射程椭圆，为 Carrier 预创建三个实时护航/队列指示（八向舰体使用选中后下方信息行），并为 Submarine 创建低对比度艏艉细节与实体本地 `STEALTH` / `SONAR` / `DETECT` / `CONTACT` cue；十类设施使用原创透明纹理和贴地锚点；HUD 选择面板在写入行文本时使用集中式海空短码与有界单行 fitting，小地图海军/空军 blip 另增加已知朝向与选中交战微齿；地图构建还沿共享四方向岸线边表为 `.sand` / `.oil` 增加低对比湿沙唇，其中 `.sand` 水邻 tile 按 `terrainDetailHash(for:)` 与 `edge.index` 稀疏增加至多一条短平行潮痕和一个小漂砾，为水邻 `.ridge` 稀疏增加暗色礁石边缘，海军双炮线加入短暂方向化错列与成对水柱反馈，Carrier 对已知 `.air` 目标的既有攻击再使用短时 `CV INTERCEPT` 舰载机、导引光迹与空中命中环，节点只进入 `mapNode` / `effectsLayer` 并继续受 `fogLayer` 覆盖；这些节点仍沿用现有迷雾、选择、告警和死亡清理链路，所有新增 cue 都不改攻击、移动或生产规则。

Helicopter 的既有 salvo 共享入口还按 `updateAirShadow(...)` 的世界偏移，在有效 `.sand` / `.oil` 投影锚点经 `tile(at:)` / `terrain(at:)` 生成低透明压缩 rotor-wash 尘环、两侧短尘流和固定颗粒；普通 root 约 0.52 秒统一清理，persistent capture 立即保留完整构图，road / ridge / water / 无效点和未知敌方来源不进入该 effects-layer 视觉链。

海军实体的 `navalWakeNode` 与选中艏向箭头都在实体配置阶段一次性预创建：Battleship / Carrier 依舰体尺度绘制艏部 V 形浅水冲洗、近 / 远段递减尾流、泡沫边与舰艉推进器扰流，Submarine 仅保留低透明扰动；移动时 `updateNavalWake` 用同一 `localWakeDirection` 与 `xScale` 镜像同时旋转尾流和箭头。选择刷新只让玩家选中、存活且可见的三类海军显示箭头；停止保留最后 rotation，取消选择、死亡、重开和 fog 隐藏继续复用实体父节点生命周期，不新增状态、每帧节点或第 25 次探针。读图：海军 movement direction 分流到既有 wake rotation 与 heading cue rotation，selection / alive / fog 门槛控制 cue 显隐。

`HudPage` 保留全部 26 个 `HudAction` 的五页映射，显示名为 Orders / Build / Air / Fleet / Support；`HUDLayout(size:insets:page:detailsExpanded:)` 是绘制、触摸和云端契约的唯一框来源。小屏默认44pt选择卡只显示单位/数量、HP与当前状态，44pt Info/Close经同一route切换100pt五事实与队列；平板默认52pt、展开156pt。切页/详情切换保留选择、生产与互斥pending，SKRM收起详情。底部56pt动作区保留44pt控件，任务卡36pt/必要文字槽12pt，小地图去除重复图例边带。启动指引只保留在空选择摘要，不再额外弹出默认消息横幅；实际命令/警告短消息仍由单调时钟驱动，3.2s后在0.45s内连背景完全淡出，隐形区域归还world路由；提示期限不因HUD重建重置。双指仍优先pan/pinch，其他可见静态面板与间隙仍inert。`HUDPalette`与共享命令符号/生产纹理沿用；25组生产契约增加50次详情状态检查、五项事实互不重叠、hidden-toast路由和精确恢复，原标签/投影/失败门槛保留。

两张原创透明Effects纹理与实体共用384px解码/alpha裁边，`showArtworkImpact`只投影原效果入口，在0.48–0.56s内有界清理；水柱、火焰烟尘、舰载机原飞机纹理和细化弹道继续沿原可见性/发射延迟/单次伤害链路。ready要求两图实际解码及相关固定场景真实挂载；正常任务标题/正文和默认摘要由`essentialHUDTextCompleteness`要求完整sourceText，原长文本拟合/ellipsis与边界门槛保留。

Carrier 静态舰体由原创透明纹理承载，动态甲板三个停机位和队列提示仍属于原实体渲染子树，不创建新飞机实体或生产状态。

Fighter 对 `.air` 的视觉分派由 `showFighterAirMissileSalvo(...)` 从两个翼下点复用两次既有 guided trail，第二枚约错后 0.055 秒；只有攻击者对玩家已知且目标为玩家单位或玩家已知时才创建，门槛失败不回落通用单弹。双弹只属于 `effectsLayer` 视觉，统一 `fire(...)` 仍保持一次 HP、一次伤害飘字和一次空中命中反馈。

Submarine 对 naval 的视觉分派先经过“攻击者为玩家 / 玩家已知且目标为玩家 / 玩家已知”门槛：通过后显示单鱼雷与短窄低透明扰流 / 气泡，水面舰再显示一次方向化水柱和一次舰体命中；门槛失败不回落通用 tracer，sub-vs-sub 不显示水面舰水柱。全部节点只进入 `effectsLayer`，普通模式有限清理、persistent 只供既有 `naval-damage` 构图，统一 `fire(...)` 仍只结算一次 HP / floater / impact / kill XP，sonar / `revealedUntil` / CONTACT / ASW / fog 保持原链路。

## 1. 项目核心逻辑图

读图说明：从 App 启动开始，SwiftUI 只负责承载 SpriteKit；所有游戏运行态进入 `GameScene`。每帧 update 推进各系统，最后更新节点渲染、HUD、小地图和胜负状态。

```mermaid
flowchart TD
  App["DesertFrontlineApp\n创建窗口入口"] --> View["GameView / GameSurface\n显式GameRenderView: SKView / 单一SceneHolder\n窗口与有效bounds后异步present / 拆卸nil / 黑底"]
  View --> Holder["SceneHolder\n创建非零初始 GameScene\nresizeFill 并跟随窗口尺寸"]
  Holder --> Scene["GameScene.didMove\n逻辑cameraRig / native camera nil / 中心anchor\nworld逆倍率与负位移 / HUD直接挂scene"]
  Scene --> Init["初始化链路\n地形 -> 确定性沙纹/连通道路/岩脊/油田/海岸地图 -> 控制点 -> 初始部队 -> HUD -> 迷雾"]
  Init --> Loop["GameScene.update 每帧循环\n统一推进游戏状态"]
  Loop --> Build["施工 / 生产\n建筑进度、RAD/SON/GT/SAM/CB、AA Truck、旗点覆盖、BuildOrder、航母3PAD甲板状态/起飞反馈、出兵、集结点与面板状态"]
  Loop --> Economy["经济 / 占领\nHQ、油井、旗点收入/视野/覆盖、旗点奖金与占领进度"]
  Loop --> Commands["移动 / 命令\nMOVE柔青细线落点、AMOV金色虚线环、已知目标珊瑚细虚线环与深色字牌、STOP一键清理、TGT循环视野内已知合法目标/混编只改合法攻击者、沙地/油地陆军方向胎迹与尘团、海军方向航迹、空军方向投影/84间距/同阵营避让/攻击环站位、HOLD、Carrier guard wing最多2架anchor station/分配组成cue/脱离反馈、已知HQ指引和面板摘要、路径和编队"]
  Loop --> Combat["战斗 / 维修\n单选 Blue HMV/TNK/ART/HEL/JET 显示 attackRange 只读陆空射程椭圆，多选/AA/SAM/Mechanic/结构/海军/pending 隐藏；合法主目标/Engaged/Ready/Wounded/Critical只读态势、已知来袭攻击者单次快照/IN方向标、共享FOCUS目标百分比/分段血条、未完工攻击结构禁火、SAM/AA 防空与选中空军已知覆盖威胁圈/顶标/摘要、岸防反舰、目标搜索、Carrier guard wing近域威胁优先、Mechanic自动维修双层束/目标十字/双方已知过滤、有效伤害、Artillery已知炮位炮口焰/烟尘/炮线、玩家可知 Fighter 对空双翼下错发导弹/单次命中、其他空战导弹烟迹/弹体/命中环、已知 Carrier 三机错列俯冲/双反舰弹/方向化近舷水溅射与近失回响/舰体命中且单次伤害、已知战列舰/岸防双发齐射、岸防双炮后坐/炮床冲击/岸边尘浪与可见水面主副水柱/舰体命中、已知潜艇 direct-fire 双压力环/水沫/气泡 ASW HIT、潜艇局部艏艉/潜望镜/声呐穹顶细节与已知接触 cue、支援命中潜艇短暴露、击杀 XP、老兵徽章、死亡清理"]
  Loop --> CarrierAirVisual["Carrier 对空纯视觉\nCV INTERCEPT 甲板脉冲 / 舰载战斗机 / 导引光迹 / 空中命中环\n只在既有 fire 已接受且目标已知时创建短生命周期 effectsLayer 节点"]
  CarrierAirVisual --> Render
  Loop --> SubmarineTorpedoVisual["Submarine -> naval 纯视觉\n玩家认知门槛 -> 单鱼雷 / 窄扰流气泡\n水面舰一次方向化水柱 + 舰体命中；未知来源无 tracer"]
  SubmarineTorpedoVisual --> Render
  Loop --> HealthVisual["实体耐久与甲板视觉\nconfigureEntityNode 创建原创兵模、小阵营点、水平生命条与 Carrier 三个停机位\nupdateHealthBar 以 hp/maxHP ratio 更新填充格；refreshCarrierDeckAircraftVisuals 只读绑定翼队/BuildOrder\n旧兼容条隐藏；节点随实体镜像、移动、维修、战损与迷雾"]
  HealthVisual --> Render
  Loop --> AI["敌方 AI\n补建含声呐浮标、防空阵地和岸防炮、空军压力补防空、已知潜艇压力补 ASW、合法认知 SCAN 巡扫、生产机动防空、长期保留占点队、反夺旗点优先级、旗点防守响应、海岸目标权重、跳过不可生产兵种、支援、混编主攻波次、低血单位撤退回修、受损老兵保护、空闲Carrier警戒翼队、高价值海军护航门槛、attack-move 波次"]
  Loop --> Fog["战争迷雾\n单位/已完工建筑/RAD/脆弱专职 SON/GT/SAM/CB 视野、侦察、潜艇检测、支援命中暴露"]
  Loop --> Mission["任务 / 胜负\n占油、夺旗、海岸资产分项摘要、混编/破生产奖励、已知HQ情报与AMOV面板摘要、HQ 摧毁判定"]
  Build --> Render["SpriteKit 渲染\n原创陆海空与十类设施纹理 / 精细环境 / 缓存细粒地形\n原有尾流、阴影、战损、舰载机与战斗特效 / 同一 fogLayer"]
  Economy --> Render
  Commands --> Render
  Combat --> Render
  Combat --> RotorWash["Helicopter salvo -> rotor wash\n投影锚点 terrain guard、压缩尘环、双侧尘流、固定颗粒\n普通 root 约 0.52 秒移除 / persistent 立即构图"]
  RotorWash --> Render
  AI --> Render
  Fog --> Render
  Mission --> HUD["HUD / 小地图\nTACT九动作/全局26动作、TACT/BUILD/AIR/SEA/SUP五页单排命令条、TGT select/none/CODE i-n动态状态、单选目标HP/距离/装填/INCOMING、多选Combat/Engaged/Ready/Wounded/Critical/PRIMARY/IN与面板目标血条、选中战斗面板行色层级(自身HP/目标HP/Ready-Reload/INCOMING)且每帧恢复中性、选中玩家作战单位选择圈低侧预创建武器就绪刻度(attackTimer/effectiveAttackCooldown只读分段)、选中受威胁实体方向箭头/小地图告警圈、金钱、队列、生产来源提示、航母甲板/集结/普通翼队组成/GW组成与紧凑绑定站位/接触数类型目标交战状态/多选CV GW组成摘要/HEL-JET CV GUARD组成与距离状态/HOLD Carrier无bound wing也显示anchor范围圈、高价值海军护航状态/缺口类型/半径圈/多选摘要、Mechanic维修反馈/来源提示/范围圈、集结点pending来源摘要、选择/反潜/声呐信息、海岸资产职责/计入状态、海岸任务摘要、声呐覆盖圈、任务、跨页命令高亮、支援按钮缺资产/资金提示、目标面板资产提示、领域化小地图符号/选择外圈/相机框"]
  Render --> HUD
```

## 2. 玩家输入与命令流程图

读图说明：触摸输入会先判断 HUD 和小地图；HUD 可处理控制组保存 / 召回并清理 pending 模式。建筑放置、支援技能、集结点和 attack-move 都是互斥 pending 状态，最后才进入普通选择、攻击或移动；无效世界目标只补短暂拒绝标记，不改变命令合法性或 pending 语义。

```mermaid
flowchart TD
  Touch["玩家触摸输入\nBegan / Moved / Ended"] --> PageCheck{"是否点到 TACT/BUILD/AIR/SEA/SUP 页签"}
  PageCheck -- "是" --> PageSwitch["handleHudPage\n只切换单排动作页并重建HUD\n保留选择/队列/pending状态"]
  PageCheck -- "否" --> HUDCheck{"是否点到当前页 HUD 按钮"}
  HUDCheck -- "是" --> HudAction["handleHudAction\nG1/G2 保存或召回控制组\nHOLD、STOP统一撤销、TGT按视野/已知/canAttack稳定循环并复用直接攻击、AMOV、生产、支援、AI、重开\nCarrier guard wing anchor station/分配cue/脱离反馈/近域威胁优先状态\n终局AMOV提示已知HQ并刷新面板摘要\npending按钮及所属隐藏页签高亮由状态刷新"]
  HUDCheck -- "否" --> GapCheck{"是否位于命令条行内空隙"}
  GapCheck -- "是" --> InertGap["HUD inert gap guard\n消费本次触摸起点\n不执行命令、不改 pending、不进入世界"]
  GapCheck -- "否" --> MiniMap{"是否点到小地图"}
  MiniMap -- "是" --> Camera["移动相机到小地图位置"]
  MiniMap -- "否" --> MultiTouch{"是否双指触摸"}
  MultiTouch -- "是" --> PanZoom["HUD坐标度量平移 / 缩放\n更新唯一逻辑相机 -> world统一逆投影"]
  MultiTouch -- "否" --> Pending{"是否存在 pending 模式"}
  Pending -- "建筑" --> Place["放置预览 / placeStructure\n检查视野、基地/旗点覆盖、地形规则和资金"]
  Pending -- "支援技能" --> Support["executeSupportPower\n检查资金、冷却、资产需求、效果"]
  Pending -- "集结点" --> Rally["setRallyPoint\npending面板显示来源摘要\n生产来源设置出兵目标"]
  Pending -- "AMOV" --> AttackMove["issueAttackMoveOrder\n编队推进并沿途交战\n金色AMOV虚线落点与深色字牌"]
  Place -- "无效目标" --> Denied["showDeniedMarker\n点击位置短暂红橙拒绝反馈"]
  Support -- "无效目标" --> Denied
  Rally -- "无有效来源" --> Denied
  AttackMove -- "无作战单位" --> Denied
  Pending -- "无" --> WorldTap{"世界点击目标\n精确实体 > 合法敌军26pt辅助\n> 己方26pt辅助 > 空地"}
  WorldTap -- "双击己方机动单位" --> TypeSelect["选择当前视野内同 kind 玩家机动单位"]
  WorldTap -- "单击己方精确/辅助命中" --> Select["稳定循环选中实体 / refreshSelection"]
  WorldTap -- "精确敌军" --> Attack["issueDirectAttackOrder\n不可攻击时NO ATK且不穿透"]
  WorldTap -- "无精确实体/合法敌军辅助" --> AssistAttack["玩家已知 + selected operational canAttack\n26pt屏幕半径/距离桶-ID首项/不循环\nATK TAP CODE"]
  AssistAttack --> Attack
  Attack --> AttackResult["兼容攻击者设置attackTarget\n珊瑚细虚线footprint-aware目标环 + 深色ATK字牌\n必要时提示CV guard released"]
  WorldTap -- "地面" --> Move["issueFormationMove\n按陆空海分组移动\n青绿色MOVE落点\n必要时提示CV guard released"]
  Attack -- "选中单位都不能攻击" --> Denied
  Move -- "无移动单位或集结来源" --> Denied
  Touch --> Drag{"单指拖动空地"}
  Drag -- "超过阈值" --> Box["框选玩家移动单位"]
```

## 3. 自主迭代与任务恢复流程图

读图说明：用户直接提出目标，同一模型完成规划、开发、自查和验证。`work.md` 持续保存当前步骤与下一步，恢复上下文时先读再核对现场。纯文档不进入 CI；代码任务先确认云端入口能覆盖本轮相关范围，不静默扩为无关整套。必需验证失败或受阻时保留工作台，全部完成后才清空任务内容。

```mermaid
flowchart TD
  Goal["用户目标与验收标准"] --> Resume["读取 AGENTS.md / work.md\n核对 Git、已有改动和相关源码"]
  Resume --> Plan["work.md\n目标 / 小步骤 / 编辑范围 / 相关验证"]
  Plan --> Implement["同一模型小步实现、自查\n同步必要文档并更新工作台"]
  Implement --> Static["baseline 静态检查\ndiff / 链接 / 本轮相关配置"]
  Static --> StaticOK{"静态检查通过"}
  StaticOK -- "否" --> Implement
  StaticOK -- "是" --> Docs{"纯文档任务"}
  Docs -- "是" --> Accepted["检查目标与必需验证"]
  Docs -- "否" --> Scope{"云端入口匹配本轮范围"}
  Scope -- "否" --> Gap["记录入口缺口\n只补必要定向支持或报告受阻"]
  Gap -- "可安全补齐" --> Implement
  Gap -- "需用户决策" --> Pause["保留 work.md\n阻塞 / 证据 / 精确下一步"]
  Scope -- "是" --> Push["安全同步 main / 仅提交授权内容\npush origin/main 并记录实现 SHA"]
  Push --> Cloud["云端 generic build\n直接相关与必要关联验证"]
  Cloud --> Artifact["同一模型下载未加密结果包\n核对 SHA / run / attempt / 真实日志与证据"]
  Artifact --> Pass{"必需验证与验收通过"}
  Pass -- "否且有新修复依据" --> Implement
  Pass -- "阻塞或同因连续失败" --> Pause
  Pass -- "是" --> Accepted
  Accepted --> Remaining{"目标还有剩余步骤"}
  Remaining -- "有" --> Plan
  Remaining -- "无" --> Done["保存必要结论到长期文档/日志\n清空 work.md 任务内容并交付"]
```

## 4. 当前完整云端入口与运行证据

以下图示描述现有完整入口，不是每轮必跑清单。当前 workflow 尚无按改动选子集的输入，真实触发范围和选择限制见 [测试规范](../test/test.md)；不能仅修改文档就宣称 CI 已裁剪。单次版本与验收结论见 [更新日志](../../update_log.md)。

### 云端超时与失败留证

读图说明：云端 build/simctl 经有限 watchdog；首轮 bootstatus 只有满足已知等待分类、完整回执与剩余预算才直接续等一次，中间无 fresh-state RPC 或 reboot。成功后进入安装与完整清单截图，失败也尽力进入 metadata/upload；各阶段限时以实际 workflow/脚本为准，强制销毁 runner 仍可能阻止留证。

读图补充：HUD 与 fog 保持独立层级，截图入口记录 raw 元数据、旋转策略与最终图像。当前 portrait 规范化策略来自已有 hosted 证据，不是任意 runtime 的自动方向识别；实际官方画面仍须确认文字正向、HUD 无遮挡，不能仅凭宽高或本地旋转副本判定通过。

### 战场优先 HUD 与云端契约

读图说明：真实窗口几何先去重排队，初始化完成后在安全update点应用，布局非重入。注册HUDTextLabel显式保存完整sourceText，text仅为实际显示；每次从源文/base/固定锚点重算，至多两次缩字和九次Character前缀加ellipsis实测，按真实父局部bbox对齐，不依赖已失败的native单行截尾，不改slot/字号底线/容差。云端prewarm复用生产框/路由完成25组合，labels实测六阶段双fit和原态恢复；actual恢复与bbox合法性分别严格参与原门槛。显式GameRenderView宿主关闭自动剔除并保留兄弟顺序，实际SKView类名及两个false写入ready且被runner/metadata核对；这不证明GPU已呈现，前5图重复早停与全部24原图目视仍保留。CPU配置/投影不能替代实际画面，也不能证明小屏占屏或视觉已验收。

```mermaid
flowchart TD
  Window[真实 UIWindow inset与GameRenderView.bounds] --> Pending[布局回调外异步合并 / 外部几何排队 / 不重复present]
  Pending --> SceneInsets[初始化结束后update统一应用 / layout非重入]
  Page[当前 HudPage] --> Layout[HUDLayout 生产框与 route]
  SceneInsets --> Layout
  Layout --> Draw[左侧竖向分类 / 单排命令 / 28pt 顶栏 / 顶部选择卡 / 小地图]
  Draw --> Source[生产只写完整sourceText / text仅显示 / 不猜测上次输出]
  Source --> Fit[base与固定锚点 / 两次缩字 / 最多九次前缀实测 / 父局部bbox对齐]
  Layout --> Touch[双指优先后单指 route]
  Touch --> Inert[可见静态卡与 gap inert / pending 不变]
  Touch --> Details[Info / Close 44pt命中 / 默认摘要与五行详情 / pending不变]
  Details --> Layout
  Clock[单调时钟 / 消息期限] --> Toast[文字与背景同步淡出 / 隐形时归还world路由]
  Toast --> Touch
  Touch --> Command[既有 page / action / zoom / map / world]
  Layout --> SwiftContract[现有 prewarm 内五尺寸乘五页检查]
  SwiftContract --> LabelAudit[原labels类 / 六阶段双fit / 正bbox 源文 幂等 base恢复 往返重建]
  SwiftContract --> ViewportAudit[原roundTrip类 / 每case三倍率真实world-HUD正逆换算 / 共75样本]
  SwiftContract --> DisclosureAudit[每case展开收起 / 五行与文字框 / pending保持 / 隐形提示穿透]
  SwiftContract --> Readable[正常任务标题正文与默认指令完整显示 / 拒绝过度ellipsis]
  Readable --> Restore
  DisclosureAudit --> Restore
  ViewportAudit --> Restore
  LabelAudit --> Restore[恢复实际场景与原文 / 实际窗口双fit并入stateRestored]
  Restore --> JSON[Documents DesertCI nonce报告 / run SHA attempt PID probe nonce hash]
  JSON --> Read[选定设备dataPath / 当前容器bundle metadata / 安全路径与hash]
  Read --> Gate[runner 与 metadata 独立复核 / manifest 与 JUnit gate]
  Read --> Capture[保留原24 launch PID PNG / 所有等待]
  Capture --> Gate
```

读图说明：直接trace不是系统log推断。每次launch独立nonce，真实初始化阶段、fixture事实和稳定两帧后才能截图；任何后续几何失效会否定旧ready。snapshot冻结预热HUD或正式截图检查后的已验证字节，保留live日志供诊断，不把后续stderr追加当作snapshot篡改；原预算与最小等待不变。

```mermaid
flowchart TD
  Launch[原prewarm或24项独立launch / 唯一nonce与stdout stderr] --> Stages[真实terrain map control units HUD fog fixture完成]
  Stages --> Frames[生产实体 HUD文本 迷雾 相机 恢复检查 / didFinishUpdate稳定两帧]
  Frames --> Projection[world-node-affine-v1 / native camera nil / scene HUD与world父关系\n实际world矩阵匹配逻辑camera / 两view中心 / 屏内玩家单位]
  Projection --> Ready{当前身份与latest ready有效}
  Ready -- 否或窗口到期 --> Stop[准确失败 / 保存trace和已有图 / 后项not_run]
  Ready -- 是 --> Image[保持90s或8s与4s最小等待 / 原PID raw270 final链]
  Image --> Unique{前五不同页PNG无重复SHA}
  Unique -- 否 --> Stop
  Unique -- 是 --> Seal[截图PID后再核latest ready / 冻结snapshot与hash]
  Seal --> Metadata[runner与metadata分别复核 / sceneReadinessOutcome / JUnit10含1跳过]
  Metadata --> Review[同一模型核对精确run未加密ZIP / 完整入口全部官方图目视]
  Stop --> Metadata
```

读图补充：只有原prewarm发出ready后异步一次导出生产worldNode/hudNode的节点坐标crop，直接trace绑定原nonce并记录核心事实指纹和错误；runner经同设备App容器校验后归档两个diagnostic PNG及JSON。它是与正式屏幕图对照的非gate证据，不能补24图、旋转成替身或令重复图通过；普通游戏/正式launch不导出，原等待/总预算和取消传播不变。

### 同设备有界安装恢复

读图说明：每次install有独立180秒cap但仍扣同一个共享deadline。只有实际CLI回执完整且失败明确可重试时，才允许一次同UDID就绪检查和第二次安装；预算不足、取消或永久/未知失败不绕路。receipt记录CLI信号发送与leader回收，不宣称系统安装服务或所有后代已清理。557/617秒为保留既有等待与命令运行余量的准入，不是最坏I/O保证。

```mermaid
flowchart TD
  Boot[既有同设备boot成功] --> Admit1{剩余至少557s}
  Admit1 -- 是 --> Install1[同UDID与App install1 cap180 / 实际CLI回执]
  Admit1 -- 否 --> Fail[失败或取消finally落盘 / 有界诊断与上传]
  Install1 -- 正常exit0且回执完整 --> Prewarm[既有prewarm90s / HUD25 / 冻结snapshot / 原24图]
  Install1 -- 失败 --> Classify{实际回执完整且124超时或明确暂态}
  Classify -- 否或取消 --> Fail
  Classify -- 是 --> AdmitRecovery{剩余至少617s}
  AdmitRecovery -- 否 --> Fail
  AdmitRecovery -- 是 --> Ready[同UDID bootstatus cap60 / 不新增boot或shutdown]
  Ready -- 失败 --> Fail
  Ready -- 成功 --> Admit2{重新检查至少557s}
  Admit2 -- 否 --> Fail
  Admit2 -- 是 --> Install2[同UDID与App install2 cap180 / 不再重试]
  Install2 -- 失败或回执不完整 --> Fail
  Install2 -- 正常exit0且回执完整 --> Prewarm
  Prewarm --> Gate[runner与metadata复核安装身份预算分类输出回执 / HUD25与24PNG]
  Gate --> Artifact[manifest boot install scene独立outcome / JUnit10含1跳过 / 未加密ZIP]
  Fail --> Artifact
```

### CLI回收后只读组证据

读图说明：原TERM/0.5秒/KILL/wait顺序不变，入口已有returncode非None或重入即失败且不发旧组非零信号。只有图示窄条件才查一次signal0；它不发送信号，即使数字PGID复用也只会保守失败。新终态保留原EPERM，不冒充KILL成功，仍由既有共享receipt校验接入runner/metadata，没有新增独立gate。

```mermaid
flowchart TD
  Entry{首次cleanup且已有returncode为None} -- 否 --> Fail[失败 / 禁止旧组非零信号]
  Entry -- 是 --> Original[TERM / 原0.5s grace / KILL / 最多1s wait]
  Original --> Legacy{原信号回执完整且reaped / 无留证错误}
  Legacy -- 是 --> Success[原success / owned CLI组边界]
  Legacy -- 否 --> Narrow{TERM sent / KILL error EPERM / reaped且return为负TERM}
  Narrow -- 否 --> Fail
  Narrow -- 是 --> Query[仅一次原PGID signal0 / 此后无非零信号]
  Query -- 真实ESRCH --> Absent[group_absent_after_reap / 保留KILL error与errno]
  Query -- 返回0或任意错误 --> Fail
  Absent --> Receipt[既有cli_receipt_complete窄证据链 / runner与metadata]
```

### 同设备纯监控直接续等

读图说明：一次help必须有明确默认monitor-until-complete正文和唯一条件-b说明，不依赖标题或精确[-b]可选列表，支持已留证[-bcd]；缺失/含糊/矛盾仍拒绝，正式argv无-b/-c/-d。之后只有一次初始boot。首轮真实watchdog超时、完整CLI收尾且最后为已知非terminal等待，才直接申请同UDID第二monitor；没有中间fresh list或selectedState，明确失去该时刻runtime/dataPath/available/Booted观察，初选身份不是实时状态。接口允许boot前监控且无-b不自动boot，最终只有真实正常exit0才就绪。每条命令从原deadline重算557s安装保留和本CLI2s，预算或证据不够准确失败，不延长预算、不暗中再boot；原安装恢复不充当第三次启动等待。

```mermaid
flowchart TD
  Help[云端一次help cap10 / 原文与真实回执] --> Semantics{默认monitor至完成正文 / 唯一条件-b说明}
  Semantics -- 否 --> Fail[finally保存boot证据 / 只清理所选设备 / 未加密结果包]
  Semantics -- 是 --> Boot[一次初始boot cap60 / 正常exit0或精确already-Booted]
  Boot -- 未确认成功或取消 --> Fail
  Boot -- 合格 --> Wait1[同UDID bootstatus无-b / cap最多240 / 重算remaining减557减2]
  Wait1 -- 正常exit0与完整回执 --> Ready[原安装557准入 / HUD25与全部24图]
  Wait1 -- 非成功 --> Eligible{真实watchdog124 / 收尾完整 / 最后已知迁移或System App等待}
  Eligible -- 否 --> Fail
  Eligible -- 是 --> Admission[原deadline重算remaining减557减2 / 不查fresh状态]
  Admission --> Budget{实际cap大于0}
  Budget -- 否 --> Fail
  Budget -- 是 --> Wait2[同UDID第二次纯监控 / cap最多240 / 无中间shutdown或boot]
  Wait2 -- 非正常成功 --> Fail
  Wait2 -- 正常exit0与完整回执 --> Ready
  Ready --> Gate[新policy仅3或4角色 / runner与metadata验证 / simulatorBootOutcome / JUnit10含1跳过]
  Fail --> Gate
  Gate --> Review[同一模型核对精确run官方ZIP回执与预算 / 完整入口全部正式原图]
```


### 小地图呈现边界

读图说明：世界事实只读投影到原内容框；直接图元夹框/相机框求交只影响呈现，不回写世界或改变点击坐标，也不需要离屏遮罩。

```mermaid
flowchart LR
  Facts["地形 / 已知实体 / 旗点 / 逻辑相机"] --> Mapping["原 mapPoint / HUDLayout 内容框"]
  Mapping --> Dots["普通 SKNode
完整符号包围框夹入 / 相机框求交"]
  Dots --> Screen["真实屏幕 / 原24正式PNG验收"]
  Dots --> Contract["HUD25 bands
真实容器与图元框内"]
  Touch["小地图点击"] --> Inverse["原 worldPoint / 镜头聚焦"]
```

## 原创兵模与材质链路

读图说明：素材只进入渲染子树，不增加平行玩法系统。玩家与 AI 的同种实体共享贴图缓存；坦克八向UV只读原移动/合法目标并补偿父镜像，血条与选择不随贴图转向。source/bundle 检查和 ready trace 验证资源，最终效果仍以云端原生屏幕为准。

```mermaid
flowchart LR
  Manifest[Art 清单 / 原创 PNG] --> Decode[ImageIO 至多 384px / 透明边距归一化]
  Decode --> Cache[按 EntityKind 缓存 20 类实体 SKTexture]
  Manifest --> TankAtlas[坦克图集一次1536px解码 / 保留格边距]
  TankAtlas --> TankUV[八个384px UV格 / 同74世界格与地面pivot]
  TankUV --> Facing[updateTankArtworkFacing / 索引迟滞 / sprite镜像补偿]
  Intent[原destination / 已知attackTarget] --> Facing
  Facing --> Body
  Cache --> Body[GameEntity.artworkNode]
  Cache --> Portrait[当前页生产按钮肖像]
  Decode --> Scenery[3 类环境纹理缓存 / 岩石 / 棕榈 / 村落]
  Scenery --> Map
  State[原 hp / faction / selection / fog] --> Body
  State --> Markers[小阵营点 / 六格水平生命条]
  Terrain[原 terrain / tile hash] --> Bake[一次性烘焙最多 15 种细粒表面 / 路与岩脊复用沙地]
  Bake --> Map[mapNode SKSpriteNode / 原 fogLayer]
  Terrain --> Detail[正交及有界对角路连接 / 仅邻陆边浅水 / 原 terrain 和 fog]
  Detail --> Map
  Symbol[UIKit SF Symbol] --> Raster[白色像素实际栅格化 / SKTexture 缓存与青色混合]
  Raster --> Screen
  Manifest --> Verify[云端 source 与实际 App bundle 校验]
  Body --> Screen[云端 ready trace 与原生 PNG]
  Portrait --> Screen
  Map --> Screen
```

## 战术提示与效果生命周期

读图说明：空军与坦克共用图集解码，空军读原移动/已知攻击目标选择八向，最后抵消父镜像；云端样本明确区分实际实体与未入场的渲染样本。

```mermaid
flowchart LR
  Atlas[原创战斗机 / 直升机4x2透明图集] --> Decode[共用1536px解码 / 等大UV格]
  Facts[原destination / 已知存活attackTarget] --> Facing[八分区迟滞 / 停止保留视觉索引]
  Decode --> Facing
  Facing --> Sprite[原artworkNode / 固定世界格与高度 / 抵消父镜像]
  Sprite --> Lifecycle[原阴影 / 选择 / 血条 / 战损 / fog / 死亡 / SKRM]
  Sprite --> Audit[云端两机型八向x两镜像 / 固定几何 / 恢复]
  Audit --> Subject[实际entity或明确detached-renderer / 不加入对局]
  Lifecycle --> PNG[正式原生PNG目视]
```

读图说明：原命令、选择和合法目标只投影成视觉；缓存节点修正父镜像并随原实体生命期，短弹迹不触发新伤害。云端CPU证据检查坐标和节点，最终清晰度仍看正式屏幕图。

```mermaid
flowchart LR
  Facts[原选择 / destination / 已知attackTarget / hp] --> Intent[三份实体指令节点 / convert世界端点]
  Facts --> Focus[四份共享集火节点 / 空心括线 / 标签和HP]
  Reset[SKRM清空effectsLayer] --> Reattach[重挂同一focus根]
  Reattach --> Focus
  Fire[原fire结算] --> Visual[短暖色弹迹 / 视觉移动后移除]
  Move[原海军direction与xScale] --> Foam[预建断续低对比泡沫]
  Intent --> Screen[原fog与正式屏幕]
  Focus --> Screen
  Visual --> Screen
  Foam --> Screen
  Intent --> Audit[云端两镜像端点 / 节点身份 / 重挂与状态恢复]
  Focus --> Audit
```


## 海军方向与迷雾格边

读图说明：三类海军与坦克/空军共享视觉朝向函数，仍使用原实体状态；迷雾只调整边缘覆盖，透明度和可见性集合保持原来来源。

```mermaid
flowchart LR
  State[原destination / 已知存活target] --> Facing[共享八向迟滞 / 父镜像补偿]
  Atlas[战列舰 / 航母 / 潜艇4x2图集] --> Facing
  Facing --> Hull[原实体artworkNode / 固定格与高度]
  Fog[原visible / explored集合] --> Alpha[原0 / 0.48 / 0.86]
  Alpha --> Tiles[精确共享菱形边 / 无重叠 / 关闭边缘抗锯齿]
  Hull --> Evidence[三舰八向x两镜像逐位mask / 实际姿态 / 几何恢复 / 原生PNG]
  Tiles --> Evidence
```

截图读取仍处于正式采集与规范化之间：同一个ready场景首次45秒，只有owned CLI超时且回收完成才在原180秒总预算内重读一次。候选输出按nonce和attempt隔离；两次都不重启App或设备，结果包独立核对回执和原始日志。

```mermaid
flowchart LR
    A[同PID / nonce / ready] --> B[首次读取 最多45秒]
    B -->|有效PNG| E[正式路径与原规范化]
    B -->|超时且完成回收| C[原180秒内仅重读一次]
    B -->|其他失败| F[停止并留证]
    C -->|有效PNG| E
    C -->|失败| F
    E --> G[metadata独立复核]
```

HUD初始化与文字契约共用`hudControlTextIDs(for:)`：分类单标题、命令标题加状态；原生ready与审计都从这一规则核对实际文字节点。失败诊断只用于定位，不进入通过条件。

读图说明：四类新增陆军只扩展贴图渲染，朝向来自原移动和可见性规则；生产预览也读取同一缓存。审计短暂改变贴图朝向后恢复，不向实体表增加样本。

```mermaid
flowchart LR
  Atlas[侦察 / 火炮 / 防空 / 维修4x2图集] --> Cache[1536px解码 / 8格共享缓存]
  State[原destination / 已知存活target] --> Facing[共享八向迟滞与父镜像补偿]
  Cache --> Facing
  Facing --> Sprite[固定世界格 / 地面pivot / 原实体子树]
  Cache --> Preview[生产按钮SE预览]
  Sprite --> Audit[32方向x两父镜像 / 几何与精确恢复]
  Preview --> Evidence[原生ready / source与bundle / 正式PNG]
  Audit --> Evidence
```

读图说明：羽化只向较亮格内部增加黑色阴影，原视野集合、基础雾格和敌军隐藏规则仍决定可见性。共享纹理按四边组合缓存，精确菱形裁切避免邻格叠黑，SKRM经drawMap清理节点。

```mermaid
flowchart LR
  Vision[原visible / explored / supportReveal] --> Base[原0 / .48 / .86基础fog tile]
  Vision --> Key[四邻更暗边 / 组合key]
  Key --> Cache[最多95张172x86黑色alpha遮罩]
  Cache --> Clip[每tile一个复用SKShapeNode / 精确菱形fillTexture]
  Clip --> Inside[只向亮格内衰减 / 四边max不叠乘]
  Vision --> Enemy[原known / 潜艇侦测 / node.isHidden]
  Base --> Evidence[云端实际节点/像素合同 + 原生PNG]
  Inside --> Evidence
  Enemy --> Evidence
```


读图说明：底材只在地图创建或重开时生成；地形掩模、道路/油污与装饰仍取自同一GameScene，实体和迷雾沿原上层链路覆盖。HUD着色与布局/输入各自复用已有状态。

```mermaid
flowchart LR
  Map["drawMap / SKRM"] --> Mask["真实tile → footprint / sea / 陆水边"]
  RGB["原创RGB沙地 / 海面<br/>各解码≤1024px"] --> Bake["统一世界坐标镜像重复<br/>一次烘焙≤4096px / 道路与岸线"]
  Mask --> Bake
  Bake --> Surface["唯一continuous-surface<br/>mapNode z=-100"]
  Map --> Detail["油污 / 岩石 / 村落 / 细致环境"]
  Surface --> Layers["原实体 / 战斗 / 迷雾 / 相机"]
  Detail --> Layers
  Shade["两张32×128渐层缓存"] --> HUD["原HUDLayout五页 / 44pt / 路由"]
```


读图说明：道路与海岸现在和底材共用一次性画布；七种环境仍是原地图的装饰子节点，原实体和视野负责玩法。战术分组只改变同一组布局框与颜色，命中和命令处理保持原流向。

```mermaid
flowchart LR
  Map["真实terrain / roadConnectionPoints"] --> Bake["连续地表 / 陆地内道路磨损 / 细步岸线"]
  Bake --> Surface["唯一map底材 / SKRM重建"]
  Art["七类原创Scenery / 384px缓存"] --> Decor["原位置挂图 / mapNode子树"]
  Decor --> Evidence["挂图计数 / 纹理几何mask127 / 云端PNG"]
  Surface --> Evidence
  Layout["HUDLayout.actions / 五页 / 九战术动作"] --> Groups["编队3 / 交战4 / 导航2 / 金色Advance"]
  Layout --> Touch["原44pt命中 / consumeHUDTouch / pending"]
  Groups --> Evidence
  Touch --> Evidence
```


读图说明：界面仍只有一份布局数据；分类沿左边缘排列，任务与选择信息位于上方，命令留在底边。旧第二排释放区域复用原world输入路径，详情开合不会移动Info按钮。

```mermaid
flowchart LR
  State["原hudPage / 选择 / pending / 详情状态"] --> Layout["唯一HUDLayout"]
  Layout --> Left["左侧五页 / 图标+单标题 / 44pt以上"]
  Layout --> Top["任务旁的选择卡 / 固定Info / 向下展开"]
  Layout --> Bottom["底部单排命令 / 原3-4-2分组"]
  Layout --> Route["原consumeHUDTouch / 地图与命令路由"]
  Layout --> Clear["旧第二排44pt高区域 / 三点world采样"]
  Clear --> Evidence["25合同 / 50详情态 / 状态恢复 / 云端24PNG"]
  Route --> Evidence
  Left --> Evidence
  Top --> Evidence
  Bottom --> Evidence
```


读图说明：预热产出的HUD与就绪trace先按原规则冻结；每个正式场景沿既有launch参数结束上一份App并启动新nonce。未运行场景优先报告原失败阶段，仍按失败处理。

```mermaid
flowchart LR
  Warm["成功预热 / HUD合同 / 当前ready"] --> Archive["原snapshot规则冻结 / 保留live诊断"]
  Archive --> Launch["正式launch --terminate-running-process / 新nonce与PID"]
  Launch --> Screens["原24原生截图 / 原gate"]
  Screens --> Status{"24项全success?"}
  Status -- 否 --> Failed["失败 / 未运行项 / 原failureStage"]
  Status -- 是 --> Identity["独立nonce / trace与PNG完整性"]
```


读图说明：海岸曲线只改变地表呈现，共用原地图并保留每格中心与周边内部点的分类；固定空袭取景另检查完整模型框和实际 HUD 面板，原图负责最终画面验收。

```mermaid
flowchart LR
  Terrain["原terrain / 精确共享顶点"] --> Loops["闭合水域轮廓 / 有界海岸曲线"]
  Loops --> Bake["同源sea和land / 浅滩 / 湿沙 / 碎浪 / 道路裁切"]
  Bake --> Surface["唯一地表 / 地图建立或SKRM烘焙"]
  Loops --> Native["完整有界 / 每格5点分类 / mask511"]
  Frame["空袭飞机与目标兵模 / 真实HUD转换 / 4pt边距"] --> Rects["实际safe / art / 七面板矩形"]
  Rects --> Check["runner与metadata / 安全区内且不相交"]
  Surface --> PNG["同SHA云端正式PNG目视"]
  Native --> PNG
  Check --> PNG
```


读图说明：截图像素先经系统Vision读取文字，受已知系统通知遮挡的候选保留为失败留证；同一场景最多重读一次，只有clear原图才能作为正式结果。历史fixture只验证检测器。

```mermaid
flowchart LR
  Fixtures["历史污染/清晰/超时原图 / 横竖两态云端重放"] --> OCR["云端Vision helper / 内存1280px / CPU fast / 顶部ROI / 原图摘要"]
  Native["当前同设备/PID/nonce/ready的原生PNG"] --> OCR
  OCR --> Status{"已知Apple通知?"}
  Status -- "首图是" --> Keep["保留候选/报告 / 等6秒 / 原180秒内第2次"]
  Keep --> Native
  Status -- "第二图是或OCR失败" --> Failure["停止 / 原图+阶段日志+partial回执"]
  Status -- 否 --> Formal["clear原图 / 原sips规范化 / metadata复核 / 正式PNG"]
```


## 截图检测的预算分配

读图说明：所有路径仍在同一180秒与全局工作deadline内，I/O不能占用最后的检测与收尾时间；只有原规则允许的CLI超时或明确系统通知可重读一次，检测预算不足则保留原图并失败。

```mermaid
flowchart TD
  Ready["同一存活场景 / ready"] --> Admit["I/O准入：预留25秒检测与收尾"]
  Admit --> IO["原生截图：首次最多45秒 / 最多两次"]
  IO --> Budget{"本地与全局剩余均大于17秒？"}
  Budget -- 是 --> OCR["完整15秒额度 / CPU fast Vision"]
  Budget -- 否 --> Fail["保留原图、日志和回执 / 失败"]
  OCR --> Status{"检测结果"}
  Status -- clear --> PNG["核对身份并保存正式PNG"]
  Status -- 首图已知通知且允许重读 --> Admit
  Status -- 错误或第二次通知 --> Fail
```


## 陆军接触影的复用

读图说明：接触边界由实际图集解码一次，实体只保留一个阴影节点；转向更新同一个节点，既不移动兵模也不改变玩法坐标。云端验证检查真实节点/像素与恢复，最终贴地感仍须看同SHA正式图。

```mermaid
flowchart LR
  Atlas["40格真实alpha / 每格≤384px"] --> Bounds["下部30%接触边界缓存"]
  Shared["共享64px径向柔影纹理"] --> Shadow["每个陆军预建一个ground-contact"]
  Bounds --> Shadow
  Facing["原八向入口 / 父镜像"] --> Pose["同一阴影的位置与尺寸更新"]
  Shadow --> Pose
  Pose --> Lifecycle["同实体fog / 死亡 / SKRM清理"]
  Pose --> Audit["云端80姿态 / 像素 / 复用 / 恢复"]
  Audit --> PNG["同SHA原生PNG逐张目视"]
```
