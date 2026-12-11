# Changelog

已发布版本历史。架构与开发规范在 `docs/development.md`，本文件不承担规范职责。

## 0.6.1

首次上架 PyPI：发行名定为 `dengyie-automation-kit`。原计划直接用 `automation-kit`
注册 pending publisher，被 PyPI 名称混淆保护拒绝（2026-12-12 实测，与
api-automation-kit / data-automation-kit / tk-lab-automation-kit 过于相似），故
发行名加 `dengyie-` 前缀。导入名（`automation_core` / `automation_runner`）与
console script（`automation-runner`）不变；仅「按发行名解析」的载体改名——
sibling path 取用（`pip install -e ../automation-kit`）照旧可用，但下游
pyproject 里**按旧发行名声明的 pip 依赖会因名字不匹配去包源找旧名而 404**，
三个消费者仓已同日同步改名（slidex 0.16.18、app-dianping、app-damai，
依赖行与 poetry lock 均按新发行名重锁）。

- `pyproject.toml`：发行名 `automation-kit` → `dengyie-automation-kit`，版本 0.6.1。
- `scripts/smoke_installed_package.py`：`DIST_NAME` 与说明文案同步新发行名。
- `automation_runner/yaml_loader.py`：缺 PyYAML 的装配错误提示改指
  `dengyie-automation-kit[yaml]`。
- `.github/workflows/publish.yml`：verify-from-index 两处从包源安装的引用同步；
  trusted publisher 五字段中仅 project 名随发行名变化（`dengyie-automation-kit`，
  2026-12-12 已在 PyPI 注册 pending publisher，见 docs/development.md §10.8）。
- 测试同步：`tests/test_release_metadata.py`、`tests/runner/test_yaml_loader.py`。

## 0.6.0

重启开发三轨（见 `docs/development.md` §12.16）：publish uia2 对等性、provider
运行治理、设备农场最小切入。公共 API 变更：

- `adapters.uia2`：`SUPPORTED_BY` 新增 `uiautomator` composite descriptor by
  （白名单多 kwarg dict，`instance` 位置约束）；快照域操作保持单键 by。
- `automation_core.capabilities`：registry 支持同 capability 多个具名注册
  （未命名注册保持单 provider 语义）；`CapabilityManifest` 新增 `priority`；
  新增 `health.py`（`ProviderHealthBook`/`HealthPolicy`/`HealthSnapshot`，
  注入时钟确定性状态机）；resolver 新增 `peek`/`supported_candidates`/
  `resolve_candidate`/`probe`；executor 改为走查式故障转移（探针通过者依次
  尝试，失败记健康账本，全 open 抛 `CapabilityProviderUnavailableError`）。
- `automation_runner`：`CapabilityPolicy` 新增 `backoff_multiplier`（默认 1.0
  保持固定退避）；runtime 将 workflow metadata 的 `platform` 传入能力解析。
- `scripts/`：新增 `live_parallel_smoke.py`（双设备并行 smoke 编排器，
  默认干跑）；`live_probe_wave2.py` 的 SERIAL 改 `AUTOMATION_UIA2_UDID` env。

真机迭代（2026-11-22 第八批，见总纲 §12.16）：第七批合入后的 review 收尾。

- `adapters.uia2`：`_write_hierarchy` 守卫超时现在记 `_stall_events`
  （`op="dump_artifact"`）——与 `_capture_snapshot` 的 dump stall 观测面
  对齐，`transport.stall_health` 可见 artifact 捕获中的传输卡顿。
- 纯测试/文档收尾：`_dump_kwargs` docstring 精确化（探测点事实）、factory
  穿透测试升级为行为断言、+1 stall 记录回归测试。RPC 隧道卡顿特征化结论
  （延迟非丢数据、拒连=u2 server 冷态自愈）记入总纲，深挖项关闭。

真机迭代（2026-11-22 第七批，见总纲 §12.16）：第六批后最后一条大报文热路径是
`dump_hierarchy`（Settings 页固定 74KB，1/12 概率 >60s 卡顿）。真机实验表明
本 ROM u2.jar 的服务端压缩参数是 no-op、60s 卡顿在 adb transport 层（JSON-RPC
HTTP 隧道同样中招），故本批交付两件低成本接线而非字节削减。

- `adapters.uia2`：`Uia2Session`/`Uia2SessionFactory` 新增可选参数
  `snapshot_dump_compressed`（默认 True）——`_dump_kwargs` 按
  `inspect.signature` 对 dump 做鸭子能力探测，真 u2 `dump_hierarchy` 收到
  `compressed=True`（服务端压缩在支持的 jar 版本上剥冗余属性；本 ROM 上实测
  字节级 no-op、零成本），零 kwarg fake 与 C builtin 保持原调用（既有测试
  零改动）。
- `adapters.uia2`：`_write_hierarchy`（page_source/ui_tree artifact）接入
  `driver_call_timeout` 墙钟守卫（与 `_capture_snapshot` 同款）——卡在传输
  卡顿上的 dump 快速抛 `AdapterArtifactError`，不再死等 ~60s；异常消息契约
  不变，不加重试。

真机迭代（2026-11-21 第六批，见总纲 §12.16）：`app_current` 的 adbutils 内部
fallback 链最多跑 3 条 dumpsys（40KB + 40KB + 140KB）且失败整链重试——140KB
`dumpsys activity top` 是实测卡顿触发器，而受控实验表明 ≤20KB 报文零卡顿。

- `adapters.uia2`：`Uia2Session`/`Uia2SessionFactory` 新增可选参数
  `foreground_shell_query`（默认 True）——`_foreground_app` 优先用设备侧
  `grep` 查前台（`dumpsys window | grep mCurrentFocus`，未命中再
  `dumpsys activity activities | grep ResumedActivity`），响应 <1KB；解析
  口径镜像 adbutils（`ResumedActivity:` 兼容有无 `m` 前缀两种拼法——Redroid
  云机 ROM 上 adbutils 自己的前两步查询恰好都落空，这才是它总是落到 140KB
  `activity top` 的原因）；shell 守卫超时直接降级（不向抖动中的传输投大报文，
  stall 记入 `_stall_events`，`op="app_current_shell"`），其余失败落回既有
  `app_current` 路径。容忍契约不变。
- `scripts/live_probe_composite.py`：`foreground.snapshot_alignment` 的
  live 真值改走 session `_foreground_app`（复用守卫与 stall 统计）；
  `run_probe` 新增可选 `driver_call_timeout` 参数（默认 12.0 不变）。

真机迭代（2026-11-21 三星云机压力深测发现，见总纲 §10.12）：两台三星云机的 adb
TCP 传输对 ≈30KB 以上的 shell 报文有**概率性 ~60s 卡顿**（socket 读超时常量；
Settings 页 dump 固定 74KB，实测 semantic_snapshot 1/12 概率 >60s、app_current
1/8 概率卡 32–60s）。

- `adapters.uia2`：`Uia2Session`/`Uia2SessionFactory` 新增可选参数
  `driver_call_timeout`（默认 12.0s，0 = 禁用保持旧行为）——`_capture_snapshot`
  的每次 dump 与 `_foreground_app` 的 app_current 改走守护线程墙钟上限；卡顿
  调用被放弃后按既有重试预算重试（实测重试一次即恢复），app_current 超时沿用
  容忍契约（跳过前台覆盖校验）。超时事实记入 session `_stall_events`（实例
  属性，公共契约不变）。
- `scripts/live_probe_composite.py`：每项 check 产出 `elapsed_s` 墙钟耗时；
  新增 `transport.stall_health` check（读 `_stall_events`，stall 证据 fail-warn
  不 fail-red）。

真机迭代（2026-11-06 双云测试发现，见总纲 §10.9）：Redroid 云机 `dump_hierarchy`
窗口合并方向不定，overlay-only dump 会蒸馏出"合法但错误窗口"的语义快照。

- `adapters.uia2`：`Uia2Session`/`Uia2SessionFactory` 新增可选参数
  `snapshot_dump_attempts`（默认 3）与 `snapshot_dump_interval`（默认 0.4s）——
  `_capture_snapshot` 现按前台包证据（节点 `package=` 属性或
  `resource-id="{pkg}:"` 前缀）校验每次 dump 并有界重试；`app_current` 不可用时
  跳过校验（容忍契约不变）；重试耗尽优雅降级到最后一次 dump。语义快照/@N ref/
  scroll_into_view 全部受益。
- `scripts/live_probe_composite.py`：新增 `foreground.snapshot_alignment` 硬断言
  （快照元素必须携带前台包 evidence，meta 对比是同义反复）。

真机迭代（2026-11-11 云机复验发现，见总纲 §10.10）：`@N` ref 是**位置**引用——
一份 dump 里发出的 `@3` 在下一份 dump 里可能指向完全不同的节点。

- `adapters.uia2`：ref 陈旧守卫。发出 ref 的快照被记为该 ref 的「签发方」
  （`_issued_snapshot`）；温缓存过期后重解析 ref 时，新 dump 必须仍描述同一个
  节点才放行，否则动作**确定性失败**（`ref @N is stale: ...`），不再静默改指他物。
  同一节点判定：相同 `resource-id` > 相同 role+text 且当前快照内唯一（滚动位移）；
  前台包已变则直接判陈旧（跨应用必然换了节点）。`semantic_snapshot` 与
  `scroll_into_view` 返回的 ref 会把自己设为签发方，observation→action 与
  scroll→tap 流程不受影响。

发布能力与制品验收（见 `docs/development.md` §10.8）。纯发布工具链与测试，运行时行为、
公共接口、report schema v2 与 flow schema v1 均无变化。

- `.github/workflows/publish.yml`：tag `v*` 触发正式发布（PyPI trusted publishing，
  OIDC，无存储 token）；`workflow_dispatch` 支持 TestPyPI 演练；发布后从包源安装并跑
  安装件自证。
- `.github/workflows/ci.yml` 新增 `package` job：构建 wheel → 干净环境安装 → 自证，
  离线验证制品（不依赖 sibling path）。
- `scripts/smoke_installed_package.py`：安装件自证脚本。断言 `automation_core` 来自
  site-packages、版本三方一致、随包资源齐全、console script 可执行、`[yaml]` extra 已
  声明、CLI 与 flow 校验器可用。设计成独立脚本而非 pytest，因为本仓测试套件是仓库绑定
  的（读 pyproject/CHANGELOG/docs），且 `tests/__init__.py` 会让 pytest 把仓库根放进
  `sys.path`，对 wheel 跑套件只会测到源码树。
- `tests/test_release_metadata.py`：版本门禁。pyproject / `automation_core.__version__`
  / CHANGELOG 标题一致，声明的包资源存在，tag 与版本匹配。
- `tests/test_imports.py` 的版本字面量断言改为只断言 `__version__` 非空，精确一致性统一
  由 `tests/test_release_metadata.py` 保证，避免版本号散落多处。

复查（2026-10-19）修掉发布门禁自身的一个假绿并收紧自证：

- `publish.yml` 的 `verify-from-index` 补 `always()`。实测 `needs` 里的依赖被 skip 时，
  依赖方 job 也会被 skip（哪怕它自己的 `if` 为真）；tag 路径上 `publish-testpypi` 恒被
  skip，所以原先这道「发布后从包源装一遍」的最关键验证会在最需要它的时刻静默不执行，
  而 run 仍报成功。
- `scripts/smoke_installed_package.py` 收紧：`automation_runner` 也断言来自 site-packages；
  CLI 子进程固定 cwd（`python -m` 会把 cwd 放进 `sys.path`，从仓库根跑时会导入源码树）；
  console script 改为真的执行 `automation-runner --version`；`yaml` extra 增加「真能解析
  最小 YAML 流」的功能检查（缺 PyYAML 明确失败而非静默跳过）；flow 校验器增加反向对照
  （必须拒绝非法流）。
- `ci.yml` 的 `package` job 改为 `pip install "<wheel>[yaml]"`，让 pip 真正消费 extra
  元数据（原先是手工补装 pyyaml，会掩盖 extra 声明错误）。
- `tests/test_release_metadata.py` 新增三个门禁测试：tag 门禁确实读 `GITHUB_REF_*` 且会因
  错误 tag 失败；`verify-from-index` 的 `if` 必须带 `always()`；所有 workflow 调用冒烟时
  必须传期望版本（漏传等于版本门禁不存在）。
- 制品矩阵补上 sdist 腿：发布上传 sdist + wheel 两种制品，但原先只有 wheel 被安装过。
  `ci.yml` 的 `package` job 改为 `artifact: [wheel, sdist]` 矩阵（构建步骤不能加 `--wheel`）；
  `verify-from-index` 增加 `--no-binary automation-kit` + 独立 venv 的源码构建腿（共用
  解释器时 pip 判定「已满足」而不构建，这条腿会沦为空跑）。实测当前 `0.5.0` sdist 本身
  无问题（tarball 含 4 个声明资源、干净 venv 安装成功并由声明带出 pyyaml、自证 8 项全 ok），
  补的是「每次 push 都会检查」这件事；两条不变量由
  `test_ci_package_job_installs_both_artifact_kinds` 与
  `test_verify_job_installs_published_sdist_too` 钉住。
- 发布定位澄清（文档，无代码行为变更）：核实消费侧真实取用方式后确认——本地与四仓 CI
  一律 sibling 检出 + `pip install -e ../automation-kit`，pyproject 里的
  `automation-kit>=0.5.0,<0.6.0` 从未被任何包源解析。故**上架包源是可选动作、不是缺口**：
  `v0.5.0` 作为仓库内版本基线属既定状态（tag 已打在发布基线上）。`docs/development.md`
  §10.8（PyPI 配置标为可选）、§11.3 阶段 3（从交付要求降级为可选，含核实依据）、§14 第 8 条
  同步更新；publish 机制与 `package` 门禁保留，需要对外分发时配好凭据走一次 tag 即可。

## 0.5.0

发布准备完成于 2026-10-18，验证基线见 `docs/development.md` §10.6。

新增（additive，无破坏性变更）：

- `adapters.uia2`：uiautomator2 Android adapter（`Uia2Session`/`Uia2Element`/
  `Uia2SessionFactory`、`by` 词表、`screenshot`/`page_source` artifact）；语义快照
  `semantic_snapshot`、`scroll_into_view`（含 `settle`）、`press_back`/`press_home`
  与 `@N` ref 选择器随演进波 2 一并交付。
- `automation_core.observations`：`ScreenBounds`/`ScreenElement`/`ScreenSnapshot`。
- `adapters.phone_playwright`：`semantic_snapshot` 动作 data 由 markdown 字符串改为
  dict（`to_dict` 结构 + `markdown` 键）。
- `WorkflowStep.artifact(..., capture_on="always"|"failure")`：声明式失败捕获；
  省略参数时行为与历史完全一致。
- CLI 新增子命令 `run-yaml`（YAML 声明式流，flow schema v1，`${param.*}`/`${env.*}`
  插值）与 `report-view`（单文件离线 HTML 报告）。
- `automation_runner.viewer`：prepared artifacts 新增 `text_content` 字段；
  `.md/.json/.txt/.xml` artifact 由 `linked` 改为内嵌 `embedded`。
- 可选依赖 extra `automation-kit[yaml]`（PyYAML）。

未变更：`WorkflowStatus`/`StepStatus` 取值、report schema v2、flow schema v1、
`report-schema-v1.json` 继续冻结。

配套：app 仓依赖范围同步为 `automation-kit>=0.5.0,<0.6.0`。

## 0.4.0

2026-09-03（本文件自 0.5.0 起维护，此条依据 `docs/development.md` §10.4 回填）。

- runtime 模型收口：`ExecutionContext`/`ExecutionFailure`/step result 模型、
  Provider V2 单一异步入口、`WorkflowRuntime`、runtime-owned `ReportCollector` 与
  report schema v2 成为唯一路径；legacy `ManagedWorkflow`/`LegacyWorkflowResult`/
  `run_workflow_steps`/`WorkflowRunner`/task runner/action batch/`RunState`/task event
  模型删除，CLI 与 examples 只产出 report schema v2。
