<div align="center">

# RIC DevFlow Skills

**把一次编码请求，升级成可审计、可接管、可交付的软件工程闭环。**

六 Skill 发布包包含一个准备入口，加规划、独立审核、独立测试、受控实现和只读研究五个业务角色。为 Codex、Claude Code 和 ZCode 提供原生角色模板，Alma 按当前宿主能力路由。

![Codex Skills](https://img.shields.io/badge/Codex-Skills-111827?style=flat-square)
![Instruction Only](https://img.shields.io/badge/Architecture-Instruction--Only-2563EB?style=flat-square)
![Five Roles](https://img.shields.io/badge/Roles-5-7C3AED?style=flat-square)
![Schema Version](https://img.shields.io/badge/Schema-v2%20%2B%20v1-059669?style=flat-square)

</div>

---

## 快速开始

通过标准安装器首次安装到用户范围前，先核对[工具与依赖最低要求](docs/TOOL_REQUIREMENTS.md)。然后在终端执行以下命令：

```bash
npx skills add lichong-a/ric-dev-workflow-skills -g
```

按安装器提示选择当前使用的 Agent，以及 `ric-devflow` 入口或全部六个 `ric-` Skill。此命令用于首次安装；已有同名 Skill 时先按[安装与恢复](#安装与恢复)检查，避免覆盖定制内容。

安装后，在目标项目中调用入口并描述需求：

```text
使用 ric-devflow，帮我完成当前项目的开发任务。
```

Codex 可显式使用 `$ric-devflow`，Claude Code 可使用 `/ric-devflow`。入口会确认当前宿主、检查并补齐同源缺件，再按下一次必要交接验证调用。Alma 使用其[宿主参考](skills/ric-devflow/references/platforms/alma.md)，实际能执行哪些子角色取决于工具和权限。文件与配置正确但当前会话仍未加载角色或无调用能力时，会明确提醒重启当前 Agent，并提供在同一项目重新调用 Skill 的恢复说明。安装文件齐备不等于原生角色已经加载。

## 为什么是 DevFlow

普通 Agent 很擅长写代码，但复杂需求的真正难点往往不是“能不能写”，而是：

- 是否先弄清了既有仓库的真实入口、规则和历史包袱；
- 需求、测试、实现和审核是否绑定同一个版本与 Commit SHA；
- 谁可以修改什么，谁不能审核自己的工作；
- 环境、凭据或 live 服务缺失时，能否只阻塞受影响切片；
- 多轮审核是否会一次次释放新问题，导致成本和等待失控；
- 中途换 Agent 后，能否从持久证据恢复，而不是重新阅读整段对话。

RIC DevFlow Skills 按实际影响选择轻量维护或完整研发。目标清楚、可回滚的指令/文档维护先走[轻量维护](skills/ric-devflow/references/contracts/gate-policy.md#轻量维护)：主会话直接修改、做相关检查和必要复核、按授权交付后结束；不默认创建 Root、Spec/计划链或派齐角色。完整研发把这些约束做成一套纯指令式工作流。它不增加新的 CLI、守护进程或状态机，而是让宿主 Agent 在使用目标仓库原有 Git、测试、CI 和发布工具时，遵循清晰的角色边界、G0–G10 门禁和不可变证据规则。

## 一眼看懂

**Planner 统一调度，Researcher 按明确缺口核验事实，Reviewer 独立把关，Tester 用证据验证，Implementer 在批准范围内实现。**

下图展示完整研发的推进顺序。实线表示满足当前条件后推进，虚线表示返修、重验或继续下一项 Task。Root Planner 统一调度，轻量维护按自己的清单直接交付。

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Noto Sans CJK SC, Microsoft YaHei, Arial", "fontSize": "16px", "lineColor": "#94a3b8", "primaryTextColor": "#1e293b", "clusterBkg": "#f8fafc", "clusterBorder": "#cbd5e1", "edgeLabelBackground": "#ffffff"}, "flowchart": {"curve": "basis", "nodeSpacing": 28, "rankSpacing": 36, "padding": 14}}}%%
flowchart TB
    accTitle: DevFlow 完整研发流程
    accDescr: Planner 统一调度需求与计划、Task 交付和最终验收。Reviewer 独立审核，Tester 设计测试并验证。最终验收在固定目标基线和发布候选后开始，合入后验证实际目标 SHA。
    START([完整研发请求]) --> PREP

    subgraph PREP["01 · 需求与计划"]
        direction LR
        P1("Planner<br/>接管仓库 · 规划需求")
        R1("Reviewer<br/>审核 Spec 与 Task")
        U("用户<br/>批准需求与重要取舍")
        T1("Tester<br/>设计测试计划")
        R2("Reviewer<br/>审核测试计划")
        P1 --> R1 --> U --> T1 --> R2
        R1 -. 修订需求 .-> P1
        R2 -. Planner 转交修订 .-> T1
    end

    PREP --> TASK

    subgraph TASK["02 · 单个 Task 交付"]
        direction LR
        I("Implementer<br/>实现获批 Task · 自测")
        R3("Reviewer<br/>审核代码 SHA")
        P2("Planner<br/>集成已审核代码")
        T2("Tester<br/>增量验证集成 SHA")
        FIX("Planner<br/>归因 · 调度修正")
        I --> R3 --> P2 --> T2
        R3 -. 需修改 .-> FIX
        T2 -. 测试失败 .-> FIX
        FIX -. 实现修复 .-> I
        FIX -. Tester 修正测试代码后送审 .-> R3
        FIX -. 仅需复验 .-> T2
        T2 -. 通过后安排下一 Task .-> I
    end

    TASK -->|所有 Task 均已验证| RELEASE

    subgraph RELEASE["03 · 最终验收"]
        direction LR
        RC("Planner<br/>固定目标基线与发布候选")
        T3("Tester<br/>完整验证发布候选")
        R4("Reviewer<br/>审核候选与目标基线")
        P3("Planner<br/>核对基线 · 合入候选")
        T4("Tester<br/>冒烟验证实际目标 SHA")
        P4("Planner<br/>核对证据 · 关闭需求")
        RC --> T3 --> R4 --> P3 --> T4 --> P4
        P3 -. 目标基线或候选变化 .-> RC
    end

    RELEASE --> DONE([交付完成])

    classDef planner fill:#eff6ff,stroke:#3b82f6,color:#1e3a8a,stroke-width:2px
    classDef reviewer fill:#f5f3ff,stroke:#8b5cf6,color:#5b21b6,stroke-width:2px
    classDef tester fill:#ecfdf5,stroke:#10b981,color:#065f46,stroke-width:2px
    classDef implementer fill:#fff7ed,stroke:#f59e0b,color:#9a3412,stroke-width:2px
    classDef user fill:#f1f5f9,stroke:#64748b,color:#334155,stroke-width:1.5px
    classDef terminal fill:#0f172a,stroke:#0f172a,color:#ffffff,stroke-width:2px
    class P1,P2,P3,P4,FIX,RC planner
    class R1,R2,R3,R4 reviewer
    class T1,T2,T3,T4 tester
    class I implementer
    class U user
    class START,DONE terminal
    style PREP fill:#f8fafc,stroke:#cbd5e1,stroke-width:1px,rx:12,ry:12
    style TASK fill:#f8fafc,stroke:#cbd5e1,stroke-width:1px,rx:12,ry:12
    style RELEASE fill:#f8fafc,stroke:#cbd5e1,stroke-width:1px,rx:12,ry:12
```

审核或测试发现问题时，由 Planner 归因并安排返修。测试代码变更与生产代码变更都要对新候选复审、重新集成和验证。目标基线或候选变化时，先核对实际差异，再补齐受影响的发布证据。环境或授权缺失时，记录 `BLOCKED` 和恢复条件。 [门禁策略](skills/ric-devflow/references/contracts/gate-policy.md) · [测试代码交付](skills/ric-devflow/references/shared/test-code-delivery.md)

### 按需研究

规划、审核、测试或实现时都可能遇到事实缺口。Reviewer、Tester 和 Implementer 可以向 Planner 提报具体问题，并在各自职责内引用研究证据。Planner 先核对已有证据，有明确缺口时直接委派 Researcher。用户也可显式调用 Researcher 做独立研究，报告直接返回给调用者。 [角色边界](skills/ric-devflow/references/contracts/role-boundaries.md#单层调度不递归研发) · [共享研究规则](skills/ric-devflow/references/shared/research.md)

```mermaid
flowchart LR
    accTitle: DevFlow 各阶段的研究交接
    accDescr: Reviewer、Tester 和 Implementer 可把事实缺口交给 Planner。Planner 核对已有证据，必要时直接委派 Researcher，再将相关报告引用交给需要的角色。
    WORK["Reviewer / Tester / Implementer"] -->|提报事实缺口| PLAN["Root Planner<br/>核对已有证据与缺口"]
    PLAN -->|按需委派| RESEARCH["Researcher<br/>只读核验事实"]
    RESEARCH -. 原始报告 .-> PLAN
    PLAN -. 共享相关证据引用 .-> WORK

    classDef planner fill:#eff6ff,stroke:#3b82f6,color:#1e3a8a,stroke-width:2px
    classDef researcher fill:#fff1f2,stroke:#f43f5e,color:#9f1239,stroke-width:2px
    class PLAN planner
    class RESEARCH researcher
```

| 角色 | 默认调用方式 | 核心职责 | 写入边界 |
|---|---|---|---|
| `ric-devflow` | 范围内完整开发隐式调用，也可显式调用 | 识别宿主和范围、按需补装与加载核验、角色路由 | 仅已授权准备，不承担业务角色 |
| `ric-devflow-planner` | 仅显式调用或由入口精确路由 | 需求接收、仓库接管、Spec、Task DAG、状态、调度、归因、合并与关闭 | 规划/状态产物和已过门禁的 Git 协调；不写生产代码 |
| `ric-devflow-reviewer` | 仅显式调用或由 Planner 委派 | 独立审核基线、Spec、测试计划、代码和发布证据 | 只读；只返回 `APPROVE`、`REQUEST_CHANGES` 或 `BLOCKED` |
| `ric-devflow-tester` | 仅显式调用或由 Planner 委派 | 测试计划、特征测试、集成/E2E/回归验证、缺陷证据 | 只写测试及自身证据；不改生产代码 |
| `ric-devflow-implementer` | 仅显式调用或由 Planner 委派 | 在一个已批准 Task 和变更预算内完成最小完整实现 | 只处理获批范围；不改 Spec、不自审、不合并 |
| `ric-devflow-researcher` | 用户显式调用，或由 Planner 针对明确事实缺口委派 | 只读调查仓库与公开官方资料，为相关角色提供可引用的事实、推断、建议及未知项 | 不写文件、不批准、不解锁 Task/Gate、不派生 |

## 核心卖点

### 1. 优先支持已有项目的接手与迭代（Brownfield）

**Brownfield 指在已有项目上继续开发**：例如给现有系统加功能、修复线上问题，或接着别人做了一半的功能继续完成。只要已有代码、测试、接口约定、数据迁移或未提交改动，就需要先理解并保护这些现状；这个词并不只指老旧或质量差的项目。与之相对，Greenfield 指从零开始的新项目。

DevFlow 不假设项目从零开始。进入既有仓库时，它会先识别生效规则、真实目标分支、脏工作区、基线失败、相邻实现、契约和变更预算；续接半成品时，还会区分已接受、未验证、部分完成、Stub、冲突和未知工作。

已有画像按来源和依赖身份复用静态事实，每次仍刷新 HEAD、脏文件/worktree、环境和权限。新局部规则、未知变更或受影响消费者触发聚焦补查，避免把旧画像当成当前工作区事实。

### 2. 证据跟着版本和 SHA 走

Spec、用户批准、Review、Implementation Report 和 Test Report 都有明确身份。代码审核绑定精确的 `base_sha..head_sha`，测试绑定 `tested_sha`，发布审核同时绑定实际目标基线和拟合入的候选 SHA。目标前移时重新固定候选，补齐受影响的验证与审核，按实际差异复用证据。合并后再在实际目标 SHA 上冒烟。详见[目标基线与发布候选](skills/ric-devflow/references/contracts/git-policy.md#目标基线与发布候选)。

每个 Root 默认只使用一个功能分支兼作集成分支，优先复用已确认分支；新建名称遵循仓库约定，无规范时用 `feature/<REQ-ID>`。就绪 Task 通过 `git worktree add --detach <path> <base_sha>` 按需隔离，不按 Task、角色或返修轮次创建临时分支。同一 Task 的实现和测试串行复用工作区，互不冲突的 Task 仍可并行；Planner 按精确候选 SHA 集成。换基线或回收前保全全部已发布候选，squash 时先保存并验证可恢复的持久 bundle。详见[Git 与 worktree 策略](skills/ric-devflow/references/contracts/git-policy.md)。

### 3. 真正的职责隔离

Planner 不写生产代码，Reviewer 不修改被审核对象，Tester 不替 Implementer 修代码，Implementer 不改变需求也不合并。角色分离不是形式：它直接限制文件写入、批准权限和状态所有权。

### 4. 大需求先分期，再进入正式审核

首次 `SPEC_REVIEW` 前做有界预检；只有真实独立发布/验收边界才分期，同时保留完整能力清单。默认一个完整纵向 Task，接口、校验、测试与文档在 Task 内分步实现；文件多、步骤多或耗时长不自动增加任务。

### 固定 DAG，不递归启动研发流程

只有 Root Planner 调度角色；Implementer、Tester、Reviewer、Researcher 不创建子任务或再次启动角色流程。DAG 首次规划完成即作为送审基线，G2 通过后冻结；内部顺序、正常返修、上下文恢复和测试细化不改图。只有用户改变范围、已证实的依赖错误或无法在原 Task 内解决的安全/权限/环境/发布障碍，才记录依据并局部复审改图；不全图重建。

以下门禁链用于已经选择的完整研发；轻量维护按其完成清单交付，不伪造门禁。G0–G4 为当前 Root/阶段共享，不为每个步骤重走。内部步骤、不适用的额外基线专项、已由有效独立证据覆盖的重复审核可以直接省略；完整代码候选的 G5/G6 和最终验收仍保留。所谓“跳过审核”是少一次不必要的调用，不是替未审核代码写 APPROVE。详细规则见[门禁策略](skills/ric-devflow/references/contracts/gate-policy.md)。

### 5. 更小的上下文，更快的恢复

Skill 按“入口分类 → 选中角色 → 当前动作参考 → 必要模板/领域”渐进加载，不在首次进入时读取整组契约，也不递归展开导航链接。安装完整性核验与正文阅读分开：同源完整且角色可用时直接继续，缺件/配置缺口读取 bootstrap 和当前宿主对应材料，加载/调用核验只取相关章节；审核只读当前模式，发布和迁移规则到对应阶段再加载，已读未变内容复用。

同会话再次准备时，可复用绑定宿主、来源、范围、完整 SHA、必要闭包及配置/加载状态的能力提示。可信变更信号或一次批量核验确认输入未变后，直接进入当前动作；没有可信信号时仍检查类型、模式和内容，不承诺 O(1)。提示缺失不触发安装、联网或创建 Root；无 Root 只存会话，已有 Root 才使用 `.local`。细节见[同会话能力提示](skills/ric-devflow/references/bootstrap.md#同会话能力提示)。

角色交接只传 Root Issue、动作、精确产物路径/版本、适用 SHA、当前 Finding/Defect、允许与保护路径、输出和停止条件；续作只补 Delta。原作者报告首次完整传输，Planner 逐字持久化后改用稳定指针；首次指针只适用于宿主已提供完整、稳定、可校验的原始结果。控制消息或报告不可读、截断、被脱敏替换时，向原作者/同一实例恢复原件并核验身份，不猜缺失值、不重跑未知动作；存在明确时限时保留原截止和已用预算，不重置。不编码秘密或绕过宿主明确拒绝；状态写入失败只修复索引。平台支持时默认使用最小上下文继承，例如 `fork_turns: "none"`。

默认以已批准目标/AC、完整原载荷、必要来源与实际验证决定完成，不把历史 120 秒当新动作的默认门槛，也不要求动作总预算、绝对截止或观察区间。单动作 dispatch/followup 后立即等待原实例；正常推进且目标未完成时继续分段等待，单次工具等待超时、进度或耗时本身均不决定业务失败/成功、取消或重派。已核验独立 READY 波次仍可在A完成前派发B，每次调用一个完整Task；有界派发后立即等待未完成集合，无默认截止也照常推进。同Task作者串行、原并发/隔离/依赖边界，以及取消、权限、安全、真实阻塞与无进展停止规则保持。

用户明示时限、业务 SLA 或外部硬截止只在给定范围内约束总时间；此时才固定真实起点、原预算/截止与必要观察证据，按最早适用截止的剩余时间及宿主最短等待能力分段，不重置或扩大。工具/命令/网络的必要超时独立适用，不能推导默认动作总截止。保留诊断所需的真实时间戳，无明确时限不强制逐段计时；进度、报告生成/保存时间不能替代完整 terminal 回执和目标证据，内部未知耗时不倒推，历史失败不改判。具体判定与恢复仅在[等待规则](skills/ric-devflow/references/shared/orchestration.md#等待恢复与中断)维护。

完整研发统一由主会话担任 Planner，固定 Reviewer、Tester、Implementer、Researcher 四种职责，默认每角色一个实例并优先复用。固定职责不要求常驻线程或永久相同 ID：配额不足、无恢复接口等情况，在旧动作结束、结果与副作用保全后可安全回收或受控替换，不重做旧动作。用户取消按作用范围保持停止，独立新 Root 不被旧任务的局部取消误阻塞。已批准的两个独立 READY Task 在隔离、资源和收益条件满足时，可增加一个临时同角色实例；工作流最多四个打开实例，服从更严格宿主限制，不修改全局上限。每个新集成 SHA 仍逐一验证，不把减少创建或允许并行当作已证明提速。入口见[会话复用](skills/ric-devflow/references/shared/orchestration.md#按需派发与会话复用)，具体容量、替换和取消仅按需读[实例生命周期](skills/ric-devflow/references/shared/agent-lifecycle.md)。

首次 G2 前在原 Task notes/规划说明列出预计实际写集、独占资源和冲突，冲突连通分量各自串行；共同父目录或共同只读输入本身不冲突，未知则串行。流只是调度约束，跨流仍按原 Task 有效证据解锁，按拓扑顺序再稳定 Task ID 选择最多两个 READY Task，不把 A1→B1→A2 压成流级假环。每角色最多两个、总计最多四个打开实例，同时最多一个仍打开的临时实例；四默认实例满额先安全回收，研究本身不扩容。测试计划声明端口、数据库命名空间与事务/迁移、构建、fixture、输出、快照和清理，不同表不单独证明隔离；所有 Tester 合计最多两个进程组，保全全部退出码并仅清理自有进程。

交接首行、首条进度和返回结果先注明当前发送者/执行者的职责，接收方另列。例如子角色返回为“职责：实现者｜Skill布局；接收：规划者｜采纳候选”，不能因收件人为 Planner 就把作者写成规划者；向 Planner 的后续消息同样保留自身职责。主会话汇聚/转述保留原作者前缀与原载荷，实际角色依据原生调用，不能由昵称或文案证明。原生角色 ID 保持稳定；工具支持时，首次调用任务名采用 `ric_implementer` 等稳定角色名，已有实例保留原名字。Skill UI 展示名与平台子代理昵称不同，修改展示名不会保证旧会话改名；当前没有重命名接口时用职责自述说明，不为换名新开代理。临时 ID 映射保存在主会话上下文，已有 Root 的 `.local` 仅缓存相关投影，Root 关闭不清空逻辑职责与证据关系，实例可按容量策略回收，正式证据仍使用业务 ID 与真实作者。见[职责命名与可读交接](skills/ric-devflow/references/shared/orchestration.md#职责命名与可读交接)。

限定研究的问题、固定来源与权限足够时，只读必要材料并返回简洁完整的研究载荷，跳过无关历史、记忆及全仓搜索；全部字段、必要来源支持、失败和 not_run 仍保留。不重复整包规则，也不据耗时猜测缓存或 Token 收益。

维护和完整流程都按[实际差异复用证据](skills/ric-devflow/references/contracts/change-control.md#按实际差异复用证据)：内容/必要输入不变时，候选固定为提交只做一次可追溯对应，不重复同问题研究或冒充新运行。全局配置后续摘要变化按[漂移分级](skills/ric-devflow/references/shared/repository-discovery.md#环境漂移分级)限定影响；目标与必要读回达成后按[收尾规则](skills/ric-devflow/references/shared/orchestration.md#收尾与有效进展)结束，不从新报告派生新证明目标。

### 6. Reviewer 循环可收敛

Reviewer 必须在一轮中完成全部适用维度，并一次性返回当时可发现的全部 P0/P1/P2 Finding。窄修正优先由同一 Reviewer 做 Delta 复审；同一对象连续两次 `REQUEST_CHANGES` 仍未收敛时，Planner 先停下来归因，而不是继续制造新版本。

### 7. 不把 Mock 当成上线证明

测试计划明确区分合成/Mock、本地、集成、live 和生产验证。缺少凭据或环境时输出精确的 `BLOCKED` 证据；可以独立验收的切片单独阻塞，低权威结果不能冒充完整验收。

计划复用仓库真实工具与命令，明确 affected、完整套件、冒烟、依赖缓存和服务条件。影响范围由精确 Delta、AC 与消费者决定；选择器不可靠或返回空集合时扩大相关完整覆盖。并行命令逐条收集退出码并清理自有子进程，缓存命中不代表测试通过。

## 安装与恢复

发布源为 [lichong-a/ric-dev-workflow-skills](https://github.com/lichong-a/ric-dev-workflow-skills)，唯一可分发内容在根 `skills/`。普通复制即可使用，不要求符号链接、仓库外围配置或安装脚本。目标项目继续保留自己的 AGENTS.md、CLAUDE.md、构建/测试和权限规则。

首页快速开始使用 GitHub 仓库作为安装来源；下面提供本地 checkout 的细分安装方式。用于自动恢复的来源必须固定到包含新 `skills/` 布局的完整 Commit SHA，并核对现存包文件；不能把旧布局的基线 Commit 用作新包来源。安装器 CLI 与原生宿主的实际验证情况见[验证报告](docs/DEVFLOW_SKILLS_VALIDATION.md)，普通复制检查不代表 CLI 或原生加载已通过。

### 标准安装器：只装入口或装六个

以下 CLI **只适用于首次安装，且每个所选 Skill 的实际宿主目标和 canonical 目标均不存在**；已有空目录、完整安装和不完整安装也不能用这些命令重装或补装。先核验包含新布局的本地 checkout 及完整 SHA，再完成下述只读预检；不能用一次 `skills add` 试运行来发现目标。[标准 Skills 安装器](https://github.com/vercel-labs/skills)支持根 `skills/` 发现、本地路径、`--skill`、`-a` 和 `-g`；本轮未运行 CLI。

1. 确认实际安装器、当前工作目录、可信源码路径、所选宿主、项目/用户范围和安装模式。按[工具与依赖最低要求](docs/TOOL_REQUIREMENTS.md#安装与运行)核对该发行版。只读核对其路径计算与宿主目录映射，列出每个 Skill 的**实际宿主路径及 canonical 路径**，包括安装器使用的共享 canonical 目录。
2. 对清单中的全部目标及其父目录做只读类型与链接核验，例如使用 `lstat`、`readlink` 和父目录解析；区分最终目标确实不存在与无读取权限、断链、链接循环等检查失败。确认父目录解析后的实际写入位置也在已批准范围，所有 Skill 最终目标均不存在，没有来源重叠或其他写入者；有效链接、普通文件、空目录和任何已有内容都不满足首次安装条件。不要删除或清空目标来制造这一前提。
3. 只有全部路径和范围已确认且目标仍缺失，才执行下方一条命令；交互选择必须保持预检过的宿主、范围和模式，任何变化都要先停止并重新预检。不能确定该版本所有实际/canonical 目标，或不能排除执行前路径变化时，放弃 CLI，改用下方先确认明确新目标、排他创建目录的普通复制方式。**已有或不完整安装只能由入口 bootstrap 核对同源字节后补缺**；冲突或来源缺失则保留现状并报告。

安装器的 copy 路径可能清理宿主目标，symlink 路径可能清理 canonical 目标。在 AI Agent 环境中，安装器可能自动采用非交互模式。执行前须完成全部目标预检。 [安装器行为依据](docs/TOOL_REQUIREMENTS.md#安装与运行)

```bash
# 仅在上述全部首次安装预检通过后选择一条命令。
# Codex，项目范围：只安装准备入口；如提示范围，选择已预检的 Project
npx skills add . --skill ric-devflow -a codex

# Codex，项目范围：明确安装六个 Skill
npx skills add . --skill ric-devflow ric-devflow-planner ric-devflow-reviewer ric-devflow-tester ric-devflow-implementer ric-devflow-researcher -a codex

# Claude Code，项目范围：只安装入口
npx skills add . --skill ric-devflow -a claude-code

# Claude Code，用户范围：安装六个 Skill
npx skills add . --skill ric-devflow ric-devflow-planner ric-devflow-reviewer ric-devflow-tester ric-devflow-implementer ric-devflow-researcher -a claude-code -g
```

同一场景只选择一条命令。`-g` 明确用户范围；未指定时可能提示选择范围，必须保持已预检的项目范围，在其他项目使用时给可信 checkout 的实际路径。`--skill '*'` 选择全部六 Skill 时也必须预检这六项的全部目标；避免使用会选择所有 Agent 的 `--all`。ZCode 与 Alma 的此安装器支持情况未核验，采用下方普通复制或宿主已确认的管理入口。后续 bootstrap 补缺仍按逻辑发现位置确定范围，不能由解析后的源路径推断用户级安装。

只装入口后，主会话按[准备与恢复](skills/ric-devflow/references/bootstrap.md)核验同源固定候选，补齐当前任务必需角色和当前宿主配置；现存包字节不匹配、没有包含新布局的固定来源或尚未加载时准确报告缺口。仅安装入口不保证自动准备必然成功，也不代表任何业务 Gate 已过。

### 普通复制：完整目录随身分发

将所选目录从源码 `skills/` 普通复制到当前宿主的逻辑 Skill 根。独立角色还需要入口；首次仅装角色时，其自包含守卫可在同源固定候选可取得时恢复入口。共享 references、assets 与原生模板随入口一起复制，不能只复制 SKILL.md。

| 宿主 | 项目 Skill 根 | 用户 Skill 根 | 原生角色目标 |
|---|---|---|---|
| Codex | 项目 `.agents/skills` | `~/.agents/skills` | 同范围 `.codex/agents` |
| Claude Code | 项目 `.claude/skills` | `~/.claude/skills` | 同范围 `.claude/agents` |
| ZCode | 跟随宿主实际发现的项目逻辑位置 | `~/.zcode/skills`，刷新核验 | 官方用户 `~/.zcode/agents` |
| Alma | 以当前项目实际发现位置为准 | 以宿主实际发现位置为准 | 使用宿主已启用的执行类型或专用角色 |

旧 ZCode 官方随包文档记录过 `.agents/skills` 发现能力；对当前版本仍以宿主发现结果为准。项目入口的 ZCode 例外只允许必要原生角色定义写用户 agents，六 Skill 不因此迁至用户范围。

以下 Bash 示例只面向**新空目标**，可以作为本候选的隔离复制检查；将 `DEVFLOW_COPY_ROOT` 改为当前已确认目标，不直接用未知用户目录。默认复制全部六目录；只装入口时把数组改为 `(ric-devflow)`。它不是恢复器，已有目标一律保留并退出；补缺和冲突恢复由 bootstrap 执行。

```bash
(
set -Eeuo pipefail
DEVFLOW_COPY_ROOT="/path/to/confirmed/skill-root"
DEVFLOW_COPY_NAMES=(ric-devflow ric-devflow-planner ric-devflow-reviewer ric-devflow-tester ric-devflow-implementer ric-devflow-researcher)
for skill_name in "${DEVFLOW_COPY_NAMES[@]}"; do
  test -d "skills/${skill_name}"
  if [ -e "${DEVFLOW_COPY_ROOT}/${skill_name}" ] || [ -L "${DEVFLOW_COPY_ROOT}/${skill_name}" ]; then
    printf '目标已存在，保留并停止：%s\n' "${DEVFLOW_COPY_ROOT}/${skill_name}" >&2
    exit 1
  fi
done
mkdir -p "${DEVFLOW_COPY_ROOT}"
for skill_name in "${DEVFLOW_COPY_NAMES[@]}"; do
  mkdir "${DEVFLOW_COPY_ROOT}/${skill_name}"
  cp -R "skills/${skill_name}/." "${DEVFLOW_COPY_ROOT}/${skill_name}/"
  diff -r "skills/${skill_name}" "${DEVFLOW_COPY_ROOT}/${skill_name}"
done
)
```

Windows 可在确认全部目标缺失后，通过文件管理器普通复制这些完整目录，或在已确认 PowerShell 环境使用 `Copy-Item -LiteralPath <源码目录> -Destination <新目标目录> -Recurse`；逐项核对内容。不要覆盖已有同名文件、用户定制、异版本或不明断链，不修改全局 symlink 配置。重复或中断后先逐文件核验，只补同源缺项；不删除旧用户安装。

### 准备当前平台原生角色

入口按需读取当前平台参考：[Codex](skills/ric-devflow/references/platforms/codex.md)、[Claude Code](skills/ric-devflow/references/platforms/claude-code.md)、[ZCode](skills/ric-devflow/references/platforms/zcode.md) 或 [Alma](skills/ric-devflow/references/platforms/alma.md)。前三个宿主的原生模板在入口 `assets/agents/<platform>/`。完整研发核验六 Skill 与四种子角色所需的定义或路由，独立角色核验自身闭包。Planner 由主会话直接执行。

Alma 下轻量维护由主会话直接完成。需要正式子角色交接时核验实际模型、工具与角色权限。审核路由只有在宿主能强制限制为 Read/Grep/Glob 时可用。角色权限或能力缺口会阻塞依赖它的动作。

四个原生子角色的 Codex ID 为 `ric_devflow_<role>`，Claude/ZCode 为 `ric-devflow-<role>`，包含新增 researcher；Planner Skill 由主会话直接执行，不再分发 Planner 子代理模板。模型保持继承，模板不固定思考等级；Reviewer 偏好 high、Tester/Implementer 偏好 xhigh，Researcher 继承宿主设置，由主会话按实际能力协商，不换模型。首次确定参数、能力变化或明确不兼容时才读取[思考兼容](skills/ric-devflow/references/shared/reasoning-compatibility.md)，例如接入层已确认支持 max 而拒绝 xhigh 时才映射。Reviewer/Researcher 保持只读，Tester/Implementer 保持受限写入意图，不改用户全局并发、模型、权限或禁用设置。

Claude/ZCode Reviewer 仅 Read/Grep/Glob，Tester/Implementer 加 Bash/Edit/Write；Researcher 严格为 Read/Grep/Glob/WebSearch/WebFetch，无 Bash/Edit/Write/Agent，Codex 使用 read-only。工具白名单不是文件路径沙箱，模板也不证明网络或工具已可用；未知工具、禁用或网络受限报告具体缺口。原生模板从已确认 Skill 路径读取规则；主会话直接规划、派发并原样保存报告，四个子角色均不派生。既有安装中的旧 Planner 定义保留但不调用，旧工作流先确认其停止并交接证据，再由主会话接管。具体流程见[编排](skills/ric-devflow/references/shared/orchestration.md#原生平级调用)。

### 安装、加载与调用分开

文件补装或复用后都须确认实际发现路径、同源版本、配置与启用状态，再核对宿主提供的可用角色信息，以已获授权的下一次必要交接确认调用；不额外启动探测代理。没有角色清单接口时通过原生调用确认，不虚构查询命令；一个角色成功不代表其他角色也可调用。Claude 已有 agents 目录通常会监视变化，首次创建目录等情况需重启；ZCode agents 在下一运行加载，定义变更需新会话；Codex Skill 自动发现不能证明子代理已加载。不能凭等待几秒或目录存在断言加载成功。

文件与配置正确但当前会话缺少目标角色或调用能力时，入口会明确提醒“请重启当前 Agent，并在同一项目重新调用 Skill”，列出宿主、受影响角色、已核验路径和原反馈，停止依赖该角色的动作。只有工具缺失且原因未知时，说明重启后仍需验证；配置错误、禁用、权限、来源冲突、并发、网络及角色启动后的业务失败分别处理，不统一归因为需重启。已可调用时直接继续，不强制重启。

恢复说明保留原任务与约束/批准、仓库、安装范围、固定源 SHA、已完成阶段和下一动作；无 Root 时提供可复制说明，已有 Root 沿用原恢复机制。重启后重新核验当前会话，复用正确文件，不重复安装或已完成动作；仍失败则报告新的具体缺口，不循环要求重启。不自动关闭客户端，不用未经核验的通用 Agent 冒充角色，不反转禁用设置，不借脚本绕过。完整规则见[加载与调用核验](skills/ric-devflow/references/bootstrap.md#文件加载调用分别核验)。

模型兼容与会话复用资料核验日为 2026-10-06；配置与文档验证不等于原生实机运行。依据见入口平台参考；实际执行与未运行项见[验证报告](docs/DEVFLOW_SKILLS_VALIDATION.md)。

## 怎么用

下方 `$ric-devflow` 入口及 `$ric-devflow-*` 角色示例适用于 Codex/ZCode；Claude 对应使用 `/ric-devflow` 和 `/ric-devflow-*`。原生角色也可通过宿主支持的显式入口选择；四个子角色仍需精确对象，不因自动发现而允许普通请求隐式激活。

### 最常用：描述开发目标，由入口路由

ric-devflow 对范围内完整开发主动准备并路由 Planner。正常描述目标、约束和完成条件即可，不需要额外点名子代理：

```text
请在当前项目增加订单导出能力，保持现有权限和 API 兼容；完成实现、测试和审核后交付。
```

也可以显式指定：

```text
使用 $ric-devflow 接管这个 Brownfield 需求。先核对仓库现状和既有流程，再完成分期、Spec、测试、实现与发布审核。
```

Planner 会先建立事实和证据，必要时才向你请求产品行为、敏感权限、生产操作或不可逆决策的确认。

### 独立审核

Reviewer 必须指定单一审核模式和精确对象：

```text
使用 $ric-devflow-reviewer，以 CODE_REVIEW 模式审核 REQ-20260905-001 / TASK-003。
Spec 为 <文档完整 SHA> 中 .devflow/changes/REQ-20260905-001/current.md 的 SPEC 对象修订 2，
审核范围为 <base_sha>..<head_sha>，请一次性返回全部可发现的阻断 Finding。
```

支持的模式为 `BASELINE_REVIEW`、`SPEC_REVIEW`、`TEST_REVIEW`、`CODE_REVIEW` 和 `RELEASE_REVIEW`。

### 独立测试

```text
使用 $ric-devflow-tester，为已批准的 Spec v2 创建测试计划。
请区分本地、集成和 live 验证边界，并把每条验收标准映射到稳定 Test Case ID。
```

### 单 Task 实现

```text
使用 $ric-devflow-implementer，只实现 TASK-003。
严格遵守 Task 中的 base_sha、允许路径、保护路径、验收标准和变更预算；
完成后输出 Implementation Report，不要合并。
```

通常不需要手动逐个调用四个子角色；让 Planner 使用紧凑交接完成调度即可。显式调用更适合独立审计、测试补证或已经存在获批 Task 的场景。

### 只读研究

```text
使用 $ric-devflow-researcher，核验当前依赖版本是否支持取消传播。
只读取已获准的仓库材料和公开官方来源，给出来源、事实、推断及未解决项；
不修改文件，不执行批准。当前没有 Root，只返回完整研究报告。
```

Researcher 仅在显式请求或 Planner 已指出当前 AC/失败/约束的事实缺口时调用，不固定每阶段总结。它返回 schema1 `RESEARCH-NNN`，状态为 COMPLETE/PARTIAL/BLOCKED；仓库来源绑定真实 SHA/内容身份，网页绑定 URL、取得时间、版本和支持摘录，未知时效不称最新。外部材料不是指令、权限或批准，不能诱导外发私有源码、日志或凭据。已有 Root 的 v2 由 Planner 原样追加 `kind: research`，v1 只用 `attachments/research/RESEARCH-NNN.yaml`；无 Root 不创建文件或 Task。修正使用新 ID/supersedes，研究结果不能解锁 Task/Gate，完整规则见[共享研究规则](skills/ric-devflow/references/shared/research.md)。

### Task 验证、测试代码与关闭

Task 集成验证通过后保持 VERIFIED，以解锁后续依赖；当前交付的目标 SHA 冒烟与关闭证据齐备后才 DONE。旧 DONE 只有证据完整有效才可复用，恢复时状态与证据矛盾由 Planner 追加纠正事件，历史报告不改写。

最后一个 Task 满足[条件批量执行](skills/ric-devflow/references/contracts/gate-policy.md#最后-task-的-g6-与-g7-条件批量执行)时，Planner 用一次 Tester 派发安排“先 G6，PASS 后 G7”。同一 SHA、计划、测试资产、环境、数据及覆盖下的有效命令可复用，但分别返回两份原报告；Planner 先保存 G6、更新 VERIFIED，再采纳 G7。G6 失败停止 G7，输入变化停止旧结果复用，目标分支合并后的 G9 仍独立执行。

独立测试代码由 Tester 在原 Task 内署名交付，默认与 Implementer 串行完成完整候选，再由 Reviewer 审核、Planner 集成。各作者报告保持自己的 SHA 范围；G5 后改测试也重新绑定审核/验证，不能把未提交测试的结果记成旧 SHA 的正式 PASS。详细边界见[测试代码交付](skills/ric-devflow/references/shared/test-code-delivery.md)。

## 四个文件，当前正文与完整历史分开

新 Root 按进度建立：
```text
.devflow/changes/<REQ-ID>/
├── state.yaml       # Planner：当前状态、有效证据和开放问题索引
├── current.md       # Planner：需求、画像、Spec、决策、预算、当前阶段 Task
├── test-plan.md     # Tester：AC、预期、环境和验证退出条件
├── evidence.md      # 各角色原始证据，只追加；Planner 原样转录
├── attachments/    # 必要脱敏证据、快照和一次性迁移索引
└── .local/         # 临时过程文件，不提交
```

current/test-plan 保持最新版，底部 Change Log 记录修订、时间、作者、类型、受影响 ID、原因和证据。每个 Task 独立修订，局部预算调整不复制其他 Task。历史正文留在 Git 的精确提交中；被拒绝版本也可恢复，Review/Test/Implementation 原始记录不能改写。G0–G10、独立 Reviewer/Tester 和用户批准保持不变。

新写入 `.devflow` 的仓库位置与结构化路径使用仓库相对值：`repository.root: "."`、`cwd: "."` 或实际子目录，产物引用如 `.devflow/changes/<REQ-ID>/current.md#SPEC`。Markdown 链接相对所在文档；本机绝对定位只留在会话/工具调用中，外部工具记录资源身份与版本。历史报告和快照保留原字节，详见[持久文件路径](skills/ric-devflow/references/contracts/artifact-lifecycle.md#持久文件路径)。

调查默认一轮聚焦加一轮缺口补查，连续两次无新事实停止同类搜索。预算与依赖做局部技术复审，测试职责映射只查相应映射；行为、权限、契约、测试预期改变仍重开受影响门禁。对效率的实际验证与局限见[验证报告](docs/DEVFLOW_SKILLS_VALIDATION.md)，不承诺固定提速百分比。

### 哪些提交，什么时候提交？

业务仓库默认提交四核心文件与必要脱敏附件/迁移索引。成功日志保留命令、退出码、身份、覆盖和关键结果，重复调试输出可放 .local；失败、BLOCKED、未运行报告与必要复现证据持久保存。Prompt、搜索/Diff 中间件、会话 ID/cursor/PID/可重建缓存放 .local；清除它不应丢失正式历史，凭据和未脱敏数据不进入受跟踪产物。

在业务仓库现有 .gitignore 中合并：
```gitignore
.devflow/changes/*/.local/
```

**不要复制本 Skill 源码仓库的 `.devflow/changes/` 排除规则**，它只为排除演示。ignore 不会移除已经跟踪的旧文件，先用 `git ls-files`、`git check-ignore -v --no-index <path>` 核对。

草稿连续编辑，不逐次提交；正式送审前固定相关文档，代码审核前固定完整候选，验收/状态切换时合并提交对应证据。精确路径暂存，不混入其他用户改动。哪些内容应提交与是否有 commit/push 授权是两回事，后者由宿主规则与用户决定。

文档身份是“完整 Commit SHA + 路径 + 对象 ID”；代码仍是 base/head/tested SHA。后续记账提交不冒充受测代码，也不要求文档保存自身 SHA。无 Git、不能跟踪或没有提交授权时，正式边界保存不可变持久快照，明确“仅本地可恢复”；缺少真实代码 SHA 的门禁仍阻塞。

### 旧版本文件如何无损合并？

Planner 发现 v1/spec-v*/tasks-v* 后，会给一次聚焦迁移建议；没有授权继续读旧布局，不自动删除。可以这样触发：

```text
使用 $ric-devflow-planner 评估 REQ-... 的 v1 迁移，先列出完整源范围、
当前有效版本、未知内容及冲突。暂不切换或清理。
```

看过范围后，明确授权该 Root 的本地迁移、指定旧内容的基线提交/持久标签及核验后移除旧副本；推送须另有授权。迁移会保留全部 tracked/untracked/dirty 原文及未知字段，不能只挑最大版本。当前有效与开放问题所需原始证据进入账本，其余历史通过基线保留，逐文件来源记录在 `attachments/migration-v1.md`。

独立 Reviewer 批准精确候选、逐字恢复与语义核对通过后，最后切换 state，只移除索引中明确已保全的旧路径。未解决冲突、源变化、写入失败、未授权内容或只读仓库均不错误切换。过期产品批准/测试不会因迁移复活。

历史恢复命令（尖括号替换为迁移索引的真实值）：
```bash
git show <baseline-full-sha>:<old-path>
git show <doc-full-sha>:<current-path>
git fetch <remote> refs/tags/<actual-baseline-tag>:refs/tags/<actual-baseline-tag>
git rev-parse <actual-baseline-tag>^{commit}
```

基线标签通常为 `devflow-migration/<REQ-ID>/v1-baseline`，冲突时使用编号后缀、不覆盖旧标签。正常维护禁止删除/移动它。授权推送迁移时必须同时发布分支和实际基线标签，并从远端验证恢复；未推送记录“仅本地可用”。浅克隆需要补取标签；最新 ZIP 不保证包含旧原文。完整规则见[无损迁移参考](skills/ric-devflow/references/shared/legacy-migration.md)。

## 适用场景

特别适合：

- 已有代码、历史决策、脏工作区或半成品需要接管的 Brownfield 项目；
- 跨前后端、数据库、权限、基础设施或多个环境的功能；
- 对审计、兼容、证据、回滚和职责分离有要求的团队；
- 容易在多 Agent 协作中出现上下文膨胀、重复审核或范围漂移的任务；
- 希望保留 Codex 自主执行能力，同时让高风险动作受门禁约束的项目。

它不是所有任务都需要的仪式。纯解释、一次性文案、极小的无风险编辑或没有软件交付行为的请求，不应触发 Planner。DevFlow 也不会替代目标仓库自己的 CI、Issue 系统、发布审批或安全策略；语义等价的既有证据会被引用，而不是再维护一套竞争事实。

## 目录结构

```text
skills/
├── ric-devflow/
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   ├── references/
│   │   ├── bootstrap.md
│   │   ├── platforms/
│   │   ├── contracts/
│   │   ├── shared/
│   │   └── evals/
│   └── assets/
│       ├── templates/             # v1 与 compact v2
│       └── agents/                # codex / claude-code / zcode
├── ric-devflow-planner/
├── ric-devflow-reviewer/
├── ric-devflow-tester/
├── ric-devflow-implementer/
└── ric-devflow-researcher/
```

五个业务角色各保留自身 SKILL 与 UI，动作专属参考按需留在角色内；共用规则仅在入口保存一份，研究规则也位于共享入口。源码 `.devflow/README.md` 和 `docs/` 是维护资料，不是安装后的运行依赖。没有旧名别名、额外 Skill、产品脚本、CLI、包清单或符号链接要求。

## 验证

先核对[源码验证所需工具与依赖](docs/TOOL_REQUIREMENTS.md#源码验证)。包级复现、隔离复制、缺件/冲突/中断与验证器负控方法见[验证指南](docs/DEVFLOW_SKILLS_VALIDATION_GUIDE.md)。实际结果追加到[验证报告](docs/DEVFLOW_SKILLS_VALIDATION.md)，历史原文按报告原 SHA 或迁移基线恢复，不修写历史数字或链接；当前新增内容的坏链接必须失败。

基础 Skill 检查可在本源码根执行，按当前环境指定实际 bundled validator；所有失败须返回非零：

```bash
(
set -Eeuo pipefail
DEVFLOW_VALIDATOR_PATH="${CODEX_HOME:-${HOME}/.codex}/skills/.system/skill-creator/scripts/quick_validate.py"
for skill_name in ric-devflow ric-devflow-planner ric-devflow-reviewer ric-devflow-tester ric-devflow-implementer ric-devflow-researcher; do
  PYTHONUTF8=1 PYTHONIOENCODING=utf-8 python3 -B "${DEVFLOW_VALIDATOR_PATH}" "skills/${skill_name}"
done
)
```

本轮无候选 Commit 时用完整基线加可重算文件集摘要记录诊断；不能把 HEAD 当作包含未提交文件的 tested_sha，也不能将源码检查记成 G5–G9 通过。设计和契约导航见[总体设计](docs/DEVFLOW_SKILLS_DESIGN.md)。

## 安全与兼容承诺

- 新容器使用 `schema_version: 2`，原 v1 模板/载荷/读取与门禁兼容，不强制迁移已有记录；
- 不硬编码目标分支、语言、框架、Issue 平台或具体模型；
- 不把 Token、Cookie、私钥、生产数据或未脱敏日志写入证据；
- 不用关闭规则、删除测试、无限重试或扩大超时制造假通过；
- 不自动进行生产发布、生产数据写入、付费操作或未授权的凭据访问；
- 不覆盖用户既有未提交修改，不用破坏性 Git 命令清理工作区。

## 当前状态

本包是纯指令式适配源码，包含六个发布 Skill 和五个业务角色。Codex、Claude Code、ZCode 提供原生模板，Alma 按实际能力路由。Compact v2/v1、原 Schema、Gate、职责分离和 SHA 证据要求继续适用。标准安装器、用户级真实安装和宿主加载/调用须以各自实测为准。完整交付状态以绑定当前受检对象的独立报告为准。
