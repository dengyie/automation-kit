# automation-kit 平台开发总纲

最后更新：2026-09-03

本文是 automation-kit 生态唯一维护的开发、架构、状态与协作基线。README
只承担安装和使用入口，稳定的用户参考可以独立保留；架构决策、跨仓状态、开发计划、
验收标准和 agent 协作规则只在本文更新。历史过程通过 git 追溯，不再维护开发日志、
隐藏记忆文件或重复的阶段计划。

本文同时记录两个状态：**当前基线**描述已经交付并可运行的代码；**目标架构**描述已经
批准、但需要后续版本实现的边界。目标架构没有实现之前，不得在 README、公共 API 或
验收表中把它当成现状。

## 1. 平台定位

automation-kit 不是点评或大麦的专用脚本集合，而是为点评、大麦以及未来其他 Web、
Android 和图像自动化应用提供底层能力的通用平台。

平台交付三类稳定价值：

1. **执行内核**：统一任务生命周期、动作、重试、状态、事件、证据和错误语义。
2. **能力平台**：通过稳定契约注册、发现和调用浏览器、移动端、视觉等可插拔能力。
3. **应用框架**：让业务仓库只负责目标软件的流程、配置、选择器和业务验收。

点评和大麦是平台消费者及验收样板，不是底层抽象的定义者。任何只对单一目标软件有
意义的名称、规则或依赖都不得进入 `automation_core`。

### 1.1 目标

- 新应用可以只依赖公共契约构建工作流，不复制底层生命周期与错误处理。
- Selenium、Appium、Slidex 和未来 provider 可以替换或扩展，而不修改业务流程骨架。
- 当前 V1 的同步动作和异步能力拥有明确边界；目标 V2 由异步内核统一执行，调用方只
  使用 runtime 的异步入口或最外层同步外观，不自行管理事件循环兼容逻辑。
- 每次运行都可以用 `run_id` / `task_id` 关联结果、事件、日志和 artifact。
- 默认测试完全离线；真实浏览器、设备、网络和账号测试显式选择执行。
- 公共契约可版本化，跨仓兼容可自动验证。

### 1.2 非目标

- 不把业务选择器、账号策略、反爬规则或站点名称放入核心。
- 不把 Playwright、Selenium、Appium、ADB、OCR 引擎或 Slidex 变成核心硬依赖。
- 不在当前阶段建设分布式调度中心、Web 管理后台或远程插件市场。
- 不承诺绕过目标平台安全规则；生产使用必须满足授权、合规和目标平台条款。
- 不恢复 `automation-plugin-ocr`；视觉能力统一由 Slidex 承担。

### 1.3 架构状态

- 当前 `0.5.0`（2026-10-18 发布，见 §10.6/§10.7）：在 `0.4.0` 的 runtime 模型收口
  （2026-09-03，随该版本 legacy 路径不复存在）之上叠加 §12.12 的 additive 公共 API
  （`adapters.uia2`、`capture_on`、`run-yaml`/`report-view`、optional pyyaml）。
  `ExecutionContext` / `ExecutionFailure` / step result 模型、Provider V2 单一异步入口、
  `WorkflowRuntime`、runtime-owned `ReportCollector` 和 report schema v2 仍是唯一路径；
  CLI/examples 已完全切到 runtime 结果模型，legacy `ManagedWorkflow` /
  `LegacyWorkflowResult` / `run_workflow_steps` / `WorkflowRunner` / task runner /
  action batch / `RunState` / task event 模型已删除。
- CLI 只产出 report schema v2；`report-schema-v1.json` 保持冻结，仅作为已发布的历史
  schema 资源继续可查询（`automation-runner report-schema --version 1`）。
- 2026-09 演进波（开源框架借鉴，Task 9-12）：`adapters/uia2`（uiautomator2 轻量
  Android adapter）、`automation-runner run-yaml`（YAML 流描述层，flow schema v1）、
  `automation-runner report-view`（离线 HTML viewer）、
  `WorkflowStep.artifact(capture_on="failure")`（声明式失败截图）随 `0.5.0` 交付；
  kit 版本已 bump 至 `0.5.0`，两个 app 仓依赖范围同步 bump 至 `>=0.5.0,<0.6.0`
  （damai 随本次发布提交；dianping 已先行提交 pin，其 lock 本轮一并补齐），三仓
  `poetry.lock` 均用 Poetry 2.4.1 重新生成并通过 `poetry check --lock`。合并与打 tag
  已于 2026-10-18 执行：三仓 `feat/evolution-m1-m2` 快进至 `main` 且 CI 全绿，kit 打
  `v0.5.0`、两个 app 各打 `v0.3.0`（见 §10.7）。**PyPI 发布不具备条件**（四仓均只有
  `ci.yml`，无 publish workflow；无 `~/.pypirc`、无 `TWINE_*`/`PYPI_*`；`automation-kit`
  在 PyPI 为 404），`0.5.0` 的对外分发仍是 sibling path / `pip install -e`。
- 目标 `1.0.x`：冻结 workflow、capability、错误和 report v2 公共契约；在此之前目标
  设计允许破坏性调整，不添加没有外部需求支撑的兼容包装。

## 2. 仓库与所有权

| 仓库 | 平台角色 | 拥有内容 | 禁止内容 | 当前版本/状态 |
| --- | --- | --- | --- | --- |
| `automation-kit` | 执行内核与公共 SDK | 核心模型、能力契约、runner、通用 adapter、报告 | 业务规则、Slidex 或厂商硬依赖 | `0.5.0` |
| `slidex` | 可选视觉能力 provider | slider、OCR、图像识别、人工兜底、视觉 telemetry | 点评/大麦流程、反向要求核心依赖 Slidex | `0.5.0` |
| `automation-app-damai` | Web/业务应用 | 大麦配置、流程、业务验收、workflow step 声明 | 通用执行内核、视觉算法 | `0.3.0` |
| `automation-app-dianping` | Android/业务应用 | 点评配置、流程、业务验收、workflow step 声明 | 通用执行内核、OCR 实现 | `0.3.0` |
| `automation-plugin-ocr` | 归档仓库 | 仅保留迁移说明 | 任何新功能 | 已归档 |

`automation-plugin-ocr` 的 GitHub remote 当前返回 `Repository not found`。除非管理者明确
恢复远端，否则它不参与开发、发布或兼容矩阵。

## 3. 总体架构

采用“本机 Python SDK + 异步执行内核”的模块化平台架构。当前规模下所有契约都以
Python 包内接口交付；不建设 RPC、服务发现、分布式调度、多租户或远程 provider
协议，也不为这些假设中的需求预留空壳框架。

```mermaid
flowchart TB
    subgraph Apps["业务应用层"]
        Damai["automation-app-damai"]
        Dianping["automation-app-dianping"]
        Future["future automation apps"]
    end

    subgraph Composition["应用装配入口"]
        Root["composition root"]
        Factory["provider factory"]
    end

    subgraph Runner["编排与运行时 automation_runner"]
        Runtime["workflow runtime"]
        Policy["timeout / retry policy"]
        Collector["report collector"]
        CLI["CLI / config / sync facade"]
    end

    subgraph Kernel["公共内核 automation_core"]
        Context["execution context / failure / step result"]
        Capability["capability contract / resolver / executor"]
        Registry["provider registry"]
        Contract["action / driver / event / artifact contracts"]
    end

    subgraph Infrastructure["基础设施与能力实现"]
        Selenium["Selenium adapter"]
        Appium["Appium adapter"]
        Slidex["Slidex visual capability"]
        Providers["future capability providers"]
    end

    Apps --> Root
    Root --> Factory
    Root --> Runtime
    Factory --> Registry
    Runtime --> Policy
    Runtime --> Collector
    Runtime --> Context
    Runtime --> Capability
    Capability --> Registry
    Runtime --> Contract
    Selenium --> Contract
    Appium --> Contract
    Slidex --> Capability
    Providers --> Capability
    Kernel -. "不得反向依赖" .-> Apps
    Kernel -. "不得硬依赖" .-> Infrastructure
```

### 3.1 依赖规则

依赖只能向内：

```text
business apps -> composition root -> automation_runner -> automation_core
composition root -> optional capability providers -> automation_core contracts
adapters -> automation_core contracts
```

- `automation_core` 只依赖 Python 标准库。
- `automation_runner` 可以依赖 `automation_core`，不能导入业务应用或 Slidex。
- adapter 实现核心的 `DriverSession` 等协议，核心不能导入具体 adapter。
- provider 实现核心能力协议；provider 可以提供到核心模型的单向映射。
- app 只在 composition root 选择 provider；workflow 模块只声明能力需求。
- app 必须在可选 provider 未安装时仍可导入并运行默认离线测试。
- 跨仓调用只依赖公共导出，不导入其他仓库的内部模块或测试 fixture。

### 3.2 分层职责

#### L0：公共模型

包含不可感知业务和技术实现的值对象：`ExecutionContext`、`ExecutionFailure`、
`StepExecutionResult`、`ActionResult`、`ArtifactHandle`、`EventEnvelope`、`RunState`、
`CapabilityManifest`、`CapabilityRequest` 和 `CapabilityResult`。这些对象必须可测试、
安全序列化并遵循已声明的版本契约。

#### L1：执行内核

负责状态机、运行身份、能力注册/解析/单次调用、错误归一化和敏感信息处理。该层不
启动浏览器、不连接设备、不访问网络，也不持有业务资源。

#### L2：编排层

负责异步 workflow runtime、步骤编排、timeout/retry policy、资源作用域、CLI、dry-run、
报告收集和 schema。编排层决定“何时、以什么策略调用什么”，不实现“能力如何完成”。

#### L3：adapter/provider 层

- adapter 把 Selenium、Appium 等外部 driver 映射为通用 session/action。
- provider 把视觉识别等高阶能力映射为统一 capability。
- 实现负责自己的资源申请与清理，调用方拥有的资源不得被 provider 关闭。

#### L4：业务应用层

拥有 workflow、目标 URL/package、选择器、业务数据校验、业务错误解释和 live E2E。
业务应用通过能力名和操作名请求能力，不依赖 provider 内部类。

### 3.3 异步内核与同步外观

- `WorkflowRuntime.arun()` 是唯一原生执行入口，Action 和 Capability 都在同一个异步
  生命周期中执行。
- `WorkflowRuntime.run()` 只提供给没有运行中 event loop 的同步调用方；它不能在异步
  上下文中嵌套创建事件循环。
- 同步外观只存在于 runtime 最外层，核心 executor 和 Provider V2 不维护双入口。
- provider 和 action adapter 都不得在协程中隐藏未隔离的阻塞 I/O 或 CPU 工作。线程包装
  必须公开声明不可可靠取消；需要硬终止语义的阻塞任务使用独立 worker process 或
  driver 自身提供的终止接口。

### 3.4 Composition Root

每个 app 在唯一装配入口创建 `ProviderFactory`、`CapabilityRegistry`、
`CapabilityResolver`、policy 和 `WorkflowRuntime`。模块 import 不创建浏览器、线程、
连接或 provider 实例。Registry 在 workflow 启动前完成注册和校验，运行期间只读；测试
为每个用例创建独立装配，不使用全局单例或隐式共享状态。

## 4. 核心对象模型

### 4.1 运行身份

- `ExecutionContext` 是 runner 创建的不可变运行上下文，不使用 `metadata` 代替。
- `run_id`：一次完整 workflow 运行的唯一标识，由 runner 生成；调用方可以提供外部
  关联 ID，但不能伪造 step identity。
- `task_id`：一个 workflow step 的唯一标识，由 runner 为每个 step 生成。workflow 根上下文
  的 `task_id` 为 `None`，进入 step 前必须通过 `for_step(task_id)` 派生出非空 step 上下文。
- `workflow_name`：稳定的 workflow 名称，用于发现、配置和报告。
- `correlation_id`：跨系统链路标识；调用方可以提供，缺省时由 runner 生成。
- `deadline`：可选的绝对截止时间，作为 runtime policy 的输入，不由 provider 自行修改。
  step policy 的 timeout 不能突破该 deadline，二者取更早者；没有 deadline 时使用 step
  policy，二者都没有时使用 runtime 默认值。

推荐形状：

```python
ExecutionContext(
    run_id="run-1",
    task_id="step-3",
    workflow_name="damai-web",
    correlation_id="trace-1",
    deadline=None,
)
```

所有 event、artifact、action result 和 capability result 都必须由这个上下文关联。业务
扩展字段单独放在受控的 `metadata` 中；平台身份字段不能被 provider 覆盖。

### 4.2 动作与能力

动作与能力不是同一个抽象：

- **Action** 是 driver session 上的低阶、短时操作，例如 `click`、`tap`、`open`。
- **Capability** 是可发现、可替换、可能异步的高阶能力，例如视觉挑战求解、OCR、
  文档解析或人工确认。
- **WorkflowStep** 是 runtime 的生命周期单位，可以是 action 或 capability；它拥有
  step identity、执行策略、attempts、状态和结果。
- **Workflow** 组合 workflow step，表达业务过程。

不得为了复用而把所有业务步骤伪装成通用 action，也不得让 capability 接管整个业务
workflow。

### 4.3 步骤与结果

`WorkflowResult.steps` 是结果的唯一事实来源，不分别维护第二份 action/capability 状态。
Action 和 Capability 保持不同业务模型，但通过统一步骤包装进入 workflow 生命周期：

```python
StepExecutionResult(
    step_id="step-3",
    step_name="solve-captcha",
    kind="capability",
    status="succeeded",
    attempts=1,
    duration_ms=320,
    action_result=None,
    capability_result=CapabilityResult(...),
    error=None,
)
```

`WorkflowResult` 至少包含 `ExecutionContext`、最终状态、`steps`、事件和 artifact 索引。
旧的 `actions` 或 provider 专属字段只能作为从 `steps` 计算出的只读视图，不能成为第二
个写入路径。目标架构中的 capability 必须通过 `WorkflowStep.capability(...)` 进入
runtime，而不是由 app 在 workflow 外部手动调用 executor。

### 4.4 能力协议

公共协议使用以下语义：

```python
CapabilityManifest(
    name="visual.challenge",
    version="1.0.0",
    operations=("solve",),
    platforms=("web", "android", "image"),
)

CapabilityRequest(
    capability="visual.challenge",
    operation="solve",
    parameters={
        "challenge_type": "slider_captcha",
        "context": "playwright_page",
        "page": page,
    },
    metadata={"run_id": run_id, "task_id": task_id},
)

CapabilityResult(
    success=True,
    provider="slidex",
    data={...},
    artifacts=[...],
    events=[...],
)
```

约束：

- 能力名采用小写点分命名，如 `visual.challenge`、`document.extract`。
- 操作名采用小写 snake_case，必须由 manifest 明确声明。
- `parameters` 可以承载进程内资源句柄，但写入报告前必须经过安全序列化。
- `metadata` 当前仍承载部分链路信息；新代码不得继续扩展这种用法，迁移目标是
  `ExecutionContext` 显式传递。
- provider 异常由 executor 归一化为 `CapabilityResult` 失败结果；注册、查找和协议错误
  使用明确异常，避免把平台配置错误误判为业务失败。
- Provider V2 只保留一个异步入口：

```python
class CapabilityProvider(Protocol):
    manifest: CapabilityManifest

    def execution_profile(
        self,
        request: CapabilityRequest,
    ) -> CapabilityExecutionProfile:
        ...

    async def execute(
        self,
        request: CapabilityRequest,
        context: ExecutionContext,
    ) -> CapabilityResult:
        ...
```

Manifest 必须声明执行特征，例如：

```python
CapabilityManifest(
    name="visual.challenge",
    version="1.0.0",
    operations=("solve",),
    platforms=("web", "android", "image"),
    default_cancellation="cooperative",
)
```

`execution_profile(request)` 是无副作用的同步描述，允许同一 capability 按 operation、
platform 或 context 声明不同取消能力。例如 Playwright slider 可以是 cooperative，线程
封装的同步 OCR 可以是 unsupported。Runtime 在执行前读取 profile，不能只依赖 manifest
顶层默认值。

原生异步 provider 必须响应取消。包含阻塞 OCR 或 CPU 工作的 provider 必须自己隔离；
线程包装只能声明不可可靠取消，runtime 不得对这类调用承诺硬超时。需要硬终止语义时，
provider 使用独立 worker process。V1 到 V2 的入口变化是公共契约变化，不能通过增加
第三个隐式入口解决。

### 4.5 能力注册与选择

`CapabilityRegistry` 是进程内注册表：

- 以 manifest 的 `name` 唯一注册 provider。
- 默认拒绝同名覆盖；显式 `replace=True` 才能替换，便于测试和受控装配。
- 支持按能力名读取、列出 manifest、按 operation/platform 过滤。
- 注册时校验 manifest 和 provider 执行入口。
- registry 不做全局单例，应用在 composition root 创建并注入，保证测试隔离。
- registry 在运行期间只读；provider 的替换只能发生在装配或显式测试 setup 阶段。

`CapabilityResolver` 独立于 registry，负责按 capability、operation、platform 和
manifest 选择 provider。当前只有一个 provider 时，resolver 只做确定性解析；多 provider
优先级、健康检查、熔断和 fallback 在真正出现第二个同类 provider 后增加。

### 4.6 能力执行与策略

`CapabilityExecutor` 只承担单次调用边界：

1. 校验请求能力名与 operation。
2. 从 resolver 得到 provider。
3. 在一个异步调用中执行 provider。
4. 响应取消并保证 executor 不越权关闭 provider 资源。
5. 捕获 provider 运行异常并生成稳定失败结果。
6. 校验返回值是 `CapabilityResult`。

执行策略由 `WorkflowRuntime` 的 capability step 持有，而不是由 provider 自行决定：

```python
CapabilityPolicy(
    timeout=30,
    max_attempts=2,
    backoff=1,
)
```

- provider 只返回业务结果和 `retryable` 建议，不自行 retry。
- runtime 是 timeout、retry、backoff、fallback 和最终失败判定的唯一权威。
- 每次 retry 保持同一个 `task_id`，增加 attempt 记录和 attempt event。
- timeout 只有一个来源；provider 不得再套一层无法协调的 platform timeout。
- backoff 属于 runtime 预算的一部分：进入 backoff 前按剩余 deadline 截断等待
  （`min(backoff, remaining)`）；deadline 已耗尽时不再发起下一次 provider 调用，直接以
  `deadline_exceeded` timeout failure 结束该 step。

目标 V2 平台错误分类：

| 分类 | 示例 | 处理 |
| --- | --- | --- |
| 注册错误 | manifest 非法、同名 provider | 启动/装配阶段立即失败 |
| 解析错误 | capability 不存在、operation 不支持 | 调用前立即失败 |
| 请求/配置错误 | 参数结构非法、字段缺失 | 执行前抛出 typed exception |
| provider 运行错误 | OCR 引擎异常、浏览器失败 | 生成 `ExecutionFailure`，固定安全摘要 |
| timeout | 超过 runtime deadline | 进入 timeout failure，按 policy 决定 retry |
| cancelled | 调用方取消 workflow | 保留 `CANCELLED`，不转换为普通失败，不 retry |
| 业务失败 | 未识别文本、验证未通过 | 返回 `CapabilityResult(success=False)` |
| cleanup failure | listener、session 或临时资源清理失败 | 记录 secondary failure；不能覆盖原始错误 |

`ExecutionFailure` 至少包含 `category`、`code`、`message`、`retryable`、`source` 和已
脱敏的可序列化 `details`。原始异常文本和 traceback 只进入受控诊断日志，不进入公开
result 或 report。

### 4.7 资源所有权

- `WorkflowRuntime` 拥有本次 workflow 创建的 browser、device、driver、session 和临时
  根目录，并以 `AsyncExitStack` 管理其生命周期。
- provider 接收的 page、driver、session 是借用资源；provider 不得关闭调用方拥有的资源。
- provider 自己创建的 CDP session、listener、临时文件由 provider 在 `finally` 中清理。
- capability step 不通过全局变量持有跨 step 资源。
- workflow 取消时必须执行清理；清理失败不得把取消改写成成功。
- 所有资源清理规则必须由失败路径或资源所有权测试证明。

## 5. 标准执行链路

```mermaid
sequenceDiagram
    participant App as Business App
    participant Root as Composition Root
    participant Runtime as WorkflowRuntime
    participant Core as Core Executor
    participant Adapter as Driver Adapter
    participant Cap as Capability Provider
    participant Report as ReportCollector

    App->>Root: build runtime and workflow
    Root->>Runtime: inject registry, resolver, policy
    App->>Runtime: arun()
    Runtime->>Runtime: create ExecutionContext
    Runtime->>Adapter: start owned session
    Runtime->>Adapter: execute action step
    Adapter-->>Runtime: ActionResult
    Runtime->>Report: record step result
    Runtime->>Core: execute capability step
    Core->>Cap: await execute(request, context)
    Cap-->>Core: CapabilityResult + evidence
    Core-->>Runtime: normalized single-call result
    Runtime->>Report: record attempts, events, artifacts
    Runtime->>Adapter: close owned session
    Runtime->>Report: finalize immutable report v2
    Report-->>App: WorkflowResult
```

目标生命周期顺序：

1. Runtime 创建 `ExecutionContext` 和 workflow 资源作用域。
2. 每个 step 由 runtime 分配 `task_id`，按 policy 执行并写入 collector。
3. provider 只返回能力结果和能力证据；workflow 生命周期事件由 runtime 生成。
4. Runtime 在成功、失败或取消后统一关闭自己拥有的资源。
5. Collector 生成不可变 `WorkflowResult` 和 report v2。

app 不得在 workflow 外部直接调用 executor 充当业务流程；capability 一律通过
`WorkflowStep.capability(...)` 进入 runtime 生命周期。纵向能力验证通过带 fake provider
的离线 workflow 测试完成。

## 6. Slidex 视觉能力

Slidex 是 `visual.challenge` 的推荐 provider，不是 automation-kit 内核的一部分。

它负责：

- `slider_captcha`、`ocr_text`、`image_text` 等视觉挑战。
- Playwright page、CDP、图像 bytes/path、Android screenshot 等上下文。
- provider manifest、视觉结果、telemetry、视觉 artifact 和人工兜底。
- 将 `VisualChallengeResult` 单向转换为 `CapabilityResult`。

它不负责：

- 大麦或点评 workflow。
- Appium session 生命周期。
- automation-kit runner 的状态机和报告 schema。
- 关闭调用方传入的浏览器或 page。

Slidex 的 `SlidexVisualCapability` 适配器位于
`slidex.integrations.automation_kit`。未安装 automation-kit 时，Slidex 自身仍可导入和
运行；使用该适配器时通过 `slidex[automation-kit]` 或等价开发环境提供公共类型。
适配器在进入 solver 前校验 capability、operation、枚举、上下文必需输入和
`timeout_ms`。当前 V1 超时会取消异步 solver、返回 `error_code="timeout"`，并由适配器
发出 `capability.end`；迁移到 V2 workflow step 后，事件由 runtime collector 统一生成，
workflow 的 `task.end` 仍由 runner 独占生成。

### 6.1 Provider 作者规范

Provider 是能力实现层，不是业务 workflow 层。Provider 作者必须：

- 声明稳定的 name、version、operations、platforms、支持的上下文和取消能力。
- 只实现能力本身；不得复制 workflow、retry、event、artifact store 或 registry 逻辑。
- 通过公共 `automation_core` 导出类型交互，不导入 app、测试 fixture 或核心内部实现。
- 对调用方传入的 page、driver、session 只做借用，不关闭、不改变所有权。
- 在自己创建的 listener、CDP handle、临时文件和 worker 上实现确定的 `finally` 清理。
- 将 provider 运行异常转换为安全错误；不得把 token、cookie、原始响应或 traceback 写入
  `CapabilityResult` 和公开 report。
- 为成功、业务失败、provider 异常、timeout、取消和清理失败提供 deterministic 测试。

Slidex 内部的 slider provider 可以继续使用 `CaptchaProvider`、检测、元素定位、图像
提取和轨迹执行等实现细节，但这些不是 automation-kit 公共契约。跨仓接入统一通过
`SlidexVisualCapability`，OCR、截图识别和人工兜底也不得重新复制 slider provider 抽象。
Provider 注册只发生在 composition root；不得依赖进程级全局注册表实现租户或请求隔离。

## 7. 业务应用规范

每个 app 仓库至少包含：

```text
automation_app_<name>/
  __init__.py
  config.py       # 业务配置与校验
  workflow.py     # workflow factory 与能力请求组装
tests/
  test_config.py
  test_workflow.py
  test_imports.py
```

应用必须：

- 通过 `automation_runner.workflows` 构建 workflow。
- 在 workflow 中声明 `WorkflowStep.action(...)` 或 `WorkflowStep.capability(...)`，不在
  workflow 外部手动调用 executor 作为业务流程的一部分。
- 在 composition root 注入 registry、resolver、provider factory、policy 和 runtime，
  不在模块导入时初始化外部资源。
- 保留 provider 未安装时的默认离线测试。
- 对真实目标软件维护 opt-in live E2E，默认 CI 不执行。
- 把业务验收写成明确结果，不以“调用未抛异常”代替成功。

应用不得：

- 直接导入 Slidex 的内部模块。
- 复制核心重试、事件、artifact 或注册逻辑。
- 把 Appium/Selenium 原生对象写入 JSON 报告。
- 把 `run_id`、`task_id` 或 retry policy 塞入 capability metadata 代替显式上下文。
- 在仓库 README 维护另一套架构或开发状态。

### 7.1 Workflow 作者规范

仓库边界固定为：`automation_core` 提供模型和执行边界，`automation_runner` 提供
workflow authoring/runtime/CLI，`adapters` 提供 Selenium/Appium session，业务 app 或
`examples` 只负责目标软件流程。新 workflow 必须：

1. 放在业务 app 或 `examples/<domain>_<platform>/`，不能放入 `automation_core`。
2. 接受注入的 `session_factory`、provider registry 或 runtime，不在 import 时创建 live
   client。
3. 目标 V2 使用 `WorkflowStep.action(...)` 和 `WorkflowStep.capability(...)`；不把
   URL、selector、package name 或业务决策塞进公共核心。
4. 为 dry-run、默认离线 fake session 和 opt-in live E2E 分别提供测试。
5. 返回带有 context、steps、events 和 artifacts 的 `WorkflowResult`，不通过业务字典
   重新定义平台生命周期。

workflow factory 的 CLI 契约：`create_workflow(session_factory=..., context=...,
options=...)` 返回 `ComposedWorkflow`（或任何 `run()` 产出
`automation_core.execution.WorkflowResult` 的对象）；factory 应把 context 中的
live/factory 信息写入 runtime 的 `metadata`，使 v2 报告带可公开的运行配置摘要。
CLI 的优先级固定为：显式 CLI > 环境变量 > 配置源 > 代码默认值。`--param KEY=VALUE` 的值保持字符串，由业务 workflow 负责解析；空 key、
空 factory、空 URL、空 app id 在 factory 加载前拒绝。built-in 的必填选项由
`WORKFLOW_METADATA` 的 `required_options` 声明并由 CLI 统一校验（单一事实源，
新增 built-in 登记即自动获得 guard）。built-in workflow name 与
`--workflow-factory` 不能同时提供。

适配器 action alias 只能位于 adapter 层。Selenium/Appium 的 `open`、`click`、`tap`、
`type_text`、`launch_app`、`wait_for_element` 等别名必须返回公共 ActionResult；lookup
或执行失败不得静默抛弃。等待、批量 action 和 `stop_on_failure` 的执行结果必须明确区分
已执行与 skipped action。

## 8. 配置、报告与可观测性

### 8.1 配置优先级

稳定优先级为：显式 CLI > 环境变量 > 配置源 > 代码默认值。配置在加载 provider 或
session factory 前完成类型和空字符串校验。业务参数由 app 校验，平台参数由 runner
校验。

### 8.2 报告

报告 schema 必须带版本。runner 与 CLI 只产出 `report-schema-v2`（以 `steps` 为中心）；
`report-schema-v1.json` 冻结为历史发布资源，不再有生产者。新增可选字段保持向后兼容；
删除或改变字段语义必须提升主版本。报告只写安全序列化后的数据，不直接序列化 page、
driver、bytes 或任意对象。workflow factory 装配失败发生在运行开始之前，没有 run
identity 可报告——此时 CLI 以 stderr 报错并返回退出码，不产出报告。

目标 v2 报告至少包含：

- schema version、`ExecutionContext` 摘要和最终状态。
- `steps[]`，每个 step 包含 action 或 capability 结果、attempts、duration 和 failure。
- event 列表和 artifact 索引。
- 使用的 provider 名称与版本。
- 可公开的运行配置摘要。

#### 8.2.1 v1 冻结字段

`report-schema-v1.json` 冻结了 legacy runner 时代报告的完整顶层集合（该路径已删除，
schema 仅作为历史发布资源保留）。下列字段是 v1 报告的完整顶层集合：

- `schema_version`
- `workflow`
- `workflow_factory`
- `session_factory`
- `workflow_context`
- `success`
- `status`
- `run_id`
- `run_state`
- `live`
- `elapsed_seconds`
- `events`
- `session`
- `actions`
- `artifacts`
- `error`
- `action_batch`

v1 的每个 artifact entry 只允许以下字段：

- `artifact_type`
- `path`
- `metadata`

v1 的 artifact metadata、event payload 和 workflow context 必须递归脱敏；不得把 raw bytes、
page/driver 对象、cookie、token、action data 或 skipped action parameters 写入公开报告。
新增或改变 v1 字段只能通过兼容扩展或新 schema 版本完成，不能静默修改语义；v1 schema
文件本身不再随功能演进修改。

### 8.3 事件与报告收集

`ReportCollector` 由 runtime 拥有，采用 append-only 记录并按 `event_id` 去重。provider
可以返回 capability-local evidence，但不能直接写 workflow 生命周期事件。目标事件顺序为：

```text
workflow.start
  -> step.start
  -> retry.attempt*
  -> action.end | capability.end
  -> artifact*
  -> step.end
  -> workflow.end
```

取消、主失败和清理失败必须保留在同一份 report 中；旁路日志、metrics、trace hook 不得
改变 workflow 结果。

Runtime 默认按声明顺序串行执行 step。并行 step 必须由 workflow 显式声明并拥有独立的
并发边界；collector 在事件循环内或受锁保护的临界区分配单调递增的 sequence，不能依赖
并行 provider 的完成顺序推断业务顺序。

### 8.4 脱敏

以下键名及其大小写变体必须递归脱敏：`authorization`、`cookie`、`password`、
`secret`、`token`、`x5sec`、`x5secdata`。唯一实现是 `automation_core.redaction.redact`；
所有报告、事件、artifact metadata、capability 参数/结果/action data 序列化边界都必须
经过它，禁止在边界处复制私有脱敏实现。原始图片和页面源也可能包含个人信息，
artifact 保留策略由部署方配置，默认不得上传公共 CI。

### 8.5 Artifact 契约

Artifact 是业务无关的调试证据，路径统一为：

```text
<artifact-root>/<run-id>/<artifact-type>/<artifact-name>
```

默认根目录为 `artifacts`，可通过 `WorkflowRuntime(artifact_root=...)` 显式指定（用于
runtime 合成的未写入路径——取消或 last-resort 失败的 artifact step——应与 adapter 的
artifact root 在 composition root 对齐）；dry-run 可以返回 deterministic 路径但不写文件。`run_id`、
`artifact_type` 和 artifact name 都是单一安全路径组件：拒绝空值、`.`、`..` 和目录穿越，
空格按既定 store 规则规范化。推荐类型包括 `screenshot`、`page_source`、`ui_tree`、
`trace` 和 `log`。

JSON report 只允许写 artifact type、path 和脱敏 metadata；不得嵌入 raw bytes、page
source、图片、token、cookie、action data 或 skipped action parameters。adapter 负责捕获
具体证据，`ArtifactStore` 负责路径和记录，runner 负责 report attachment；三层不能互相
复制实现。

Artifact 成功语义是「证据确实产生」，不是「路径已构造」。adapter 的 `capture_artifact`
必须显式校验：未知 artifact 类型直接失败（`AdapterArtifactError`），驱动缺少捕获能力、
驱动显式返回失败（例如 `save_screenshot` 返回 `False`）或写入后目标文件不存在，都必须
失败而不能返回成功 handle。runner 只把 `SUCCEEDED` 的 artifact step 计入 report 的
artifacts 与 artifact 事件；失败或取消的 artifact step 仅携带 namespaced 未写入 `Path`
供诊断，不得作为已产出证据出现在报告里。

## 9. 版本与兼容

- automation-kit 公共契约采用语义化版本；发行名自 2026-12-12 起为
  `dengyie-automation-kit`（原名 `automation-kit` 被 PyPI 名称混淆保护拒用），
  导入名与 console script 不变。
- app 的发布元数据按发行名声明 `dengyie-automation-kit>=0.5.0,<0.7.0`；Poetry 仅在
  开发锁中使用 sibling path 解析当前源码，wheel 不得包含本机路径。跨仓改发行名时
  下游依赖声明与 poetry lock 必须同日连锁重锁，并以「无 `--no-deps` 的本地按名解析」
  验证（CI 的 `--no-deps` 会完全掩盖断裂）。
- Slidex 的 `automation-kit` extra（键名保留作调用面）声明兼容范围并运行跨仓契约测试。
- manifest 的 provider 版本描述 provider 行为版本，不替代 Python 包版本。
- 公共 dataclass 新增字段必须提供默认值；枚举新增值可以兼容，重命名/删除不兼容。
- `report-schema-v1.json` 冻结后只做兼容扩展；破坏性变化创建新 schema 文件。
- `0.3.x` 引入 Provider V2 和 workflow capability step；`0.2.x` 的双入口 provider
  协议只作为迁移基线，不再扩展。
- `0.5.x` 演进波：`adapters/uia2`、YAML 流层（optional PyYAML extra）、
  `WorkflowStep.artifact(capture_on=...)`、CLI `run-yaml`/`report-view`；均为
  additive 变更，app 依赖范围随发布同步 bump（>=0.5.0,<0.6.0）。
- `1.0.x` 冻结 V2 workflow、capability、failure 和 report 契约。
- 跨仓发布顺序固定为 automation-kit -> Slidex -> app；下游依赖范围必须与已发布版本
  一致，不能依赖临时 sibling path 作为发布元数据。

## 10. 测试金字塔与发布门禁

### 10.1 测试层级

1. **核心单元测试**：状态、注册、解析、错误和序列化，不需要外部依赖。
2. **provider 契约测试**：同一组行为验证 fake 和真实 provider adapter。
3. **跨仓兼容测试**：app -> automation-kit -> Slidex 的请求/结果链路。
4. **adapter 集成测试**：使用 fake driver 验证 Selenium/Appium 映射和资源清理。
5. **live E2E**：真实页面/设备/网络，显式标记、按需执行、不得阻塞默认离线 CI。

目标架构必须增加以下回归门禁：

- `ExecutionContext` 身份在所有 step、event、artifact 和 report 中一致。
- `WorkflowStep.capability(...)` 的成功、业务失败、异常、timeout 和取消路径。
- provider 取消后无后台副作用；阻塞 provider 的取消能力声明与实际行为一致。
- retry 只由 runtime 执行，同一个 `task_id` 的 attempts 和 event 顺序稳定。
- provider 不关闭借用资源；runtime 在 workflow 结束、失败和取消时释放自有资源。
- `steps` 是唯一事实来源，report collector 不产生重复 event/artifact。
- wheel 的 `Requires-Dist` 不含本机路径，跨仓安装使用已发布版本范围。

### 10.2 默认验证命令

```bash
# automation-kit
PYTHONPATH=. pytest -q -o addopts=''

# automation-app-damai
PYTHONPATH=.:../automation-kit pytest -q -o addopts=''

# automation-app-dianping
PYTHONPATH=.:../automation-kit pytest -q -o addopts=''

# slidex
PYTHONPATH=. pytest -q

# slidex -> automation-kit contract
PYTHONPATH=.:../automation-kit pytest -q tests/test_automation_kit_integration.py
```

CI 拓扑：automation-kit 在 Python 3.8/3.11 执行完整测试；两个 app 在 Python
3.8/3.11 检出 sibling automation-kit 并执行 coverage 门槛，另有 app ->
automation-kit -> Slidex 的 3.11 契约 job；Slidex 在 Python 3.10/3.12 检出并安装
automation-kit 后执行完整测试。Python 3.8/3.11 测试环境统一用 pip 安装 sibling
源码；Poetry `2.4.1` 仅在 Python 3.11 契约 job 校验 lock，避免 Poetry/virtualenv
工具运行版本阻断 Python 3.8 测试。

### 10.3 2026-07-18 验证基线

| 范围 | 结果 |
| --- | --- |
| automation-kit 全量离线测试 | Python 3.8/3.12 均 `323 passed`，coverage `93.79%`/`93.82%` |
| Damai 默认/跨仓测试 | Python 3.8 `10 passed, 1 skipped`；Python 3.12 + Slidex `11 passed` |
| Dianping 默认/跨仓测试 | Python 3.8 `7 passed, 1 skipped`；Python 3.12 + Slidex `8 passed` |
| Slidex + automation-kit 全量测试 | Python 3.10/3.12 均 `258 passed` |
| 归档 OCR 基本测试 | `2 passed` |
| wheel 构建与隔离安装 | 四仓 wheel 构建通过；Python 3.8/3.12 隔离安装通过 |
| 五仓 `git diff --check` | 通过 |

### 10.4 2026-09-03 验证基线（v0.4.0）

| 范围 | 结果 |
| --- | --- |
| automation-kit 全量离线测试 | `300 passed`，coverage `91.14%`（门禁 80%） |
| legacy 结果路径 | `automation-kit` 内已删除；CLI/examples 只产出 report schema v2 |
| wheel 构建与隔离安装 | 通过（`pip wheel --no-deps`） |
| `git diff --check` | 通过 |
| 根因修复（`11f3769`） | 元数据驱动 required-options、synthetic step result 统一、run clock 透传、`artifact_root` 显式化 |

### 10.5 2026-10-16 验证基线（演进波 2：AI 无障碍原生）

| 范围 | 结果 |
| --- | --- |
| automation-kit 全量离线测试 | `551 passed`（基线 473 + 演进波 2 新增 78，含 review 根因修复与真机回归），coverage `90.01%`（门禁 80%） |
| wheel 构建 | 通过（`pip wheel --no-deps`，当时产物 `automation_kit-0.4.0`；0.5.0 bump 见 §10.6） |
| boundary / 禁词守卫 | 通过（adapters 不 import SDK；core 无 selenium/appium/slidex/damai/dianping/webdriver 禁词） |
| 真机验证（Samsung SM-F900F，Android 13，10.144.144.52:5555） | uia2 全链路通过：多窗口语义快照（视口 1080x2376）、`@12` warm-cache ref 点击（0 次额外 dump，命中可见区中心）、`element_bounds`、`scroll_into_view`（1 swipe + settle 命中「电池」→ ref 点击 0 dump 打开子页）、`press_back`/`press_home`；完整链路 3 次 dump 完成 观测→滚动→点击→再观测 |

Final review（同日）根因修复闭环：ref 下发点夹取到可见区（bounds ∩ viewport）中心
（部分可见元素点击不再出界）；phone_playwright 映射按 `role=="input"` 推断
`editable`（跨 adapter 观测口径对齐）；`_has_interactive_descendants` 纳入
scrollable 叶子（嵌套交互容器剪枝口径与 `is_interactive` 一致）；
`scroll_into_view` 新增 `settle` 参数（默认 0.3s，swipe 后等动画稳定再 dump）；
删除重复测试替身 `SwitchingHierarchyDevice`（`_fakes.py` 副本）与空跑死测试
`test_core_actions_are_generic`（`automation_core/actions` 目录已不存在）。

真机探针回归（同日，`db33461`）发现并根因修复多窗口 dump 缺陷：uiautomator
层级 dump 常见多个顶层窗口节点（如 SystemUI 导航栏 [0,2218][1080,2376] 与应用
窗口并存，顺序不确定），`parse_hierarchy` 原只取首个节点并以它的 bounds 当视口，
快照塌缩成 158px 导航条且应用子树从不遍历。现解析全部顶层窗口为合成根的孩子，
视口取窗口 bounds 并集（单窗口/裸 node dump 行为不变），3 个新单测覆盖并集、
跨窗口 ref 顺序与顺序无关性；`scripts/live_probe_wave2.py` 为真机能力探针。

### 10.6 2026-10-18 验证基线（v0.5.0 发布准备）

| 范围 | 结果 |
| --- | --- |
| automation-kit 全量离线测试 | `554 passed`，coverage `91.51%`（门禁 80%） |
| 版本同步 | `pyproject.toml`、`automation_core.__version__`、`tests/test_imports.py` 断言三处一致为 `0.5.0` |
| `poetry check --lock`（Poetry 2.4.1，与 CI 同版本） | 通过；`poetry.lock` 内容无变化——版本号不参与 content-hash，故 kit 只需改 pyproject 与 `__version__` |
| wheel/sdist 构建 | `automation_kit-0.5.0-py3-none-any.whl` + `automation_kit-0.5.0.tar.gz`；资源齐全：report schema v1/v2、flow schema v1、`viewer-template.html`、`adapters/uia2`、`examples`、console script `automation-runner` |
| 隔离安装 | 干净 venv 安装 `automation_kit-0.5.0[yaml]` 通过（带出 pyyaml）；`automation-runner --version` 输出 `automation-runner 0.5.0` |
| damai 依赖范围与 lock | `automation-kit>=0.5.0,<0.6.0`；`poetry lock` 重生成（kit 0.5.0 经 sibling path 解析，仅 kit 条目与 content-hash 变化），`poetry check --lock` 通过 |
| dianping 依赖范围与 lock | pin `>=0.5.0,<0.6.0` 已于 2026-09-13 先行提交，但其 `poetry.lock` 长期漂移（缺 Pillow 与 slidex extra，无 CI job 校验）；`poetry lock` 曾直接无法解析——slidex extra 的 Python `>=3.10` 与项目 `>=3.8` 冲突，而「3.8 CI 不装 slidex」此前只是注释。补 PEP 621 环境标记（`; python_version >= "3.10"`）使该约束由元数据强制，重生成后 kit 记录 0.5.0、`poetry check --lock` 通过、wheel 元数据带 marker；CI 行为不变（契约 job 走 `-e ../slidex`）；dianping `252 passed` / coverage `83.00%` |
| damai 全量测试 | `56 passed`，coverage `92.09%` |
| damai 元数据一致性 | `automation_app_damai.__version__` 由 `0.1.0` 修正为 `0.3.0`，与 pyproject 及 dianping 惯例一致 |
| 两仓 `git diff --check` | 通过 |

### 10.7 2026-10-18 发布执行（合并 `main` + 版本 tag）

管理者授权后执行，跨仓顺序 automation-kit → Slidex → app。三仓均为快进合并
（`main` 完全包含于 `feat/evolution-m1-m2`，`feat..main = 0`），远端 `main` 用
`git push origin feat/evolution-m1-m2:main` 推进，未直接编辑受保护分支的工作区；
三仓 `git diff --check` 通过。

| 仓库 | `main` 提交 | tag | `main` CI |
| --- | --- | --- | --- |
| automation-kit | `a29bb82` | `v0.5.0` | test 3.8 / 3.11 通过 |
| automation-app-damai | `3f6e5d5` | `v0.3.0` | test 3.8 / 3.11 + slidex-contract 通过 |
| automation-app-dianping | `66172e6` | `v0.3.0` | test 3.8 / 3.11 + slidex-contract 通过 |

两个 app 的 CI 在 kit `main` 已是 `0.5.0` 之后运行，`poetry check --lock` 在真实
`main` 上解析 `automation-kit>=0.5.0,<0.6.0` 通过——这是本次发布唯一可自动验证的
跨仓证据。

**Slidex 未随本批发布**：其 `automation-kit` extra 仍声明 `>=0.4.0,<0.5.0`，与已发布
的 `0.5.0` 不一致，按既定顺序本应先改；但执行时该仓工作区正被另一并发会话占用
（分支 `fix/cdp-probe-followup`，`slidex/solver.py` 与 `tests/test_cdp_mode.py` 有
未提交改动），且其 `main` 当时 CI 为红（`a1f4bdd`：Python 3.10 上
`_cdp_http_base("127.0.0.1:9222")` 因 `urlparse` 的版本差异返回 `http://9222`，而
3.12 同一次运行是绿的）。为避免把并发会话的在途改动卷进发布提交，本次未触碰该仓，
pin bump 与 tag 顺延。

**PyPI 未发布（不具备条件）**：四仓均只有 `ci.yml`、无 publish workflow；无
`~/.pypirc`、无 `TWINE_*` / `PYPI_*`；`https://pypi.org/pypi/automation-kit/json`
返回 404。故 `v0.5.0` 是仓库内的版本基线而非包源制品，对外消费仍是 sibling path 与
`pip install -e`。补齐发布能力（PyPI 凭据 + publish workflow + 从包源安装的制品矩阵）
是新的工作项，不计入本次发布。

### 10.8 2026-10-19 发布能力落地（publish workflow + 安装件自证）

§10.7 记的两项未完成中，Slidex 的 pin bump 已补上；PyPI 正式发布本身仍缺凭据。本节
记录为补齐发布能力新增的机制、验证证据与一次性外部配置。

新增文件（kit 提交 `6804be9`，CI run `39162177107`：`package` / `test (3.8)` /
`test (3.11)` 全绿）：

| 文件 | 作用 |
| --- | --- |
| `scripts/smoke_installed_package.py` | 安装件自证：断言被测 `automation_core` 来自 site-packages 而非源码树、版本三方一致、随包资源齐全、console script 可执行、`[yaml]` extra 已声明、CLI 与 flow 校验器可用 |
| `.github/workflows/publish.yml` | tag `v*` 触发正式发布；`workflow_dispatch` 支持 TestPyPI 演练；发布后从包源安装并跑同一个自证脚本 |
| `.github/workflows/ci.yml` 的 `package` job | 离线半边：构建 wheel + sdist → 矩阵两支各在干净环境装一种 → 从非仓库目录跑自证（不依赖 sibling path） |
| `tests/test_release_metadata.py` | 版本门禁：pyproject / `__version__` / CHANGELOG 标题一致，声明的包资源存在，tag 与版本匹配（由 `GITHUB_REF_TYPE` / `GITHUB_REF_NAME` 驱动，本地无环境变量时不误报） |

**为什么自证不是 pytest**：`tests/__init__.py` 的存在会让 pytest 把仓库根插进
`sys.path`，于是「装好 wheel 再跑测试」实际测的是源码树——这是假绿。自证改成独立可
执行文件、从非仓库 cwd 运行，并显式断言 `automation_core.__file__` 落在 site-packages；
该断言已用 `PYTHONPATH` 指向源码树反向验证过会以非零退出失败。同理，本仓测试套件读
`pyproject.toml`、`CHANGELOG.md`、`docs/`，是仓库绑定的，对 wheel 跑它只会假红，不能
当制品验收。

**发布门禁自身的三个洞（2026-10-19 复查后修掉）**：

1. **`verify-from-index` 在 tag 路径上根本不会跑（假绿）**。它 `needs` 两个发布 job，而
   `if` 只写了两个 result 判定、漏了 `always()`。实测（临时分支上放一个探针 workflow）：
   **`needs` 里的依赖被 skip 时，依赖方 job 会被 skip——哪怕它自己的 `if` 条件为真**，
   只有 `always() && ...` 能把它救回来。tag 路径上 `publish-testpypi` 恒被 skip，于是这道
   「发布后从包源装一遍」的最关键验证会在最需要它的时刻静默不执行，而整个 run 仍报成功。
   修法即补 `always()`；该语义已由 `tests/test_release_metadata.py::
   test_verify_job_runs_even_when_one_publish_job_is_skipped` 钉住，防止被"简化"回去。
2. **安装件自证有几处可以假绿，一并收紧**：`automation_runner` 也纳入 site-packages 来源
   断言（原先只查 `automation_core`）；CLI 子进程固定 cwd 到临时目录（`python -m` 会把
   cwd 放进 `sys.path`，从仓库根跑时子进程会导入源码树而非安装件）；console script 从
   「入口点存在」升级为「真的执行 `automation-runner --version`」（入口点存在不等于命令
   可用：`[tool.poetry.scripts]` 指向的可调用对象写错时，包装脚本照样装得上、只在运行时
   报错）；`yaml` extra 从「元数据里声明了」升级为「真能解析一份最小 YAML 流」（缺 PyYAML
   明确失败，不再静默跳过）；flow 校验器加反向对照（必须拒绝非法流，否则「接受合法流」
   什么也没证明）；`ci.yml` 的 `package` job 改为 `pip install "<wheel>[yaml]"`，让 pip
   真正消费 extra 元数据，而不是手工补装 pyyaml——手工补装恰好会掩盖 extra 声明错误。

   反向验证（每条都跑过，确认门禁真的会红）：`PYTHONPATH` 指向仓库 → 来源断言失败；
   期望版本传 `9.9.9` → 版本断言失败；卸掉 PyYAML → yaml 功能检查失败而「已声明」仍通过
   （这正是原先会静默放过的情形）。
3. **制品矩阵只覆盖 wheel，sdist 全程免检**。发布上传 sdist + wheel 两种制品，但离线
   `package` job 只装 wheel，`verify-from-index` 默认命中的也是 wheel——sdist 是唯一
   「从没被安装过」的制品。sdist 不是 wheel 的同义反复：pip 装 wheel 只是解包，装 sdist
   要现场调用 build backend 构建，内容由 `include`/包发现规则决定——一个漏了
   `schemas/` 的 sdist 在 wheel 分支上永远暴露不出来。实测（2026-10-19，CI 同款
   `python -m build` 产出的 `automation_kit-0.5.0.tar.gz`）：tarball 含 4 个声明资源，
   干净 venv 里 `pip install "<sdist>[yaml]"` 成功并由声明带出 pyyaml，自证 8 项全 ok——
   即当前 sdist 本身没问题，缺的是「每次 push 都会检查」这件事。修法：`ci.yml` 的
   `package` job 改 `artifact: [wheel, sdist]` 矩阵（构建步骤不能加 `--wheel`，否则 sdist
   分支取不到 tarball）；`verify-from-index` 增加一条 `--no-binary automation-kit` +
   独立 venv 的源码构建腿（共用解释器时 pip 判定「已满足」而根本不构建，这条腿会沦为
   空跑）。两条不变量分别由 `test_ci_package_job_installs_both_artifact_kinds` 与
   `test_verify_job_installs_published_sdist_too` 钉住。

**一次性的 PyPI 侧配置（2026-12-12 已执行完毕并首次发布转正）**：在 PyPI 与
TestPyPI 各配一个 trusted publisher，字段固定为 project `dengyie-automation-kit`、
owner `dengyie`、repo `automation-kit`、workflow `publish.yml`，environment 名分别为
`pypi` 与 `testpypi`——必须与 `publish.yml` 的 `environment:` 逐字一致。发行名
**不能**用 `automation-kit`：2026-12-12 注册 pending publisher 时被 PyPI 名称混淆
保护拒绝（与 api-automation-kit / data-automation-kit / tk-lab-automation-kit 过于
相似），已按 `dengyie-automation-kit` 注册 pending publisher（首次上传即转正）；
TestPyPI 侧彼时未注册，演练前需先补。配置完成后
的发布流程：改版本 → 补 CHANGELOG → 提交并快进 `main` → 打 `v<version>` tag 推送 →
workflow 构建、测试、发布，再从包源安装自证。首次建议先 `workflow_dispatch` +
`target=testpypi` 演练（TestPyPI 侧需要 `--extra-index-url` 才能解析 pyyaml 等真实依赖）。
**注意**：包源已于 2026-12-12 正式上架并转正（`dengyie-automation-kit 0.6.1`，wheel +
sdist，PyPI JSON API 可查）；此前 2026-10-19 的「不发布包源没有功能损失」定级为历史
记录，不再适用于当前状态。

**Slidex pin bump 已补（2026-10-19）**：并发占用解除后，slidex `0.6.39` 把
`automation-kit` extra 从 `>=0.4.0,<0.5.0` 提到 `>=0.5.0,<0.6.0`，并把
`slidex/integrations/automation_kit.py` 的 `ImportError` 文案从 `>=0.3.0` 对齐到
`>=0.5.0`（详见 slidex `CHANGELOG.md` 的 0.6.39 节）。slidex 无 tag、不上包源，其
「发布」就是 `main` 上的版本 bump，app 通过 git SHA 消费。

**并发教训**：`E:/code/*` 的工作树被多个会话共用，`git status` 的结论会过期。§10.7 的
Slidex 顺延正是撞上这一点。此后每次编辑或提交前都重查分支与远端 HEAD，一旦发现不是
本次任务的在途改动就退出、不提交。

### 10.9 2026-11-06 验证基线（backlog 根因修复 + 双云真机）

- 离线：kit 638 项 / dianping 260 项 / slidex 779 项 / damai 57 项全绿；CI main 全绿
  （kit `ebbfeed`、dianping `2e50453`、damai `b199eac`）。
- 真机（云手机 2 `10.144.144.52:5555`，SM-F900F/Redroid）：
  - `scripts/live_probe_composite.py` 5/5 全绿——composite descriptor 单键查找、
    instance 语义（live 真值上探 + 越界 fail-closed）、`wait_for_element`、治理
    failover（恒败 primary → 真实 session `semantic_snapshot` secondary，健康账本
    断言）、编排器 `--uia2-probe composite --execute` 真机 lane rc=0。
  - `live_probe_wave2.py` 基线 `PROBE COMPLETE`（scroll 段预期性失败：探针自身
    press_home 后回到桌面找不到 Settings 文本——观察性设计，非回归）。
  - **平台发现**：Redroid 云机 `dump_hierarchy` 窗口合并方向不定且与 live
    UiSelector 的活动窗视野可完全不相交——探针候选发现已改为 semantic_snapshot
    （与 live 同源），instance 检查只信 live 真值；该发现是本次真机测试的核心产出。
- 云手机 1（`10.144.144.51:5555`）mesh 层 100% 丢包（Termux EasyTier 守护离线），
  未参测；恢复后以同脚本复测即可。
- 不打 tag：publish 无凭据，上架保持可选定级。

### 10.10 2026-11-06 复验基线（dump 前台覆盖加固迭代，§12.16 第三批）

- 离线 645 项全绿；CI main 绿（`5f24857`）。
- 云手机 2 复验：composite 探针 6/6 全绿（新增 `foreground.snapshot_alignment`
  以元素级前台 evidence 断言——meta 对比是同义反复）；**wave2 scroll 段自愈**
  （`scroll success: True`，1 次 swipe 命中「电池」——session 层守卫的直接证据）；
  编排器 composite lane rc=0（run `cloudphones-20261106-v2`）。
- 追加平台发现两个：① systemui 导航条亚秒级闪现/隐藏，overlay 节点不可作
  instance 语义检查材料（探针候选已改为前台包优先、排除 systemui）；② 该 ROM
  上 u2 `app_start` 静默失效而 shell `am start` 稳定，且 probe 自身 ref tap 会把
  launcher 打进「批量整理」编辑态并抢回焦点（wave2 §5 先 HOME 退编辑态再 shell
  启动，启动失败显式归因跳过）。
- 云手机 1 仍离线（mesh 100% 丢包）。

### 10.11 2026-11-11 复验基线（ref 陈旧守卫迭代，§12.16 第四批）

- 设备面：**两台云机均已在线**（`.51` cloudphone-1 / `.52` cloudphone-2，serial
  认机口径见 vault 设备池注册表）；OnePlus 7T（`.53`）本轮不可达（adb 10060），
  点评真机腿顺延。
- 复验（**云机 1 与 2 双跑**）：composite 探针 **6/6 全绿**（含
  `foreground.snapshot_alignment` 以元素级前台 evidence 断言）；wave2 探针两机均
  `scroll success: True`（`.51` 1 次 swipe 命中「电池」，`.52` 0 次 swipe 直达
  可见区），**scroll 段自愈** 复现。
- 复验同时暴露平台级隐患（**P1，已修复**）：`@N` ref 是位置引用，一份 dump 发出的
  `@1` 在下一份 dump 可能指向完全不同的节点。真机证据：Settings 搜索框 `@1` →
  回桌面后 `element_bounds @1` 报成功却返回桌面时钟挂件矩形（827x1792），
  **动作静默打到别的节点**。修复见 §12.16 第四批（`_issued_snapshot` 签发方 +
  `_stale_ref_error` fail-closed）；真机复验：同一场景 `tap`/`element_bounds` 均
  报 `ref @1 is stale: the screen changed since it was issued ...`。
- 离线：kit 全量 **941 passed**、覆盖率 97.92%（门禁 ≥80%）。

### 10.12 2026-11-21 复验基线（adb 传输卡顿加固迭代，§12.16 第五批）

- 压力深测定位平台级根因（两台三星云机 `.51`/`.52` 同现，SM-F900F，Windows adb
  36.0.0）：adb TCP 传输对 **≈30KB 以上的 shell 报文有概率性 ~60s 卡顿**（恰为
  socket 读超时常量）。受控实验（`dd|base64` 逐档）：≤20KB 零卡顿、30–80KB 区间
  随机 8–120s、卡顿时 rc=255 + **部分报文**；卡顿期间 mesh ICMP 正常（排除组网层）。
  后果链：Settings 页 dump 固定 74KB → `semantic_snapshot` 实测 **1/12 概率 >60s**
  （p50 ≈1.5s）；`app_current`（adbutils fallback 到 `dumpsys activity top`，
  140KB）**1/8 概率卡 32–60s**。此前各批次的「偶发慢」首次有定量根因。
- 修复见 §12.16 第五批（`_call_with_timeout` 守护线程墙钟上限 + 重试）；真机
  复验：composite 探针 7/7（含新 `transport.stall_health`），单操作 elapsed 全部
  <15s；stall 事件出现时探针 WARN 报告但保持绿。
- 离线：kit 全量 **948 passed**、覆盖率 97.92%（门禁 ≥80%）。

### 10.13 2026-11-21 复验基线（app_current 小报文快路径，§12.16 第六批）

- 动机：第五批的墙钟守卫把卡顿变成"快速失败+重试"，但 `app_current` 仍是暴露
  面——adbutils 每次最多 3 条 dumpsys（40KB+40KB+140KB）且失败整链重试。受控
  实验结论（≤20KB 零卡顿）指向源头修复：设备侧 grep 把响应压到 <1KB。
- **真机形状勘误（复验首跑发现，已修）**：该 Redroid ROM 的 `dumpsys window
  windows` 没有 `mCurrentFocus` 行（adbutils 第一步恒落空——这正是它总落到
  140KB `activity top` 的机制），真值在裸 `dumpsys window`；activity 侧字段
  拼法 `ResumedActivity:`（无 `m` 前缀），adbutils `mResumedActivity:` 正则
  同样落空。快路径命令/正则按真机形状校正（`49408cc`）。
- 真机复验（`.51`/`.52` 双机，红线零重启）：composite 探针双机各 3 轮 7/7
  全绿、零 stall；`foreground.snapshot_alignment` elapsed 0.23–0.47s（第五批
  基线 ~1.5-2s 级）；编排器 composite lane 双机 rc=0（run
  `fastpath-194428` / `fastpath51-194505`）；wave2 双机 PROBE COMPLETE。
- 离线：kit 全量 **957 passed**、覆盖率 97.92%（门禁 ≥80%）。

### 10.14 2026-11-22 复验基线（dump_hierarchy 源头瘦身，§12.16 第七批）

- 动机：第六批后最后一条大报文热路径是 `dump_hierarchy`（Settings 页固定
  74KB，1/12 概率 >60s）。探索期双机实验收敛出关键负结果：u2 v3 dump 走
  JSON-RPC HTTP 隧道（非 adb shell），隧道 20 样本 1/20 命中 60.42s——卡顿
  在 adb transport 层，压缩救不了频率；本 ROM u2.jar 的 `compressed=True`
  是字节级 no-op、`max_depth` 剪深丢 depth-15 可见行、`root_in_active` 丢
  systemui 元素。故选型为低成本接线（`snapshot_dump_compressed` 鸭子能力
  探测，jar 升级时自动受益）+ 第二处裸暴露修复（`_write_hierarchy` 接
  `driver_call_timeout` 守卫，artifact 捕获不再死等 ~60s）。全记录见 §12.16
  第七批小节。
- 真机复验（`.51`/`.52` 双机，红线零重启）：composite 探针双机各 3 轮 7/7
  全绿、零 stall；`foreground.snapshot_alignment` elapsed 0.22–0.45s（第六批
  基线持平，`compressed=True` 在 no-op jar 上无回归）；编排器 composite
  lane 双机 rc=0（run `dumpslim-034401`）；wave2 双机 PROBE COMPLETE。
- 离线：kit 全量 **963 passed**（+6 dump-slim 测试矩阵）、覆盖率 97.92%
  （门禁 ≥80%）。

### 10.15 2026-11-22 复验基线（dump-slim review 根修，§12.16 第八批）

- 动机：第七批合入后的生产级 review 收尾（三个 P3 根修：`_write_hierarchy`
  超时记 stall 事件、docstring 精确化、factory 穿透测试改行为断言）+ RPC
  隧道卡顿根因特征化（结论见 §12.16 第八批：延迟非丢数据、拒连=u2 server
  冷态自愈、与报文大小无关——守卫语义正确，深挖项关闭）。
- 真机复验（`.51`/`.52` 双机，红线零重启）：composite 探针双机各 3 轮 7/7
  全绿；`.51` 实机 artifact 捕获 0.09s/16KB 且 `compressed=True` 确认送达
  真驱动；编排器 composite lane 双机 rc=0（run `dumpslim2-045910`）；wave2
  双机 PROBE COMPLETE。
- 离线：kit 全量 **964 passed**（+1 stall 记录回归测试）、覆盖率 97.92%
  （门禁 ≥80%）。

### 10.16 0.6.0 发布定稿基线（2026-11-22）

- 动机：第七/八批（真机迭代）作为 Unreleased 追加在 0.6.0 块之后，而 0.6.0
  尚未打 tag——发布语义上七/八批应属 0.6.0 内容。收尾动作：CHANGELOG 的
  Unreleased 七块（11-06 多窗口对齐 → 11-11 ref 陈旧守卫 → 11-21 卡顿守卫
  → 11-21 第六批 → 11-22 第七/八批 → 发布工具链）整体折入 0.6.0 块，
  Unreleased 清空；`pyproject` / `__version__` / CHANGELOG 三方 0.6.0 一致
  （`test_release_metadata.py` 10 passed 复证）。
- 版本基线：main `b6f4bb2`（CI 44949534829 绿）之上仅文档定稿变更；发布
  方式维持既定口径——打 tag `v0.6.0` 触发 `publish.yml`，本地/四仓 CI 继续
  sibling 检出（§10.8 PyPI 上架为可选动作）。
- 离线：`tests/test_release_metadata.py` 10 passed（全量套件与第八批基线
  964 passed 相同，本批无代码变更）。

### 10.17 0.6.0 tag 首跑与 R3 编排器实跑（2026-11-30）

- **发布**：tag `v0.6.0`（附注，打在 main `d9ddfbf`）已推，`publish.yml`
  首次触发。结果：`build` ✓（47s，全量离线门禁 + sdist/wheel 双制品）；
  `publish-pypi` ✗（12s，"Trusted publishing exchange failure"——PyPI 侧
  trusted publisher 一次性配置从未做过，OIDC 交换失败即中止，**包源未收到
  任何上传、版本号未烧**）；`publish-testpypi` 正确 skip；`verify-from-index`
  因 publish 非 success 正确 skip。补发路径：按 §10.8 在 PyPI 侧配好
  trusted publisher（owner/repo/workflow/environment 五项一致）后
  `workflow_dispatch` target=pypi 即可，无需删 tag 重打。
- **R3 编排器首次双机实跑**（§12.13 Task 14 验收动作）：`--execute` 双
  composite lane（`.51`+`.52`，run `20261130-batch9`），两车道并发子进程
  rc=0、隔离 env/artifact 根，各 7/7 check 全绿、零 transport stall，
  `summary.json` 落盘。与 Task 14 原计划的差异：车道用两台三星云机而非
  OnePlus 7T——后者是用户私人手机，未经明示不拉探针；编排路径本身
  （多车道/隔离/聚合）与原设计完全一致。
- 离线：本批无代码变更，全量套件与 §10.16 基线相同（964 passed /
  97.92%）。

## 11. 当前状态与差距

### 11.1 已实现

- automation-kit 已有 task/action/driver/event/artifact/retry/state 基础模型。
- automation-kit 已有通用 capability manifest/request/result、registry、同步/异步
  provider 协议与 executor。
- runner 已有 workflow、CLI、配置、dry-run、报告和 schema v1。
- Selenium/Appium adapter 已实现通用 `DriverSession`。
- Appium adapter 平台感知：session platform 从 driver W3C capabilities 的
  `platformName` 派生；坐标 tap 按 Android（`mobile: clickGesture`）/ iOS
  （`mobile: tap`）分派，XCUITest 真机链路在 adapter 层已打通。
- Slidex 已有统一视觉 request/result、OCR、slider、provider manifest、人工兜底和
  automation-kit capability result/event/artifact 映射。
- Slidex 已通过 `SlidexVisualCapability` 实现通用视觉能力 provider。
- 大麦和点评只保留通用 capability 入口和跨仓纵向测试；旧 Slidex helper 已删除。
- OCR 独立插件已归档。
- runtime 模型收口（2026-09-03）：CLI/examples 只产出 runtime `WorkflowResult` 与
  report schema v2；legacy 结果路径删除；`automation_core.redaction` 成为唯一脱敏实现
  （v1 词表遗漏的 `x5sec`/`x5secdata` 一并补齐）；runtime 对 action/artifact 异常做
  归一化（异常不再逃出 `arun`），capability 装配错误按 registration/resolution/config
  分类，`execution_profile` 的取消能力由 runtime 消费（unsupported 不承诺硬超时），
  `retry.attempt` / `action.end` / `capability.end` / `artifact` 事件进入报告流，
  deadline 在单调钟上执行。
- 演进波 Task 9-12（2026-09）：uiautomator2 adapter（`adapters/uia2`，duck-typing
  注入不引依赖、`by` 词表含 contains 变体、严格 artifact 成功语义）；examples
  damai-android live factory（driver 选型在 factory 层，CLI 契约零改动）；YAML 流
  loader（`run-yaml`、flow schema v1、capability builder 引用制、PyYAML 走 optional
  extra，dev group 安装供 CI 实测）；report viewer（`report-view` 单文件 HTML、
  截图嵌入上限、`--artifact-root` 根约束、`</` 转义防注入）；声明式失败捕获
  （`capture_on="failure"`：happy path 记 SKIPPED，失败分支在会话存活时按声明顺序
  执行，捕获失败只记自身 failed step，不掩盖原始失败）。
- 演进波 2：AI 无障碍原生（2026-10，详见 §12.15）。`automation_core.observations`
  平台中立观测值模型（ScreenBounds/ScreenElement/ScreenSnapshot + `to_markdown`
  语义视图）；uia2 adapter 视图蒸馏（视口裁剪/标签提升/语义角色推断）+ 温缓存
  ref 快速下发（1s TTL 快照，`@N` 直击缓存坐标免二次 dump）+ `scroll_into_view`/
  `press_back`/`press_home`/`semantic_snapshot` artifact + `find_element` 元素契约；
  phone_playwright 快照映射到同一观测模型；report viewer 文本类 artifact（md/json/
  txt/xml）内嵌 `<pre>` 预览（恒逃逸 + 尺寸上限 + artifact_root 根约束）。

### 11.2 本轮已完成交付

本轮建立第一条平台能力纵向链路：

1. 在 `automation_core.capabilities` 增加 manifest、request、result、provider 协议、
   registry 和 executor。
2. 同步与异步 provider 均通过明确入口调用，并覆盖注册、解析、协议和运行错误测试。
3. 在 Slidex 增加 `SlidexVisualCapability`，把视觉请求与结果映射到通用能力协议。
4. 大麦和点评只保留依赖 automation-kit 的能力请求/执行入口，删除重复的旧 Slidex
   helper 和未使用的 `visual_solver` 注入参数。
5. 增加三仓纵向契约测试，证明 app 可以通过通用 executor 调用 fake/Slidex provider。
6. 经生产审查补强异常脱敏、严格请求校验、可取消超时、独立 capability 结束事件、
   V1 双入口模式边界、版本约束、发布制品和跨 Python 版本 CI；V2 runtime 设计列入阶段 2。

### 11.3 后续阶段

#### 阶段 2：执行上下文与 workflow capability step（✅ 已完成，含 CLI/examples 收口）

交付：统一 `ExecutionContext`、`ExecutionFailure`、`StepExecutionResult`；异步
`WorkflowRuntime` 和同步外观；`WorkflowStep.capability(...)`、单一异步 Provider V2
入口、runtime-owned policy 和 `ReportCollector`；report schema v2 为 CLI 唯一输出。
验收：同步和异步 workflow 各有端到端离线测试，成功、业务失败、异常、timeout、取消和
清理失败路径均可验证，`run_id`/`task_id` 在所有 step/event/artifact 中一致。
对应详细任务：Task 1、Task 2、Task 3、Task 4、Task 5。

#### 阶段 3：发布与兼容矩阵

交付：发布 automation-kit 契约版本；CI 增加从正式包源安装的发布制品矩阵。app wheel
版本范围、源码 sibling 检出、四仓契约 CI 和本地 wheel 隔离安装已经建立。验收：正式
发布后不使用 sibling path 也能从包源完成安装与离线测试，兼容失败会阻止发布。
对应详细任务：Task 0、Task 6 的版本发布部分、Task 8 的发布门禁。
2026-10-18 进展：`0.5.0` 发布准备完成（版本 bump、两仓 pin 与 `poetry.lock` 重生成、
wheel 构建与隔离安装验证，见 §10.6）；合并 `main` 与打 tag 已执行（kit `v0.5.0`、
两 app `v0.3.0`，见 §10.7）。2026-10-19 进展：发布能力本身落地——`publish.yml`
（tag 触发正式发布 / `workflow_dispatch` 演练 TestPyPI）、`ci.yml` 的 `package` job
（构建 wheel → 安装 → 自证）与版本门禁测试（`tests/test_release_metadata.py`），
见 §10.8；Slidex 的 pin bump 已补（slidex `0.6.39` 声明 `>=0.5.0,<0.6.0`）。
**2026-10-19 定级（发布改为可选，不再算未完成项）**：核实了消费侧的真实取用方式——三个
消费仓（slidex / damai / dianping）**本地与 CI 一律 sibling 检出 + `pip install -e`**
（damai/dianping CI 先 checkout kit 仓再 `-e ../automation-kit`，自己用 `--no-deps` 装；
slidex CI 装 `[dev,remote]` + editable kit，刻意不带 `automation-kit` extra），本地开发用
poetry path 依赖（`{ path = "../automation-kit", develop = true }`）。也就是说 pyproject 里
那句 `automation-kit>=0.5.0,<0.6.0` **从未被任何包源解析过**，它只是兼容范围的声明。
结论：不发布包源对本仓与四仓现状**没有任何功能损失**，故阶段 3 的「从包源安装的发布制品
矩阵」不再是交付要求；发布降级为**可选**动作，收益仅在「换成不可变坐标 `==0.5.0`、让那句
范围声明在干净环境可解析、或对外分发」时兑现，机制已就位（配好 trusted publisher 后走一次
tag 即可），但不再阻塞任何里程碑。相应地，`v0.5.0` 是仓库内版本基线这一点属于**既定状态
而非缺口**（tag `v0.5.0` 已打在发布基线上）。
**2026-12-12 收口**：包源已正式上架并转正（`dengyie-automation-kit 0.6.1`，PyPI
trusted publishing OIDC，实配见 §10.8），阶段 3 的「从包源安装」验收自此常态化满足
（publish.yml `verify-from-index` 每次发布对 wheel + sdist 做强制源码构建自证）；
上方 2026-10-19 定级是历史记录。跨仓改名连锁与 runner 漂移实录见同日 CHANGELOG 0.6.1。

#### 阶段 4：provider 运行治理（✅ 已完成 2026-11，见 §12.16 R2）

交付：registry 多 provider 存储（注册键 + manifest priority）、确定性健康账本
（closed/open/half-open，注入时钟）、executor 走查式故障转移、runtime 平台维度
接线、`backoff_multiplier` 指数退避。验收达成方式：门控以真实第二 provider 解锁
（slidex `SlidexManualCapability` 人工兜底，kit→slidex 合并序），多 provider
选择、故障转移与取消能力全部由 deterministic 测试证明（test_provider_governance
/ test_health / test_runtime_governance）。按错误类分类策略仍等真实需求，未预建。

#### 阶段 5：真实应用闭环

交付：大麦 Playwright 和点评 Appium/ADB 的 opt-in E2E；真实结果关联报告、telemetry
和 artifact。验收：在授权测试环境中证明业务成功条件，并确认失败不会泄露凭据或
残留浏览器/设备会话。
对应详细任务：Task 7、Task 8 中 app 侧 live 配置和证据门禁。
2026-09 进展：damai live web session factory（`live_factory.py`，Task 10A）与
patchright 引擎开关（Task 10B）已交付；dianping uia2 driver 路径（Task 9）已交付。
2026-11 进展：publish 流程 uia2 对等性已交付（§12.16 R1——kit composite
`uiautomator` descriptor by + dianping 翻译器结构化解析，app 仓同步提交）；真机
live E2E（编辑器+不提交）在设备在线时执行，验收脚本与门禁已就位。

### 演进波（2026-09，开源框架借鉴）

Task 9-14 的完整方案与开放决策见分支 `feat/evolution-m1-m2` 的本文 §12.12-12.14；
选型依据来自 2026-09-13 框架调研（uiautomator2 / Maestro / Midscene / DrissionPage /
Patchright / stf）。原则：外部 SDK 一律依赖注入，不进 `automation_core`；默认离线
测试不破坏；live opt-in；kit → slidex → app 发布顺序。

## 12. 详细开发方案

本节是目标架构的可执行实施方案。开发 agent 必须按任务顺序推进；任务中的文件路径、
公共输入输出和测试门禁是交付边界，不得以“先实现再补抽象”的方式跨层放置代码。每个
任务独立提交，提交只包含该任务及其必要测试、类型导出、版本或文档变更。任务完成后，
先在所属仓库验证，再进入下一任务；跨仓任务必须按 automation-kit -> Slidex -> app
顺序发布。

阶段到任务的映射：

| 阶段 | 任务 | 说明 |
| --- | --- | --- |
| 阶段 2 | Task 1-5 | L0/L1/L2 执行内核、runtime、collector、资源边界 |
| 阶段 3 | Task 0、Task 6 发布、Task 8 发布门禁 | 版本、wheel、正式包源矩阵 |
| 阶段 4 | Task 2 resolver 基线 | 多 provider 治理仅在真实需求出现后扩展 |
| 阶段 5 | Task 7-8 | 业务 app 迁移与真实闭环证据 |
| 演进波 | Task 9-10（已实现）、Task 11-12（已实现）、Task 13（已实现，§12.13）、Task 14（规划，触发条件制） | 开源框架借鉴：uia2 adapter / live factory+patchright / YAML 层 / viewer+capture_on / HAR 工具 / 设备农场 |
| 演进波 2 | W1-W4（已实现，§12.15） | AI 无障碍原生：观测值模型 / 蒸馏+ref 下发 / phone_playwright 映射 / viewer 文本预览 |

### 12.1 分层实施原则

| 层 | 所属模块 | 可以依赖 | 不得承担 |
| --- | --- | --- | --- |
| L0 模型 | `automation_core.execution`、现有 core models | Python 标准库和其他 L0 值对象 | provider 选择、I/O、重试和业务解释 |
| L1 内核 | `automation_core.capabilities`、driver contracts | L0、公共协议 | workflow 编排、资源创建、业务配置 |
| L2 编排 | `automation_runner` | L0/L1、注入的 adapter/provider | OCR、浏览器细节、站点选择器 |
| L3 实现 | `adapters`、Slidex provider | 公共 core contracts、外部 SDK | 修改 runtime 状态、关闭借用资源 |
| L4 应用 | Damai、Dianping、examples | runner 公共入口和已发布 provider | 复制 retry/event/artifact/registry |

每个任务均遵守三条硬约束：

1. 输入边界由上层传入，输出边界由本层公共类型返回；不把下层私有对象泄漏到上层。
2. 失败必须在本层转换为已声明的错误或结果；不能用 `None`、裸字典或日志替代状态。
3. 测试必须覆盖成功、失败和取消/清理路径中该层拥有的责任；没有测试门禁的目标能力
   不得标记为完成。

### 12.2 Task 0：冻结基线、版本与发布顺序

- **所属层和仓库**：项目管理层；`automation-kit` 的 `docs/development.md`、
  `pyproject.toml`、`.github/workflows/ci.yml`，并读取四个下游仓库的发布元数据。
- **输入/输出接口**：输入是当前 `0.2.x` 公共 API、已发布 wheel、四仓依赖范围和 CI
  基线；输出是本文第 2、9、10 节中的版本矩阵、任务分支命名和
  automation-kit -> Slidex -> app 的发布顺序。不得在代码里增加接口。
- **实现边界**：建立 `0.3.x` 破坏性迁移窗口；冻结 `report-schema-v1`；把 V1 双入口
  标记为迁移对象而不是继续扩展的兼容目标；确认四仓 CI 使用正式发布版本验证，开发
  时才允许 sibling path。
- **测试文件和场景**：
  `tests/structure/test_boundaries.py` 验证 core 不依赖 app/provider；
  `tests/runner/test_report_schema.py` 验证 v1 schema 不变；四仓 CI 各运行一次离线
  smoke 和 wheel metadata 检查，确认 `Requires-Dist` 不含本机路径。
- **执行命令**：
  `PYTHONPATH=. pytest -q -o addopts=''`；
  `python -m build`；
  `python -m pip wheel --no-deps . -w /tmp/automation-kit-wheels`；
  `git diff --check`。
- **独立提交边界**：`docs: freeze v2 migration baseline`；只允许版本/CI/总纲基线变更，
  不提交 runtime 实现。
- **依赖前置与验收条件**：前置是当前四仓工作树干净且基线测试通过；验收是版本范围、
  发布顺序、v1 冻结和默认离线命令均能由文档及 CI 复现，且没有未记录的开放决策。

### 12.3 Task 1：实现 L0 execution models

- **所属层和仓库**：L0，`automation-kit`。
- **精确文件路径**：新增 `automation_core/execution/__init__.py`、
  `automation_core/execution/context.py`、`automation_core/execution/failures.py`、
  `automation_core/execution/results.py`；修改 `automation_core/__init__.py` 的稳定导出；
  新增 `tests/execution/test_context.py`、`tests/execution/test_failures.py`、
  `tests/execution/test_results.py`。
- **输入/输出接口**：
  `ExecutionContext(run_id, task_id, workflow_name, correlation_id, deadline, metadata)`
  为 frozen 值对象；`for_step(task_id)` 返回同一 run identity、非空 step identity 的
  新 context；`ExecutionFailure(category, code, message, retryable, source, details)`
  只允许安全可序列化 details；`StepExecutionResult` 接收 action 或 capability 的一个
  结果并输出稳定 status、attempts、duration、failure；`WorkflowResult` 只以 `steps`
  为事实来源并提供不可写的派生视图。
- **实现边界**：模型不导入 provider、runner、driver SDK 或业务 app；身份字段不可被
  metadata 覆盖；根 context 的 `task_id` 必须是 `None`，step context 必须显式派生；
  序列化遇到 page、driver、bytes 等对象必须产生安全占位或拒绝，而不是隐式 `repr`。
- **测试文件和场景**：验证 frozen/不可变、根到 step 的身份继承、空/重复 task id 拒绝、
  deadline 序列化、敏感字段递归脱敏、八类 failure category、action/capability 互斥、
  `steps` 派生视图不产生第二写入路径，以及 Python 3.8 dataclass 行为。
- **执行命令**：`PYTHONPATH=. pytest -q tests/execution tests/structure/test_boundaries.py -o addopts=''`。
- **独立提交边界**：`feat: add execution identity and result models`；不修改 runtime、
  provider adapter 或 report v2。
- **依赖前置与验收条件**：前置是 Task 0；验收是 L0 可独立导入，核心测试不启动外部
  资源，所有公共类型从稳定包入口导出，且 `WorkflowResult.steps` 已成为唯一事实来源。

### 12.4 Task 2：迁移 L1 Provider V2、Resolver 与 Executor

- **所属层和仓库**：L1，`automation-kit`。
- **精确文件路径**：修改 `automation_core/capabilities/contracts.py`、`models.py`、
  `registry.py`、`executor.py`、`errors.py` 和 `__init__.py`；新增
  `automation_core/capabilities/resolver.py`；修改 `tests/capabilities/test_models.py`、
  `test_registry.py`、`test_executor.py`；新增 `tests/capabilities/test_resolver.py`、
  `test_provider_v2_contract.py`。
- **输入/输出接口**：`CapabilityProvider.execute(request, context)` 是唯一异步入口；
  `execution_profile(request) -> CapabilityExecutionProfile` 是无副作用描述；
  `CapabilityResolver.resolve(capability, operation, platform, request)` 选择 provider；
  `CapabilityExecutor` 接收 resolver 和 context，输出已校验的 `CapabilityResult` 或
  typed `ExecutionFailure`。
- **实现边界**：Registry 只登记和校验，Resolver 只选择，Executor 只做单次调用；
  timeout/retry/fallback 不得进入三者；运行期间 registry 只读；V1 `execute(request)` /
  `aexecute(request)` 双入口在迁移提交中直接删除，不增加第三个包装入口；manifest 的
  `default_cancellation` 不能替代 request-specific profile。
- **测试文件和场景**：覆盖非法 manifest、同名注册、operation/platform 解析、单 provider
  确定性选择、V2 返回类型错误、provider exception 脱敏、cooperative cancellation、
  unsupported cancellation 的显式声明、取消不 retry，以及借用资源不被 executor 关闭。
- **执行命令**：`PYTHONPATH=. pytest -q tests/capabilities tests/structure/test_boundaries.py -o addopts=''`；
  `python -m build`。
- **独立提交边界**：`feat: migrate capability execution to provider v2`；公共契约改变时
  同步提升 pre-1.0 minor 版本并更新兼容矩阵，不修改 Slidex/app。
- **依赖前置与验收条件**：前置是 Task 1 的 context/failure 类型；验收是 core 内不存在
  V1 provider 双入口调用路径，resolver/registry/executor 可分别替换测试，错误分类和
  取消能力均有确定性测试。

### 12.5 Task 3：拆分 L2 WorkflowStep 与 WorkflowRuntime

- **所属层和仓库**：L2，`automation-kit`。
- **精确文件路径**：从当前过大的 `automation_runner/workflows.py` 拆出新增
  `automation_runner/steps.py`、`automation_runner/policies.py`、
  `automation_runner/runtime.py`；修改 `automation_runner/workflows.py`、
  `automation_runner/runner.py`、`automation_runner/__init__.py`；新增
  `tests/runner/test_steps.py`、`test_runtime.py`、`test_runtime_cancellation.py`、
  `test_runtime_resources.py`。
- **输入/输出接口**：`WorkflowStep.action(...)` 和
  `WorkflowStep.capability(request_builder, policy)` 只保存声明；
  `WorkflowRuntime.arun(workflow, context=None) -> WorkflowResult` 是原生入口；
  `WorkflowRuntime.run(...)` 只为无运行 event loop 的同步调用方服务；
  `CapabilityPolicy(timeout, max_attempts, backoff, fallback)` 由 runtime 解释。
- **实现边界**：runtime 创建 root context、为每个 step 派生 task context、执行 action 或
  capability、按 policy 处理 timeout/retry/backoff/fallback，并以 `AsyncExitStack` 拥有
  workflow 资源；step 不直接访问 registry 内部；同步外观不得嵌套 event loop；默认串行，
  并行必须显式声明独立边界。`automation_runner.context.WorkflowContext` 继续作为 CLI 与
  factory 配置上下文；`automation_core.execution.ExecutionContext` 是 runtime 生命周期
  身份。两者不得混写：factory 可以读取 `WorkflowContext`，runtime 内部只能创建和传递
  `ExecutionContext`。
- **测试文件和场景**：验证 action/capability 顺序、成功和业务失败、provider exception、
  timeout、调用方取消、retry 次数和 backoff、deadline 取更早值、同步入口在已有 loop
  中拒绝、workflow 失败/取消后 session 仍清理，以及 fallback 只在 policy 允许时触发。
- **执行命令**：`PYTHONPATH=. pytest -q tests/runner tests/tasks tests/actions -o addopts=''`；
  `PYTHONPATH=. pytest -q tests/examples`。
- **独立提交边界**：`feat: add layered workflow runtime`；允许删除旧 workflow 内部
  helper，但不引入 report collector 逻辑，避免 Task 3/4 交叉写状态。
- **依赖前置与验收条件**：前置是 Task 1、Task 2；验收是 runtime 成为唯一 workflow
  生命周期拥有者，`WorkflowResult.steps` 中每个 step 都具有 context、status、attempts
  和 failure，且现有离线 action workflow 可迁移运行。

### 12.6 Task 4：实现 ReportCollector 与 report schema v2

- **所属层和仓库**：L2，`automation-kit`。
- **精确文件路径**：新增 `automation_runner/collector.py`、
  `automation_runner/schemas/report-schema-v2.json`；修改 `automation_runner/reports.py`、
  `automation_runner/schemas/__init__.py`、`automation_runner/cli.py`、
  `pyproject.toml`；新增 `tests/runner/test_collector.py`、`test_report_schema_v2.py`、
  `test_report_event_order.py`。
- **输入/输出接口**：`ReportCollector.record(event)`、`record_step(result)`、
  `attach_artifact(handle)`、`finalize(result) -> WorkflowResult/report`；事件必须带
  event id、run/task identity、sequence 和安全 payload；schema v2 以 `steps[]`、events、
  artifacts、provider summary 为主要输出。
- **实现边界**：collector 由 runtime 创建并独占 workflow 生命周期事件；append-only
  记录按 `event_id` 去重；并行声明下 sequence 在受保护临界区分配；provider-local evidence
  只能映射为 capability 结果，不能写 `workflow.start/step.end`；v1 文件和 CLI 输出冻结。
- **测试文件和场景**：验证成功/失败/取消/cleanup failure 均有 workflow.end，事件顺序
  稳定，重复 event/artifact 不重复，平行完成顺序不改变声明顺序，payload 脱敏，v2
  schema 与实际 report 一致，v1 schema 仍通过原有测试，schema 资源被 wheel 打包。
- **执行命令**：`PYTHONPATH=. pytest -q tests/runner tests/artifacts tests/events -o addopts=''`；
  `python -m build`；`automation-runner report-schema --version 2`。
- **独立提交边界**：`feat: add workflow report collector and schema v2`；不得同时迁移
  Slidex 或 app 的业务流程。
- **依赖前置与验收条件**：前置是 Task 3；验收是 report 只有一个写入来源，v2 可从
  runtime 结果重建，v1/v2 版本选择明确，且所有事件和 artifact 都能关联同一 run/task。

### 12.7 Task 5：统一 Action 异步边界与资源生命周期

- **所属层和仓库**：L1/L3，`automation-kit`。
- **精确文件路径**：修改 `automation_core/drivers/contracts.py`、
  `adapters/selenium/session.py`、`adapters/appium/session.py`、
  `automation_core/artifacts/store.py`；必要时修改 `automation_core/events/models.py`；
  新增 `tests/adapters/test_async_lifecycle.py`、`tests/adapters/test_resource_ownership.py`
  和对应 Selenium/Appium fake session 场景。
- **输入/输出接口**：driver/action adapter 接收注入的 session/resource owner，输出公共
  `ActionResult`、`ArtifactHandle` 和 cleanup result；runtime 通过明确的 async context
  protocol 开启/关闭资源；阻塞 OCR/CPU 接口必须声明 `CancellationCapability`。
- **实现边界**：runtime 关闭自己创建的 browser/device/driver/session；adapter/provider
  不关闭借用资源；provider 自己创建的 listener、CDP handle、临时文件必须在 `finally`
  清理；线程包装只声明不可可靠取消，硬终止由独立 process 或 driver API 负责；失败和
  取消都必须执行 cleanup，cleanup failure 只能作为 secondary failure。
- **测试文件和场景**：验证 start/stop 正常及异常、workflow cancel 后 stop 必执行、借用
  page/driver 未关闭、listener/temporary file 清理、artifact 写入失败不吞原始错误、
  阻塞任务取消能力与 profile 一致、重复 cleanup 幂等。
- **执行命令**：`PYTHONPATH=. pytest -q tests/adapters tests/drivers tests/artifacts -o addopts=''`。
- **独立提交边界**：`fix: enforce action and provider resource ownership`；不改变业务 app
  流程，不加入新的全局资源管理器。
- **依赖前置与验收条件**：前置是 Task 2/3 的 context 和 runtime 作用域；验收是资源所有
  权责能由 fake 测试证明，超时和取消不会留下后台任务或未关闭 session。

### 12.8 Task 6：将 Slidex 迁移到 Provider V2

- **所属层和仓库**：L3 provider，`slidex`。
- **精确文件路径**：修改 `slidex/integrations/automation_kit.py`、
  `slidex/vision/solver.py`、`slidex/vision/models.py`、`pyproject.toml`；修改
  `tests/test_automation_kit_integration.py`、`tests/test_vision_solver.py`；将现有
  `tests/test_provider_guide_examples.py` 改为 Provider V2 contract tests，若仅剩文档
  解析逻辑则删除该测试文件。
- **输入/输出接口**：`SlidexVisualCapability.execute(request, context)` 接收公共
  `CapabilityRequest` 与 `ExecutionContext`，输出 `CapabilityResult`；
  `execution_profile` 根据 slider/OCR、page/bytes context 返回取消能力；solver 继续是
  Slidex 内部实现，不向 automation-kit 暴露。
- **实现边界**：slider page/CDP 协作取消必须真实响应；同步 OCR 通过隔离 worker 执行并
  明确不可可靠取消或硬超时能力；适配器不得关闭调用方 page；视觉 telemetry/artifact
  只转换为公共结果，不生成 workflow 生命周期事件；`slidex[automation-kit]` 只声明已
  发布 automation-kit 范围。
- **测试文件和场景**：fake slider 成功/业务失败/异常/timeout/取消、fake OCR 的 profile
  差异、listener/CDP/solver 清理、token/cookie/原始图片不进公开结果、Provider V2 contract
  同时跑 fake 与真实适配器，以及无 automation-kit 安装时 Slidex 基础导入仍成功。
- **执行命令**：`PYTHONPATH=. pytest -q -o addopts=''`；
  `PYTHONPATH=.:../automation-kit pytest -q tests/test_automation_kit_integration.py`；
  `python -m build`。
- **独立提交边界**：`feat: migrate slidex to automation-kit provider v2`；提交后发布
  Slidex，再允许 app 开始迁移；不把 provider guide 重新作为独立规范文档保留。
- **依赖前置与验收条件**：前置是 automation-kit Task 2 发布；验收是 Slidex 只依赖一个
  V2 异步入口，取消/清理/脱敏 contract 全部通过，wheel 能在隔离环境安装已发布 core。

### 12.9 Task 7：将 Damai/Dianping 迁移为 capability workflow step

- **所属层和仓库**：L4，`automation-app-damai`、`automation-app-dianping`。
- **精确文件路径**：修改 Damai 的 `automation_app_damai/workflow.py`、
  `tests/test_workflow.py`、`pyproject.toml` 和 `.github/workflows/ci.yml`；修改 Dianping
  的 `automation_app_dianping/workflow.py`、`tests/test_workflow.py`、`pyproject.toml` 和
  `.github/workflows/ci.yml`；删除已无调用的直接 executor helper、旧 Slidex 类型导入和
  `visual_solver` 注入参数。
- **输入/输出接口**：每个 app 的 composition root 创建 registry/resolver/provider
  factory/policy/runtime；`workflow.py` 只创建 `WorkflowStep.action(...)`、
  `WorkflowStep.capability(...)` 和业务参数；输出统一 `WorkflowResult`，不自行拼装
  workflow event/report。
- **实现边界**：Damai 只声明 web/page slider 请求；Dianping 只声明 android screenshot
  OCR 请求；URL、package、selector、业务成功条件留在 app；app 不导入 Slidex 内部模块，
  不复制 retry/event/artifact/registry，不在 import 时创建 live client。
- **测试文件和场景**：默认 fake session dry-run、capability step 成功/业务失败/异常、
  provider 未安装时导入、显式 provider 注入、run/task identity 贯穿报告、live E2E opt-in
  且默认跳过、版本范围与正式 wheel 安装；确认旧 helper 符号已无调用和无导出。
- **执行命令**：分别在两个 app 根目录执行
  `PYTHONPATH=.:../automation-kit pytest -q -o addopts=''`；跨仓环境执行
  `python -m build` 和隔离 wheel 安装测试。
- **独立提交边界**：每个 app 一个提交，分别使用
  `feat: compose damai workflows with capability steps` 和
  `feat: compose dianping workflows with capability steps`；必须在 Slidex 发布后提交。
- **依赖前置与验收条件**：前置是 automation-kit Task 3/4、Slidex Task 6 已发布；验收是
  两个 app 的业务模块只依赖 runner 公共入口，离线测试不需要浏览器/设备/网络，跨仓
  contract CI 使用正式版本而非 sibling path。

### 12.10 Task 8：发布门禁、文档收口与废弃清理

- **所属层和仓库**：项目治理层，四仓同步；主文档位于 `automation-kit/docs/development.md`。
- **精确文件路径**：automation-kit 修改 `README.md`、`tests/runner/test_report_schema.py`、
  `.github/workflows/ci.yml`，删除 `docs/adding-a-workflow.md`、`docs/artifacts.md`；Slidex
  修改 `README.md`、`README_EN.md`、`CHANGELOG.md`、`tests/test_provider_guide_examples.py`
  （转换或删除）并删除 `docs/PROVIDER_GUIDE.md`；保留 `docs/report-schema-v1.json`、
  `automation_runner/schemas/report-schema-v1.json` 和各仓 `CHANGELOG.md`。
- **输入/输出接口**：输入是总纲已覆盖的 workflow/provider/artifact/report 规范；输出是
  唯一维护文档、入口 README 链接、机器可读 schema、测试门禁和删除清单。文档测试只能
  验证总纲中的明确契约，不得通过读取已删除文档制造第二事实来源。
- **实现边界**：删除重复 prose、过期 provider guide 示例和无调用兼容包装；历史 changelog
  只保留已发布事实，并明确旧文档已并入总纲；不删除机器可读 schema、安装入口、版本
  历史或仍被代码/发布工具读取的资源。
- **测试文件和场景**：全仓 `rg` 不再命中被删除文档路径（历史 changelog 的历史说明除外）；
  Markdown heading/code fence/link 检查；report schema 文档契约读取 `development.md`；
  四仓默认测试、wheel metadata、隔离安装、`git diff --check` 全通过；删除项无调用方、
  无测试依赖、无打包引用。
- **执行命令**：各仓执行默认测试；automation-kit 执行
  `PYTHONPATH=. pytest -q -o addopts=''`、`python -m build`；Slidex 执行
  `PYTHONPATH=. pytest -q`；最后在总纲之外执行
  `rg -n "adding-a-workflow|artifacts\.md|PROVIDER_GUIDE" --glob '!docs/development.md'`
  和 `git diff --check`。
- **独立提交边界**：automation-kit 使用
  `docs: consolidate development docs and add implementation plan`；Slidex 使用
  `docs: retire duplicate provider guide`；app/OCR 只在发现实际重复引用时独立提交，不能
  顺手改业务代码。
- **依赖前置与验收条件**：前置是 Task 0-7 已分别通过并完成跨仓发布；验收是本文成为
  唯一开发/架构/工作流/provider/artifact 规范，删除清单全部有依据，默认 CI 和发布制品
  验证通过，且不存在未记录开放决策或指向旧规范的死链接。

### 12.11 任务执行检查表

开发 agent 回报任务时必须按以下顺序提供证据：

1. 任务编号、所属层、仓库和独立提交哈希。
2. 改动文件及每个文件的输入输出边界，说明没有跨层实现。
3. 失败测试、修复后的测试和完整执行命令；跨仓任务附正式版本安装证据。
4. 资源、取消、重试、脱敏和报告事实来源是否覆盖；未覆盖项必须标为阻塞而不是后续事项。
5. 对总纲、公共 API、schema、版本范围和 README 的同步变更说明。

任何任务如果需要修改本节未列出的公共路径，必须先更新总纲并经过管理者 Review；不得
在实现分支里临时扩大职责边界。
### 12.12 演进波 Task 9-12（已实现，2026-09）

#### Task 9：uiautomator2 Android adapter

- **所属层和仓库**：L3，`adapters/uia2/`；`examples/damai_android/live.py`；dianping app。
- **接口**：`Uia2Session`（duck-typing 注入 `uiautomator2.Device`，镜像 AppiumSession
  语义）+ `Uia2Element`（click/input_text/text）+ `Uia2SessionFactory`。`by` 词表：
  `None→text`、`id/text/description/class/xpath/text-contains/description-contains`；
  未知 `by` typed 拒绝。artifact：`screenshot`（PIL/bytes）、`page_source`/`ui_tree`
  （dump_hierarchy）。`stop()` 幂等，仅调用注入对象的一个 close 钩子
  （disconnect 优先于 quit）。
- **边界**：本包禁止 import `uiautomator2`（boundary 测试钉住）；连接与 SDK 导入
  只发生在 app/examples 的 lazy factory（`_connect_uia2` → `u2.connect`）。
- **app 侧**：dianping `DianpingUia2Session`（组合 kit session，模块导入不依赖 kit
  adapter）+ `translate_uiautomator_selector`（id:/~/xpath:/单方法 UiSelector 链 →
  kit `by` 词表；instance/childSelector 候选跳过不致命）+ `build_session_factory`
  按 `DIANPING_DRIVER`/`--driver` 分派；publish 流程 uia2 对等性为后续任务。
- **验收**：离线 fake 全路径 + boundary；kit examples smoke 双通道对拍；真机
  smoke（OnePlus 7T）与 appium 通道对拍为 live gate。

#### Task 10：damai live factory 与浏览器隐身引擎

- **10A**：`automation_app_damai/live_factory.py` 的 `PlaywrightSession`（open/click/
  type_text/wait_for_element + 严格 artifact 语义）与 `create_live_session_factory`；
  同步 API 是刻意选择（DriverSession 同步 + runtime.run() 同步外观，§3.3）。
- **10B**：`DamaiAppConfig.browser_engine`（默认 `playwright`，`patchright` 授权
  live opt-in）；引擎经 `_import_sync_playwright` 懒加载，缺 SDK 保留可操作的
  ImportError，启动失败归一 `AdapterStartupError`。
- **合规**：隐身引擎仅用于授权环境的稳定性与调试，不承诺绕过目标平台安全规则。

#### Task 11：YAML 声明式流（v1）

- **接口**：`automation-runner run-yaml <flow> [--param K=V] [--capability-builders
  module:attr] [--factory] [--live]`；`load_flow()` → `LoadedFlow`（workflow_name +
  steps）。
- **词汇表 v1**：`action`（adapter 别名 + 插值参数）、`artifact`（含 capture_on）、
  `capability`（builder 引用制——YAML 无法持有活对象；builder 注册表由 composition
  root 注入）、`assert.element_present`（映射 wait_for_element；text_visible 因
  selenium/uia2 文本定位语义分叉而推迟）。
- **实现边界**：纯描述层，执行语义 100% WorkflowRuntime；`${param.*}`/`${env.*}`
  插值（未知键 = 装配错误）；PyYAML 为 optional extra（`dengyie-automation-kit[yaml]`），
  dev group 安装供 CI 实测；schema 校验失败 = 装配错误（stderr + 退出码 2）；
  `flow-schema-v1.json` 为已发布资源，`flow_schema.py` 校验器为权威。
- **红线**：含敏感信息的 env 插值必须使用 redact 七词表键名或仅运行时注入。

#### Task 12：声明式失败捕获与离线报告 viewer

- **capture_on**：`WorkflowStep.artifact(type, name, capture_on="always"|"failure")`；
  默认值省略键，历史 parameter 形状不变。`failure` 捕获在失败分支执行（声明顺序、
  会话存活时），happy path 记 SKIPPED（可见但无证据），runtime 循环中断条件由
  「非 SUCCEEDED」收紧为 FAILED/CANCELLED。捕获失败只记自身 failed step（未写入
  path），不掩盖原始失败；取消路径不触发捕获。**取消打断捕获**：中断的捕获记
  cancelled step 后重抛，主失败保留为 `failure`、status 置 CANCELLED（§8.3 要求
  主失败与取消同报告保留）。
- **viewer**：`automation-runner report-view <report.json> [--artifact-root]
  [--output]` 渲染单文件离线 HTML（steps 时间线、failure 详情、截图内嵌 ≤5MB、
  事件/provider 列表）。`--artifact-root` 之外的路径不内嵌；数据岛转义 `</` 防止
  script breakout；report schema v2 无任何变更。
- **公共 API 变更清单（0.5.0）**：`adapters.uia2.*` 新增；`WorkflowStep.artifact`
  新增可选 `capture_on` 参数；`WorkflowStatus/StepStatus` 无变化；CLI 新增
  `run-yaml`/`report-view` 子命令；`pyproject` 新增 optional `pyyaml` 与
  `[tool.poetry.extras] yaml`。

### 12.13 演进波 Task 13-14（Task 13 已实现 2026-10；Task 14 规划，触发条件制）

#### Task 13：HAR 抓包工具（damai `tools/inspect_network.py`，已实现）

- **接口**：`inspect_network.py --url <authorized-url> --output <cleaned.har>
  [--engine playwright|patchright] [--headed] [--wait-seconds N] [--wait-until
  commit|domcontentloaded|load|networkidle]`；可编程面 `inspect_url()` /
  `sanitize_har()`（纯函数，返回 `(cleaned, RedactionStats)`）/ `summarize_har()`。
- **录制**：Playwright 内建 HAR（`new_context(record_har_path=..., **HAR_RECORD_OPTIONS)`，
  `record_har_mode="full"`、`record_har_content="omit"`）。录制选项是 damai
  `live_factory.HAR_RECORD_OPTIONS` 常量而非 CLI 开关：响应体从不入 HAR，故清洗器
  永远无需扫描任意正文。`create_live_session_factory(record_har_path=...)` 是唯一
  新增生产面参数（工具专用；生产 workflow 不传，仍拿裸 context）。
- **清洗**：词表单一来源 `automation_core.redaction`（`SENSITIVE_KEY_TERMS` /
  `REDACTED` 直接 import，不另立第二份）。按 HAR 位置清洗——header/queryString/
  postData.params 的敏感**名**置换成对；HAR cookie **值**一律置换（不论名）；
  `url`/`redirectURL` 及 header 值（HTTP/2 `:path`、`Location` 等）内的 query
  参数逐对置换；`postData.text` 若为 JSON 递归清洗、否则按表单键值对清洗；
  任意深度的敏感**键**整体置换。输入文档不被修改。
- **数据红线**：原始 HAR 仅存在于 `tempfile.TemporaryDirectory` 内，函数返回前随
  临时目录删除；只有清洗后的 artifact 落盘；不写公开 report。词表是键名词表，
  平台特有签名（如 MTOP `x-sgext`/`_m_h5_tk`）不在表内 → 文档与 CLI 均声明
  「分享前需人工复核」。
- **边界**：`tools/` 不是 capability/provider（单一需求不预建抽象），不被 setuptools
  打包（`packages.find` 只含 `automation_app_damai*`），生产 workflow 不依赖。
  真机/授权环境验收（小节中的 live gate）：实测真实 chromium HAR 录制 → 清洗 →
  artifact，`httpbin.org/cookies/set?token=...` 场景全文档零明文残留。
- **测试**：`tests/test_inspect_network.py`（fake HAR 清洗矩阵 + fake engine 录制编排，
  离线；含 `:path` 伪头回归）/ 扩展 `tests/test_live_factory.py`（HAR 选项只在显式
  要求时下发）。
- **独立提交**：`chore: add authorized har inspection tool for damai`。

#### Task 14：设备农场（触发条件制）

触发条件：≥2 台真机并行 live E2E，或需远程操控 pxed 之外设备。触发后先评估
openatx `atxserver2`（与 uia2 生态同源）vs `DeviceFarmer/stf`。Camoufox（Firefox
源码级反指纹）为页面级风控升级的最后预案，成本是放弃 Chromium 生态。

**2026-11 最小切入（R3，`scripts/live_parallel_smoke.py`）**：触发条件经设备资产
盘点实质半满足——OnePlus 7T（mesh `10.144.144.53`）与云手机 2（mesh
`10.144.144.52:5555`）经 EasyTier 已可并行 adb 直连，连接织物不是瓶颈；缺的只是
编排与设备身份约定。本仓交付：

- `scripts/live_parallel_smoke.py`：双设备并行 smoke 编排器（dianping live
  smoke 子进程 + uia2 wave-2 探针子进程，独立 env/artifact 根/日志，
  `--execute` 才实际拉起，默认干跑打印计划；纯函数离线测试
  `tests/scripts/test_live_parallel_smoke.py`）。
- `scripts/live_probe_wave2.py` 硬编码 SERIAL 改 `AUTOMATION_UIA2_UDID` env
  （对齐 examples/damai_android/live.py 惯例；缺省回落历史 mesh 节点）。
- 设备注册表（设备名→serial→用途→健康判据）沉淀在 vault
  `Note/Infra/automation-kit 设备池注册表.md`，不进本仓。
- **atxserver2/stf 继续缓触发**：uia2 adapter 的鸭子注入意味着 atxserver2 管理
  的 u2 设备对象可直接落入 `Uia2Session`，试点时零改造；stf 的浏览器远程操控与
  现有 scrcpy + game-auto 控制台重叠且 Node 栈部署成本高。双设备并行实跑由
  orchestrator 在设备在线时执行（`--execute`），结果回写 vault 运维手册。

### 12.14 演进波执行检查表补充

- 外部 SDK（uiautomator2/patchright/playwright）只能出现在 lazy factory；boundary
  测试与 `Requires-Dist` 双重验证。
- kit minor 发布（0.5.0/0.6.0）必须同步：两 app 依赖范围 bump、`poetry.lock`
  再生成、跨仓契约 CI、本文 §11 状态与「公共 API 变更清单」；`0.5.0` 的这一组同步
  已于 2026-10-18 完成，见 §10.6。

### 12.15 演进波 2：AI 无障碍原生（已实现，2026-10）

本轮把手机端 AI 无障碍最佳实践（phone-playwright 框架：温缓存快速下发、视口感知
语义蒸馏、语义 `@N` 引用）沉淀为平台通用能力，而不是留在单一 driver 内。原则沿用
演进波 1：外部 SDK 依赖注入、观测值模型进 core（纯 stdlib）、算法留在 adapter 层。

#### W1：平台中立观测值模型（L0，`automation_core/observations/`）

- **所属层**：L0 core，纯 stdlib（pydantic 都不引），字段与 phone-playwright 的
  PageSnapshot/CompactElement 对齐并平台中立。
- **接口**：`ScreenBounds`（x/y/width/height + center + dict 往返）、
  `ScreenElement`（role/text/bounds/ref/resource_id/clickable/editable/scrollable/
  enabled，稀疏 dict 序列化）、`ScreenSnapshot`（viewport + 元组元素 + 设备元数据；
  `element(ref)` 查找、`interactable()` 过滤、`to_markdown()` 语义视图、dict 往返，
  `from_dict` 兼容 `"@N"` 字符串 ref）。`to_markdown()` 输出形态与 phone-playwright
  对齐：`# Device Viewport: {w}x{h}` / `# Active App:` / `# Activity:` /
  `## Interactive Elements:` / `- [@N] role: "text"`（不可交互 元素为 `(info)` 行）。
- **边界**：不 import 任何 adapter / SDK；测试全部离线。

#### W2：uia2 蒸馏与温缓存 ref 下发（L3，`adapters/uia2/`）

- **蒸馏**：`distill_snapshot(xml, *, package_name, activity_name, device_id,
  captured_at, min_element_size=8) -> ScreenSnapshot`，镜像 phone-playwright 语义
  蒸馏器：视口几何裁剪、空容器折叠、后代文本标签提升（深度 5、去重）、
  `@N` 引用按文档序编号、min_element_size 过滤、类名到语义角色推断
  （edittext→input、button、checkbox、switch、tab、scrollable 列表、imageview→image
  等）。解析失败归一 `HierarchyDistillError`。
- **ref 快速下发**：`Uia2Session(snapshot_ttl=1.0)` 持有温缓存快照；
  `tap/type_text/element_bounds` 接受 `@N` 引用，TTL 内直击缓存坐标（免二次
  dump_hierarchy），过期或越界返回 typed 失败（含当前可交互元素数）。`snapshot_ttl=0`
  语义为「总是刷新」。**下发点语义**：点击/聚焦坐标取元素可见区（bounds ∩ viewport）
  中心——部分可见元素不再按完整 bounds 中心出界下发；`element_bounds` 仍返回完整
  物理矩形（与 phone-playwright `CompactElement.bounds` 契约一致，几何计算方自己取交集）。
- **新动作**：`semantic_snapshot`（refresh 参数 + markdown 数据）、
  `scroll_into_view`（每轮新 dump、text-contains/id 短形态/ref 匹配、几何 swipe、
  `settle` 参数默认 0.3s——swipe 后等动画稳定再 dump）、
  `press_back`/`press_home`（`press(key)` 优先、dedicated 方法兜底）、
  `find_element`（ElementLookupSession 契约；ref/坐标选择器拒绝）。
- **元素**：`RefElement`（`@N` 标识、enabled/interactable/editable 守卫、坐标下发
  click、clear→send_text 输入）。
- **artifact**：`semantic_snapshot` 落 markdown。
- **顺带修复（预存缺陷）**：`_run_action` 现在透传 ActionResult（此前元素级失败被
  包成 success=True 塞进 data）；phone_playwright 同款语义早已在位。
- **边界**：不 import `uiautomator2`（boundary 测试钉住不变）；全部离线 fake 测试。

#### W3：phone_playwright 快照映射（L3，`adapters/phone_playwright/`）

- `snapshot_to_screen_snapshot(snap) -> ScreenSnapshot`：duck-typed 映射，缺失
  viewport/elements 抛 ValueError；`"@N"` 字符串 ref 转 int；interactive 按 ref 存在
  推断、`editable` 按 `role=="input"` 推断（CompactElement 无交互标志字段，与 uia2
  蒸馏器角色词表对齐）。`semantic_snapshot` 动作与 artifact 改为产出结构化 dict
  （`to_dict` + `markdown`），不再返回裸 markdown 字符串——**这是行为变更，见下方
  API 变更清单**。

#### W4：viewer 文本类 artifact 内嵌预览（L2，`automation_runner/viewer.py`）

- `.md/.json/.txt/.xml` 且位于 `--artifact-root` 内、≤5MB 的 artifact 以
  `text_content` 内嵌，模板渲染 `<pre class="text-preview">`；内容恒 HTML 转义
  （`&`→`&amp;` 等先于 `<`/`>`），叠加既有 `</` 数据岛转义，杜绝任何 payload 注入。
  超限记 `oversize`、根外记 `external`、缺失记 `missing` 图像同款语义。
- report schema v2 无任何变更（viewer 是纯渲染层）。

#### 演进波 2 公共 API 变更清单（随 0.5.0 发布）

- `automation_core.observations.*`：新增 `ScreenBounds`/`ScreenElement`/
  `ScreenSnapshot`。
- `adapters.uia2`：新增 `distill_snapshot`/`HierarchyDistillError`/`RefElement` 导出；
  `Uia2Session` 新增 `snapshot_ttl` 参数、`find_element` 方法、动作
  `semantic_snapshot`/`scroll_into_view`（含可选 `settle`，默认 0.3s）/
  `press_back`/`press_home`、artifact 类型 `semantic_snapshot`、
  `tap`/`type_text`/`element_bounds` 支持 `@N` ref 选择器；`SUPPORTED_BY` 新增
  `ref`。ref 点击/聚焦的下发点为可见区中心（final review 修复语义）。
- `adapters.phone_playwright`：`semantic_snapshot` 动作 data 由 markdown 字符串改为
  dict（含 `to_dict` 结构 + `markdown` 键）——行为变更。
- `automation_runner.viewer`：prepared artifacts 新增 `text_content` 字段；
  `.md/.json/.txt/.xml` artifact 由 `linked` 变为内嵌 `embedded`——行为变更。
- report schema v2 / flow schema v1 无变化。

### 12.16 重启开发（2026-11）：publish uia2 对等性与 provider 运行治理

重启时的既定残项：§11.3 阶段 4（provider 运行治理）与阶段 5（dianping publish
uia2 对等性）。三轨推进：uia2 对等性（composite 定位 + app 侧翻译升级）、provider
运行治理（第二 provider 解锁门控后建优先级/健康/熔断）、设备农场最小切入
（设备注册表约定 + 探针 env 化 + 并行 smoke 编排），各小节随交付就地补记。

#### R1：uia2 composite `uiautomator` descriptor by（L3，`adapters/uia2/`）

- **背景**：dianping publish 配置存在两处无法被单方法 `by` 词表表达的构造——
  `className(...).descriptionContains(...)`（店铺行）与
  `resourceId(...).instance(N)`（图片缩略格），此前 app 侧以 dump 几何 + 原生
  u2 直驱绕过（"kit translator rejects instance() chains"），选择器级对等性缺口。
- **接口**：`SUPPORTED_BY` 新增 `uiautomator`；`by="uiautomator"` 接受**结构化
  descriptor dict**，白名单键 = 原生 uiautomator2 selector kwargs：
  `resourceId / className / text / textContains / description /
  descriptionContains`（非空字符串）+ `instance`（非负 int，拒绝 bool），
  经 `_normalize_uiautomator_descriptor` 校验后作为一次
  `Device(**descriptor)` 多 kwarg 查找下发。未知键 typed 拒绝（fromParent/
  childSelector 等 compound 构造不支持）。元素标识 `uiautomator={descriptor}`。
- **范围控制**：composite 仅用于元素解析 + `tap`/`click`/`type_text`/
  `element_bounds`/`wait_for_element`/`find_element` 动作；快照域操作
  （`scroll_into_view`、ref 解析、`_match_in_snapshot`）保持单键 by，composite
  typed 拒绝。字符串选择器 + `uiautomator` by 也 typed 拒绝（附 descriptor 提示）。
- **边界**：不 import `uiautomator2` 不变；descriptor 校验纯函数；测试全部离线
  fake（`tests/adapters/uia2/test_composite_selector.py`：分派、点击、校验矩阵、
  快照域拒绝）。

#### R2：provider 运行治理（L0，`automation_core/capabilities/`）

- **门控解锁**：slidex 侧新增 `SlidexManualCapability`（provider 名 `slidex-manual`，
  包装现成 `ManualFallbackSession`）作为 `visual.challenge` 的第二个真实同类
  provider——「自动求解失败→降级人工兜底」的故障转移语义真实成立，优先级/健康/
  熔断的建设不属预建空壳。
- **registry 多 provider 存储**：`register(provider, *, name=None, replace=False)`
  增加 注册键 `name`（默认 = capability 名，未命名注册保持单 provider 旧语义与
  `replace` 行为）；同 capability 可挂多个不同名 provider，`candidates(name)` 按
  **manifest priority 降序 + 插入序**返回，`get` 返回最高优先级者。
- **manifest**：新增 `priority: int = 0`（`to_dict` 同步携带），向后兼容默认值。
- **健康账本**（新模块 `health.py`，纯 stdlib）：`ProviderHealthBook(HealthPolicy,
  clock=...)`，closed/open/half-open 三态，`failure_threshold` 连续失败→open、
  cooldown 到期放行**单个** half-open 探针、成功复位/失败重开；时钟注入保证
  deterministic 测试。状态键 = 注册名。
- **resolver**：`supported_candidates`（操作/平台过滤、不触健康）+ `probe` +
  `resolve_candidate`（首个可探针候选，全 open → 新错误类
  `CapabilityProviderUnavailableError` fail-closed）+ `peek`（advisory 解析，
  **不消费探针**——供 `execution_profile` 使用，避免与 execute 的探针竞争）。
- **executor 走查式故障转移**：`execute` 按序对每个通过探针的候选执行；业务失败
  与 provider 异常都记健康账本并继续下一家；首个成功即返回；全败返回最后一个
  失败结果；全 open 抛 unavailable。协议错误（CapabilityProtocolError）不记健康
  直接上抛；CancelledError 照旧上抛。
- **runtime 接线**：workflow metadata 的 `platform` 现在传入
  `execution_profile`/`execute`（修复一直闲置的平台维度）；平台不匹配在 advisory
  解析即按 wiring/RESOLUTION 失败，不触发 provider 调用。
- **重试策略**：`CapabilityPolicy` 新增 `backoff_multiplier`（≥1，默认 1.0 = 固定
  退避旧行为），退避延迟 = `backoff * multiplier**(attempt-1)`；YAML flow
  policy 同步解析 `backoff_multiplier`。按错误类分类策略仍等真实需求，不预建。
- **测试**：`tests/capabilities/test_health.py`（状态机全迁移路径）、
  `test_provider_governance.py`（双 provider failover / 熔断路由 / 优先级 /
  恢复）、`tests/runner/test_runtime_governance.py`（platform 传递、指数退避、
  固定退避兼容）；全量 625 项全绿（含下述评审修复批次）。

#### R2 评审修复（2026-11-06，final review 批次）

final review 发现并修复三处 P1/P2（全部为本 wave 引入）：

1. **探针滞留 bricking**：走查中探针授予后，`_profile`/getattr 校验、
   provider 内 `CapabilityProtocolError`、外部取消、非法返回值四条路径此前
   不记健康直接 raise，`half_open.probe_granted` 永久滞留 → provider 进程级
   不可用。修复：`ProviderHealthBook.release(name)`（仅复位 probe_granted）+
   executor **契约校验前移到 probe 之前**（校验失败不消耗探针）+ 两条
   re-raise 路径与 `_validate_result` 失败路径显式 release。语义定调：走查中
   协议错误 = 中止并上抛（非记失败继续），健康账本只在真实执行产出时记账。
2. **编排器 `--execute` 必崩**：`main()` 曾把 `run_id` 注入 lane plan，
   `execute_plan` 将其当 lane 迭代（TypeError、子进程孤儿化、summary 永不
   落盘）；uia2 lane cwd 不存在导致 spawn FileNotFoundError；dry-run 曾整份
   打印 os.environ（凭据泄漏）。修复：run_id 独立传参、`run_lane` 预创建
   cwd、打印走 `_redact_plan` env 白名单投影（`DISPLAY_ENV_KEYS` 之外渲染
   `<inherited>`，真实 spawn 仍用完整 env）。补 `main()` 真实子进程端到端
   测试与 cwd 前置断言。
3. **`CapabilityProviderUnavailableError` 报告语义**：runtime 显式捕获 →
   `category=RESOLUTION` / `code=provider_unavailable`，与真实 provider 崩溃
   （PROVIDER/`provider_exception`）在报告中可区分。
4. `health.probe`/`snapshot` 对未知名不再懒创建账本条目。

#### R2 backlog 根因修复批次（2026-11-06，final review 遗留全部闭环）

- **Cancellation-consistent failover**（见 §4.4 补记）：executor 走查按参考语义过滤。
- **Deadline 覆盖守卫**：attempt 循环顶与 backoff 段的 `deadline_exceeded` 覆盖
  只在记录的不是业务失败（result-only）时发生；runtime timeout 保持历史契约
  （`test_retry_backoff_is_clamped_to_remaining_deadline` 钉住）。
- **uia2 descriptor**：instance-only（无属性约束）typed 拒绝。
- **registry**：`replace=True` 降位语义（同优先级组末位）docstring 定调 + 测试钉住。
- **live 质量门**：新增 `scripts/live_probe_composite.py`（composite descriptor
  文档序 instance 对照 + 真机 session 治理 failover，全硬断言 + JSON summary +
  非零退出码，可作编排 lane 质量门）；编排器 `--uia2-udid` 支持多次（一设备一
  lane，`uia2-1..n`）与 `--uia2-probe {wave2,composite}` 选探针。
- 验证基线：双云手机（mesh .51/.52）真机回归见 §10.9。

#### R2 真机迭代批次（2026-11-06 第三批：dump 前台覆盖加固）

真机测试核心发现（§10.9）：Redroid 云机 `dump_hierarchy` 窗口合并方向不定
（有时仅 systemui overlay 窗），且 live UiSelector 只见活动窗——dump 与 live
可完全不相交，overlay-only dump 会蒸馏出"合法但错误窗口"的语义快照。平台层
根因修复（探针此前只是绕行）：

- `_dump_covers_foreground`（session 私有，子串双证据：`package="{pkg}"` /
  `resource-id="{pkg}:"`，零二次 XML 解析）；`app_current` 不可用 → 跳过校验
  （容忍契约保持，test_semantic_snapshot_tolerates_bad_device_metadata 钉死）。
- `_capture_snapshot` 有界重试：`snapshot_dump_attempts`（默认 3）/
  `snapshot_dump_interval`（默认 0.4s）双构造器参数；重试耗尽优雅降级到最后
  一次 dump（持续分歧由探针 alignment check 观测）；非字符串 dump 不重试；
  成功才写缓存、ref 编号绑定单次 (dump, snapshot) 对的不变式保持。
- composite 探针新增 `foreground.snapshot_alignment` 硬断言：快照元素必须携带
  前台包 evidence（meta 对比是同义反复）。

#### R2 真机迭代批次（2026-11-11 第四批：ref 陈旧守卫）

云机复验（§10.10）暴露平台级隐患：`@N` ref 是**位置**引用，一份 dump 里发出的
`@3` 在下一份 dump 里可能指向完全不同的节点。真机证据（云手机 2，SM-F900F）：
Settings 搜索框 `@1` → 回桌面后 `element_bounds @1` 报成功，返回的是桌面时钟挂件
的矩形（`{'x': 0, 'y': 0, 'width': 827, 'height': 1792}`）——**动作静默打到了另一个
节点**。误点击另一个节点比动作失败更危险（点评链路上可能落到相册私图格）。

平台层根因修复（不是探针绕行）：

- `_issued_snapshot`：发出 ref 的快照被记为该 ref 的「签发方」。
- `_stale_ref_error`：温缓存过期后重解析 ref 时，新 dump 必须仍描述同一节点才
  放行，否则动作**确定性失败**（`ref @N is stale: ...; re-observe with
  semantic_snapshot`）。同一节点判定优先级：相同 `resource-id` > 相同 role+text
  且在当前快照内唯一（滚动位移的列表行仍算同一节点）；前台包已变则直接判陈旧
  （跨应用必然换了节点）。
- 签发方随 `semantic_snapshot` / `scroll_into_view` 返回的 ref 更新，故
  observation→action 与 scroll→tap 两条既有流程不受影响；从未被观察发出过的
  ref 仍按「当前 dump 的第 N 个」解释（`find_element` 契约依赖）。

#### R2 真机迭代批次（2026-11-21 第五批：adb 传输卡顿加固）

压力深测（§10.12）定位平台级根因：两台三星云机的 adb TCP 传输对 ≈30KB 以上的
shell 报文有概率性 ~60s 卡顿。适配器两条热路径裸调用直接暴露：`_capture_snapshot`
的 `dump()`（Settings 页固定 74KB，1/12 概率 >60s）与 `_foreground_app` 的
`app_current()`（adbutils 内部 fallback 到 140KB `dumpsys activity top`，1/8
概率卡 32–60s）。适配器此前无任何墙钟超时机制（win32 排除 signal）。

平台层根因修复（不是探针绕行）：

- `_call_with_timeout(fn, timeout_seconds)`：模块级私有原语，守护线程 + Queue
  单次调用墙钟上限。超时返回 `(None, "driver call timed out after {t}s")`；
  异常透传原始 `str(exc)`（既有错误文案契约不回归）；`timeout<=0` 同步直调
  （禁用语义，向后兼容）。**不杀线程**——卡顿的 adb 调用幂等只读、自行结束；
  守护线程不能阻塞解释器退出（`ThreadPoolExecutor` 的非 daemon worker 会在
  退出时 join，曾把离线测试卡死，已弃用）。
- 双构造器新参数 `driver_call_timeout: float = 12.0`（>60s 卡顿 p95 留足余量；
  0 = 禁用）。重试预算沿用既有 `snapshot_dump_attempts`：卡顿概率性、实测重试
  一次即恢复（p50 0.2s），超时计入 `last_error` 后走同一重试/优雅降级路径。
- `_foreground_app` 超时沿用容忍契约返回 `(None, None)`（跳过前台覆盖校验），
  超时事实记入 `session._stall_events`（`{op, timeout_s, at}` 实例属性列表，
  公共契约不变）。
- composite 探针：每项 check 产出 `elapsed_s`；新 check
  `transport.stall_health` 读 `_stall_events`——stall 证据 fail-warn 不
  fail-red（吸收成功恰证明守卫生效，但 transport 在抖动需运维知晓）。
- 明知不做：不改 `ScreenSnapshot`/`ActionResult` 公共契约；不 patch adbutils
  `app_current` 实现（第三方库面）；不做线程杀灭（Python 无法安全杀线程）。

#### R2 真机迭代批次（2026-11-21 第六批：app_current 小报文快路径）

第五批把卡顿变成"快速失败+重试"，但 `app_current` 仍是暴露面：uiautomator2 3.7.0
委托 adbutils 2.12.0，`app_current` 每次跑**最多 3 条 dumpsys**（40KB
`window windows` → 40KB `activity activities` → 140KB `activity top`），且
`@retry(tries=3)` 失败整链重来（最坏 ~9 轮）；`_capture_snapshot` 每次都调
`_foreground_app`。受控实验（§10.12）结论是卡顿取决于过线报文大小（≤20KB 零卡顿）。

平台层根因修复（从源头缩小报文，不是只靠重试掩盖）：

- 双构造器新参数 `foreground_shell_query: bool = True`。`_foreground_app` 在
  `app_current` 之前优先走 shell 快路径（仅当 driver 暴露 callable `shell`；
  离线 fake 均无 `shell`，既有测试零影响）：①
  `dumpsys window | grep mCurrentFocus` → ②
  `dumpsys activity activities | grep ResumedActivity`，响应 <1KB。正则
  口径镜像 adbutils `shell.py` 的 `mCurrentFocus`/`mResumedActivity` 解析。
  **真机形状勘误（复验首跑发现）**：该 Redroid ROM 的 `dumpsys window
  windows` 里根本没有 `mCurrentFocus`（adbutils 第一步恒落空——这正是它总
  落到 140KB `activity top` 的机制），真值在裸 `dumpsys window`；activity
  侧字段拼法是 `ResumedActivity:`（无 `m` 前缀），adbutils 的
  `mResumedActivity:` 正则同样落空。故命令选裸 `dumpsys window`、正则兼容
  两种拼法（双机实测 grep 后 86/106B + 170/248B）。
- 返回形状容忍两种：u2 `ShellResponse(output, returncode)`（取 `.output`）与
  adbutils 裸 `str`（`_shell_output` 归一）。
- 兜底语义二分：**守卫超时** → 记 `_stall_events`（`op="app_current_shell"`）并
  直接返回 `(None, None)`——传输正在抖动，不向其投 40–140KB 大报文；**快速失败**
  （grep 无命中 rc=1、异常、形状不认识）→ 落回既有 `app_current` 路径（传输
  大概率健康，值得再试）。容忍契约（跳过前台覆盖校验）不回归。
- composite 探针 `foreground.snapshot_alignment` 的 live 真值从裸
  `device.app_current()` 改为 `session._foreground_app()`——守卫/降级/
  `_stall_events` 统计全部复用，真值来源（window manager 状态 vs dump 元素
  证据）仍非同义反复；`run_probe` 新增可选 `driver_call_timeout` 参数供离线
  测试注入快速超时（默认 12.0 不变）。
- 明知不做：不动 `dump_hierarchy` 74KB 暴露面（adb forward + 本地 socket /
  u2 压缩 dump 属独立批次）；不 patch adbutils、不升级依赖；不改公共契约；
  编排器不加 per-op stall 检测（探针 elapsed_s + stall_health 已够用）。

#### R2 真机迭代批次（2026-11-22 第七批：dump_hierarchy 源头瘦身）

第六批后最后一条大报文热路径是 `dump_hierarchy`：Settings 页固定 74KB，实测
1/12 概率 >60s 卡顿。探索期实验改变了选型（均为 2026-11-22 双机只读实测）：

- **u2 v3 的 dump 不走 adb shell**——它走 JSON-RPC HTTP
  （`dumpWindowHierarchy`，经 `create_connection(adbutils.Network.TCP, port)`
  的 adb 隧道 socket，非 adb forward）。"adb forward + 本地 socket 换读路径"
  只换框架不省字节，方案证伪放弃。
- **RPC 隧道同卡**：对 JSON-RPC 隧道本身做 20 样本受控实验，`.52` p50 0.16s
  但 1/20 命中 60.42s（`.51` 1/15 命中 60.28s）——60s 卡顿在 adb transport 层，
  与 shell/HTTP 无关。**压缩救不了频率**，只能缩小单次卡顿的代价。
- **`compressed=True` 在本 ROM 的 u2.jar 上是字节级 no-op**（`.52` 76208B 两种
  参数完全一致；`.51` 65501B 同样）。kit 仍默认接线 `snapshot_dump_compressed`
  （见下）：忽略该参数的 jar 零成本，未来升级到真压缩的 jar 时自动受益。
- **`max_depth` 剪深不可用**：depth≤13 → 63335B 但丢失 13 个蒸馏元素（含
  Settings 显示/电池/应用管理行，均在 depth 15）；depth≥14 → 字节不变。
  **`root_in_active` 不可用**：仅省 ~11KB 且丢 systemui/状态栏元素
  （Termux/Tetherly 通知、以太网、时钟）——探针 instance 语义检查正用这些。
  单节点 tag 即 426B 属性样板，服务端参数无一处能在保行数的前提下缩体。

平台层接线（本批交付的两项）：

- 双构造器新参数 `snapshot_dump_compressed: bool = True`。`_dump_kwargs` 按
  `inspect.signature` 对 dump 调用做**鸭子能力探测**：签名含 `compressed`
  且开关开启 → 传 `compressed=True`；零 kwarg fake（全部既有测试 driver）与
  C builtin → 传零参，行为不变（既有测试零改动）。`_capture_snapshot` 与
  `_write_hierarchy` 统一走 `dump(**self._dump_kwargs(dump))`。
- **第二处裸暴露修复**：`_write_hierarchy`（page_source/ui_tree artifact）原先
  调 `dump()` 无守卫——一次传输卡顿即死等 ~60s 才失败。现复用
  `_call_with_timeout(dump, driver_call_timeout)`：超时/异常 →
  `AdapterArtifactError`（消息契约不变），不加重试（artifact 一次性语义，
  失败由 runner 处理）。
- 明知不做：gzip/传输层压缩（u2 HTTP 层明确禁用，nanohttpd 泄漏）；patch u2 /
  升级依赖；`max_depth` 默认接线（剪深丢可见元素，语义风险 > 收益）；不改
  公共契约（新参数 additive）。RPC 隧道卡顿根因深挖（用户可选）留待后续。

#### R2 真机迭代批次（2026-11-22 第八批：dump-slim review 根修 + 隧道卡顿特征化）

第七批合入后的生产级 review 收尾批次（`feat/dump-slim-followup`），三个 P3
根修 + 一项平台事实深挖：

- `_write_hierarchy` 守卫超时现在记 `_stall_events`（`op="dump_artifact"`）——
  与 `_capture_snapshot` 的 dump stall 观测面对齐；此前 artifact 捕获中招
  卡顿时 `transport.stall_health` 看不到。附回归测试。
- `_dump_kwargs` docstring 精确化：探测点事实是 `_capture_snapshot` hoist
  一次、`_write_hierarchy` 每次调用（无重试循环）。
- factory 穿透测试升级为行为断言（`CompressedDumpDevice` 收到裸调用），
  接线拼错不再可能静默通过。
- **RPC 隧道卡顿根因特征化（只读实验，零重启）**：① `tcp:9008` 隧道
  `closed` 拒连 ≠ 服务器挂死——只是 u2 app_process server 未运行（冷态
  20 连拒，`u2.connect` 内部 `_check_alive` 失败自动 relaunch 后即通，
  自带自愈）；② 暖态 `.52` 20 样本 p50 0.27s、1/20 中招 60.27s，**卡顿
  报文最终完整送达**（HTTP 200 + 完整 Content-Length 83751/91455）——
  传输延迟非丢数据，墙钟守卫（放弃+重试）语义正确；③ payload 83→91KB
  不改变卡顿分布，与报文大小无相关性。结合第六批 shell 同卡结论，根因
  指向 adbd/mesh 传输层概率性 60s stall（恰为 socket 读超时常量）；
  缓解已落地，根治需动 mesh/adbd 层（不属 kit 范围），此项关闭。
- 实机深度测试（`.51`）：真 u2 驱动 `capture_artifact("page_source")`
  0.09s / 16169B（桌面 launcher 页），`_dump_kwargs` 探针确认
  `compressed=True` 送达真驱动，`_stall_events` 全程干净。

#### R1 app 侧：dianping publish 选择器对等（dianping 仓，随 0.6.0 消费）

- `translate_uiautomator_selector` 结构化升级：多方法链与 `.instance(N)` 解析为
  `("uiautomator", descriptor)` 复合描述符（单方法链保持 kit 单键 by 旧映射）；
  支持转义引号参数；`.instance(` 出现在字符串参数内不再误读为位置约束；
  `fromParent`/`childSelector`/未知方法/无约束裸 instance 仍拒绝。
- `_pick_photo_tile` 改走 kit `find_element` 契约 + composite descriptor（删除
  raw-u2 直驱绕过）；`_node_matches_selector`/`preferred_tap_rect`/
  `clickable_ancestor_rect` 支持 descriptor 属性约束匹配（instance 在 dump 匹配
  中忽略，位置语义由活体选择器解析）。
- 死代码清理：`DianpingSelectors.rating_stars` 字段、`rating_star()`、
  `rating_selector()`（旧定位方案，workflow 已改 label 锚定）删除；
  `default_selectors()` 相应简化。

#### R3：设备农场最小切入

见 §12.13 Task 14 的 2026-11 补记（`scripts/live_parallel_smoke.py` 编排器 +
探针 SERIAL env 化 + 设备注册表沉淀 vault；atxserver2/stf 缓触发）。
2026-11-30 验收补记：编排器 `--execute` 双机实跑完成（composite 双车道
rc=0、各 7/7 全绿，详见 §10.17），atxserver2/stf 缓触发结论维持。

#### 重启开发公共 API 变更清单（随 kit 0.6.0 发布）

- `adapters.uia2`：`SUPPORTED_BY` 新增 `uiautomator`（dict descriptor 专用 by，
  白名单 `resourceId/className/text/textContains/description/
  descriptionContains/instance`）；字符串选择器 + `uiautomator` by typed 拒绝。
- `automation_core.capabilities`：`CapabilityManifest.priority` 新字段；
  `CapabilityRegistry.register` 新增 `name` 注册键参数；新增
  `candidates()`；新增 `health` 模块（`ProviderHealthBook`/`HealthPolicy`/
  `HealthSnapshot`）；`CapabilityResolver` 新增 `peek`/`supported_candidates`/
  `resolve_candidate`/`probe`；executor `execute` 语义升级为多 provider 走查
  故障转移（单 provider 行为不变）；新增错误类 `CapabilityProviderUnavailableError`。
- `automation_runner`：`CapabilityPolicy.backoff_multiplier` 新字段（默认 1.0）；
  runtime capability 解析接入 workflow metadata `platform`。
- slidex（0.7.0）：新增 `SlidexManualCapability`（provider 名 `slidex-manual`，
  manifest priority=-10）；`automation-kit` extra 范围扩展至 `<0.7.0`。
- report schema v2 / flow schema v1 无变化。

## 13. 本轮已实现文件

### automation-kit

- 创建 `automation_core/capabilities/models.py`：公共能力值对象。
- 创建 `automation_core/capabilities/contracts.py`：同步/异步 provider 协议。
- 创建 `automation_core/capabilities/errors.py`：注册、解析、模式与协议错误分类。
- 创建 `automation_core/capabilities/registry.py`：注册、发现和校验。
- 创建 `automation_core/capabilities/executor.py`：同步/异步执行与错误归一化。
- 创建 `automation_core/capabilities/__init__.py`：稳定导出面。
- 创建 `tests/capabilities/test_models.py`、`test_registry.py`、`test_executor.py`。
- 修改 `tests/structure/test_boundaries.py`：守住核心依赖方向。

### slidex

- 修改 `slidex/integrations/automation_kit.py`：仅保留 `SlidexVisualCapability`，实现严格
  校验、超时、结果映射与 `capability.end`。
- 修改 `tests/test_automation_kit_integration.py`：覆盖通用能力请求、结果、超时取消、
  敏感字段和事件所有权。

### 应用仓库

- 修改两个 app 的 `workflow.py`：增加通用 `CapabilityRequest` 构造与异步 executor 调用。
- 修改两个 app 的 `tests/test_workflow.py`：证明新入口不直接依赖 Slidex 类型。

上述生产行为均先写失败测试，再实现最小代码；仓库默认测试和跨仓兼容测试均已执行。

### 重启开发 2026-11（§12.16）

- automation-kit：修改 `adapters/uia2/session.py`（composite by）、
  `automation_core/capabilities/{models,registry,resolver,executor,errors,__init__}.py`、
  新增 `automation_core/capabilities/health.py`、修改
  `automation_runner/{runtime,policies,yaml_loader}.py`；新增
  `scripts/live_parallel_smoke.py`、修改 `scripts/live_probe_wave2.py`；测试新增
  `tests/adapters/uia2/test_composite_selector.py`、`tests/capabilities/
  test_health.py`、`tests/capabilities/test_provider_governance.py`、
  `tests/runner/test_runtime_governance.py`、`tests/scripts/
  test_live_parallel_smoke.py`。
- slidex：修改 `slidex/integrations/automation_kit.py`（新增
  `SlidexManualCapability`）、扩展 `tests/test_automation_kit_integration.py`
  （含双 provider failover 门控证明）。
- automation-app-dianping：修改 `automation_app_dianping/session.py`（翻译器
  结构化升级 + 照片格选择改走 kit 契约）、`config.py`（死代码清理）、
  `tests/test_drivers.py`、`tests/test_config.py`。

## 14. Agent 协作与合并规则

总体分支管理者负责架构、边界、任务拆分、评审、跨仓兼容和文档；开发 agent 只在分配
范围内实现，不自行改变平台定位。

每个开发任务必须说明：

- 所属层和仓库，为什么代码应放在那里。
- 消费和产出的公共接口。
- 明确非目标与禁止依赖。
- 失败测试、通过测试和跨仓影响。
- 是否改变公共契约、schema 或版本范围。

合并门禁：

1. 不直接修改受保护的 `main` worktree。
2. 开发分支合并前 rebase 到最新 `origin/main`。
3. 跨仓契约发布按 automation-kit -> Slidex -> app 的顺序进行；下游 CI 只验证已经进入
   上游 `main` 的公共契约，不引用临时功能分支。
4. `git diff --check` 通过。
5. 仓库默认测试通过；涉及公共契约时跨仓兼容测试通过。
6. 公共接口、架构、状态或验收命令变化时同步更新本文。
7. 不重新引入开发日志、重复架构文档、隐藏项目状态或已完成计划目录。
8. 发布动作（打 tag、触发 publish workflow、上架包源）与合并同序
   automation-kit -> Slidex -> app；先确认上游 `main` 已是待发布版本且 CI 全绿，再打
   下游 tag。制品验收一律从非仓库目录跑 `scripts/smoke_installed_package.py`，不得用
   仓库测试套件代替（理由见 §10.8）。**包源已上架**（2026-12-12：发行名
   `dengyie-automation-kit`，tag -> publish.yml -> PyPI trusted publishing OIDC，
   实配见 §10.8；2026-10-19 的「可选」定级就此作废）。跨仓改发行名是连锁动作：
   所有下游 pip 依赖声明与 poetry lock 须同日重锁，并以无 `--no-deps` 的本地按名
   解析验证（2026-12-12 三消费者同日实录）。

## 15. 维护文档集合

仅维护以下文档职责：

- `automation-kit/docs/development.md`：本文，唯一的开发、架构、workflow、provider、
  artifact、report、状态和实施方案总纲。
- `automation-kit/docs/report-schema-v1.json`：冻结的机器可读 v1 schema；它是发布资源，
  不是第二份 prose 开发文档。
- `automation_runner/schemas/report-schema-v1.json`：随 wheel 发布的 v1 schema 副本，
  由测试保证与上一个文件一致。
- `automation_runner/schemas/report-schema-v2.json` / `flow-schema-v1.json`：随 wheel
  发布的 v2 报告与 v1 流 schema；flow 的权威校验器是 `automation_runner/flow_schema.py`。
- 各仓库 `README.md` / `README_EN.md`：安装、最小用法和指向本文的入口。
- 各仓库 `CHANGELOG.md`：已发布版本历史，不承担当前架构规范。
- 业务仓库确有必要的环境前置说明时，只维护可执行安装前置；开发边界、workflow 和
  provider 规范必须回到本文，不得另起架构文档。

原 `slidex/docs/ARCHITECTURE.md` 已删除；Slidex 内部实现细节通过模块代码、测试和
契约测试维护，不再形成第二份总体架构或 provider 开发规范。
