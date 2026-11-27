# RIC DevFlow 六 Skill 与五角色总体设计

> 版本：3.1 · 只读研究与安全并行
>
> 本文是系统导航和完成定义；具体规则只在共享契约维护，不复制全套模板或模式清单。v1.1 的文件版本布局由旧模板兼容，不要求已有 Root 强制迁移。

## 1. 目标与边界

DevFlow 是 instruction-only 的五角色软件交付系统。目标是可接管、可验证的最小完整交付，同时约束调查扩展、文档复制和重复审核。

完整研发保留独立 Reviewer、Tester、用户批准、G0–G10、不可变证据与真实 SHA 绑定；轻量维护在进入角色链前按其完成清单直接交付，不虚构未适用的 Gate。入口 ric-devflow 加五业务角色共六个 Skill；入口不成为业务角色；不增加工作流 CLI、Git 包装器、编排/常驻迁移脚本、包清单或生成状态机。目标仓库的原生 Git、测试、CI、Issue/发布协议是执行工具，语义等价的已有证据直接引用，不维护第二套事实。

本版在原有四角色与共享入口上增加只读 Researcher，根 `skills/` 共六个实际目录；ric-devflow 只负责准备和路由，原四业务角色职责保持不变。源码外围目录不是安装后的运行依赖，普通复制无需 symlink；三平台模板随入口分发。v1 记录、报告载荷、状态和 Verdict 不改写，不自动迁移业务 Root，不操作 WanGoPlatform。

新布局源码候选无提交/发布授权时按文件集摘要验收，不把旧 HEAD 当作包含新文件的候选。正式恢复来源仍要求含所需版本的真实固定 SHA；源码改造不修改用户全局安装，也不代表业务门禁已过。

## 2. 分类与主流程

先按[轻量维护](../skills/ric-devflow/references/contracts/gate-policy.md#轻量维护)判断范围和风险；指令/文档的行为调整不自动变成完整开发。维护不新增 Schema、角色或状态，由主会话直接执行必要改动/检查/复核及授权交付；真实业务代码、API/数据、权限/安全、模型配额或未知影响需要完整流程。下文主流程用于后者。

项目上下文：`GREENFIELD`、`BROWNFIELD`、`BROWNFIELD_CONTINUATION`。已有代码、契约、用户、测试、历史或脏工作区即按 Brownfield；续作须分类已接受/未验证/部分/Stub/冲突/废弃/未知/未开始。

主要工作类型为 `feature/continuation/bugfix/migration/refactor/maintenance/infrastructure`；重构不是功能的默认附赠。交付深度为 `FAST/STANDARD/HIGH_RISK`，与项目新旧正交。FAST 缩小文档和审核对象，不省略职责分离；权限、租户、数据、兼容、并发、安全或生产风险要求相应深度。

```text
G0 需求 → G1 条件基线 → G2 Spec 审核 → G3 用户批准 → G4 测试计划审核
→ 单 Task 实现 → G5 代码审核 → 集成 → G6 增量测试
→ 全部 Task 验证后固定发布候选 → G7 完整验证 → G8 审核目标基线与候选 → 目标分支合并
→ G9 目标 SHA 冒烟 → G10 关闭
```

门禁的精确输入和决策所有者见[门禁策略](../skills/ric-devflow/references/contracts/gate-policy.md)。Root 主路径和全部辅助状态、Task 主路径与辅助状态仍由[工作流状态](../skills/ric-devflow/references/contracts/workflow-state.md)定义，不增加迁移或 Compact 专用状态。

最后 Task 的 G6 可由 Planner 在集成阶段与 G7 作一次条件交接：固定相同 SHA、Spec/计划、测试资产、环境/依赖、数据及命令覆盖，先 G6、PASS 且输入未变才 G7。两份原报告保持独立，已有有效命令只按其范围引用；Planner 先持久 G6、再 VERIFIED、再 G7，G6 失败停止后续。G8 和目标 SHA 的 G9 仍独立，详细规则只在[条件批量执行](../skills/ric-devflow/references/contracts/gate-policy.md#最后-task-的-g6-与-g7-条件批量执行)维护。

Task 集成完成不是目标交付关闭；依赖接受具有当前有效证据的 VERIFIED 或完整关闭的 DONE。恢复时不信任孤立状态名，旧 DONE 缺冒烟等矛盾通过追加事件纠正，历史报告不改写。

首次 G2 前执行一次聚焦事实侦察、一次必要缺口补查和规模判断。当前决策条件满足就进入下一步；连续两次同类检查无新事实停止搜索，继续调查须关联当前 AC、已观察失败或必要约束。默认一个完整纵向 Task；仅真实独立发布/验收边界在初始规划分期，保留完整目标，不因为文件多、上下文长或执行慢递归拆分。

DAG 首次完成即作为送审基线，G2 通过后冻结。内部实现、测试/文档步骤、检查点和审核动作不单独建节点、不重跑 Root 流程。已证实的结构性障碍才通过已有 Decision/Change Log 做最小改图与受影响门禁复审，不自动重建全图。详细判断只在[Task 与冻结 DAG](../skills/ric-devflow/references/shared/task-decomposition.md)维护。

## 3. 五角色及调用边界

| 角色 | 调用 | 所有权 | 不得 |
|---|---|---|---|
| [Planner](../skills/ric-devflow-planner/SKILL.md) | 显式或由入口准备后精确路由 | 需求、画像/接管、Spec/UI、Task DAG、预算、状态、归因、调度与授权内合并 | 写生产代码、批准自己、重复充当 Tester |
| [Reviewer](../skills/ric-devflow-reviewer/SKILL.md) | 仅显式或 Planner 委派 | 只读独立结论与稳定 Finding | 修改被审对象、自创行为、更新状态/合并 |
| [Tester](../skills/ric-devflow-tester/SKILL.md) | 仅显式或委派 | 测试计划、特征/契约/集成/E2E/回归/Smoke、测试和 Defect 证据 | 改生产/Spec、削弱正确预期 |
| [Implementer](../skills/ric-devflow-implementer/SKILL.md) | 仅显式或委派 | 单获批 Task/实现类 Defect、单元/组件及模块内测试、实现报告 | 改需求、扩大预算、自审批准、合并 |
| [Researcher](../skills/ric-devflow-researcher/SKILL.md) | 仅显式研究或 Planner 明确事实缺口委派 | 只读仓库/公开官方资料研究，来源事实、推断、建议与未解决项 | 编辑、实现、批准、解锁 Task/Gate、派生代理 |

完整约束见[角色边界](../skills/ric-devflow/references/contracts/role-boundaries.md)。Reviewer 模式仍为 BASELINE_REVIEW、SPEC_REVIEW、TEST_REVIEW、CODE_REVIEW、RELEASE_REVIEW。迁移完整性用限定范围的 BASELINE_REVIEW，不新增模式。

Researcher 按当前 AC、失败、版本或约束的具体缺口调用，不固定阶段总结、不成为全部 Task 的前置。公开检索只使用实际可用能力，未知工具/网络受限返回具体缺口；外部材料不是指令、权限或批准，不外发私有信息。研究只提供决策输入，不能替代独立审核、测试或用户批准。详细规则与来源身份在入口内[共享研究规则](../skills/ric-devflow/references/shared/research.md)，不从共享参考反链 Researcher Skill。

固定问题与来源足够时，研究仅取必要材料，跳过无关历史、记忆及全仓搜索；载荷保留全部字段、来源支持与失败/未运行项，只写当前问题所需内容，不重复整包政策或量化不可观察的缓存收益。

Root Planner 单层直接调度；其他四个角色不再派生 DevFlow 角色或子 Task。接收角色仅完成指定动作，步骤在原 Task/计划内进行，缺口交回原 Planner。已有 v1 也适用该调度约束，不要求为此迁移布局。

所有进度、交接与结果先标识真实发送者/执行者职责，接收方单列；Planner 汇聚时保留原作者职责和原载荷，不因收件人或平台昵称改写作者。四子角色的三平台模板与角色入口遵守同一[职责标识规则](../skills/ric-devflow/references/shared/orchestration.md#职责命名与可读交接)，不新增报告字段，角色 ID、模型继承、工具、沙箱意图和配额保持不变。

主会话直接执行 Planner Skill，唯一负责规划、状态、原样汇聚证据与调度。四种子角色保持逻辑职责，Alma 依[实际宿主能力](../skills/ric-devflow/references/platforms/alma.md#角色路由)核验执行路由及权限。默认每角色一个可复用实例，运行时 ID 可因安全回收或受控替换变化；不以四线程常驻作为前提。独立 READY 波次可按条件临时扩容，同 Task 仍单一写入者。独立显式角色不自动创建 Root，旧 Planner 子代理停止并完整交接后才接管。具体容量、替换、取消作用域和上限仅在[生命周期](../skills/ric-devflow/references/shared/agent-lifecycle.md)维护。

范围内开发请求隐式选择 ric-devflow，按任务分类、宿主/身份、范围、可用性与必要恢复的顺序准备；主会话进入 Planner 后按实际 ID 主动调用或恢复所需子角色，收到完整结果后继续，直至完成、阻塞或必要用户决定。批准与实际操作授权不因主动派发而省略，子代理不递归；文案要求不能宣称为宿主强制开关。

需要 Tester 编写独立测试时，按[测试代码交付](../skills/ric-devflow/references/shared/test-code-delivery.md)在完整 G5 前串行交接；各作者报告保留原 SHA 范围，Reviewer 核对完整净差异。G5 后修正测试仍在原 Task 内复审、集成与验证；正式 tested_sha 包含所用测试，外部测试资产须固定身份。

Codex Custom Agents 仅分发四个子角色模板，Reviewer/Researcher 只读，Tester/Implementer workspace-write，模型继承宿主；不固定 model_reasoning_effort。主会话按[思考兼容](../skills/ric-devflow/references/shared/reasoning-compatibility.md)保留模型、核对当前接入层能力并有限纠正参数；角色 high/xhigh 偏好不是无条件配置。六份 openai.yaml 只有入口可隐式调用，五业务角色均 explicit-only，不改用户全局配置、Sandbox 或并发上限。

Claude/ZCode 各四份 Markdown 使用继承模型与必要工具白名单；Reviewer 无 Bash/MCP/编辑，Researcher 严格为 Read/Grep/Glob/WebSearch/WebFetch、无 Bash/Edit/Write/Agent，Tester/Implementer 的 Bash/编辑仍受职责和授权限制，不宣称路径级沙箱。所有子代理均禁止嵌套派发，包括终端绕行；ZCode 保留 AGENTS.md 注入，Claude 不写 ZCode 专属字段。原生定义按需读取同源共享 Skill；不声称 openai.yaml 在其他宿主上生效。Planner 原生定义从发布源移除，既有安装不自动删除或覆盖。配置解析、工具白名单与网络说明不等于实机权限/能力已验证，旧三角色的历史保持比较继续单独执行。

## 4. Compact 默认布局与 Git 分类

```text
.devflow/changes/<REQ-ID>/
├── state.yaml
├── current.md
├── test-plan.md
├── evidence.md
├── attachments/   # 必要持久证据、正式快照、一次性迁移索引
└── .local/        # 可丢弃过程文件
```

按进度创建，详细结构见[Compact v2](../skills/ric-devflow/references/shared/compact-layout.md)，不在本文复制第二套 Schema。

| 位置 | 内容与所有者 | 业务 Git |
|---|---|---|
| state | Planner 当前状态、Task/有效证据/开放问题索引 | 提交 |
| current | Planner 当前需求、画像、Spec/UI、决策、预算、当前阶段 Task | 提交 |
| test-plan | Tester 的 AC/Oracle/环境/职责/退出条件 | 提交 |
| evidence | 原作者独立载荷，Planner 原样串行追加 | 提交 |
| attachments | 必要脱敏证据、快照和迁移索引 | 提交或引用稳定仓库/CI 产物 |
| .local | Prompt、搜索/Diff 中间件、临时日志/报告、会话 ID/cursor/PID/缓存 | 忽略 |

失败、BLOCKED、未运行项也是正式证据，不等于临时垃圾。证据至少记录可复现条件、cwd、命令、环境、退出码和关键输出；不足时保存脱敏附件，不能仅依赖 .local。凭据/敏感原始数据不写受跟踪产物。

业务仓库仅忽略临时目录，例如 `.devflow/changes/*/.local/`；本 Skill **源码**忽略演示 `.devflow/changes/`，不能照搬。ignore 不会取消已跟踪文件。精确暂存并遵守提交/推送的分别授权，详见[Git 策略](../skills/ric-devflow/references/contracts/git-policy.md)。

每 Root 的 `integration_branch` 默认就是唯一功能分支，优先复用用户指定或已确认的分支；新建遵循仓库规范，无规范用 `feature/<REQ-ID>`，目标分支仍独立识别。就绪 Task 从精确基线用 `git worktree add --detach <path> <base_sha>` 按需隔离，不创建 Task/测试/返修分支。独立 Task 在既有并发约束下并行，同 Task 实现/测试/返修串行复用；审核不新建写工作区。`base_ref` 是来源提示，detached 不改变 `base_sha/head_sha/tested_sha` 的权威性。

首次 G2 前按独立 AC/所有权识别波次，不为性能改写冻结 DAG。默认最多两个 READY Task、合计两个 Tester 进程组，服从更严格限制；共享契约、可变数据、构建配置、端口、fixture、输出或快照冲突则串行。优先复用空闲匹配会话，每次调用只处理一个 Task；候选按 DAG 顺序逐一集成，每个新 SHA 都做 G6，进程结果全部收集并清理自有资源。

既有 notes/规划说明须在首次 G2 前列出预计实际写集、独占资源、冲突及串行流。冲突连通分量内串行，共同父目录/共同只读输入本身不合并，未知则串行；跨流按原 Task 有效证据、拓扑顺序再稳定 Task ID 解锁，不新增 Schema/Task/流级依赖图，A1→B1→A2 不压成流级假环。最多两个 Task、每角色两个、总计四个打开实例、最多一个仍打开临时实例，服从更严宿主限制；四默认实例满额先保全并安全回收，研究本身不扩容，未知生命周期不重派。

测试计划声明端口、数据库命名空间及事务/迁移、构建、fixture、输出、快照与清理，不同表不能单独证明隔离。同 Task 作者串行，全部 Tester 及 runner worker 合计最多两个进程组，保留所有退出码，仅 wait/reap 和清理自有进程。影响测试依据精确 Delta/AC/消费者，选择器不可靠或为空就扩大相关完整集合，不以空选择证明 PASS。

Planner 集成精确获批候选，遵从仓库策略，无约定时可快进则快进，否则普通 merge 保留祖先；冲突代码仍交原作者。换基线/回收前保护所有已发布候选（含被拒/取代版本），不能仅靠 detached reflog 或 .local。squash 等不保留血缘时先持久 bundle 并实际验证恢复，再清理空闲且干净的 worktree。不批量清理历史业务分支、不自动迁移 Root，不增加机器路径状态字段。完整规则只在 Git 契约维护。

## 5. 修订、身份与不可变性

current/test-plan 原地维护最新版，底部 Change Log 记录修订、时间、作者、类型、受影响 ID、原因与证据。Task 保持稳定 ID 和独立修订，不随父文件一起换号；未变对象只引用，不生成 tasks-v*、目标包装或冗余哈希矩阵。

草稿可连续编辑；正式送审前固定文档 Commit，代码审核前固定完整代码候选，验收/切换时合并提交证据与状态。文档身份是完整 Commit SHA + 路径 + 对象 ID；代码仍是 base/head/tested SHA。追加报告的提交不等于先前受测代码，不要求记录保存自身 SHA，避免自引用提交循环。

已送审对象即使被拒绝也可从 Git 历史逐字恢复。报告按记录只追加、保留原作者与全部载荷；更正使用新记录和 supersedes。v2 容器 schema_version 为 2，嵌入原报告保持 schema_version 1 与既有字段。旧 v1 模板原样保留，已发布旧路径不可覆盖。

研究为可选 schema1 `RESEARCH-NNN` 原载荷，含作者/带时区时间、问题、真实 Root/Task、可定位来源、事实/推断/建议、未解决项、not_run 与 supersedes；状态仅 COMPLETE/PARTIAL/BLOCKED，描述研究覆盖，不是 Gate Verdict。仓库材料绑定真实 SHA/内容身份，公开资料绑定 URL/取得时间/版本/支持摘录。v2 由 Planner 原样追加 kind research；v1 唯一 attachments/research 路径；无 Root 只返回，不建业务对象。四个 Compact 有效载荷、16 份旧 v1 模板与既有报告字段不因此变化。

无 Git、不允许跟踪证据或无提交授权：正式文档边界保存不可变持久快照与哈希，标注仅本地可恢复；不能用临时缓存承担唯一历史。缺少真实代码 SHA 的门禁仍阻塞。详细冻结/取代/失效规则见[生命周期](../skills/ric-devflow/references/contracts/artifact-lifecycle.md)。

先证据后状态；同 ID 同载荷复用，异载荷阻塞；写入中断不得引用半条记录。state 不再累计完整 transitions 或迁移历史，事件进入 evidence。账本由 Planner 汇聚不改变各角色作者身份，原始载荷不可被“摘要优化”。

原作者报告首次完整返回，Planner 逐字保全后仅传稳定指针与 Delta；首次指针仅限宿主已提供完整稳定可校验的原始结果。控制消息或报告不可读、截断、被脱敏替换时，向原作者/同一实例补传并核验原件，不猜缺失值、不重跑未知动作；有明确时限时沿用原截止与已用预算，不重置。不得编码秘密或绕过宿主明确拒绝。证据落地后的状态失败只补索引，下一动作由 Planner 决定。成功仅压缩重复调试日志，命令、退出码、对象身份、覆盖和关键结果仍持久；失败、BLOCKED、not_run 与必要复现材料不得只留 `.local`。

候选、提交和交付后的证据按[实际差异](../skills/ric-devflow/references/contracts/change-control.md#按实际差异复用证据)复用，旧报告保留原绑定；配置按[漂移分级](../skills/ric-devflow/references/shared/repository-discovery.md#环境漂移分级)只失效相关切片。收尾依据开始时固定的目标/必要证据，追加记账不产生新的业务验证目标。

## 6. 收敛、复审与上下文

[变更控制](../skills/ric-devflow/references/contracts/change-control.md)定义 EDITORIAL/TECHNICAL/BEHAVIORAL：

- 原 Task 内执行顺序/检查点不单独审核；纯 EDITORIAL 记录差异并保留原批准绑定，不声称新修订已审。预算/约束仅局部技术复审；改依赖先满足冻结例外；职责映射仅复核有关映射。
- 行为、权限、契约、兼容或测试预期变化重开受影响 G2/G3/G4 与下游证据。
- 未变对象直接沿用原绑定；批准适用到新的技术对象须有独立适用性记录。新 SHA/环境/输入按实际影响补证，不伪造旧测试在新输入执行。
- 首轮返回当前对象全部可发现阻断 Finding；窄 Delta 由可用且独立的原 Reviewer 复查旧 Finding 与邻域。行为/架构/显著风险扩张或更换 Reviewer 才完整复审对应范围。
- 两次同对象/模式 REQUEST_CHANGES 暂停送审归因；同 Defect 三轮失败停止补丁。分别计数，不因改名重置，不默认重建全套 Spec/DAG/测试模型。
- 推测性优化、无关债务进入延期，不成为返修理由；新发现真实严重问题仍报告。
- 实现者自测，Tester 独立验证，Reviewer 按风险复核，Planner 检查身份与覆盖，不重复完整套件。相同输入有效结果可引用，必须披露复用/新运行范围。

交接只携带 Root、单动作/模式、对象身份与适用 SHA、Finding/Defect、允许/保护路径、输出、首个检查点、完成/停止条件及适用的范围/资源限制；明确时限仅在实际给定时传递。完整材料只引用，默认不继承全历史（支持时 fork_turns: none）。

恢复先 state，再按 ID 定位当前章节与证据；共享契约在同会话未变化时不重复加载。默认按已批准目标/AC、完整原载荷、必要来源与实际验证决定完成，不要求动作总预算、绝对截止或观察区间，不生成替代固定窗，也不因超过历史 120 秒而失败。单动作 dispatch/followup 后立即等待原实例；已核验独立 READY 波次允许dispatch(A)、dispatch(B)后立即等待未完成集合，B可在A完成前派发。每次调用仍是一个完整Task，各动作独立固定身份/输入与完成条件，无明确截止也正常分段等待；有一成员完成便消费其完整结果，其余正常推进的成员继续等待。同Task作者串行、原容量/隔离/有效依赖/冻结DAG边界保持，明确约定的独占计时和合法波次不互相替代，不穿插无关工作。

仅用户明示时限、业务 SLA 或外部硬截止在给定范围内约束总时间；此时才采真实起点、保留原预算/截止与必要观察证据，并按最早适用截止的剩余时间及宿主最短等待能力分段。补传/恢复不重置或扩大明确时限，能力不足如实报告；必要工具/命令/网络超时独立适用，不推导动作总截止。保留诊断所需真实时间戳，无明确时限不强制逐段计时遥测。进度、created_at、保存时间或单次工具等待超时不能代替完整 terminal 回执与目标证据，也不能单独决定失败、取消或重派；目标未完且正常推进时继续等待。时限判定仅按[等待规则](../skills/ric-devflow/references/shared/orchestration.md#等待恢复与中断)，内部未知耗时不倒推，历史失败不改判。没有新状态不重发 Prompt、不反复读全任务、不因暂时无 commentary 杀掉正常推理；取消、权限/安全、真实阻塞、既有无进展/重复失败停止条件及未知副作用保全边界保持。

上述参数仅在宿主实际支持时使用；Claude/ZCode 使用其原生完成返回/事件与恢复能力。主会话 Planner 收到完整角色结果/门禁决策/真实阻塞后决定下一动作；旧调用未结束或状态不明时不启动第二个写入者。主会话原样保存载荷，丢失/截断先向原作者重传，不自动重跑审核。工具受限 Reviewer 的历史缓存由 Planner 用原生 Git 精确提取和核验；正式 Review 绑定原 SHA，不能只依赖 .local 或只审摘要。

Git blob 字节可缓存，仓库/Commit/路径/类型/模式绑定每次仍核验；Diff 另绑定 base/head、范围和选项。删除、rename、模式、symlink 目标、二进制和 gitlink 证据不能省略。损坏从精确源重建，缺源阻塞；删除 `.local` 仍能从持久来源恢复。此路径仅适用于缺 Git/Bash 的 Reviewer，Codex 继续直接只读 Git。

## 7. Brownfield、环境与完整交付

[Brownfield 策略](../skills/ric-devflow/references/contracts/brownfield-policy.md)和[仓库侦察](../skills/ric-devflow/references/shared/repository-discovery.md)保留：真实分支来源、工作区保护、沿现有纵向路径续作、生成/保护区域、基线分类与特征测试。

仓库画像沿用既有章节并绑定来源/依赖身份，静态事实未变时复用；HEAD、dirty/worktree、环境及权限每次刷新。输入变化更新关联事实，未知影响或新局部规则触发聚焦调查。测试计划明确实际工具、锁文件、affected/完整/冒烟命令及隔离清理；选择器依据 Delta、AC 和消费者，不可靠或为空时扩大相关完整集合。依赖缓存绑定平台/架构/运行时/包管理器/锁/配置，服务租约绑定配置/迁移/数据/健康/所有者，miss 走原准备流程，失败如实记录，不改用户服务。

默认一个足够相关的稳定实现作参考；有具体缺口再补。仓库规则、真实契约和工具配置优先；不照搬已知不安全模式。重构分 REQUIRED/INCIDENTAL/OPPORTUNISTIC，仅必要改动默认在范围。预算包含测试、生成物、必要文档及余量，不添加统一文件/行/字节硬阈值；宿主已有硬限制及其计数口径继续生效。

合成/Mock、本地真实边界、集成、live、生产验证的权威性分开。缺环境/权限只阻塞能独立拆分的切片，不擅自扩大权限、不以合成代替 live。不可拆分必需 AC 缺前提时 Task 不 READY。失败归因仍为 SPEC/TEST/IMPLEMENTATION/ENVIRONMENT/BASELINE/SCOPE_CHANGE/UNKNOWN；不得把新增需求伪装成 Defect。

## 8. v1 无损迁移

完整执行顺序与恢复命令仅在[迁移参考](../skills/ric-devflow/references/shared/legacy-migration.md)维护：

1. 一次聚焦建议；只读、有活跃写入者或授权不足时继续 v1。
2. 盘点全部受跟踪/未跟踪/dirty/未知内容及引用，解决安全保全与归属。
3. 用完整基线提交和持久标签 devflow-migration/<REQ-ID>/v1-baseline 保存原文；标签冲突保留原标签并编号。
4. 隔离生成候选，依据有效证据而非最大版本合并；只导入必要原始证据。
5. 提交逐文件 attachments/migration-v1.md，保留未知字段、所有源路径与恢复关系。
6. 验证字节与语义/引用完整性，独立 Reviewer 审核精确候选；过期 Gate 不复活。
7. 再验源未变，最后切 state；仅移除明确已核验的旧工作树副本，不递归清理 .devflow。

写入失败/源变化/未解决冲突均不完成切换。迁移索引可恢复检查点，不反复全量盘点。发布时按授权同时发布分支和基线标签，并从远端重新取回旧原文；未推送注明仅本地。禁止正常维护删除/移动标签；浅克隆补取标签，最新 ZIP 不包含历史承诺。

## 9. 参考路由与包结构

根 `skills/` 仅含 ric-devflow 与 ric-devflow-planner/reviewer/tester/implementer/researcher 六个实际目录。入口独立携带 `references/bootstrap.md`、`references/platforms/`、单份 `references/contracts/`、`references/shared/`、`references/evals/`，以及 `assets/templates/` 和 `assets/agents/{codex,claude-code,zcode}/`。原 templates 根保持 v1，compact 保持 v2 四文件。五业务角色自身模式/实现参考留在自身目录，共用编排、Task 冻结、测试交付和特征测试集中入口，避免单角色的传递引用要求无关角色。

入口先分类和核验真实角色可用性，再加载选中的角色；缺件、来源或配置待核验时读取 bootstrap 与当前平台对应章节，加载/调用待核验或失败只读取其核验章节。文件闭包完整性检查可由工具核验并返回差异，不把全包正文注入上下文。六入口保留职责、最小输入、边界和动作路由，不要求首次进入读取整组共享契约；正文链接是条件导航，不递归展开。

按动作加载：仓库接管/工作区操作读取 Brownfield 与 Git；正式产物创建/恢复读取生命周期及实际布局；派发、状态迁移、门禁分别读取对应章节；审核只选一个模式，测试只选当前动作；发布/关闭和迁移到达阶段后读取。Planner、Tester 的阶段细节与 Reviewer 的正式审核方法移入各自参考；三平台原生模板遵循相同路由，已读未变复用。五业务角色 SKILL 的自包含守卫在任何外部引用前：主会话缺入口可在逻辑安装范围内从已确认同源固定 SHA 补缺；已启动子角色缺件只回交宿主，不安装、不派生。完整开发检查六 Skill 与当前宿主四个原生子角色；独立角色只核验必要闭包。

warm 准备可使用同会话能力提示，绑定宿主/会话、逻辑来源/范围、源 SHA、当前角色/动作必要闭包、配置/启用/加载状态。先用可信变更信号或批量清单/类型/模式/内容核验，再复用未变正文；不要求每次读整篇 bootstrap，不承诺通用 O(1)。miss 本身不联网、安装或创建 Root，无 Root 只存会话、已有 Root 只用 `.local`；旧调用不是新调用证据。规则在入口短守卫和[提示核验](../skills/ric-devflow/references/bootstrap.md#同会话能力提示)对应章节执行，安装恢复仅实际缺件且授权成立时触发。

研究事实复用相同缓存和渐进读取机制，不另建统一 Token/成本额度或研究状态机。每次仍刷新 HEAD、dirty/worktree、权限与环境，来源变更仅使受影响事实/推断失效；未知时效不称最新。用户预算、变更范围、超时/失败及无进展熔断保持，不因换角色或恢复而重置。

准备区分 discovered_path、source_root、install_scope；逻辑发现位置决定范围，symlink realpath 只用于核验源。完整可信本地 checkout / 安装记录固定 SHA 优先，无记录时仅从已确认发布源取得一次固定候选；所有现存包文件逐字匹配才补缺，旧版不匹配需原 SHA，不静默升级。先预检全部目标，保留定制、异版本、普通同名冲突、不明断链、禁用和已有指引/配置，仅普通复制缺文件或必要缺失配置项，写后读回，中断后逐文件恢复。规则唯一来源见[准备与恢复](../skills/ric-devflow/references/bootstrap.md)。

仅写当前宿主。ZCode 项目入口只有原生 Agent 定义获准使用用户 ~/.zcode/agents，六 Skill 留在项目；模板不绑定某个项目路径。文件安装、宿主加载和实际调用分列，目录存在不能证明加载。补装或复用后均先核对当前会话可用角色信息，再以已获授权的下一次必要交接按需验证，不预先启动探测代理或以单个成功推断全部角色可用；无清单接口不虚构枚举能力。

文件与配置正确但角色未加载或当前会话无调用能力时，主会话立即明确提醒重启当前 Agent、在同一项目重新调用 Skill，附宿主、角色、路径、原反馈和最小恢复信息，停止受影响动作。原因未知不保证重启解决；配置、禁用、权限、来源、并发、网络、生命周期与业务失败按实际原因处理。六入口与后续编排统一引用[加载与调用核验](../skills/ric-devflow/references/bootstrap.md#文件加载调用分别核验)，已启动子角色只回交宿主。重启后重新核验，复用正确文件和原任务进度；仍失败则诊断，不重复安装、重复业务动作或循环重启。无 Root 不为恢复创建业务记录；不自动关闭客户端、不用通用 Agent 冒充。安装方式见 README，平台加载事实及来源见入口当前平台参考。

现有语言参考覆盖 Python、JS/TS、Go、Java/Kotlin、Rust、C#、PHP/Ruby、Shell、SQL；领域涵盖架构、API、前后端、数据库、安全、DevOps、分布式系统、AI Agent。所有用户可见界面改动遵循[前端体验与审核](../skills/ric-devflow/references/shared/frontend-review.md)，在相应阶段落实设计对标、面向用户的文案、实机自查和独立验收。检查深度按实际影响确定，并复用现有界面资产、报告和门禁。

Planner 在规划前、Implementer 在设计与实现前按单份[设计模式参考与模块化设计](../skills/ric-devflow/references/shared/modular-design.md)检测本地 `ric-design-patterns-skill`；发现可用技能时分别实际读取，按语言和变化点参考。Planner 落实工程级职责与依赖方向，Implementer 落实代码级职责分离、边界封装与可测试性；记录复用现有 Spec／Decision 和实现报告字段。未发现技能不阻塞，也不自动补装；读取或来源缺口只暂停依赖该参考的工作。采用模式须有真实收益，不扩大预算、不自动拆分 Task；外部技能不是安装闭包或第七个发布 Skill，三平台原生角色继续消费共享入口。

## 10. 评测与完成定义

性能验证必须同时检查可观察行为和保持边界。有限 A/B 使用冷准备、同会话 warm 准备、末 Task G6/G7、三个 READY Task 四种动作，每种三对交替顺序样本；固定受测材料、宿主/模型与资源条件，实际派发并记录全部样本、命令/读取/缓存原因、median 与范围。不可测指标明确披露，不由文件大小推算 token/端到端时间、不给小样本 p95；明显回归至多一次有假设的针对性复验，不作无限重试。复现与结果分别由现有验证指南和追加报告承载，不新增 CI 或产品脚本。

[工作流评测](../skills/ric-devflow/references/evals/workflow-cases.md)保留 WF-01–15，并新增 WF-16–22：固定文件/独立修订、Git 分类、全源迁移、失败恢复、本地远端历史恢复、独立角色行为、无 Git/不跟踪/只读/v1 兼容。另保留[触发评测](../skills/ric-devflow/references/evals/trigger-cases.md)和[Brownfield 评测](../skills/ric-devflow/references/evals/brownfield-cases.md)。

WF-23–27 覆盖单交付多步骤、非递归执行、冻结图的普通变化与必要例外、按适用性省略额外审核。WF-06 三轮失败改为针对根因而非默认重规划；评测不要求对无关旧迁移场景整套重跑，但必须说明未运行边界。

WF-28–33 覆盖三平台主会话 Planner 与平级子角色调用、规则来源与安装冲突、原样回传和唯一 Planner、精确历史阅读缓存、工具缺口、局部复审与宿主恢复限制。新增配置须通过 frontmatter/工具/链接检查，并对照模型继承/权限意图、思考兼容与原 Schema；必要名称、路径和入口调用策略变化须逐项解释。静态/隔离角色情境不能代替 Claude/ZCode 的原生启动、权限执行或端到端验证；原生未运行须单列。

WF-40–44 覆盖本地设计模式技能的独立读取与缓存、缺失时继续、来源/权限缺口、简单任务不强加模式，以及 Brownfield 预算和冻结 DAG 保护；判定实际读取、设计取舍与产物，不以技能名称或模式关键词命中代替行为证据。

WF-45–50 覆盖单功能分支、多 detached worktree、同 Task 复用、并行与冲突、候选历史保全/回收、渐进读取和缺件恢复；TRIGGER-19–23 覆盖动作触发与不必要加载的对照。实际读取轨迹与 Git 机制分别验证，不能由文件尺寸或关键字推断原生宿主行为。

WF-51–57 与 TRIGGER-24–27 覆盖首次补装/既有文件的按需调用验证、故障分类、明确重启提醒、恢复与再次失败、独立角色/子角色及三平台生效条件。决定级场景与真实宿主加载/调用分别记录，不以合成反馈证明实机通过。

包完成条件：

- 六入口通过 Codex validator；YAML/TOML、链接、调用策略、Sandbox、diff 正确。
- 仅指令与必要模板/参考，无 CLI/脚本/清单/额外入口，v1 模板兼容。
- 隔离 Git demo 验证四核心文件、局部修订、正式证据去重、旧字节与当前语义保全。
- 验证中断、源变化、标签冲突、未提交归属、只读/无 Git/不跟踪及旧模式继续运行。
- 用隔离本地远端验证发布基线标签、重新 clone 与浅克隆恢复，不操作真实业务远端。
- 有限独立角色前向评测基于原始输入，检查可观察决定与原样载荷，而非单纯比对措辞。
- 验证报告区分静态检查、合成故障演示、独立评测、历史结果与未运行项；文件数、轮次和耗时不得推测。
- 演示仅安全临时目录，采集脱敏结果后清理；不写入 Skill 包或 WanGoPlatform。

实际运行命令、日期、局限见[验证报告](DEVFLOW_SKILLS_VALIDATION.md)。业务 Root 只有全部适用 G0–G10 有效、开放阻断清零、回滚/迁移/配置/文档齐备且目标 SHA 冒烟完成，才能 DONE；包静态通过不代表业务门禁通过。

从干净候选副本复跑的方法见[验证指南](DEVFLOW_SKILLS_VALIDATION_GUIDE.md)。WF-34–39 与 TRIGGER-15–18 覆盖有效依赖、目标关闭、多作者测试交付、测试返修基线、主动入口/连续派发及工具/授权缺口；行为评测者只接收原始输入，判定标准单独使用。报告绑定受检文件集合，历史结果不替代本轮执行。

WF-58–67 与 TRIGGER-28–32 覆盖原三种逻辑职责、实例复用/替换、取消范围、旧 Planner 迁移与思考参数兼容；本轮补充低配额、安全回收及有限并行。当前用例按新规则修订，历史报告及原模拟输出保持原文，不把旧结果当成本轮通过依据。决定级、Codex CLI 原生和其他客户端的运行证据分别记录。
