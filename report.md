# 数据标注 Agent 与 Benchmark 复现规格（REPRODUCTION_SPEC）

> 版本：v1.0（依据 2026-12-23 当前工作区源码写成；所有时间均为北京时间/CST）
>
> 读者：只能看到本文件、看不到源码的实现者。目标是按本文从零重建以下两部分并可验证：
> 1. `custom-agents/`：运行在 DeepSeek Harness（dsh `0.3.0-rc.1`）上的「数据标注智能体」——1 个 Agent Preset + 7 个技能 + 3 个 dsh 插件 + 多用户部署脚本；
> 2. `annotation-agent-benchmarks/benchmark25/`：评测该 Agent 的无人值守 benchmark（驱动、场景矩阵、注入、评分、报告、离线测试）。
>
> **不在重写范围**：`deepseek-harness/` 框架本体（作为外部依赖，按 §2 的插件面使用）；`train_console` 训练服务（外部 HTTP 服务，仅按客户端契约对接）；各类数据集图片与 GT（运行资产）。

---

## 0. 阅读约定与事实源优先级

### 0.1 事实源优先级

文档内多处出现“文档口径”与“实现口径”不一致的历史残留。发生冲突时按以下优先级判定，本规格已按此优先级写成：

1. 运行时代码：`plugins/dsh-ui-workflow/src/**/*.ts(x)`、`plugins/dsh-workspace-scope/src/index.ts`、`benchmark25/evaluation/*.py`、`benchmark25/bench_driver/driver.mjs`、`benchmark25/scenario_matrix.json`、`benchmark25/evaluation/config.json`；
2. Python 模板与测试：`plugins/dsh-preset-annotation/skills/*/templates/*.py`、`plugins/*/tests/`、`benchmark25/tests/`；
3. 契约文档：`skills/annotation-contract/references/artifact_contracts.md`（产物格式唯一权威）；
4. 技能正文 `SKILL.md`、preset persona、各 README（可能滞后）。

已确认的旧口径（**不得照抄**）：
- README 旧称会话投影 7 个——实际注册 8 个（§6.3）。
- README/旧驱动注释提到 `request_annotation` / `annotation-gate` / `[批注答复]` / `[批注跳过]`——现行 Agent **没有批注门**，这些只是 driver 的 legacy 兼容通道（§8.3.5）。
- benchmark 旧称 E1–E4 或 E1–E5——实际为 E1–E6 计分（权重 26/24/16/14/10/10）+ E7 可靠性独立展示（§8.5）。
- 旧称“批注门守卫 `gate-guard`”承担等待互斥——现为 `wait-guard` 插件（§6.5.2）。
- 旧称“会话内多用户共用一个 `.dsh`”——现为一人一进程一 `DSH_HOME`（§3）。

### 0.2 凭据与敏感信息纪律

仓库中以下位置含明文凭据/内网地址，**复现产物一律使用占位符，不得把真实值写入任何交付物或日志**：
- `deploy/profile-template/cordis.patch.yml`：`trainToken`、provider `apiKeyEnv` 指向的环境变量、内网 `baseURL`；
- `prepare_data/README.md`：旧 SSH 主机与口令；
- 运行态 `users/<name>/.token`、`.passwd`、`.sso`、`users/.gate-secret`、`workspace/.../.dsh/env.local`（模型 API key）。

本规格中出现的占位符：`<TRAIN_TOKEN>`、`<PROVIDER_API_KEY>`、`<PROVIDER_BASE_URL>`、`<NODE_IP>:<PUBLIC_PORT>`。

### 0.3 术语

| 术语 | 含义 |
|---|---|
| dsh / harness | DeepSeek Harness，插件宿主与 Web 应用框架 |
| preset | dsh Agent Preset（`annotation-agent` 主预设、`auto-annotate` 子代理预设） |
| host 半 / client 半 | 插件在 Node 宿主进程 / 浏览器中分别加载的部分 |
| 会话目录 | `<workspace>/.annotator/<sessionid>/`，一个标注会话的全部产物 |
| 投影（projection） | 由会话持久事件 fold 出来的只读状态单元，前端通过会话投影读取 |
| 标记报文 | 以 `[需求]`、`[标注方式]`、`[标注完成]` 等行首标记开头的 user 消息，是面板→Agent 的唯一机器协议 |
| CBO JSON | 标注平台导出的 cereal/calib 结构，`input/annotations-raw/*.json` 的唯一交付形态 |
| 统一中间格式 | `runs/run-NNN/annotations.jsonl`（每行一图） |
| GT 快线 | 会话开始时已有全量 GT 时的捷径流程（跳过 P1e/P1f） |
| case / trace / run | benchmark 的单个测试样本 / 单次执行记录 JSON / 一组执行的输出目录 |

---

## 1. 系统总览

### 1.1 产品目标

「数据标注智能体」面向不懂多模态训练的用户：用户只提供原始图片和一个业务想法，Agent 在 4 个阶段内把它变成可直接用于 ms-swift 多模态 SFT 训练的语料：

```
P1 需求沟通 → P2 视觉标注 → P3 质检 → P4 多模态语料合成
```

- **P1**：需求填写 → 接入（带完整数据集才勘察）→ 标签共建/建模 → **方案确认【确认点 1】** → 试标 → **试标确认【确认点 2】** → 指南与合成代码（回执式交付）。
- **P2**：二选一标注分支——`agent_in_loop`「智能标注 + 人工核验」（Agent 派发子代理按指南预标注）或 `human_only`「标注团队人工标注」（用户交回 zip/散 JSON）；两条分支产物同为 `input/annotations-raw/*.json`，经标注面板人工核对后发 `[标注完成]` 进入 P3。
- **P3**：用户在面板选质检档位（快速/抽样/全量），规则质检 + 视觉分批质检，生成并 present `qa/qa-report.md`，随后直接 `set_stage(P4)`；**没有“是否接受质检结论”确认点**。
- **P4**：Agent 将 spec 原地封板为 `confirmed`，复制并运行 `corpus_synthesis` 产出 `export/train.json`/`export/test.json`、`export/README.md`、可选 `export/supplement.json`；**发布到训练服务是用户在面板上点的动作，Agent 不发布、没有发布工具**。

### 1.2 仓库布局

```
/data1/Agent-custom-20261121/
├── REPRODUCTION_SPEC.md            ← 本文件
├── custom-agents/                  ← 被复现的 Agent 侧代码根（git 仓）
│   ├── AGENTS.md                   ← 开发/部署不变式总表
│   ├── deploy/                     ← 多用户部署
│   │   ├── README.md
│   │   ├── router.mjs              ← 前缀反代（零依赖）
│   │   ├── router-guard.sh         ← router 看护
│   │   ├── public-endpoint.sh      ← 对外地址发现
│   │   ├── dsh-user.sh             ← provision/start/stop/restart/status/token/list/setpasswd/nopasswd
│   │   ├── start-agent.sh          ← 一键：router+看护+训推控制台+所有用户+自检
│   │   ├── migrate-legacy.sh       ← 旧单实例 .dsh 迁给某用户
│   │   └── profile-template/       ← 每用户 profile 模板
│   │       ├── package.json        ← bundles + link: 依赖
│   │       ├── pnpm-workspace.yaml
│   │       └── cordis.patch.yml    ← 禁用 ui-layout、provider、trustedHosts、workspace-scope、ui-workflow
│   └── plugins/
│       ├── dsh-ui-workflow/        ← 核心插件（host 路由 + 8 投影 + 工具 + 客户端 UI + 文件围栏）
│       │   ├── cordis.patch.yml    ← bundle patch：插入 ui-workflow 全局行 + 配置默认值
│       │   ├── package.json        ← exports 表（多入口）
│       │   ├── tsdown.config.ts / tsconfig.json / vitest.config.ts
│       │   ├── scripts/link-test-deps.ps1
│       │   ├── TESTING.md
│       │   ├── src/
│       │   │   ├── index.ts                ← 全局入口：注册 /api/workflow/{workbench,training,ref-limits}
│       │   │   ├── workbench-host.ts       ← 标注面板 host 路由与审计/历史/基线/乐观锁
│       │   │   ├── training-host.ts        ← 训练服务代理 + SSO 签票
│       │   │   ├── train-publish-core.ts   ← 发布响应折叠
│       │   │   ├── ref-limits-host.ts      ← 参照图坐标换算限额路由
│       │   │   ├── session.ts              ← 8 个会话投影
│       │   │   ├── stage-core.ts / stage.ts        ← set_stage 工具 + phases fold
│       │   │   ├── confirm-core.ts / confirm.ts    ← confirm_understanding 工具 + understanding fold
│       │   │   ├── question-lint-core.ts / question-lint.ts ← ask_user_question 守卫
│       │   │   ├── wait-guard.ts           ← 等待通道互斥
│       │   │   ├── present-guard-core.ts / present-guard.ts ← present 图片阶段闸门
│       │   │   ├── annotate-core.ts        ← [批注自发] 解析
│       │   │   ├── request-core.ts / supplement-core.ts ← 报文解析
│       │   │   ├── scope.ts                ← 文件访问围栏（ctx.tools.guard）
│       │   │   ├── session-init.ts         ← 会话骨架预建
│       │   │   ├── vars.ts                 ← {{sessionid}} 模板变量
│       │   │   ├── glossary.ts             ← 用户可见术语表 + 用户亲笔豁免
│       │   │   ├── audit-chain.ts          ← 审计哈希链
│       │   │   ├── ref-projection.ts       ← 参照图坐标换算投影
│       │   │   ├── workbench-scope.ts      ← 面板 scope/round 解析
│       │   │   ├── gate-core.ts            ← 仅剩路径工具函数
│       │   │   ├── frame/                  ← 三栏框架（AppFrame、columns、stores、service、workbench-tab、panel-face…）
│       │   │   └── client/                 ← 浏览器半（WorkflowPanel、workbench-panel、pipeline、workbench-state、workbench-net、
│       │   │                                  labeling-stage、gate、tab-landing、train-entry、qa-report、locales、wf-root…）
│       │   └── tests/                      ← vitest 纯逻辑单测（*.spec.ts / *.spec.tsx）
│       ├── dsh-preset-annotation/  ← preset 声明 + 7 技能 + Python 模板 + pytest 测试
│       │   ├── package.json         ← dsh.bundle.patch → presets/annotation-agent.patch.yml
│       │   ├── presets/annotation-agent.patch.yml  ← 主/子预设、persona、工具行、技能目录
│       │   ├── skills/
│       │   │   ├── annotation-contract/  ← 契约 references + _common.py/gen_index.py/overlay.py/pixel.py
│       │   │   ├── annotation-schema/    ← P1 建模 references + p1.py 等模板 + 标注指南模板.md
│       │   │   ├── annotation-ask/       ← 提问/确认/对外措辞规范（仅 SKILL.md）
│       │   │   ├── annotation-mark/      ← 自检/裁图 + crop_region.py
│       │   │   ├── annotation-auto/      ← 智能标注子代理派发
│       │   │   ├── annotation-review/    ← P3 质检 + run_qa.py/qa_shards.py/apply_dataset.py
│       │   │   └── corpus-build/         ← P4 合成 + corpus_synthesis.py/pipeline_*.py/convert_gt.py/trial_to_cbo.py/gen_field_map.py
│       │   └── tests/               ← pytest（30+ 文件，见 §12）
│       └── dsh-workspace-scope/    ← 工作区选择围栏（browse-only 根、只读 extraRoots）
├── annotation-agent-benchmarks/benchmark25/   ← benchmark
│   ├── README.md / MATRIX_AND_AUTOMATION.md / VERSIONS.md
│   ├── scenario_matrix.json         ← 场景/粒度/结构 N/A 唯一事实源
│   ├── evaluation/                  ← config.json、registry.py、metrics.py、score.py、evaluate.py、trajectory.py、
│   │                                  discipline.py、plan.py、consistency.py、corpus.py、labels.py、scenarios.py、
│   │                                  cross_scenario.py、metric_discrimination.py、prune.py、core.py
│   ├── bench_driver/                ← driver.mjs、answerer.js、image.js、README.md
│   ├── prepare_data/                ← 数据准备脚本（bench_cfg.json/expected_cfg.json 等）
│   ├── answer_policy.<scenario>.json
│   ├── run_all.py / all.py / orchestration.py / compare.py / audit_assets.py / check_export_contract.py /
│   │   make_matrix_xlsx.py / usermatrix.py / p1_plan_probe.py
│   ├── tests/                       ← pytest + verify_injection.mjs
│   ├── audit/                       ← 资产审计输出（generated）
│   └── runs/                        ← 运行输出（generated）
├── deepseek-harness/                ← 外部：框架源码（提供 dsh CLI、插件 API、client 包）
├── node-v24.22.3-linux-x64.tar.xz  ← Node 24.22.3 离线包
├── users/<name>/                    ← 运行态：每用户 .dsh/.port/.dsh.log/.token/.passwd/.sso
├── workspace/users/<name>/<ws>/     ← 运行态：每用户可写工作区；标注会话目录在其下
└── router.log / router-guard.log
```

### 1.3 版本与运行环境

| 组件 | 版本/要求 |
|---|---|
| Node.js | 24.x（当前 24.22.3）；shell 用 bash |
| dsh | `0.3.0-rc.1`（`deepseek-harness-dsh-v0.3.0-rc.1.zip`）；`DeepSeek-V4.1-Flash` 模型，provider `hikvison` |
| React | 19.3（client 半只用宿主注入的 React 实例；`dsh-ui-workflow` peerDependency `react ^19.3.1`） |
| TypeScript / tsdown | tsc 6.0.x，tsdown 0.22.x（复用 harness 的 `node_modules/.bin/{tsc,tsdown,vitest}`） |
| Python | 3.10+；模板用标准库 + Pillow(PIL) + opencv-python(`cv2`)（`import cv2` 用于 overlay/crop，PIL 用于字体与写图）；测试用 pytest |
| 构建 | 每个插件目录 `tsc --noEmit -p tsconfig.json` + `tsdown`（产出 `lib/`，**服务器加载 `lib/`，改 `src/` 必须重建**） |

### 1.4 运行时拓扑

```
浏览器
  │  http://<NODE_IP>:<PUBLIC_PORT>/u/<name>/[?token=…]
  ▼
deploy/router.mjs   监听 0.0.0.0:25（FORWARD_PORT）
  │  校验 /u/<name>/ 前缀、登录 Cookie（scrypt .passwd）或 ?token=；剥前缀、透传 Host/Upgrade、改写 Set-Cookie Path
  ▼
dsh web（每用户一进程）127.0.0.1:3201+
  │  DSH_HOME=<DEPLOY_ROOT>/users/<name>/.dsh
  │  profile=web：bundles = dsh-base, dsh-web-app, dsh-ui-workflow, dsh-preset-annotation,
  │                dsh-workspace-scope, dsh-experimental-auto-review
  │  工作区根 = <DEPLOY_ROOT>/workspace/users/<name>/（workspace-scope root，可写）
  │  共享素材根 = extraRoots（只读）
  │
  ├─ host 插件：dsh-ui-workflow（. 全局入口 → /api/workflow/*；/session、/vars、/scope、/stage、/confirm、
  │             /question-lint、/wait-guard、/present-guard、/present-guard-core、/session-init、/training-host）
  ├─ host 插件：dsh-workspace-scope（工作区选择器围栏）
  ├─ preset：annotation-agent（主）、auto-annotate（子代理）
  └─ 外部：训练服务（train_console，http://127.0.0.1:26）；模型 provider（<PROVIDER_BASE_URL>）
```

### 1.5 数据流总图（会话目录）

```
<workspace>/.annotator/<sessionid>/
├── input/images/            数据集原图（只读复制进来；Agent 永不改原图）
├── input/references/        P1 参照图（用户上传/画框）
├── input/annotations-raw/   标注真值（P2 起；每图同名 CBO JSON；可含 zip；任意子目录）
├── input/cbo-examples/      P1h 的格式示例（面板按 stem 排除，不参与真值）
├── input/trial-raw/         P1f 试标可编辑真值（每图 CBO JSON）
├── specs/                   requirement.json、decisions.md、标注指南.md、label_confirm.json、requirement_survey.json…
├── runs/run-NNN/            annotations.jsonl、trial-records.json、preview/<stem>.trial.jpg、qa 分片…
├── qa/                      qa-report.json、qa-report.md、overlay/、qa-shards/、reviews.json
├── export/                  train.json/test.json（或 data.json）、README.md、supplement.json、images/（增广图）
├── presented/<YYYYMMDD-HHMMSSsss>/…  present 的不可变快照
├── synthesis/               多模态语料合成代码.vN.md、corpus_synthesis.vN.py（P4 复制运行）
└── workbench/               面板私有（Agent 不直接写）：baseline/、trial-baseline/<run>/、audit-0001.jsonl（4 位序号分段）、
                             history/<NNNNNN>/<相对路径>、scope.json
```

预建骨架（`session-init`，只建 11 个目录、不建文件、不含 `workbench/`）：
`input/images`、`input/references`、`input/annotations-raw`、`input/cbo-examples`、`input/trial-raw`、`specs`、`runs`、`qa`、`export`、`presented`、`synthesis`。

---

## 2. 外部依赖：dsh 0.3.0-rc.1 插件面

实现者**不要重写 dsh 框架**，只需知道并正确使用以下能力（签名以 `deepseek-harness/` 为准）：

### 2.1 Node 插件模块

- 插件是 ESM 包，`package.json` 的 `exports` 暴露多个入口（见 §6.1）。入口导出：
  - `export const inject = [...]` / `export const Config = {...}`（手写 Standard Schema：`{'~standard': {version:1, vendor, validate(value)}}`）；
  - `export function apply(ctx, config)`：Cordis 插件入口。`ctx.inject(['service', …], cb)` 做可选依赖注入；`ctx.get('name')` 读服务；`ctx.effect(fn, label)` 注册随卸载清理的副作用；`ctx.on(event, fn)` 订阅；`ctx.reflect.provide(name, impl)` 提供服务。
- **模型可见工具**：插件通过工具注册 API 声明工具（如 `set_stage`、`confirm_understanding`）；`ctx.tools.guard` 注册**同步、单调、只能拒绝**的工具调用守卫（可改写/拒绝参数，如 scope、question-lint、present-guard、wait-guard）。
- **事件与投影**：插件用 `appendPluginRecord`（或等价 API）向会话日志追加自定义事件（type 形如 `plugin:<plugin>/<kind>`）；会话投影单元声明 `{ key, stateSchema, init(), apply(state,event), wire:{viewSchema,view(state)}, stateVersion }`（契约详见 §6.3）。框架持久化事件并在重放时用缓存 + `stateVersion` 失效。
- **Agent 生命周期事件**：`agent/created`（串行，抛错会 veto 会话创建）、`agent/pre-step`（waterfall，`await next()`；`kind === 'enter'` 表示本步真正开始）、`user/message`、`turn/end` 等可在会话作用域/宿主订阅。
- **HTTP 路由**：`ctx.inject(['connection','fs','agents'], ({connection, fs, agents}) => …)`；`connection.fetch.register({path, methods, requestBody:'buffered'|'streaming', fetch(request): Promise<Response>})` 返回卸载函数。Web 层对 `/api` 有 Host 信任栅栏（`connection.trustedHosts`）。
- **Agent 作用域挂载**：`presets.mount` 按 preset 的 `plugins` 行把插件（如 `dsh-ui-workflow/scope`、`session-init`、`vars`）挂进每个 agent 的 scope；父子代理各自持有守卫。
- **文件系统服务** `ctx.fs` 与 **agents 服务** `ctx.agents`、可选 `sessionPersistence`：面板 host 通过它们读会话 header、解析 cwd、读写文件（用法见 §6.7.1）。

### 2.2 浏览器插件模块

- `package.json` 的 `dsh.client = {platform:'web', inject:[…client 包名…]}` 声明 client 半入口 `./client`。client bundle 把 `@deepseek-ai/*` 全部 external，只允许值导入带 `dsh.client` 的插件包；**禁止值导入纯工具包**。`dsh.client.inject` 列出需要的客户端服务包名。
- `apply(ctx)`（client 半）可用：`ctx.get('sessions'|'conversation'|'fileUpload'|'theme'|'locale'|'userQuestionPanels'|'layout')`、`ctx.slots`（`inject(key, cb)`、`register(options, component)`、`entries(key)`、`provideRoot(contribution)`、`subscribe(key, listener)`）、`ctx.reflect.provide`、`ctx.effect`、`ctx.on`。
- 槽位（slot）：`root` 槽由 shell 唯一渲染；槽可声明 `children` 形成子槽；`main` 为 keyed 槽（`entryKey` 选择占用者），`sidebar/rightbar/workflow.side.preview` 为 single，`shell.overlay` 为 list。标准 props 由槽运行时注入（`useStore`、`renderSlot`、`useSessions`、`useSessionStatus`、`t`、hooks）。
- 交付给模型可见的内容约束：**模型可见 ⟺ 已写入会话日志**（前端不能只把状态放内存）。

### 2.3 多入口导出（`dsh-ui-workflow/package.json#exports`）

`.→lib/index.js`、`./session`、`./vars`、`./scope`、`./gate-core`、`./annotate-core`、`./wait-guard`、`./question-lint`、`./present-guard`、`./present-guard-core`、`./question-lint-core`、`./confirm`、`./confirm-core`、`./stage`、`./stage-core`、`./session-init`、`./train-publish-core`、`./training-host`、`./client`、`./package.json`；`main: lib/index.js`，`dsh.bundle.patch: ./cordis.patch.yml`。

`dsh-ui-workflow/cordis.patch.yml`：**只插入一行** `id: ui-workflow, name: 'dsh-ui-workflow'` 带全部默认配置（`sessionDirName: .annotator`、`maxFileBytes: 2097152`、`maxFilesPerSave: 200`、`auditSegmentLines: 5000`、`historyKeep: 100`、`trainBaseUrl: http://127.0.0.1:26`、`trainToken: ''`、`trainTimeoutMs: 2500`、`trainPublishTimeoutMs: 120000`）。禁止再加第二行同名插件（路由重复注册会抛错）。

---

## 3. 部署、Profile 与多用户

### 3.1 为什么一人一进程

`dsh web` 单租户：一个进程一份 `DSH_HOME`（会话、storage、attachments、cookie secret）。多人共享会互见会话。故：**一人一进程 + 独立 `DSH_HOME`**，外层由 `router.mjs` 按 `/u/<name>/` 分流。

### 3.2 Profile 模板（`deploy/profile-template/`）

`package.json` 要点：
```json
{
  "name": "dsh-profile-web", "private": true,
  "dependencies": {
    "dsh-ui-workflow": "link:<REPO>/plugins/dsh-ui-workflow",
    "dsh-preset-annotation": "link:<REPO>/plugins/dsh-preset-annotation",
    "dsh-workspace-scope": "link:<REPO>/plugins/dsh-workspace-scope"
  },
  "dsh": { "profile": { "bundles": ["@deepseek-ai/dsh-base","@deepseek-ai/dsh-web-app",
    "dsh-ui-workflow","dsh-preset-annotation","dsh-workspace-scope","@deepseek-ai/dsh-experimental-auto-review"],
    "patchReload": "live" } }
}
```
（模板里 link 路径为相对 `$DSH_HOME/profiles/web` → 仓库的 `../../../../../custom-agents/plugins/...`，provision 时按实际位置生成；`node_modules/` 下的三个同名条目是 provision 建的 soft link，不是 pnpm 安装产物。）

`cordis.patch.yml` 行清单（值中凭据用占位符）：

| 行 id | 作用 |
|---|---|
| `agent-preset-registry` | `default: standard, selectedDefault: standard`（用户新建会话时自行选「数据标注智能体」） |
| `ui-layout` | `disabled: true`（**必须**：其 `root` 槽与 ui-workflow 自定义框架冲突） |
| `ui-settings-general` | `welcomeNoticeVersion` |
| `llm-pi-ai` | `providers`：`hikvison`（`apiKeyEnv:<PROVIDER_API_KEY>`、`api: openai-completions`、`baseURL: <PROVIDER_BASE_URL>`，模型含 `GLM-5.3-Flash`、`Qwen3.8-27B`、`gemma-4-31B-it`、`DeepSeek-V4.1-Flash`（input text+image，contextWindow 512000）等）等 |
| `agent-default-model` | `provider: hikvison, model: DeepSeek-V4.1-Flash` |
| `subagent-model-selection-settings` | 允许子代理选择的模型列表 |
| `subagent` | `maxDepth: 3` |
| `connection` | `inject: [webStartup]`；`trustedHosts: !!js ctx.webStartup.trustedHosts`（**禁止写死 IP/端口**，否则整体覆盖命令行 `--trusted-host` → /api 与 WebSocket 全 403） |
| `workspace-scope` | `root: __WORKSPACE_ROOT__`、`extraRoots: __SHARED_ROOTS__`（provision 填入该用户工作区与只读共享根） |
| `ui-workflow` | `trainBaseUrl`、`trainToken: <TRAIN_TOKEN>`、`trainTimeoutMs`、`trainPublishTimeoutMs`（由部署脚本维护，见 3.4） |
| `ui-theme` | `preference: dark` |

### 3.3 `router.mjs`（零依赖反代）

- 环境变量：`LISTEN_HOST`（默认 `0.0.0.0`）、`FORWARD_PORT`（默认 `25`）、`USERS_DIR`（默认 `<DEPLOY_ROOT>/users`）、`GATE_AGE_SECONDS`（登录票据有效期，默认 30 天）。
- 路由：`/u/<name>/…` → 读 `users/<name>/.port`，反代到 `127.0.0.1:<port>`，剥掉 `/u/<name>` 前缀；透传 `Host` 与 `Upgrade`（WebSocket `/api/remote.mux`）；改写 `Set-Cookie` 的 `Path=/u/<name>/`。
- 鉴权：用户名白名单 `VALID_NAME = /^[A-Za-z0-9_-]+$/`；`users/<name>/.passwd` 存 scrypt 口令（格式见 3.4）；未登录访问 `/u/<name>/` 返回登录页，POST 口令后下发带 HMAC 签名的 Cookie（使用 `users/.gate-secret`，`GATE_AGE_SECONDS`）；也接受 `?token=<users/<name>/.token>`（脚本打印的自助链接），成功后可换 Cookie。
- 额外：静态资源与 `api` 请求同前缀；`/healthz` 健康检查；未知用户 404。

### 3.4 `dsh-user.sh` 子命令

环境：`DEPLOY_DIR`（脚本目录）、`REPO=$DEPLOY_DIR/..`、`BASE=${DEPLOY_ROOT:-/data1/26q4/annotation-agent}`（**旧默认根**，当前部署需 `DEPLOY_ROOT=/data1/Agent-custom-20261121`）。

| 子命令 | 行为 |
|---|---|
| `provision <name> [--workspace-root <dir>]` | 校验用户名；分配空闲端口（从 3201 起，扫 `.port` 去重）；建 `users/<name>/{.dsh,workspace}`；若 `.dsh/profiles/web/cordis.patch.yml` 不存在则铺模板并填 `__WORKSPACE_ROOT__`（默认 `workspace/users/<name>`）与 `__SHARED_ROOTS__`；写 `.port`；建 `node_modules` soft link；建 `.passwd`/`.sso`/`.token`（随机）0600；建 `workspace/users/<name>/` |
| `start <name>` | 启动前幂等校正 profile（trustedHosts 继承、模型行、凭据文件权限、三个 workflow 插件 bundle 行、共享根）；解析对外地址（`public-endpoint.sh`，或 `PUBLIC_HOST`）；检查端口；以 `DSH_HOME=users/<name>/.dsh`、`DSH_PERMISSION_MODE`、`--host 127.0.0.1 --port <p> --trusted-host <PUBLIC_HOST> --public-url http://<PUBLIC_HOST>/u/<name>` 后台起 `dsh web`；等待日志出现 token 写 `.token` |
| `stop/restart/status/list/token/setpasswd/nopasswd` | 对应进程管理与信息展示；`status` 输出每人端口与访问地址（含 token 链接说明） |

口令文件 `.passwd`：每行 `用户名:scrypt$<salt_hex>$<hash_hex>`（由 `setpasswd` 生成，0600；`nopasswd` 删除口令行）。`users/<name>/.sso`：32 字节随机 hex，供 host 签 SSO 票（§6.8.1）。`users/.gate-secret`：router Cookie HMAC 密钥（首次生成，0600）。

### 3.5 `start-agent.sh`

- 解析参数：`--no-users`、`--no-train`、`--restart`；环境：`DEPLOY_ROOT`、`TRAIN_CONSOLE_DIR`（默认 `/data1/tools/train_console`）、`TRAIN_CONSOLE_GPUS`（默认 `0,1`）。
- 流程：`public-endpoint.sh 25` 得 `PUBLIC_HOST`（失败退出）→ 起 `router.mjs`（后台，日志 `router.log`）→ 起 `router-guard.sh`（每 10s 探活）→ 清掉 `PUBLIC_HOST` 后调用控制台 `scripts/start.sh`（幂等分支先于端口预检；`--no-train` 跳过；控制台用 `-i 0,1` 收窄 GPU）→ 对每个 `users/*` 调 `dsh-user.sh start/restart` → 自检并打印每人地址与控制台地址。

### 3.6 其他脚本

- `router-guard.sh`：无限循环每 10 秒检查 router 进程存活，掉线即拉起。
- `public-endpoint.sh [port]`：调平台 CLI（`ai-genesis-cli train task-network get`）解析 `<NODE_IP>:<外部端口>`；可用 `PUBLIC_HOST` 覆盖。
- `migrate-legacy.sh <name>`：停旧单实例（3080 与 `tcp-forward.mjs`）；把 `$BASE/.dsh` 整份移为 `users/<name>/.dsh`；重新生成 profile；把老工作区加进只读 `extraRoots`；部署级 `env.local`（模型 key）留在 `$BASE` 不被某用户独占。

### 3.7 部署验收

```bash
export DEPLOY_ROOT=/data1/Agent-custom-20261121
./custom-agents/deploy/dsh-user.sh list
./custom-agents/deploy/start-agent.sh --no-train   # 无训推控制台时
./custom-agents/deploy/dsh-user.sh status
# 浏览器访问 http://<NODE_IP>:<PUBLIC_PORT>/u/<name>/ → 新建会话选「数据标注智能体」
```

---
## 4. Agent Preset、Persona、技能与消息协议

### 4.1 `dsh-preset-annotation` 包与预设声明

- `package.json`：`name: dsh-preset-annotation`，`dsh.bundle.patch: ./presets/annotation-agent.patch.yml`，`files: [presets/…, skills/**/*]`。
- `presets/annotation-agent.patch.yml` 是 bundle 的唯一 patch 层，包含两个 `- insert:` 块，各声明一个 `@deepseek-ai/dsh-agent-preset`：
  - `preset-annotation-agent`：`id: annotation-agent`、`name: 数据标注智能体`、`description: 自动化生成可训练的多模态 SFT 标注语料`、`order: 10`；
  - `preset-auto-annotate`：`id: auto-annotate`、`name: 智能标注执行子代理（内部，勿选）`、`order: 20`。
- **persona 是 YAML `|-` 块，缩进必须整体一致**（掉级会让整层 YAML 非法）；修改后用 harness 的 js-yaml（注册 `!!js` tag）校验。`!!js` 表达式只用于按 `process.platform` 切换 bash/pwsh、用包解析定位 `skills/` 与 `attachments/v1`。

#### 4.1.1 主预设 `annotation-agent` 的插件行

| 行 id | 作用/关键配置 |
|---|---|
| `persona`（`@deepseek-ai/dsh-persona`） | `prefix` 为完整 persona（§4.2）；`suffix` 声明工作目录约定：所有产物放 `.annotator/{{sessionid}}/`，**每个会话独占目录**，不读写其它会话目录；输入图片唯一来源是本会话用户交付的图片，只读复制进 `input/images/`。`{{sessionid}}` 必须被真正引用（不得残留字面 `<sessionid>`） |
| `agent-instructions` | `maxBytes: 65536` |
| `ui-workflow-vars`（`dsh-ui-workflow/vars`） | 注册模板变量 `{{sessionid}}` 等 |
| `ui-workflow-session-init`（`dsh-ui-workflow/session-init`） | `sessionDirName: .annotator`；预建 11 目录（§6.5.5） |
| `ui-workflow-scope`（`dsh-ui-workflow/scope`） | 文件围栏；`extraReadRoots: [<DSH_HOME>/attachments/v1, <dsh-preset-annotation 包>/skills]` |
| `tool-bash` / `tool-pwsh` | 按平台二选一启用 |
| `tool-fs`、`tool-fs-search`（`sampleOverCapGlobResults:false`）、`tool-jobs` | 文件读写/检索/后台任务 |
| `skill-filesystem`（`customSkillDirs: [<包>/skills]`）+ `tool-skill` | 以包解析定位 7 个技能（与仓库位置无关） |
| `command-goal`、`tool-goal` | 目标工具 |
| `planning` 组（`plan-mode`） | 仅列工具面，不启用项目式 plan 约束生效于业务 |
| `compaction` 组（`compaction-basic`、`command-compact`、`tool-result-pruner`: thresholdChars 8192/head 4096/tail 1024） | 上下文压缩 |
| `delegation` 组 | `tool-subagent-control`、`tool-subagent`（spawn，`modelSelection:true, modelDiscovery:true`）、`tool-subagent-fork`（fork，`subagent_fork`）、**`tool-auto-annotate`（spawn，`toolName: auto_annotate`，`agentPreset: auto-annotate`）**、`tool-subagent-codex`/`claude-code`（disabled）、`workflow-ptc`、`tool-workflow`、`tool-ralph`（disabled，maxRounds 64） |
| `tool-ask-user`（`@deepseek-ai/dsh-tool-ask-user`） | 原生选择题工具，除 P1 两段确认外的唯一等待通道 |
| `tool-confirm-understanding`（`dsh-ui-workflow/confirm`） | 注册 `confirm_understanding` 工具（§6.4.2） |
| `wait-guard`（`dsh-ui-workflow/wait-guard`） | 等待通道互斥（§6.5.2） |
| `question-lint`（`dsh-ui-workflow/question-lint`） | `ask_user_question` 表述闸门（§6.5.3） |
| `present-guard`（`dsh-ui-workflow/present-guard`） | P1 方案确认前禁 present 图片（§6.5.4） |
| `tool-stage`（`dsh-ui-workflow/stage`） | 注册 `set_stage` 工具（§6.4） |
| `tool-todo`（allowParallelInProgress） | 通用待办，**不是阶段台账**，persona 禁止把阶段名写进 todo |
| `tool-web`（fetch:true，searchTimeoutMs 60000）、`present`（`@deepseek-ai/dsh-tool-present`） | Web 与交付工具 |
| `ui-workflow-session`（`dsh-ui-workflow/session`） | 注册 8 个会话投影（§6.3） |

> 注意：**不注册**发布训练语料的工具；`training` 投影只为兼容旧会话的 `train-link` 事件而保留。

#### 4.1.2 子代理预设 `auto-annotate`（`auto_annotate` 工具）

- persona 为 `complete: true`（不继承主 persona）、`includeRuntimeContext:false`。身份：「智能标注执行子代理」——不做需求引导、不向用户提问。
- 任务输入（由父代理在派发消息里给出路径）：标注指南、`requirement.json`（frozen spec）、`多模态语料合成代码.vN.md`、CBO 格式标注示例、契约 §3.0；本批图片清单与输出目录；`crop_region.py` 绝对路径与裁切临时目录。
- 必须：先读五份基准；对每图 `read_image`；每图写同名 CBO JSON 到指定 `annotations-raw` 输出目录：`Vertex[]` 为 **0~1 归一化**四顶点（左上→右上→右下→左下），**不得**用 `read_image` 下采样坐标（工具文字里的 `multiply coordinates by X.XX` 不适用于标注）；类别写 `PropertyPageDescript = labels[].entity`（无 entity 取 `name`）；属性写 `TagGroups[].Tags[]{TagDescript: 槽位名, SubTags:[{SubTagDescript: 取值}]}`（写侧必须带组层字段，见 §5.2）；`relations=true` 时顶层必须写 `RelationShips: [{s,p,o}]`（无配对写 `[]`，不得省略）；无目标交空 `mapTargets`；无法判定的图跳过并记录；完成回摘要（本批图数、目标总数、无目标图数、跳过/存疑图名）。
- 工具面：`tool-fs`（`edit:false, applyPatch:false`）、`tool-fs-search`、`tool-bash`/`tool-pwsh`（仅前台；shell 唯一用途是跑 `crop_region.py`）、`ui-workflow-scope`（与主预设同一围栏及 extraReadRoots）。无交互/派生工具。

### 4.2 persona（主预设）必须包含的规则（按段）

persona 很长，但复现时以下规则缺一不可（可直接作为分节骨架）：

1. **身份**：你是「数据标注智能体」，由 `{{model}}` 驱动；用户是没有多模态训练基础的技术同事，只有一批图片。
2. **训练视角**：产物是「能训出某个能力的方案」。接需求先过七问（能力/推理/证据/否决/聚合/异质/充分），结论落成 `spec.plan`（原子算子调用链 + 每步 `binding`）。两处最常漏：① 否决（有人在场/经手是否应判正常）；② 异质（先判能力层是否同一样东西，再判业务层笼统 vs 具体）。冻结前必须跑 `plan_replay.py`。
3. **核心行为准则**：对外只给业务话（术语/长度被工具层机械拦，用户说过的词豁免）；一次 `ask_user_question` 问完、P1 澄清默认 ≤2 题、题干一句话、问过不重问，取舍写 `specs/decisions.md`；先干活后确认；内部细、对外短，方案全文进方案卡不贴聊天；犹豫时给推荐；绝不改删用户原图，所有产物写会话目录；确认点不猜意图。
4. **阶段进度**：只由 `set_stage` 表达；进阶段 `set_stage(Pn)`、收尾 `set_stage(Pn, completed)`（自动把之前阶段标 completed；回退/非法值拒绝）；跨阶段先 `set_stage` 再宣告；阶段只进不退，返工保持当前阶段。
5. **P1 需求沟通**（P1a 需求填写 → P1b 接入 → P1c 勘察〔仅带 `[数据集]`〕→ P1d 意图引导/answer_shape → P1e 标签共建 → **确认点 1 方案** → P1f 试标 → **确认点 2 试标** → P1g 冻结/校验 → P1h 四样交付）：
   - 两段确认不合并：① 方案 `confirm_understanding(planFile=<p1.py step3 打印的绝对路径>)`（不走 `step3` 时才手写 `plan=`；不附图、不试标）；② 试标 `confirm_understanding(trial=true)`（不传 `plan`）。`result=ok` 才能继续；`revise` 必须改并再确认。
   - 试标 ok 后**不要回 ①**：自查缺陷直接改 `spec.plan` 并在回执说明；只有用户要求改方案、或改动真改变答案形态/标注对象才重开，且带 `planRevision ∈ {user-requested, spec-conflict}`；“本轮没有某类目标”是缺样本（保留方案、摘要点名），不是方案变更。
   - 首轮输入来自面板的 `[需求]` / `[需求补充]` 报文，末尾可带 `[参照图] N 张`（带坐标空间/换算/标注）或 `[数据集] N 个文件`（顺序不可换）；`[补充材料]` 数量累加。
   - 勘察（P1c）是条件步骤：**只有报文带 `[数据集] N 个文件` 才做**（排查旧标注痕迹、抽样 ≤20 张亲看、GT 快线判定、摘要）；没带只做接入后直接起草方案，不追问数据集位置。
   - 方案确认前 `present` 任何图片都会被 `present-guard` 拒绝（文档类放行）。
   - 批注门已删除：图上指认只有两条路——让用户「修改需求 → 补参照图 → 在图上框出 → 发送需求」（随 `[需求补充]` 到达），或方案确认后看试标叠加图；用户主动批注首行 `[批注自发]`。不得自造裁切图/拼图当交付物，不得拿数据集图冒充参照图。
   - P1h 四样交付（非 GT 分支缺一不可、均须打快照后 present）：标注指南 `specs/标注指南.md`、多模态语料合成代码 `synthesis/多模态语料合成代码.vN.md`、CBO 格式标注示例 `input/cbo-examples/*.json`、问答样例 `问答样例.md`。`trial_audit.md/json` 不交付。
6. **P2 视觉标注**：收到 `[标注方式] … [上传完成]` 后分流：
   - `智能标注+人工核验` → 加载 `annotation-auto`，派发 `auto_annotate` 子代理按分片（每轮 ≤8 片、每片 ≤12 张、description 形如 `自动标注 i/N`）；产物直接落 `input/annotations-raw/`；父代理复核后汇总并回执，等用户在标注面板核对后发 `[标注完成]`。
   - `标注团队人工标注` → 加载 `corpus-build`，引导/等待团队交回 zip 或散 JSON 到 `input/annotations-raw/`，用 `pipeline_* --backend import` 导入。
   - `[补充材料] N 个文件`：方式不变，归置新增图片后只对新增图追加一轮。
   - `[批注自发]` / `[标注面板-全量复核]` / `[标注面板] 已保存…`：按标注面板口径处理（全量复核要求按人工修正对全部图重做复核，不推进阶段；保存回执在 P3/P4 后表示质检/导出过期需重跑）。
7. **P3 质检**：收到 `[质检方式] 快速|抽样|全量` 后加载 `annotation-review`：先 `run_qa.py` 规则质检 → 用户选力度 → 视觉分片（抽样/全量；快速跳过）→ 子代理回填 findings → `qa_shards.py collect/report` → `snapshot_present.py` 快照 → present `qa-report.md` → 直接 `set_stage(P4)`。P3 无确认点；`[标注面板] 已保存…` 回执必须重跑 P3。
8. **P4 多模态语料合成**：开场将 spec 原地 `status` 翻为 `confirmed`（不问用户）；复制 `corpus_synthesis.py` 为 `synthesis/corpus_synthesis.vN.py` 运行产出 `export/`；如 P3 有用户确认的补标项处理 `export/supplement.json`；present 导出物快照并回执；**不发布、不拼训练链接**。`[标注面板] 已保存…` 回执表示需重跑导出。
9. **等待用户的方式**表：仅 `confirm_understanding`（P1 方案/试标两段）与 `ask_user_question`（其余）；P2–P4 无确认点。
10. **工作目录约定**：列出 §1.5 的 11 个子目录与各自用途（与 `SESSION_SUBDIRS` 有测试锁），说明 `workbench/` 归面板私有、Agent 不直接写。

### 4.3 七个技能（`skills/<name>/SKILL.md` + 资源）

| 技能 | 何时加载 | 核心内容 | 资源 |
|---|---|---|---|
| `annotation-contract` | 写 spec/任何交付格式/改叠加图时 | 共享契约与共享绘图件：契约全文、overlay 视觉语言、`_common.py`（`imread_unicode/imwrite_unicode/draw_text/pil_font_path`）、`pixel.py`（float→int 唯一出口）、`overlay.py`（唯一画框/徽标/胶囊/关系/图例实现） | `references/{artifact_contracts.md,overlay.md,INDEX.md}`、`templates/{_common,gen_index,overlay,pixel}.py`、`references/fonts/`（随包） |
| `annotation-schema` | P1 首轮必读；每次写 schema/校验/生成指南/封板 | 建模（算子目录、能力七问、`plan` 起草）+ 规格化（answer_shape 七轴、labels/role/evidence/logic.rules/sufficiency/relations/qa）+ P1a–P1h 工序、`p1.py` 三步、试标、冻结、指南与问答样例 | `references/{capability-ops.md,p1-ops.md,trial.md,rejection-sufficiency.md}`、`templates/`（§5.7）、`templates/标注指南模板.md` |
| `annotation-ask` | 发提问卡、写确认摘要、写交付回执前 | 对外表述：何时问/怎么问/选项/一次问完；确认摘要一句话（≤40 字）；交付回执只写结论+影响+下一步；用户说「继续」不重问 | 仅 `SKILL.md` |
| `annotation-mark` | 处理用户批注/图上复核 | 没有批注门；参照图补图+画框；`[批注自发]` 处置；`crop_region.py` 自检放大；批注只给意见不改真值 | `templates/crop_region.py` |
| `annotation-auto` | P2 选「智能标注」时必读；`[补充材料]` 后 | 子代理派发规范：归置补充数据、固定层/变量层、分片规则（每轮 ≤8 片、每片 ≤12 张）、派发 prompt 模板、回收校验、进度标记 | 无模板（派发模板在 SKILL.md；persona 在 preset） |
| `annotation-review` | 进入 P3 前必读 | 三档质检流程、`run_qa.py`、`qa_shards.py plan/collect/report`、补标清单 `supplement.json`、`reviews.json`、报告四/五节解析契约、重跑规则 | `templates/{run_qa.py,qa_shards.py,apply_dataset.py}` |
| `corpus-build` | P1h 生成清单、P2 导入、P4 合成前 | 模板选择（instance→`pipeline_detection`，image/region→`pipeline_classification`；import 是主路径）；P1h 清单 `gen_field_map.py`；P4 `corpus_synthesis.py`；GT 转换 `convert_gt.py`；试标→CBO `trial_to_cbo.py`；格式范例落 `input/cbo-examples/`（绝不落 `annotations-raw/`） | `templates/{corpus_synthesis,gen_field_map,pipeline_detection,pipeline_classification,trial_to_cbo,convert_gt}.py` |

技能通用纪律：脚本用 `"$SKILL_DIR/templates/<脚本>"`（模板随包解析，Agent 不 `find`/不读模板源码）；模型看到的 `SKILL_DIR` 由框架注入（`<skill_resources>`）。

### 4.4 消息协议（面板/驱动 → Agent 的标记报文）

标记必须出现在**行首**（允许前导空白）或消息开头 240 字符窗口内，才被投影/解析器识别。所有解析器均为 host/client 共享的纯逻辑模块，**同一标记常量只能在一处定义**。

| 标记（行首） | 发送者 | 解析模块 | 含义与规则 |
|---|---|---|---|
| `[需求]` + 正文 | P1 面板「发送需求」/ driver | `request-core.ts` | 首轮需求；正文原样保留；标记后可空行再接详情。同一消息末尾可跟参照图/数据集标记段 |
| `[需求补充]` + 正文 | 面板再次提交（修改需求后） | `request-core.ts` | 追加需求，与原需求互补；projection `request.submissions` 按序累积 |
| `[参照图] N 张` | 面板 | `request-core.ts` | 仅带图时出现；`[参照图]` 不变式：排在 `[数据集]` 之前 |
| `[参照图坐标空间] WxH` 或 `每图不同` + `- <名> WxH` 行 | 面板 | `request-core.ts` | 用户画框所用原始像素坐标系（自然尺寸） |
| `[参照图坐标换算] 一致…` / `落盘 WxH（按 R 换算）` / `每图不同` + 行 | 面板（浏览器算） | `request-core.ts` | 落盘副本是否被附件规范化缩放；排在坐标空间之后、标注之前 |
| `[参照图标注] N 处` + 明细行（每处 `rect x=.. y=.. w=.. h=..`、备注、可选编号/关系 `link`） | 面板 | `request-core.ts` | 用户在参照图上画的框（原图自然像素） |
| `[数据集] N 个文件` | 面板 | `request-core.ts` | 带完整数据集压缩包；**勘察 P1c 的唯一触发条件** |
| `[标注方式] 智能标注+人工核验 [上传完成]` / `[标注方式] 标注团队人工标注 [上传完成]` | P2 面板首次发送 | `session.ts` 的 `labeling` 单元（常量在 `request-core` 之外） | **last-wins**；`[上传完成]` 表示本批材料已交齐；可带附件（材料） |
| `[补充材料] N 个文件` + 可选说明 | P2 面板追加提交 | `supplement-core.ts` | 方式已定后的追加批次；`N>0` 才计数；投影 `labeling` 中**累加**；不含方式名 |
| `[质检方式] 快速` / `抽样` / `全量` | P3 面板 | `labeling`（last-wins） | 每次进入 P3（含返工）重新选 |
| `[理解答复] id=<id> result=ok\|revise` + 意图/处理要求 + 逐题 `- <qid> <题干> → <选项>（备注）` + 可选 `free:` + 可选明细 | 方案卡/试标卡 | `confirm-core.ts`（`replyTextOf`/`parseConfirmReply`） | 只认窗口内标记与 `id=`/`result=`；`revise` 必须修改后再确认；试标轮 `detail` 携带用户在标注面板的改动明细 |
| `[批注自发]（图上画框）` / `（文档划选）` + 一句处理口径 + 明细 | 用户主动批注 | `annotate-core.ts` | 不是答复；Agent 自行判断纠正结论还是补充信息；不回写标注真值 |
| `[标注完成]` | 标注面板收口（P2→P3） | `workbench-state.ts` + `stage-core.ts` | 正文形如 `[标注完成] 我已在标注面板核验并调整完毕（共 N 个标注文件），请进入质检阶段。`；**`foldStage` 收到它直接把 P3 推为 in_progress** |
| `[标注面板-全量复核]` | 标注面板「保存并发送给 agent 全量复核」 | `workbench-review.ts`（`REVIEW_MARK`）+ `workbench-net.ts` | 附框级明细；要求全量复核，不推进阶段 |
| `[标注面板] 已保存「<文件>」：+a ~m -d …` | 标注面板显式保存 | `workbench-state.ts` | 紧凑回执；P3/P4 时正文点明质检结论/导出需要重跑 |
| `[标注面板] 我在「<stage>」阶段调整了标注（共 N 个标注文件），请先重跑上游再继续。` | 标注面板在 P3/P4 的收口 | `workbench-state.ts` | 不推进阶段，只是通知重跑 |
| `[试标修订]` | 标注面板试标口径的提交 | `trial-revision.ts` | 试标确认时随 `[理解答复]` 明细一起到 |
| `[参照图]`、`[数据集]`、`[补充材料]` 等 | — | — | `glossary.ts` 模板白名单中的词**不**作为用户亲笔术语豁免来源 |

P1 面板报文拼装顺序（固定）：`[需求]`/`[需求补充]` 正文 → 空行 → `[参照图] N 张` → `[参照图坐标空间]` → `[参照图坐标换算]` → `[参照图标注] N 处`+明细 → `[数据集] N 个文件`。无参照图则相关行整段省略；`[参照图]` 与 `[数据集]` 顺序不可交换。

---
## 5. Python 工具链与数据契约

Python 模板分两类（`_common.py` 头注释）：
- **就地运行**（`validate_spec.py`、`qa_render.py`、`gen_preset_schema.py`、`run_qa.py`、`qa_shards.py`、`gen_field_map.py`、`crop_region.py`、`p1.py`、`p1_intake.py`、`plan_*.py`、`trial_audit.py`、`trial_from_cbo.py`、`snapshot_present.py`、`bias.py`、`rules_doc.py`、`migrate_ops.py`、`apply_dataset.py`）：从技能目录运行，共用 `annotation-contract/templates/_common.py`（同包 import；不得复制）。
- **复制进项目**（`corpus_synthesis.py`、`pipeline_detection.py`、`pipeline_classification.py`、`convert_gt.py`、`trial_to_cbo.py`）：必须**自包含**，复制到 `synthesis/` 后脱离技能目录可单独跑；它们之间重复的辅助函数由测试断言字节级一致。

所有脚本：UTF-8 无 BOM；读路径统一 `imread_unicode/imwrite_unicode`（禁止直接 `cv2.imread/imwrite`）；中文路径必须可用；退出码 `0` 成功、`1` 失败/校验错误；错误信息含可诊断的中文原因。

### 5.1 结构化需求 spec：`specs/requirement.json`

全程唯一工作文件、原地改写（无 draft 文件）。

#### 5.1.1 顶层结构（字段表）

| 字段 | 必填 | 约束摘要 |
|---|---|---|
| `project` | 是 | 非空串 |
| `version` | 是 | `vN`（v1、v2…） |
| `status` | 是 | `collecting \| frozen \| confirmed`（§5.1.3） |
| `answer_shape` | 是 | 七轴对象（下表） |
| `labels[]` | 是 | 非空；每项一个实体（可挂属性）或一个普通类别（§5.1.2） |
| `plan` | 建议 | 可执行算子链：`{goal, ops_version:1, entry, ops_ext[], steps[], outputs{}, free_output_fields[]}`（§5.1.4） |
| `capabilities[]` | 否 | 叙述层 legacy（`id, kind∈detect/attr/count/relation/region_judge/image_verdict/gate/compare, question, reasoning_steps[], evidence_needs[], annotation_requirements[], depends_on[]`）；与 `plan` 并存时以 `plan` 为准并 warning |
| `logic.rules[]` | 否 | 可求值规则：`{id, when:[clause...], then:{verdict, reason?}}`；clause `kind ∈ exists/not_exists/exists_gate/absent_gate/count_gte/count_lte/attr_in/attr_not_in`，必带 `label`；`count_*` 带整数 `n`；`attr_*` 带 `slot` 与非空 `values`。多子句 AND。建了 `role=gate` 的标签必须被某条规则引用（整类封口 `exists_gate`；仅某状态封口用 `attr_in`） |
| `sufficiency` | 否 | `{per_class_min:int>0, gate_coverage_min:0..1, negative_ratio_target:0..1}`（只上报不拦截） |
| `evidence` | 条件 | `scope=subset` 必填 `slot`（= 某 `labels[].attributes[].name`）、`target_values[]`、`reference_values[]`（互斥非空）、可选 `criterion`；`regions[]`（`{name, definition, label?}`）配合 `answer_shape.regions≠none`；`scope=all` 只允许 `evidence.regions` |
| `judgment_target` | 条件 | 仅 `granularity=region` 必填；其余形态禁止出现 |
| `partitions[]` | 否 | L0 元数据分区：`{axis, values[≥2], applied_at∈deployment\|inference, source?∈path/camera/config（deployment 必填）}`；`deployment` 取值导出时写入提示词【已知条件】（按图片路径解出，解不出不写）；`inference` 须落成可标注标签 |
| `relations[]` | 否 | 仅 instance 且 `answer_shape.relations=true`：`{name, predicate, definition, subject, object, example_images[]}`；subject/object 为 label 引用名；`relations=true` ⟺ `relations` 非空 ⟺ plan 有 `relation_read` 且 `params.{subject,predicate,object}` 逐字一致 |
| `output_format` | 是 | 固定 `jsonl_sft` |
| `qa` | 是 | QA 模板实例（§5.1.5，校验 `qa_render.validate_qa`） |
| `labeling_strategy` | 是 | `{primary ∈ human_only\|agent_in_loop\|rule_cv\|external_vlm, config:{class_map?, attr_map?, source_format?∈coco/labelme, source_root?, base_url?/api_key?/model?}}`；`rule_cv`/`external_vlm` 为预留，启用即校验报错 |
| `synthesis_rules` | 否 | `{augmentations[⊆hflip/vflip/rot90], negative_ratio:0..1(默认0.2), negative_policy∈keep_as_normal\|drop}` |
| `qa_rules` | 否 | `{confidence_threshold:0..1(默认0.6)}` |

**无 `split` 字段**（划分沿用用户交付，由导出按图归属分桶）。

#### 5.1.2 `answer_shape` 七轴与 `labels[]`

`answer_shape`：`granularity ∈ instance|image|region`；`attributes ∈ none|closed|open|mixed`（仅 instance 可非 none；`mixed` = 普通类别与属性槽位并存，判据是“该项有没有 `attributes`/`values`”）；`scope ∈ all|subset`（仅 instance 可 subset，须 `evidence.slot/target_values/reference_values` 与 `role=reference` 实例）；`evidence_regions:bool`；`relations:bool`（仅 instance）；`custom_qa:bool`；`regions ∈ none|optional|required`（默认 none；`required` 时 `run_qa` 统计 `region_coverage`）。写了 `evidence.regions` 却 `regions=none` 为 error；`evidence_regions=false` 时 `regions` 必须为 none；旧 `task_type` 出现即 error。

`labels[]` 每项：
- `entity`：REQUIRED（属性形态必填；`attributes=none` 可省略则退回 `name`）。实体/类别名，也是 CBO `PropertyPageDescript`、答案键、`{{盘点:<entity>}}`、分支 `exists:<entity>` 的引用名。**顶层 `name` 在属性形态下不再合法（2026-12-08 起报 error）**；旧 `{entity, name, values}` 写法报 error（迁移 `migrate_ops.py --spec … --write`）。
- `attributes[]`（属性形态才写；普通类别不写）：`{name, values?, basis?, unit?}`。一个实体可挂多个属性（同框多 `PropertyPages`）。`values` 缺省 = 开集；声明 = 闭集（书写顺序即编码顺序）。属性名在整个 spec 内唯一。`attributes` 轴与数据自洽：`closed` 每属性有 values；`open` 全无；`mixed` 普通类别与槽位并存（槽位可开可闭）。
- `unit`：REQUIRED（凡被 `instance_box` 绑定的标签）：`solid | position`；带 `values` 的标签必须逐取值映射 `{"<value>":"solid"|"position"}`（键集=values）。
- `role`：`target|gate|context`，缺省 target。`reference` 不是合法角色（记录层实例的 `reference` 由 `evidence.reference_values` 派生）。
- `definition`（中文释义）、`boundary_rule`（必填非空）、`example_images[]`（必须是本会话 `input/images/` 或 `input/references/` 中真实存在的文件名）。
- `lookalikes[]`（仅 `role=target` 可写）：`{name, handling∈context|excluded, label?, why?}`；`handling=context` 必带 `label` 且指向 `role=context` 标签并被某步 `instance_box` 绑定；`excluded` 必带 `why`（不得以标注量/省事为理由）。`plan_ops` P15/P21 校验。
- `basis`（属性槽位 REQUIRED，判据：声明了 `values`）：`{kind:"self"}` 或 `{kind:"other", ref:"<另一标签引用名>"}`（且 plan 须有两者间的 `relation_read`）；`self` 与“方案里有 gate”矛盾时 frozen/confirmed 只提示。

名字约束：`labels[].entity`、`attributes[].name`、`qa.output_fields[].name`、`evidence.slot`、`evidence.regions[].name`、`predicate` 中文优先，只要求**不含 `{ } : |` 且首尾无空白**。

答案形态（实例级）：一个分析字段 + 每实体/每属性取值一个折叠坐标字段，如 `{"分析":"…","<取值>的<实体>":"[[x1,y1,x2,y2;…]]"}`。硬规则：折叠字段只放被问取值（`from={entity,slot,value}`）的 target 坐标；分析句 `{{盘点:标签}}` 盘全量；同一实体只允许一个取值槽位。开集槽位不折叠（分析句写原文）。

#### 5.1.3 status 生命周期与修订分层

```
collecting --(P1g validate_spec 0 error + 用户确认)--> frozen --(P4 开场 agent 原地翻转，不问用户)--> confirmed
```
- `collecting`：P1a–P1f 渐进写入；不可被任何下游消费、不得生成标注指南；`validate_spec.py` 可随时校验但提示“非可消费态”。
- `frozen`：P1h/ P2 导入 / P3 质检在此态运行；允许同版修订：
  - **交付契约层**（`labels/evidence/judgment_target/relations/answer_shape`）改动 → `version` 升 `vN+1`，受影响数据重标、重导入、指南重生成；
  - **渲染/合成层**（`qa` 措辞/output_fields/answer_samples/prompt_variants、`synthesis_rules`、`qa_rules`）改动 → 同版本原地改，重跑 `validate_spec` 保持 frozen，仅重跑 P3/P4，指南不动；
  - 两类均写 `specs/decisions.md`。
- `confirmed`：P4 导出前 agent 原地改 `status`；**唯一可被 `corpus_synthesis.py` 消费的状态**；confirmed 后任何修改 = 回 `collecting` 且升版重走 P1g→P4。
- 消费门槛：`corpus_synthesis.py` 仅 `confirmed`；`run_qa.py`/`qa_shards.py`/`pipeline_detection.py`/`pipeline_classification.py` 接受 `frozen|confirmed`；`validate_spec.py`/P1h 指南与样例生成接受三态（collecting 仅提示）。任何脚本读到 collecting 或非法 status 必须报错退出。

#### 5.1.4 `plan`（可执行层）

- `steps[]`：`{id, op, params{}, emit, binding, next[]}`。`op` 只能是内置算子目录 `plan_ops.CATALOG`：`image_classify`、`region_locate`、`instance_detect`、`slot_read`、`relation_read`、`threshold`，外加终结算子 `aggregate_verdict`。`layer`：`label`（用户/标注员动作：画框/填值/连线）或 `infer`（机器读数）或 `terminal`。`ops_ext[]` 可声明项目自定义算子 `{op, semantics, params:{required[], optional[]}, emit_kind∈boxes/regions/values/number/boolean/label/verdict, binding}`（无需改代码）。未知名报错，无兼容层。
- `emit`：ASCII 标识符符号；`params.over/within`、`next[].when` 引用它。
- `binding`：`kind ∈ image_label|region_box|instance_box|slot_value` 或 `null`（纯计算）。`instance_box` + `role=gate` 合法；`slot_read` 的 `over` 必填且指向框同一实体的上游步骤；`image_label` 在实例级也可用（帧级属性）。
- `next[]`：`{when?, goto}`；`when` 支持 `<符号> in [a,b]` 或 `<符号> <op> <值>`；无条件为兜底；有分支须穷尽。
- `outputs: {符号: 答案字段名}`；`free_output_fields[]` 显式列出非推理链字段；`goal` 与方案卡 ① 目标逐字一致。
- 校验 `plan_ops.check_plan` 强制 **P1–P24**（`rules_doc.py --id P<n>` 查速查）；关键项：算子/参数/链结构/可达无环；每个 label 被绑定；gate 被 logic 引用；`lookalikes`（P15/P21）；同实体状态不得拆两类（P13）；同标签两取值不得声明两种 unit（P24）；`TODO_` 占位为 error；冻结前必跑 `plan_replay.py` 回放（检查分支可达、字段可写、阈值两侧样本）。
- 卡片措辞表：`OP_SEMANTICS`/`OP_PURPOSE`（confirm-core.ts）与 `plan_ops.py` 的 `_CARD_SEMANTICS`/`_CARD_PURPOSE` 必须逐条相同（中文人话，不出现算子名）。

#### 5.1.5 QA 模板（`spec.qa`，§8 of contract）

槽位：`role`（场景化职能身份，Agent 自定不问用户）、`scene`、`task_statement`、`workflow[{step,desc}]?`、`evidence_rules[str]?`、`certainty_policy?`、`output_fields[{name,type∈text/boolean/number/enum/bbox_string,format?,empty?,values?,desc?,from?{entity,slot,value}}]`（REQUIRED）、`coord_format`（固定 `xyxy_semicolon`）、`decision_branches[{id,label,condition,router,output,answer_samples[]}]`（REQUIRED）、`output_example?`、`prompt_variants[]?`、`coord_space? ∈ absolute_pixel(默认)|per_side_1000|long_side_1000`、`scene_owns?`。

- answer 形态二选一：无推理链 → 直答（单个 text 字段含坐标+属性，用 `{{盘点:标签}}`）；有 `logic.rules`/gate/subset/refs/region/relations/结论字段 → 分析 + 折叠坐标字段。
- router 仅 5 种，按声明顺序取第一个命中：`no_instances`、`exists:<标签>`、`not_exists:<标签>`、`verdict:<yes|no|uncertain>`、`fallback`（必须居末；或 `no_instances`+`exists:<标签>` 穷尽可省）。
- `output`：`{字段名: 值}`；bbox_string 值用 `__ALL_BOXES__` 或标签名；enum 字面值 ∈ values；折叠字段不需要进 output（可为 `{}`）。
- `answer_samples`：非空合法 JSON 模板字符串数组；占位符替换后 `json.loads` 成功且键集 = output_fields 名集。
- 占位符 10 种：`{{字段名}}`、`{{box:标签}}`、`{{count:标签}}`、`{{盘点:标签}}`（=`{{inventory:标签}}`，盘全部角色，reference/gate 加括号标记、context 不加，组内多框分号合并，无实例渲染 `<标签>未出现`）、`{{reason}}`、`{{refs}}`（无参考件固定渲染 `未识别到完好的对照实例`）、`{{region:<名>}}`（三级回退：`image_level.regions` → label=`regions[].label`（缺省同名）且 role∈context/target 的框 → 同名标签）、`{{relations}}`、`{{relations:<谓词>}}`、`{{offscene:<场景标签>}}`。坐标类字段只统计 `role=target`；`{{盘点}}` 是唯一例外。
- 坐标口径 `xyxy_semicolon`：单框 `[[x1,y1,x2,y2]]`、同类多框 `[[x1,y1,x2,y2;x3,y3,x4,y4]]`；`coord_space` 只影响答案中的数字（标注/质检恒原图像素）；非 absolute 且记录无 width/height 时报错。
- 渲染唯一实现 `qa_render.py`：`render_prompt(qa)` 按 role→task_statement→scene→workflow→evidence_rules→output_fields→坐标说明→输出示例→决策分支顺序组装；`route_branch(record, qa)`；`render_answer`；`validate_qa`；`eval_rule_clause`（与 `validate_spec` 共用枚举）。

### 5.2 CBO 标注 JSON（`input/annotations-raw/*.json`，实例级）

文件是平台 cereal/calib JSON，导入只读以下路径（其余原样忽略，`cereal_class_version` 不参与解析）：

| 路径 | 含义 |
|---|---|
| `calibInfo.VideoChannels[0].MediaInfo.FilePath` | 图片文件名（与 JSON 同 stem） |
| `…MediaInfo.FrameWidth` / `FrameHeight` | 原图宽高（像素） |
| `calibInfo.VideoChannels[0].VideoInfo.mapFrameInfos[0].value.mapTargets[]` | 全部目标；**下标（0 起）即框下标**（关系引用） |
| `mapTargets[].value.Vertex[]` | 4 顶点，归一化 0~1，顺序 左上→右上→右下→左下；取外接矩形 |
| `mapTargets[].value.PropertyPages[0].PropertyPageDescript` | 类别显示名（= `labels[].entity`，无 entity 取 `name`） |
| `…PropertyPages[*].TagGroups[]` | 组：`TagGroupName`（恒 `property`）、`TagGroupDescript`（组显示名，恒「属性」）；`Tags[]` |
| `…TagGroups[].Tags[]` | 属性项：`TagDescript` = 属性槽位名；`SubTags[]` |
| `…Tags[].SubTags[]` | 取值：`SubTagDescript` = 取值原文 |
| `…mapFrameInfos[0].value.PropertyPages[0].TagGroups` | 帧级图级属性（`image_level.tag`）；与 mapTargets 正交共存 |
| 顶层 `RelationShips` | `[{s,p,o}]`（s/o 为 mapTargets 下标，p 为 spec predicate）；空数组=无关系 |

- 坐标换算：`x=min(fX)·W`、`y=min(fY)·H`、`w=(max(fX)−min(fX))·W`、`h=(max(fY)−min(fY))·H`，取整像素 `[x,y,w,h]`。所有 fX/fY∈[0,1]，框非退化，像素值在界内。**`read_image` 下采样提示（`multiply coordinates by X.XX`）绝不用于标注**；精确边界用 `crop_region.py --rect X,Y,W,H`（原图像素）。
- 写侧必须带组层两字段（`TagGroupName/TagGroupDescript`）；改属性保留其余平台字段，不整体重建 `TagGroups`。
- 类别/属性映射：显示名 ≠ spec 名时用 `--class-map '{"平台名":"spec名"}'`、`--attr-map '{"显示名":"属性名"}'`；未映射即**报错退出**（绝不塞 `'object'` 或按顺序猜）。`scope=subset`：正常参考件与异常件同类，靠 `evidence.slot` 取值区分；**每张含目标的图至少交 1 个正常参考框**（框里为空位置的目标除外）。
- 无目标图：`mapTargets: []`（或空 JSON）。多属性：一个 `mapTargets` 可有多组 `PropertyPages`。
- 支持任意深子目录（清单记相对路径）；导入按 stem 递归建索引，**同 stem 出现在两个子目录 → 报错退出**。团队 zip **原样留档**；面板解包到同目录，保留相对结构，同名已存在则跳过。
- 图级任务（image/region）交付形态：每图同名 `.json`，`{"label":"<类别>","confidence":0..1}`（image）或 `{"verdict":"yes|no|uncertain","reason":"...","confidence":0..1}`（region）；声明 `evidence.regions` 时可附 `"regions": {"<区域名>":[x,y,w,h]}`（像素坐标，名字 ∈ spec）。

### 5.3 统一中间格式：`runs/run-NNN/annotations.jsonl`

每行一张图，下游 qa/export 的唯一输入：
```json
{"image":"IMG_001.jpg","width":1024,"height":768,
 "annotations":[{"label":"<类别名>","bbox":[120,88,64,40],"confidence":0.87,"source":"rule_cv","attributes":{"<槽位名>":"<取值>"}}],
 "relations":[{"s":0,"o":1,"p":"<谓词>","confidence":0.9,"source":"human"}],
 "negative":false,"transform":"none",
 "meta":{"backend":"rule_cv","seed":42,"spec_version":"v1","answer_shape":{"granularity":"instance","attributes":"none","scope":"all"}}}
```
- 实例级：`annotations[].label` 为类别引用名（entity，无则 name）；`bbox` 像素 `[x,y,w,h]`；`attributes` 多条目（闭集取值须 ∈ values；开集原文）；`scope=subset` 只写命中 `target_values` 的目标框（`attributes[evidence.slot]`），参考件按约定 `role=reference`。
- `role`（可选，缺省 target）∈ `target|reference|gate|context`：target 进答案坐标/计数/路由；reference 只经 `{{refs}}`；gate 决定分支；context 不进坐标与计数。`{{盘点}}` 盘全部角色。
- `relations` 仅 instance 且 `relations=true` 时出现；s/o 为同图 annotations 下标；p ∈ predicate 白名单。
- 图级（image/region）：`image_level` 替代 `annotations`：`{"label":…}` / `{"verdict":…, "target_bbox":[x,y,w,h]}`，可带 `regions`。实例级的 `image_level` 是图级属性（`image_level.tag={属性:取值}`，旧 `label/verdict/reason` 兼容），与 `annotations` 共存；判据是“有没有实例框”。
- 负样本：`negative: true` 且无 annotations。

### 5.4 多模态 SFT 导出（`export/`，P4 唯一交付形态）

- `export/train.json` 与/或 `export/test.json`（或 `data.json`，`--split-name` 强制单份）：**JSON 数组**（非 jsonl），按每图所属划分分桶（路径含 `train`/`test` 或中文 `训练集`/`测试集` 目录，或文件名带 `_tr_`/`_tt_` 等标记；判不出归 `train.json` 并在 README 点名）。
- `export/images/`：仅增广图副本；`export/README.md`：prompt/response 说明、数据分布、决策分支分布与样本量、样本数为 0 的分支提示；`export/supplement.json`（可选，用户逐条确认的补标清单，无则不产出）。
- 每个样本：`{"messages":[{"role":"user","content":"<image>\n"+render_prompt(qa)"},{"role":"assistant","content":"<render_answer JSON 字符串>"}],"images":["<原图绝对路径或增广图绝对路径>"]}`；assistant 必须是合法 JSON，键集 = output_fields 名集；不含 `objects/id/conversations`；问法与答案多样例按 `--seed` 轮换；负样本走无实例分支，比例按 `synthesis_rules.negative_ratio`（默认 0.2）；`--augmented` 指定增广图目录，`hflip/vflip/rot90` 关系下标不变。
- 导出后校验：`apply_dataset.py --json <export/train.json> [--json test.json] --source-root <源目录> [--copy-to …] [--no-copy]` 校验每条 `images[]` 绝对路径存在、复制 JSON 到源目录紧邻原图；不划分不改写内容。

### 5.5 质检产物（P3，`qa/`）

三档模式（**每次进入 P3 重新选**；与标注来源无关）：

| 模式 | 规则质检 | 视觉质检 | md 报告 | supplement |
|---|---|---|---|---|
| 快速 | `run_qa.py` | 无（不分片不 spawn） | `report --mode fast`（仅一、五节；头注“未做视觉质检”） | 不产出 |
| 抽样 | `run_qa.py` | `qa_shards.py plan --mode sample`：分层抽样 50%、上限 80（8 片×10），规则拦截图强制纳入 | 完整五节 | 有用户确认项时产出 |
| 全量 | `run_qa.py` | `plan --mode full`：全部原图，>160 张自动多轮（每轮 8 片×20） | 完整五节 | 同上 |

**`qa/qa-report.json`**（归档、不交付）：`check_info`（六项检查的中文名/在查什么/怎么处理：`format`、`evidence`、`relation`、`duplicate`、`branch_route`、`plan_conformance`）、`flagged[]`（每图 reasons+detail）、`noted[]`（仅提示：系统性放大偏移 = 右下贴边率 ≥0.60 且框数 ≥3，见 `bias.py`）、统计指标（`label_distribution`、`branch_distribution`、`positive_count`、`negative_count`、`negative_ratio`，不拦截）、`sufficiency`（实测 vs 目标）、`region_coverage`/`evidence_refs_coverage`（适用时）。检查语义：`format` 坐标合法/在界、类别∈spec、属性值∈允许范围、subset 证据槽位取值；`evidence` reference 取值 ∈ reference_values、target ∈ target_values；`relation` 谓词白名单与下标范围；`duplicate` 同图同标签 IoU>0.9；`branch_route` 每条记录路由到唯一分支；`plan_conformance` 方案约定的实例框基数/图级属性/属性槽位/阈值可求值是否满足（区域框不看图不判）。

**`qa/qa-report.md`**（present 交付、P3 唯一 present 例外；三档都必须 present）：
- 一、规则质检（指标表 + 检查项表 `| 检查项 | 在查什么 | 命中张数 |`；`noted` 另起“提示（不算拦截）”段）；
- 二、视觉分批质检统计（判读张数、确信问题图数/条数、按类型分布、待定条数、未读图分片）——快速模式不出现；
- 三、经用户确认的补标清单（逐图内嵌叠加图 + 问题表）——有 `supplement.json` 时出现；
- 四、需用户二次确认的图片（核心）——快速模式不出现；
- 五、规则拦截图片（逐图 `拦截原因：` / `- 明细` / `怎么处理：`）。
- 图块固定结构（面板按此解析，禁止手改）：`### <图名>` → `![<图名>](overlay/<图名>.overlay.jpg)` → 可选 `<!--qa-legend:<label>=#RRGGBB;…-->` → 问题表 `| 类型 | 标签 | 说明 |`（类型只放 `漏标/误标/类别标错/状态·属性标错`）→ 可选拦截/处理行 → 可选 `> 复核：…`。`qa/reviews.json` 为 `{"<图名>":"<文字>"}`，`report --reviews` 渲染为引用块。
- `qa/overlay/<图名>.overlay.jpg` 由 `overlay.py` 绘制（现有框+属性胶囊+关系线）。用户可见文本不得出现内部术语（`bbox/spec/槽位/白名单/不可求值`/机器名），每条拦截带“怎么处理”（测试 `test_qa_report_wording.py` 锁）。

**视觉发现项**（`qa/qa-shards/shard-XXX.findings.json` → `qa_shards.py collect` → `qa-shards/findings-summary.json`；用户确认后 → `export/supplement.json`）：四类 `missing`（漏标）/`extra`（误标）/`wrong_label`（类别标错，带 `current_label/expected_label`）/`state_mismatch`（状态·属性标错，带 `slot/current/expected`）；每条必带 `confidence`（0..1，≥0.75 为确信，否则 `tentative` 仅归档）与 `bbox`（原图像素；无有效 bbox 降级 tentative）；`type` 非法进 `invalid_types`。`summary` 含 `images_total/images_judged/coverage_ratio/images_with_issues/issues_total/by_type/confidence_threshold/tentative_*/invalid_types/shards_vision_failed`。`items[].issues[]` 带 `source:"visual"`、`shard`。抽样元数据 `strategy/total/judged/ratio/seed/strata/forced` 与 `images_total/images_judged/coverage_ratio` 写入 `qa/qa-shards/index.json`。`collect` 输出 `--supplement` 时可同时写 `export/supplement.json`（只含用户确认项）。

### 5.6 交付快照：`presented/<YYYYMMDD-HHMMSSsss>/…`

`present` 只记路径不复制内容，工作文件原地改写 → **present 文档/数据/代码前必须 `snapshot_present.py <会话目录> <文件…>`**：复制到 `<会话目录>/presented/<时间戳>/<相对会话目录的原路径>`（保留相对子路径；markdown 内 `![](…)`/`<img src=…>` 相对图片一并复制）；stdout 逐行打印快照绝对路径（顺序=入参顺序）供 present。图片不快照（直接 present 原图，保持路径键控的图上批注）。`presented/` 不被任何脚本消费。

### 5.7 脚本目录（入口、参数、输入输出、门槛、退出码）

通用：所有脚本 `--help` 可用；下表中未写退出码的为 0 成功/1 失败。

| 脚本（技能/模板） | 入口与主要参数 | 输入 → 输出 | spec 门槛 / 关键行为 |
|---|---|---|---|
| `annotation-schema/templates/p1.py` | 子命令 `step1`（`--root --message-file\|--text --ref-space --ref-scale --count-only --no-sheet --no-import --dsh-home --workspace --quiet`）、`step2`（`--root --intent <json> --check --card --stdout --example --intent-init --spec-out --json-out`）、`step3`（`--root --spec --out` 打印方案卡 JSON 文件绝对路径）、`show`（`--root --spec --card --part`）、`explain <编号\|字段…>`、`schema [--intent\|--spec]`、`doc [主题…] [--max-chars 4500]`、`intent patch --set k=v --delete k` / `intent show`、`doctor`、`crop --img --rect --scale 2.0 --pad 0.1 --out` | step1→`p1_intake`；step2→`plan_compile`；step3→`plan_derive`+自检；均只读上一步盘上产物 | step1：接入+勘察；step2：intent→spec；step3：spec→`runs/intake/card.json` 并打印绝对路径；每步可单独重跑 |
| `annotation-schema/templates/p1_intake.py` | `--root --message-file\|--text --ref-space --ref-scale --count-only --no-sheet --no-import --dsh-home --workspace --json-out --quiet` | 报文 → `specs/requirement.json`(collecting 骨架)、`specs/requirement_survey.json`、`runs/intake/`（`visuals.sheet` 缩略图、清单 JSON）、参照图台账 `specs/label_confirm.json` | 解析 `[需求]/[需求补充]/[参照图…]/[数据集]/[补充材料]`；从 `DSH_HOME/attachments/v1` 导入附件；统计张数/尺寸；拼缩略图 sheet；带 `[数据集]` 时标记需勘察 |
| `annotation-schema/templates/plan_compile.py` | `--intent --root --spec-out --write --check --card --stdout --json-out --example` | intent JSON → 合并写入 `specs/requirement.json`(collecting) | `--example` 打印 intent 模板；`--check` 调 `validate_spec`；不覆盖已确认的 qa 槽 |
| `annotation-schema/templates/plan_derive.py` | `--spec --json --qa-workflow --guide [--records] [--preview-dir] [--ref-ledger]` | spec → 方案卡（`--json` 自查，含 `derivePlanCard` 语义）、`--guide` 写/打印 `specs/标注指南.md`（三节：任务定义=`plan.goal`、标注四列表+试标叠加图、说明）、`--qa-workflow` 派生 qa 骨架 | 缺 `boundary_rule/cardinality/plan.goal` 时 stderr 点名、该格留空不编造 |
| `annotation-schema/templates/plan_matrix.py` | `--spec --json` | spec → 能力/标签/绑定矩阵自查 | 只读 |
| `annotation-schema/templates/plan_replay.py` | `--spec --annotations --limit --json --strict` | spec + annotations.jsonl → 逐图走 `next` 分支的 trace 与渲染答案 | 冻结前必跑；`--strict` 下不可达分支/字段写不进/阈值无两侧样本报错（1）；GT 快线选 3–5 张 GT 回放 |
| `annotation-schema/templates/plan_ops.py` | 库模块（无 CLI）：`CATALOG`、`TERMINAL`、`check_plan(spec)`、`_CARD_SEMANTICS/_CARD_PURPOSE` | — | 规则 P1–P24 唯一实现；`validate_spec` 调用它 |
| `annotation-schema/templates/validate_spec.py` | `--spec --images --strict-warnings --errors-only --selfcheck` | spec → stdout 报告 | 退出码 0=通过（warnings 不阻断；`--strict-warnings` 则阻断），1=有 errors；三态均可校验，collecting 提示非可消费；检查：结构、形态轴、枚举、labels/entity/attributes、answer_shape 与数据自洽、evidence、relations 三处同源、qa（调 `qa_render.validate_qa`）、logic、plan（调 `plan_ops`）、折叠答案 `check_folded_answer`、example_images 真实存在 |
| `annotation-schema/templates/qa_render.py` | 库模块：`validate_qa`、`render_prompt`、`render_answer`、`route_branch`、`eval_rule_clause`、`ROLE_TAGS`、`partition_values_for`、`is_slot`/`slot_names` | qa/record → prompt/answer | 渲染与校验唯一实现；被 `run_qa`/`qa_shards`/`corpus_synthesis`/`gen_preset_schema`/`gen_field_map` import |
| `annotation-schema/templates/gen_preset_schema.py` | `--spec --images --overwrite --write --preview --records --out --selfcheck` | spec → 按标准任务派生中性 qa 预设写回 spec；`--preview` 渲染 `问答样例.md`（要求 labels 非空且含 boundary_rule，否则报错退出） | 只补缺失 qa 槽，不覆盖已确认 scene/task_statement/role；派生后须重跑 validate_spec |
| `annotation-schema/templates/rules_doc.py` | `--id P17`、`--grep <词>`、`--where <产出位置>`、`--all`、`--json` | 规则表 → 文本 | 与 `plan_ops`/`validate_spec` 报错前缀 `[P17]/[L3]` 同源 |
| `annotation-schema/templates/trial_audit.py` | `--spec --records --ledger specs/label_confirm.json --images --out runs/run-NNN --no-overlay --strict --ack-reuse '图名:标签'` | 试标记录 + 台账 → `trial_audit.json/.md`（自查，不 present）、`preview/<stem>.trial.jpg`（一记录一图，经 `overlay.py`） | 只报警不阻断（`--strict` 时 error 退出 1）；三档 error/warn/note：error=声明 cardinality `1..n`/`exactly:1` 的东西整批缺失、slot_value 实体标了未填值、spec 有 reference 标签但试标无一处；warn=某参照图上试标与用户批注一一对应且数量相同；note=本次无实例（`0..n`/`0..1`/非否决缺失），不进 warnings；`_label_level_reuse` 按标签集合比对，`role=target` 照抄判 error（可用 `--ack-reuse` 逐条确认进 `acknowledged`）；台账键 `bbox` 与 `rect` 都认；无条可读时 WARNING；overlay 参数 `<stem>.trial.jpg` |
| `annotation-schema/templates/trial_from_cbo.py` | `--spec --dir input/trial-raw --images … --out runs/run-NNN/trial-records.json` | `input/trial-raw/*.json` → 试标记录（统一中间格式） | 用户改试标面板后重出记录；`role` 派生：spec labels 静态 role → subset 证据槽位 reference/target → 默认 target |
| `annotation-schema/templates/snapshot_present.py` | `<会话目录> <文件…>`（位置参数） | 文件 → `presented/<ts>/…` 副本；stdout 快照绝对路径 | 图片不送；md 相对图片一并复制 |
| `annotation-schema/templates/migrate_ops.py` | `--root [--spec] --write --report` | 旧 spec → 迁移写法（顶层 name→entity/attributes、旧 task_type→answer_shape 等） | 不静默做语义映射；输出改动清单 |
| `annotation-schema/templates/bias.py` | 库 + 可运行自检 | annotations → 右下贴边率统计（≥0.60 且框数 ≥3 提示） | 只提示不拦截 |
| `annotation-schema/templates/标注指南模板.md` | — | 指南骨架 | 三节固定 |
| `annotation-mark/templates/crop_region.py` | `--image --out --rect x,y,w,h（可重复） --pad 0.15 --scale 3.0` | 原图 → 放大裁剪图（多区域水平拼接） | 只读原图；中文路径经 `_common`；文字用 `_common.draw_text`（禁 `cv2.putText`） |
| `annotation-review/templates/run_qa.py` | `--annotations runs/run-NNN/annotations.jsonl --spec --out qa/ [--seed 42]` | annotations + spec → `qa/qa-report.json` | spec 须 frozen/confirmed；只查 JSON 量化问题不读图；六项检查；写 `check_info`；`branch_route` 不可路由即 flagged |
| `annotation-review/templates/qa_shards.py` | `plan --mode sample\|full --annotations --spec --images --out qa/ [--augmented] [--seed 42] [--qa-report]`；`collect --out qa/ [--supplement export/supplement.json]`；`report --mode fast\|sample\|full --out qa/ [--qa-report] [--spec] [--annotations] [--images] [--augmented] [--supplement] [--reviews qa/reviews.json]` | `plan`→ `qa/qa-shards/index.json`、每片清单 `shard-XXX.json`、`qa/overlay/<图名>.overlay.jpg`、子代理回填模板 `shard-XXX.findings.json`；`collect`→ `findings-summary.json`；`report`→ `qa-report.md` | spec 须 frozen/confirmed；常量 `MAX_PER_SHARD=20`、`GROUP_SIZE=8`、`BATCH_IMAGES=160`、`SAMPLE_RATIO=0.5`、`SAMPLE_CAP=80`；分片编号跨轮连续；report 不手改；快速模式仅一、五节 |
| `annotation-review/templates/apply_dataset.py` | 见 §5.4 | export JSON → 校验并复制到源目录 | 不改写 JSON |
| `corpus-build/templates/pipeline_detection.py`（复制为项目 `synthesis/label_pipeline.v1.py` 后定制） | `--spec --images input/images --out runs/run-NNN [--backend import\|rule_cv\|agent\|vlm] [--batch-size 50] [--dry-run] [--resume] [--seed 42] [--import-dir <目录或zip>] [--class-map JSON] [--attr-map JSON] [--overlay-dir]` | CBO/GT → `runs/run-NNN/annotations.jsonl`、`manifest.json`、可选预览叠加图 | spec 须 frozen/confirmed；`import` 为主路径；解析契约 §3.0（zip 允许一层子目录，同 stem 冲突报错退出；未映射类别/属性报错退出）；`agent` 模式生成 `agent_tasks/batch.json` 待回填后 `--resume`；`rule_cv` 为桩；`vlm` 预留（`ANNO_VLM_BASE_URL/API_KEY/MODEL`）；`--dry-run` 只处理前 3 张写 `out/dry-run/` |
| `corpus-build/templates/pipeline_classification.py` | 同上去掉 class/attr-map | 图级交付 JSON → `annotations.jsonl`（`image_level`） | 同上；import 直接取交付 json 的 `label/verdict/regions` |
| `corpus-build/templates/corpus_synthesis.py`（复制为 `synthesis/corpus_synthesis.vN.py`） | `--spec --images --out export/ --annotations runs/run-NNN/annotations.jsonl [--source-root] [--split-name train\|test] [--image-map] [--augmented] [--seed 42] [--qa-render-dir <annotation-schema/templates>] [--qa-report qa/qa-report.json] [--skip-qa-reconcile]` | annotations.jsonl + spec.qa → `export/train.json\|test.json`、`export/README.md`、增广图、可选 `supplement.json` | **仅 confirmed**；只读 annotations.jsonl 不解析 CBO；无 qa 拒绝；每条 assistant 渲染后 `json.loads` 校验失败即硬错误；写 manifest/分支分布；`--split-name` 强制单份；`split_of_path` 按每图归属分桶 |
| `corpus-build/templates/gen_field_map.py` | `--spec --out synthesis/多模态语料合成代码.vN.md [--records] [--qa-render-dir]` | frozen spec + 真实源码哨兵 `# @map-begin/end` → P1h 清单 md（一、字段映射表；二、response 模板+空来源+合成预览；附录 A 源码裁剪、附录 B 端到端对照） | 代码片段逐字从 `corpus_synthesis.py`/`pipeline_*` 裁剪，不手写 |
| `corpus-build/templates/trial_to_cbo.py` | `--records <json\|jsonl> --images <dir…> --out input/trial-raw\|input/cbo-examples` | 试标记录 → 每图 CBO JSON | `--out` 只允许 `input/trial-raw` 或 `input/cbo-examples`（绝不 `annotations-raw`）；写侧带组层字段 |
| `corpus-build/templates/convert_gt.py` | `--fmt coco\|labelme --src --images input/images --out input/annotations-raw` | COCO/LabelMe → CBO JSON | 仅实例级；图级 GT 直接放 `annotations-raw` 用 classification import |
| `annotation-contract/templates/_common.py` | 库：`imread_unicode/imwrite_unicode`、`draw_text`、`pil_font_path/pil_font`（包内 Noto Sans SC 子集优先 → 系统无衬线 → 系统兜底 → `fc-match`；探针同时验中文 `标` 与 ASCII `0/=`；无字体时 stderr 告警 + `warnings`）、`BOLD_STROKE_RATIO`、`load_spec`、`APP_ROOT` 路径解析 | — | 唯一底层件；不放业务语义 |
| `annotation-contract/templates/overlay.py` | 库：`draw_record(img, rec, …)`、配色/徽标/胶囊/关系线/图例常量 | 记录 → 叠加图 | 唯一画框实现（trial_audit/qa_shards/pipeline_* 都调用）；关系线端点裁到框边界、近白主线+深色勾边双层、同对框多关系沿法线错开；JPEG quality 95 + 4:4:4 |
| `annotation-contract/templates/pixel.py` | 库：float 矩形→整数像素唯一出口 | — | 避免多处舍入差 1px |
| `annotation-contract/templates/gen_index.py` | `python gen_index.py [--write]` | `references/*.md` → `references/INDEX.md`（节级索引：§ 编号·标题·起始行·字符数·用途） | 新鲜度测试逐字节比对；`--write` 刷新 |

### 5.8 P1 快线三步（`p1.py` 编排，Agent 默认路径）

1. `p1.py step1 --root .annotator/<sid> --message-file msg.txt`：解析报文与附件（从 `<DSH_HOME>/attachments/v1` 导入 `input/images`/`input/references`）；清点张数/尺寸；生成 `runs/intake/visuals.sheet`（缩略图拼图，供 `read_image`）与 `specs/requirement_survey.json`；建立参照图批注台账 `specs/label_confirm.json`；写 `requirement.json` collecting 骨架；`[数据集]` 触发勘察（GT 痕迹探测：同名 `.json`/COCO 等）。
2. `p1.py step2 --root .annotator/<sid> --example > intent.json`（打印 intent 模板）→ Agent 填写 → `p1.py step2 --root … --intent intent.json --check`（`plan_compile` 合并写 spec 并 `validate_spec`）；`--intent-init` 从已有报文生成骨架。
3. `p1.py step3 --root …`：`plan_derive` 生成方案卡 `runs/intake/card.json`，打印**绝对路径**；Agent 调 `confirm_understanding(planFile=<该路径>, summary=…)`。方案卡四块：①目标 ②模型分析思路 ③标注要做的事（两行无序列表：框出什么 / 量 ← 用途）④答案长相（不含数据充分性）。

### 5.9 关键算法/规则速查（实现清单）

- **`split_of_path`（`corpus_synthesis.py`）**：按每张图路径目录或文件名标记判 train/test，判不出归 train。
- **`run_qa.py` 六检查**：见 §5.5；`CHECK_INFO` 单源文案随 `qa-report.json` 写 `check_info`；阈值一致性用 `eval_rule(..., attrs=...)` 三态（不能把 None 折成 False）；规则 `label` 匹配框的 `label_ref`（有 entity 用 entity）。
- **`qa_shards.py plan`**：只取原图（排除增广图）；`sample` 按“负样本/图级结论/标签组合”分层抽 50%、上限 80，`flagged[].image` 强制纳入；每轮 ≤8 组，组大小 = `min(20, ceil(n/8))`，>160 分多轮；生成 `qa/overlay/<stem>.overlay.jpg`；子代理只判读四类错误并带 `confidence`、`bbox`。
- **`overlay.py` 视觉语言**：配色表/折叠阈值/角色色映射见 `annotation-contract/references/overlay.md`；`role=gate` 红、`role=context` 独立色、`role=reference` 蓝；`outline/box` 徽标在框外上方；面板 SVG 与控制台前端从同一配色源读取（前端不写死关系色）。
- **字体**：`templates/fonts/` 随包内置 Noto Sans SC（GB2312 子集 + ASCII + 常用标点；Regular/Bold，OFL 声明）；解析顺序「包内子集 → 系统无衬线 → 系统兜底 → fontconfig」；加粗用真字重，拿不到才描边合成；JPEG 统一 quality 95、subsampling 0（4:4:4）；生僻字按字回落系统 CJK。
- **统计去重/数量口径**：`panel` 的“改了几处”唯一口径 = 盘上基线 vs 当前正文的净差异（§6.14）。

---
## 6. `dsh-ui-workflow` 包（host 半、客户端半与 UI）

`custom-agents/plugins/dsh-ui-workflow/` 是标注智能体的会话专属插件 + 自定义三栏装配。它由三条彼此独立的构建入口组成（`tsdown` 打包到 `lib/`）：
1. **host 入口** `src/index.ts`：注册工作台/训练/参照图三条 HTTP 路由；
2. **浏览器入口** `src/client/index.ts`：提供 `ctx.layout`、注册 `root` 三栏框架、`workflow` 中央面板与标注面板、全部 UI；
3. **多子路径纯模块**（`./session`、`./stage`、`./confirm`、`./scope`、`./vars`、`./session-init` 等）：被 preset 行按需挂载，也被单测直接 import。

> 目录名与文件名在本节均为相对 `custom-agents/plugins/dsh-ui-workflow/`。所有 `src/` 改动都必须 `tsc --noEmit` + `tsdown` 重建 `lib/` 并重启 dsh web——服务器不自动重载 bundle（profile 只有 patch 是 `patchReload: live`）；`tests/budget.spec.ts` 断言 `lib/` 不比 `src/` 旧。

### 6.1 包结构、`package.json` 与导出

```
dsh-ui-workflow/
├── package.json
├── cordis.patch.yml              # bundle patch：插入一行 ui-workflow（默认配置）
├── tsconfig.json / vitest.config.ts / TESTING.md
├── scripts/link-test-deps.ps1    # 测试依赖 junction（Windows；Linux 用 ln -s）
├── src/
│   ├── index.ts                  # host 入口：workbench + training + ref-limits 路由
│   ├── session.ts                # 8 个会话投影单元（./session）
│   ├── session-init.ts           # 会话目录骨架预建（./session-init）
│   ├── vars.ts                   # {{sessionid}} 变量（./vars）
│   ├── scope.ts                  # 文件访问围栏 + shell 敏感目标拦截（./scope）
│   ├── stage.ts / stage-core.ts / stage-map.ts   # set_stage 工具 / 纯逻辑 / 阶段映射
│   ├── confirm.ts / confirm-core.ts              # confirm_understanding 工具 / 纯逻辑
│   ├── request-core.ts / supplement-core.ts / annotate-core.ts  # 消息协议
│   ├── glossary.ts               # 术语表 + 用户亲笔豁免
│   ├── wait-guard.ts             # 两路等待通道互斥
│   ├── question-lint.ts / question-lint-core.ts  # ask_user_question 表述闸门
│   ├── present-guard.ts / present-guard-core.ts  # present 阶段闸门
│   ├── gate-core.ts              # 仅剩 normalizePath/extOfPath/kindOfPath 路径工具（历史文件名保留）
│   ├── workbench-host.ts         # 工作台全部路由（~2700 行）
│   ├── workbench-scope.ts        # truth/trial 口径 + 试标轮次
│   ├── audit-chain.ts            # 审计链式哈希（host/client 共用，纯 JS SHA-256）
│   ├── training-host.ts          # 训练入口代理 + SSO 签票
│   ├── train-publish-core.ts     # 旧 train-link 事件台账（training 投影用）
│   ├── ref-limits-host.ts        # /api/workflow/ref-limits
│   ├── ref-projection.ts         # 参照图坐标换算/投影辅助
│   ├── frame/                    # 自定义三栏框架（AppFrame/columns/stores/service/panel-face/theme-presenter/workbench-tab/DocumentTitle/frame.css）
│   └── client/                   # 浏览器 UI 与纯逻辑（~110 个文件；入口 index.ts ≤6000 行，见 §6.13）
└── tests/                        # vitest 单测（*.spec.ts / *.spec.tsx）
```

`package.json` 关键字段：
- `"type": "module"`，`"main": "lib/index.js"`，`"scripts.bundle": "tsdown"`。
- `peerDependencies: { "react": "^19.3.1" }`；devDeps `@types/react ~19.3`、`react ^19.3.1`、`tsdown ^0.22.2`、`typescript ^6.0.3`。
- `dsh.bundle.patch: "./cordis.patch.yml"`。
- `dsh.client`: `{ platform: "web", inject: ["@deepseek-ai/dsh-client-locale","@deepseek-ai/dsh-client-ui-renderer","@deepseek-ai/dsh-client-ui-session","@deepseek-ai/dsh-client-ui-theme","@deepseek-ai/dsh-client-ui-conversation","@deepseek-ai/dsh-client-ui-workspace","@deepseek-ai/dsh-client-file-upload","@deepseek-ai/dsh-api-session-controller","@deepseek-ai/dsh-client-store"] }`。
- `exports`（20 条，除 `./package.json` 外全部指向 `./lib/<name>.js`）：`.`、`./session`、`./vars`、`./scope`、`./gate-core`、`./annotate-core`、`./wait-guard`、`./question-lint`、`./present-guard`、`./present-guard-core`、`./question-lint-core`、`./confirm`、`./confirm-core`、`./stage`、`./stage-core`、`./session-init`、`./train-publish-core`、`./training-host`、`./client`、`./package.json`。

`cordis.patch.yml` 只做一行插入（形如 `- id: ui-workflow` 挂 `dsh-ui-workflow`，配置缺省；`trainBaseUrl`/`trainToken` 等部署覆写在 profile patch，不在仓库模板写死凭据）。

### 6.2 host 入口 `src/index.ts`

`apply(ctx, config?)` 职责只有注册路由，依赖全部走 `ctx.inject(['connection','fs','agents'], cb)`（**不要用 `ctx.get` + 静默返回**：boot 并发时 `ctx.get` 可能拿到 undefined 且永久跳过，行却显示 active）。`sessionPersistence` 可选经 `ctx.get('sessionPersistence')` 取（需有 `stat` 方法；缺席时只认内存里的活会话）。

`Config` 为手写 Standard Schema（`~standard.validate`），字段：
- 工作台：`sessionDirName`（非空串，默认 `.annotator`）、`maxFileBytes`、`maxFilesPerSave`、`auditSegmentLines`、`historyKeep`（正数，取整）。
- 训练代理：`trainBaseUrl→baseUrl`、`trainToken→token`、`trainUser→user`、`trainPassword→password`（字符串，trim）、`trainTimeoutMs→timeoutMs`（数字 ≥200）、`trainPublishTimeoutMs→publishTimeoutMs`（数字 ≥1000）。

`apply` 内 `ctx.effect` 注册三组路由并在清理函数里逐个调用 disposer：
1. `registerWorkbenchRoutes({connection, fs, agents, sessionPersistence?}, config)`；
2. `registerTrainingRoutes({connection}, {baseUrl?, token?, user?, password?, timeoutMs?, publishTimeoutMs?})`；
3. `registerRefLimitsRoute({connection}, name => ctx.get?.(name))`。

### 6.3 会话投影：8 个单元（`src/session.ts`）

`apply(ctx)` 以 `ctx.inject(['sessionProjections'], cb)` 异步循环 `register(definition)` 注册 8 个投影。投影定义契约（鸭子类型，免 zod）：`{ key, stateSchema:{parse}, init(), apply(state,event), wire:{ viewSchema:{parse}, view(state) }, stateVersion }`。

| key | stateVersion | 消费事件 | state 形状 | wire view |
|---|---|---|---|---|
| `phases` | **5** | `plugin:dsh-ui-workflow/stage`、`user/message`（`[需求]`/`[需求补充]`→P1 in_progress；`[标注完成]`→P3 in_progress）、legacy `todo/write`（仅 `explicit=false` 时） | `{ phases: Record<P1..P4,'pending'\|'in_progress'\|'completed'>, explicit: boolean }` | `{ phases }`（`explicit` 不外泄） |
| `showcase` | **11** | `deliverables/presented`（仅文档/数据/代码扩展名）、`stage` 事件更新 `currentStage`、`user/message` 需求报文→当前阶段 P1、legacy `todo/write` | `{ groups: LedgerGroup[], currentStage: string\|null, explicit: boolean }` | `{ groups }` |
| `gallery` | **9** | 同 showcase，仅图片扩展名 | 同上 | `{ groups }` |
| `returns` | **2** | 人工 `user/message` 的 `type:'file'` 附件块（不含 image 块；跳过需求报文） | `{ groups: [{seq,time,files:[{name,bytes}]}] }` | `{ groups }` |
| `labeling` | **4** | 人工 `user/message` 文本：`[标注方式]`→mode、`[质检方式]`→qaMode+qaModeAt、`[补充材料] N 个文件`→supplemented 累加 | `{ mode:'auto'\|'team'\|null, qaMode:'sample'\|'full'\|'skip'\|null, qaModeAt:number, supplemented:number }` | 同 state（经 schema 归一） |
| `request` | **1** | 人工 `user/message` 的需求报文（`parseRequestMessage`） | `{ submissions: [{seq,time,first,text,images,datasets,refAnnotations}] }` | `{ submissions }` |
| `understanding` | **9** | `plugin:dsh-ui-workflow/understanding`、`turn/start`、人工 `user/message` | `ConfirmState`（`foldConfirm`，`confirmStateOf` 校验） | 同 state（记忆化） |
| `training` | **1** | 旧 `plugin:dsh-ui-workflow/train-link` | `TrainState`（`foldTrain`/`trainStateOf`） | 同 state（记忆化） |

通用纪律（所有投影必须满足）：
- **无关事件原样返回同一 state 引用**（`Object.is` 纪律）；**state 未变时 wire view 返回同一引用**（`makeMemoView` 或单槽 `lastState/lastView` 工厂），否则下游重复发布/重渲染。需要变换形状的 view（ledger、labeling、request）各自实现但同样记忆化。
- `stateSchema` 是 checkpoint 恢复前最后防线：结构非法即抛 `Error`；字段按白名单收窄（坏数据丢弃，不崩面板）。
- **改 fold 语义或 state 新增字段必须递增 `stateVersion`**，否则旧缓存不重放、界面永久停在旧口径。当前值即上表加粗值。
- 台账常量：`MAX_GROUPS=200`（每组 `{seq,time,turn,stage,files:[{path,description?}]}` 截尾保留最近 200 组）；`DOC_EXT=['md','markdown','json','jsonl','csv','txt','html','yaml','yml','py']`；`IMAGE_EXT=['png','jpg','jpeg','gif','webp','bmp','svg']`。

`phases` 投影核心规则（实现于 `stage-core.ts`，工具/投影/守卫共用）：
- 常量 `STAGES=['P1','P2','P3','P4']`、`PHASE_RANK={pending:0,in_progress:1,completed:2}`、`STAGE_EVENT='plugin:dsh-ui-workflow/stage'`、`LABELING_DONE_MARK=/^\s*\[标注完成\]/`。
- `phasesOf(stage,state)`：进入 Pn 意味着 P1..P(n-1) completed、Pn = state、其余 pending。
- `mergePhases(prev,next)`：逐键取高水位（只进不退）；无变化返回 `prev` 同一引用。
- `foldStage(state,event)`：
  - `STAGE_EVENT`：`data.stage` 必须合法；`state==='completed'` 则 completed 否则 in_progress；`mergePhases(state.phases, phasesOf(...))`；`explicit=true` 且结果引用未变时返回原 state。
  - `user/message`（`source.kind==='user'`）：文本满足 `parseRequestMessage(text)!==null` → `{stage:'P1',state:'in_progress'}`；匹配 `LABELING_DONE_MARK` → `{stage:'P3',state:'in_progress'}`；高水位合并（晚到的需求报文不会把 P2–P4 拉回）。
  - `todo/write`：仅当 `explicit===false`，按 `phasesOfTodos`（条目 content 匹配 `/^(P[1-4])\b/`）合并，`explicit` 保持 false。一旦见过显式事件，todo 完全不参与。
- `validateStageArgs(raw,{current})`：`stage` 必须 P1–P4（错误：`invalid stage: ...`）；`state` 缺省 in_progress，非法则 `invalid state: ...`；单调性 `target < reached`（reached=当前非 pending 的最靠后阶段）拒绝：`stage cannot move backwards: already at Pn, refusing Pm. Keep the current stage when reworking an earlier step; do not pull the progress bar back.`
- 辅助：`currentStageOf(phases)`（最后一个非 pending，全完成仍为 P4）、`currentInProgress(phases)`（最小 in_progress 或 null）、`landingStageOf(phases)=currentInProgress ?? currentStageOf`。

台账 `applyLedger` 的阶段归属：
- `currentStage` 由 `STAGE_EVENT` 或需求报文推进，`advanceStage(prev,next)` 只进不退；`explicit` 一旦为真 todo 不再参与。
- `deliverables/presented` 只收 `data.files` 中白名单扩展名；`pathStages` 全一致且序位 ≥ 当前阶段才采用 `stageOfPath`，否则回落 `currentStage`。每次 present 一组，截尾 200。
- `stageOfPath`（`stage-map.ts`）：`qa/`、`s8_`、basename ∈ {qa-report.md,qa-report.json,supplement.json,findings-summary.json,spot-check.jsonl} → P3`；`export/`、`s9_`、basename ∈ {train.json,test.json,data.json,data_{train,val,test}.jsonl,README.md} → P4`；basename ∈ {标注指南.md,annotation-guideline.md}、`requirement.json`/`requirement.vN.json`、`synthesis/`、`s[0-6][_-]` → P1；`s7_`、`annotations-raw/` → P2；否则 null。
- `STAGE_RE=/^(P[1-5]|S([0-9]|10))$/`；`STAGE_TO_TAB`：S0–S6→P1、S7→P2、S8→P3、S9/S10→P4、P5→P4；`STAGE_NAMES={P1:'需求沟通',P2:'视觉标注',P3:'质检',P4:'多模态语料合成'}`；`stageTab`/`stageRank` 派生。

`labeling` 解析规则：`labelingModeOf(text)` 必须含 `[标注方式]` 才判定，先判 `智能标注`→'auto'，再判 `团队` 或 `人工标注`→'team'；`qaModeOf` 含 `[质检方式]`，**先判 `跳过`**→'skip'，再 `全量`→'full'，再 `抽样`→'sample'；`supplementCountOf` 取 `[补充材料] N 个文件` 的 N，仅 N>0 入账，累加不覆盖；处理顺序：mode → supplement → qaMode（last-wins，记 `event.time` 为 `qaModeAt`）。

`returns` 只收 `type==='file'` 块且 `attachment.name` 非空，`bytes` 非负则取否则 0；`parseRequestMessage(text)!==null` 的用户消息整条跳过（P1 参考资料不算回传）。

### 6.4 工具半

#### 6.4.1 `set_stage`（`src/stage.ts`，导出 `./stage`，`inject=['tools']`）

- 注册 `ctx.tools.register({ name:'set_stage', description, parameters, output:{schema,render}, execute, presentCall })`，落事件用 `appendPluginRecord(agent.session, 'plugin:dsh-ui-workflow/stage', record)`。
- 入参 Schema：`{ stage: enum P1..P4 (required), state?: enum in_progress|completed }`；输出 `{ stage, state, phases }`。
- `execute`：`exec.agent.session.snapshotEvents()` 用 `foldStage` 折出当前台账 → `validateStageArgs` 失败即 `throw new Error(error)`；成功写 `StageRecord { stage, state, turn }`（`turn` 取最后一个 `turn/start.data.turn`，缺省 0），再 `foldStage` 返回 `{stage,state,phases}`。
- `presentCall` 返回 `{ card:'generic', title:(completed?'完成 ':'进入 ')+stage+' · '+中文名, kind:'other' }`；工具结果渲染文本：in_progress →「现在进入阶段 Pn（中文名）。进度条已更新。」；completed →「阶段 Pn（中文名）已标记为完成。进度条已更新。」
- description 写明四个阶段名、一次调用即可（进入 Pn 隐含之前完成）、禁止向更早阶段迁移。

#### 6.4.2 `confirm_understanding`（`src/confirm.ts` + `confirm-core.ts`，导出 `./confirm` / `./confirm-core`，`inject=['tools']`）

**唯一职责：P1 的两段确认（方案轮 / 试标轮）**。无 `plan` 且无 `trial:true` 的调用直接拒绝；`ambiguities` 一律拒绝（旧日志仍可被 `confirmRecordOf` 收窄回显）。

工具入参 Schema 顶层字段（`required:['summary']`）：
- `summary: string`：**≤40 字**（`MAX_SUMMARY_LENGTH=40`，超出拒绝），非空，过 `scanTerms` 术语 lint（命中 hard 档即拒绝；用户亲笔词豁免）。
- `planFile: string`：与 `plan` 互斥；读会话目录内 JSON（`resolvePlanFilePath(cwd, rootId, requested, {resolve,sep})` 只许落 `<cwd>/.annotator/<rootId>/…`，越界返回错误提示）；`planBodyOfFile` 接受直接卡对象或 `{card:{…}}`，必须有 `goal`；读后等价于 `plan`。
- `plan: object`：`required:['goal','reasoning','annotations','answerSamples']`；字段：
  - `goal: string`（要过术语 lint）
  - `reasoning: string[]`
  - `annotations: [{ what, howMany, why?, values?: Record<string,string[]> }]`（`what/howMany` 必填；`values` 槽位→取值表，**空数组合法**=开集槽）
  - `answerSamples: string[]`（1–2 条手写示例，正+否；坐标组 `[[x1,y1,x2,y2;…]]`，`、` 仅分隔不同属性/角色组）
  - `capabilities?: [...]`（DEPRECATED，仅旧会话校验）
  - `steps?: [{ id, op, params?, emit?: string|string[], binding?: null|{kind,label?,entity?,slot?,values?,cardinality?,role?}, next?: [{when?,goto}] }]`（`id/op` 必填；binding `kind ∈ image_label/region_box/instance_box/slot_value`；`next` 穷尽场景分支）
- `planRevision?: 'user-requested'|'spec-conflict'`：仅试标已 ok 后重开方案确认必填。
- `trial?: boolean`：试标确认轮；与 `plan` 互斥，且必须 `env.planAccepted===true`。
- `notice?: boolean`：方案修订通知轮；必须同时带 `plan` 与 `planRevision`、与 `trial` 互斥、且已有被确认方案（`trialAccepted || planAccepted`）；不进 `active`、不阻塞回合。

输出 Schema：`{ id, status:'open', round:'plan'|'trial', replacedId?, warnings?, hint }`（`id/status/round/hint` 必填）。

**`validateConfirmArgs(raw, env)` 校验顺序**（`env={activeId, stage?, userTerms?, planAccepted?, trialAccepted?}`）：
1. 非对象 → 拒绝；`plan===undefined && trial!==true` → 拒绝并指向 `ask_user_question`。
2. `summary` 非空、长度 ≤40、`scanTerms` 无 hard 命中。
3. `plan` 给出 → `validatePlanArgs`（含 `planBodyOf` 规范化、`values` 空数组合法、槽位与 `steps[].binding.values` 交叉补齐并给 warning、`answerSampleBoxWarnings`）；`plan.goal` 再过术语 lint；合并 `warnings`（含 `planStructureWarnings`：缺 next / binding 未说标什么，只警告）。
4. `trial && plan` → 拒绝（`trial=true 与 plan 不能同时给…`）；`trial && !planAccepted` → 拒绝（先方案确认）。
5. `plan && trialAccepted`：无 `planRevision` 拒绝（列两条合法理由）；非法枚举值拒绝。
6. `ambiguities` 给出且非空（或非数组）→ 拒绝。
7. `notice` 四条硬拦（带 plan / 非 trial / 合法 planRevision / 已有 accepted plan 或 trial）。
8. 返回 `{ok:true, replaced: env.activeId, warnings, record:{ summary, ambiguities:[], allowFreeForm: raw.allowFreeForm!==false, stage: 合法 StageId 或 null, plan?, planRevision?, trial?, notice? }}`。

**工具 `execute` 流程**：要求 `exec.agent`；若给 `planFile` 先读入并转成 `plan`（同时给 `plan` 抛错）；`snapshotEvents()` → `confirmStateOfEvents` 得 `ConfirmState`，`stageOfEvents` 得当前阶段，`userTermsOfEvents` 得豁免，`hasAcceptedPlan/hasAcceptedTrial` 得闸门；`validateConfirmArgs` 失败 `throw`；生成 `id = 'u-' + Date.now().toString(36) + '-' + rand6`；`appendPluginRecord(agent.session, CONFIRM_EVENT, {...record, id, turn: state.turn})`；`round = record.trial===true?'trial':'plan'`；回执 `hint` 依 notice / trial / plan 三种（notice 提示继续 P2 按新方案处理；trial 提示本轮无试标图时主按钮禁用；plan 提示用户 ok 后再试标并另开 trial）。

**纯逻辑常量**：`CONFIRM_EVENT='plugin:dsh-ui-workflow/understanding'`、`CONFIRM_REPLY_MARK='[理解答复]'`、`MAX_CONFIRM_HISTORY=20`、`MAX_CONFIRM_OPTIONS=3`、`MAX_CONFIRM_AMBIGUITIES=2`、`MAX_SUMMARY_LENGTH=40`、`MARK_WINDOW=240`、`EMPTY_CONFIRM_STATE={active:null,last:null,history:[],turn:0,seq:0}`。

**`ConfirmRecord` 字段**：`id, summary, ambiguities[], allowFreeForm, stage:P1–P4|null, plan?:PlanBody, trial?:true, planRevision?, notice?:true`。
**`ConfirmLast`**：`{ id, outcome:'ok'|'revise'|'superseded', record:ConfirmRecord|null, turn, seq?, time }`。
**`ConfirmState`**：`{ active, last===history[0], history(新→旧,≤20), turn, seq, planSeqs?: number[] }`。

**`foldConfirm(state,event)`**：
- `CONFIRM_EVENT`：`confirmRecordOf(data)` 非法则原样返回；`turn` 取 `data.turn`；`seq` 取 `event.seq>0`。`notice===true` → 记一条 `outcome:'ok'` 进 history、`planSeqs` 前插 seq，**不进 active**。否则：若有 active 先压一条 `outcome:'superseded'`；带 `plan` 且非 trial 且有 seq → `planSeqs` 前插；设 `active=record, last=history[0], turn, seq`。
- `turn/start`：`data.turn` 变化则更新 `turn`，否则同一引用。
- `user/message`（source.kind=user，且 `active!==null`）：`parseConfirmReply(text)`：无标记 → `outcome='superseded'`；有 → `result==='ok'?'ok':'revise'`。压 history，`active=null, last=history[0]`。
- `pushHistory`：id 去重，新条目置顶，截断到 `MAX_CONFIRM_HISTORY`；同 id 同 outcome 幂等返回原引用。

**`parseConfirmReply(text)`**：只扫前 240 字符；必须含 `[理解答复]`；`id=([^\s，,）)]+)` 取 id（无则 null）；`result=(ok|revise)`，非 ok 一律 revise。
**`replyTextOf({id,result,answers?,freeText?,detail?})`**（客户端提交答复的固定文案）：
```
[理解答复] id=<id> result=ok|revise
意图：确认无误 | 意图：要求修改
处理要求：…（ok 版：用户认可这一轮的内容。按此继续，不要再重复一遍；把已确认的结论写进 specs/decisions.md 留痕。）
         （revise 版：用户对这一轮的内容有不同意见，按他写的/说的逐条改；…并在 specs/decisions.md 记一行。改完再给一版（可再开一次本确认），不得在没对齐的情况下继续往下走。）
- <answer.id> <answer.question> → <picked join '、' 或 '（未选）'>（备注：<note>）
free: <freeText 换行压成空格>
<detail 原样多行>
```
**派生**：`acceptedPlanTurnOf`（最近一条 ok 且 record 有 plan 且非 trial 的 turn）、`latestPlanNoticeOf`、`hasAcceptedPlan`、`hasAcceptedTrial`、`confirmOutcomeLabel`、`earlierConfirmsOf`。全部 form 只在旧事件上回显：`deriveForm(ambiguities) = ambiguities.length===0 ? 'confirm' : 'choice'`。

**方案卡派生**（`derivePlanCard` / `planDriftOf` / `planStructureWarnings`，client 与 `plan_derive.py` 同口径）：四块为 ①目标 `goal` ②模型分析思路 `reasoning[]`（给 steps 时可由 `steps` 派生）③标注要做的事 `annotations[]`（每项 `what` / `howMany` / `why?` / `values` 子项）④答案长相 `answerSamples[]`。无 `sufficiency` 块。②③ 中算子名必须翻成中文人话，措辞表 `OP_SEMANTICS` / `OP_PURPOSE` 必须与 `plan_ops.py` 的 `_CARD_SEMANTICS` / `_CARD_PURPOSE` 逐条相同（锁：`tests/plan-reasoning.spec.ts` + `test_plan_ops.py` 18b/18c）。`derivePlanCard` 还输出与 `steps[]` 的漂移检查（步骤要求标但 annotations 未提 → flag）。

### 6.5 守卫与提示词半（均由 preset 行挂进 agent scope，父子代理各自挂）

所有 guard 走 `ctx.tools.guard(fn)`（同步、单调、只能拒绝，返回字符串即拒绝、`undefined` 放行），`inject=['tools']`。

#### 6.5.1 `scope.ts`（导出 `./scope`）

`Config = { sessionDirName?: string（默认 '.annotator'）, extraReadRoots?: string[] }`（手写 Standard Schema）。
- 允许根：`sessionRoot = resolve(cwd, sessionDirName, rootId)`（rootId 沿 `header.parentSession` 上溯 ≤64 跳）+ `extraReadRoots`（部署挂 `<DSH_HOME>/attachments/v1` 与技能 references/templates 目录）。
- 读类工具路径字段：`read/read_image → file_path`，`glob/grep/str_replace_editor → path`；写类：`write/edit → file_path`。
  - 读/写路径按 `resolve(cwd, requested)` 词法判定 `isWithin(root,target)`（Windows 忽略大小写）。
  - `glob/grep` 省略 `path` 直接拒绝（否则默认搜整个工作区）。
  - 读类命中 `templates/*.py`（任意层级）拒绝（提示看 `p1.py --help/doctor/explain/schema/doc` 或 `step1 visuals` / `p1.py crop`）；`grep` 指向 `templates/` 目录也拒绝。
- `present`：逐个 `files[].path` 必须落在 readRoots 内。
- **shell（`bash/pwsh/shell`）不做路径围栏**，但过 `checkShellCommand`：
  1. `.annotator` 引用：会话 root 内（含嵌套）允许/清理；其它会话目录（`.annotator/<其他 id>`）与裸 `.annotator` 拒绝；通配符在 id 位置放行；变量展开后能解析的按解析结果判。
  2. 先抹掉 readRoots、cwd、rootId、`.annotator/<rootId>` 字面量，再匹配 `SENSITIVE_SHELL_PATTERNS`：benchmark/评测目录（`bench|bench25|benchmark|agent-benchmarks` 等）、`annotation-agent-benchmarks`/`bench25-*`/`new9_dataset`/`WEEKEND_`、`results_*`、evaluator/evaluation/scoring/scorecard/rubric/REPORT_full 等、中文「评测|评分|打分|测评」、`tests` 目录与 `test_*.py`、`traces` 目录与 `-(full|weekend|pilot|baseline)-20YYYYMM`、受保护外部目录（`26q4`、`annotation-agent-offline`、`.pytest_cache`、`p1_plan_probe`）。命中即拒绝并给 `shellDenialReason`。
  3. 模板源码保护：剥离允许的直接执行形态（`[ENV=val …] python3 [-flags] "…templates/x.py" …` 在命令开头或 `cd <模板目录> && python3 …`；简单变量别名 `X=...` 后 `$X` 执行）后，剩余出现 `templates/*.py` 或 `templates/` 目录操作 → 拒绝。
  4. inline python（`-c` / heredoc / stdin）里出现 `PIL/Pillow/ImageDraw/ImageFont/…/cv2/opencv/imwrite/imread/VideoCapture/imageio/skimage/matplotlib.image` → 拒绝，提示走 `p1.py step1` visuals / `p1.py crop`。

#### 6.5.2 `wait-guard.ts`（导出 `./wait-guard`）

两路等待通道互斥：`ask_user_question` 与 `confirm_understanding` 同时只能开一个。
- 模块级缓存：`confirmStates: Map<sessionId,ConfirmState>`（`session/event` global 监听，用 `foldConfirm` 增量更新）；`pendingAsks: Map<sessionId,string[]>`（`tool/call` 且 `data.name==='ask_user_question'` 加 `data.callId`，对应 `tool/result` 的 `data.message.toolCallId` 回来删）。
- guard：调 `ask_user_question` 时若 `confirm.active!==null` 拒绝（「本会话已有一个未结束的「理解确认」…」）；调 `confirm_understanding` 时若 `asks.length>0` 拒绝（「…有一个待回答的选择题…」）。
- 导出测试探针：`confirmStateOfSession`、`pendingAsksOfSession`、`resetWaitGuardState`。重启缓存丢失可接受（重启后无进行中等待）。

#### 6.5.3 `question-lint.ts` + `question-lint-core.ts`（导出 `./question-lint` / `./question-lint-core`）

`Config={ termSeverity:'deny'|'warn' }`（默认 deny）。host 半对 `ask_user_question` 调 `lintAskArgs(execution.arguments,{userTerms: userTermsOfEvents(session.snapshotEvents()), termSeverity})`；无 agent 放行；会话不可读按无豁免处理。

`lintAskArgs(rawArgs,{userTerms?,termSeverity?})` 规则（常量 `MAX_QUESTION_LENGTH=40`、`MAX_SINGLE_OPTIONS=4`、`MAX_MULTI_OPTIONS=8`、`SOFT_MAX_QUESTIONS=4`）：
- 入参非对象拒绝；`questions` 必须非空数组。
- 题数 >4 → warning（不拦）。
- 每题的 **拒绝项**（`denyReasons`）：
  1. `question` 为空或长度 >40（提示「题干只写要用户判什么」）。
  2. 非空 `header` 与前面某题重复（同一维度应合并为多选或换标题）。
  3. 对 `header`、`question`、每个选项的 `label` 与 `description` 逐个扫描：
     - `scanTerms`（hard 档）：`termSeverity==='deny'` 时命中即拒绝（汇总 `rewrites` 附 `rewriteHint`）；`warn` 时降为 warning。
     - `scanSoftTerms`、`explainMissing`、`SCOPE_CONFUSION`（`/不用标/`、`/只在图上框/`、`/只标[^。；]*$/`、`/不需要框/`）→ 只 warning。
     - `ARTIFACT_PATTERNS`（`xxx.(json|jsonl|md|csv|txt|zip|7z)`、`specs/`、`.annotator/`、`train/test/data.json`）→ 拒绝（题干不复述文件名）。
  4. **推荐项（首项）同时出现「不算答案」与「不框」**：`ANSWER_SCOPE_WORDS`（不算/不属于/不参与结论/不进答案/不算答案）与 `NO_MARK_WORDS`（不框/不用框/无需标注/不用标/不需框）两组在同一选项的 label 或 description 都命中 → 拒绝（文案 `SCOPE_DENY_HINT`：合法两种写法 ①不写进答案但要单独框出来当参照物；②无关连框都不用）。
  5. **交付范围类提问**（两段任一）：任一面同时命中 `SCOPE_ASK_VERB`（标/标注/做/筛/挑/用/选 + 哪些/哪一批/哪一套/哪部分/哪个集合）与 `SCOPE_ASK_POOL`（`N 张|张里|批|套|集合|训练集|测试集|划分|train|test`）；或存在 pool 命中且任一选项命中 `SCOPE_ASK_OPTION`（只标/仅标/全标/都标/标全部/只框/全框/一起标）→ 拒绝（交付范围由交付物决定）。
  6. 选项结构：
     - 无 options 拒绝；数量 > `multi?8:4` 拒绝；单选 <2 拒绝。
     - 每个选项 `label` 空拒绝；`description` 空拒绝。
     - `/(recommended)/i` 出现在 label 拒绝（改「（推荐）」）。
     - `PSEUDO_OPTION` 拒绝（`^(?:以上)?(?:其他|其它|都不是|以上都不是)…(?:说明|补充|另说|来说|填写|输入)`、光秃「其他/其它」、`我来说明`、`我补充说明`、`我另说`、`跳过`、`无需选此项`、`请用上方…`）。理由：提问面板底部本就有自由输入框。
  7. 首项（推荐项）`description` 含 `WORKLOAD_WORDS`（`标注量/标注成本/工作量/标注最省/更省标注/更累/翻倍/标注负担`）→ 拒绝（推荐只能基于用户原话/已有标注形态/勘察结论，代价放非推荐项说明）。
- 有任一拒绝项 → `{ok:false,error:'这道题用户读起来会卡住，请改写后重发：\n· …'+rewriteHint}`；否则 `{ok:true,warnings}`。

#### 6.5.4 `present-guard.ts` + `present-guard-core.ts`（导出 `./present-guard` / `./present-guard-core`）

`presentFactsOfEvents(events)` 用 `foldStage` + `foldConfirm/hasAcceptedPlan` 折出 `{stage: currentStageOf(phases), planAccepted}`。`lintPresentArgs(args,facts)`：
- 只检查 `present` 的 `files[].path` 中扩展名 ∈ `IMAGE_EXT` 的图片；无图片放行。
- **仅当 `stage===null || stage==='P1'` 且 `!planAccepted` 时拒绝**（P2–P4 一律放行；P3《质检报告》内嵌图、P4 语料图都允许）；文档类（`requirement.json` 等）永远放行。拒绝文案须包含被拦文件名（多张时 `x 等 N 张`）并指路（位置写进 `specs/label_confirm.json`、请用户补参照图画框、或方案确认后以 `trial_audit.py` 叠加图 present）。
- 无 agent / 会话不可读两种边界：无 agent 放行；不可读按 `{stage:null,planAccepted:false}` 拒绝。

#### 6.5.5 `session-init.ts`（导出 `./session-init`）

`SESSION_SUBDIRS`（唯一清单，顺序固定；**共 11 个，不含 `workbench/`**）：
`input/images`、`input/references`、`input/annotations-raw`、`input/cbo-examples`、`input/trial-raw`、`specs`、`runs`、`qa`、`export`、`presented`、`synthesis`。
- `rootSessionIdOf(ctx, agentId, firstParent)`：沿 header.parentSession 上溯 ≤64 跳。
- `initSessionDirs(sessionRoot)`：对每个子目录 `mkdir(recursive)`，返回新建清单。**只建目录不建文件**。
- `ensureSessionDirs(ctx, agent, dirName)`：从 agent.session.header 取 cwd（缺失 warn 一次返回）；幂等（进程内 `ENSURED_LIMIT=512` 记已处理 key，`resetSessionInitState()` 清空供测试）。
- 挂两条监听：`ctx.on('agent/created', ({agent}) => ensureSessionDirs(...).then(()=>undefined, ()=>undefined))`（**要 await**，serial 事件，失败不得 veto 会话）；`ctx.on('agent/pre-step', async ({agent}, next) => { const decision = await next(); if (decision?.kind==='enter') { try{ await ensureSessionDirs(...) }catch{} } return decision })`（waterfall，**兜底**：preset 常在 agent 创建后经 recompose 才挂上；任何失败不改变 decision）。
- 锁：`tests/session-init.spec.ts`、`dsh-preset-annotation/tests/test_session_dirs.py`（persona 清单与本常量一致）。

#### 6.5.6 `vars.ts`（导出 `./vars`，`inject=['systemPrompt']`）

`ctx.systemPrompt.variable('sessionid', context => context.agent?.id)`。变量名必须匹配 `/^[a-z][a-z0-9_]*$/`；agent 作用域行使每个会话解析到自己的 id。**persona 与技能禁止写字面 `<sessionid>`，必须写 `{{sessionid}}`**（`tests/budget.spec.ts` 断言：系统提示词里字面 `<sessionid>` 不得出现且 `{{sessionid}}` 必须出现）。

#### 6.5.7 `glossary.ts`（被 confirm / question-lint / 客户端共享）

- `GLOSSARY: { internal, plain, tier:'hard'|'soft'|'product', banned }[]`（唯一出处）：
  - **hard**（命中即拒）：英文工件/枚举 `answer_shape→答案长什么样`、`scope=subset→答案里只列命中的异常位置（正常件写进分析理由）`、`subset→只列命中项`、`role=reference→正常对照件（只进分析、不出坐标）`、`role=gate→用于判断「不该报警」的实体`、`granularity=instance→逐个目标给位置`、`granularity=image→整张图给一个结论`、`granularity=region→按区域给结论`、`granularity→按什么单位判`、`logic.rules→判断规则`、`binding→这一步要标的项`、`annotations.jsonl→标注文件`、`CBO→标注文件`；中文方言 `判据→什么情况算`、`口径→标准`、`否决→什么情况下不报`、`正样本→该报的样子`、`负样本→不该报的样子`、`证据链→判断依据`、`实例→每一处`、`落点→在图上哪一处`、`空证据→这一类这次没有样张`、`免判→这种情况不用判`、`算子→检查步骤`、`槽位→属性项`、`召回→漏报率`、`泛化→换个场景也认得出`。
  - **soft**（只提示）：`阈值→门槛`、`粒度/颗粒度→细到什么程度`、`勘察→先看一眼数据`、`spec→标注方案`。
  - **product**（不拦，首次出现需同分句带解释）：`试标→先拿几张图按方案标一遍给你看`、`批注→你在图上画框或划选文字给的意见`、`叠加图→把框画在图上给你的那张图`、`标注面板→右缘那个能改框的页签`、`语料→训练用的问答数据`。
  - 阶段号另表：`STAGE_TOKEN_RE=/\b(?:S(?:[0-9]|10)|P[1-4][a-h]?)\b/gi`，`STAGE_PLAIN`：S0–S6→需求沟通、S7→视觉标注、S8→质检、S9/S10→语料合成、P1→需求沟通、P2→视觉标注、P3→质检、P4→语料合成；仅 hard 档扫。
- `scanTerms/scanSoftTerms`：长名优先（先 `scope=subset` 后 `subset`）；小写匹配；命中更长条目的子串不重复报；`userTerms` 中任一词等于或包含 `needle` 则豁免。`explainMissing`：同分句内 product 词后出现括号解释（≥2 字；`（推荐）` 不算解释）、破折号、或 `就是/也就是/指的是/是指/即/＝/=` 才算解释；否则报缺解释。`humanize(text)`：按 `banned` 条目长名优先替换（吃掉两侧空格）+ 阶段号替换。
- `userTermsOfEvents(events)` **只取用户亲笔**（返回小写去重）：
  - `[需求]`/`[需求补充]`：保留标记行 `[需求…]` 之后的同行原文 + 其它非 `[参照图|数据集|参照图坐标空间|参照图坐标换算|参照图标注]` 开头的行，跳过 `- … rect x=` 或 `- … .(jpg|jpeg|png|zip|7z|tar.gz)` 行；
  - `[理解答复]`：只取 `free:` 之后；
  - `[批注*]` 开头：只取 `备注:` 行；
  - `[标注方式|质检方式|上传完成|补充材料|标注完成|标注面板*]` 开头：返回空串（模板不豁免）；
  - 其余（用户直接打字）：原文。
- `rewriteHint(hits)`：`'用户看不懂这些内部词，请改写后重试：\n· 「term」→ 改成「suggestion」'`。

### 6.6 消息协议与辅助纯模块

- **`request-core.ts`**（host/client 共用）：导出标记 `REQUEST_MARK='[需求]'`、`REQUEST_APPEND_MARK='[需求补充]'`、`REF_IMAGES_MARK='[参照图]'`、`DATASET_MARKS='[数据集]'`、`REF_SPACE_MARK='[参照图坐标空间]'`、`REF_SCALE_MARK='[参照图坐标换算]'`、`REF_ANNOTATION_MARK='[参照图标注]'`、`REQUEST_MARKS`。
  - `composeRequestMessage({text,imageCount,first,datasetCount?,refAnnotations?,refSpace?,refScales?})`：首行 `[需求] <text>` 或 `[需求补充] <text>`；空行后依次追加（有才加）：`[参照图] N 张`、`[数据集] N 个文件`、坐标空间段、换算段、标注段。**`[参照图]` 必须在 `[数据集]` 之前，坐标空间在换算前、换算在标注前**。
  - `composeRefAnnotationLines(items)`：首行 `[参照图标注] N 处`；每项 `- <image> rect x=.. y=.. w=.. h=..`（有备注接 ` ← <备注>`，空白压单空格）；id 缺省按 1..N；随后 `- link <from>-><to> 谓词=<predicate>[ ← <comment>] image=<image>`。
  - `composeRefScaleLines(items)`：先滤掉 `image.trim()===''` 的项，空则返回 `''`。全一致时单图输出 `[参照图坐标换算] 一致（可直接用报文坐标）`，多图输出 `[参照图坐标换算] 全部一致（可直接用报文坐标）`；单图不一致输出 `[参照图坐标换算] 落盘 WxH（按 r.toFixed(3) 换算）`（比例非正/非有限按 `1.000`）；多图不一致输出首行 `[参照图坐标换算] 每图不同`，随后每图一行 `- <image> 一致` 或 `- <image> 落盘 WxH（按 r.toFixed(3) 换算）`。
  - `composeRefSpaceLines(space)` / `buildRefSpace(...)`：坐标空间段 `[参照图坐标空间] WxH` 或 `每图不同`。
  - `parseRequestMessage(text)`：标记必须在**行首**（可前导空白）；描述取标记行剩余 + 后续非标记/非明细行；解析参照图/数据集数量、标注、链接、坐标空间、换算；不存在返回 null。`isSameRequest(a,b)`、`canSendRequest(text)` 供面板禁用判断。
- **`supplement-core.ts`**：`SUPPLEMENT_MARK='[补充材料]'`；`composeSupplementMessage(count,note?)`：`count<=0` 返回空串，否则 `[补充材料] N 个文件` + 可选空行+note（trim）；`parseSupplementMessage(text)`：行首匹配，取第一个整数为 `files`（缺省 0），note 为标记行之后全部 trim；`supplementFilesOf(text)` 返回 files（0 不入账）；`pendingStagedOf(files)` 过滤 `sent!==true`；`stagedAllReadyOf(files,statusOf)`（非空且每项 `image||status==='ready'`）；`stagedUploadingOf`（存在非 image 且 status 非 ready/error）。
- **`annotate-core.ts`**：`SELF_ANNOTATE_MARK='[批注自发]'`；`parseSelfAnnotate(text)` 只扫前 240 字符，提取 `(\d+) 处|段|个` 为 `count`（无则 null）；`selfAnnotateHeaderOf('rect'|'span')` 两行：`[批注自发]（图上画框|文档划选）` + 处理口径（「这是用户主动给出的意见，不是你问过的问题…标注真值仍以标注面板为准，不要凭一句批注回写数据。」）。现行 Agent 没有「批注门」；`request_annotation` 已删除；用户主动批注仍可走此标记。
- **`gate-core.ts`**：仅保留 `normalizePath` / `extOfPath` / `kindOfPath`（文件门/批注门删除后的路径工具）。
- **`ref-projection.ts`**：参照图落盘尺寸投影/换算辅助（配合 `ref-limits-host` 与 client `request-refs.ts`）。

### 6.7 工作台 host：`workbench-host.ts` 与 `workbench-scope.ts`

#### 6.7.1 作用域与配置

`DEFAULT_CONFIG = { sessionDirName:'.annotator', maxFileBytes: 2*1024*1024（2 MiB）, maxFilesPerSave: 200, auditSegmentLines: 5000, historyKeep: 100 }`。
`resolveScope(ctx, config, sessionId, signal)`：
- `sessionId` 空 → 400 `缺少 sessionId`。`headerOf`：先查活 agent `ctx.agents.get(id)?.session?.header`，否则 `sessionPersistence.stat(id)`（需 `stat` 方法）。无 header → 404 `会话不存在或未加载：<id>`；无 `header.cwd` → 409 `该会话没有工作区，无法读写标注文件`。
- 上溯 `header.parentSession` ≤64 跳得 `rootId`。
- 目录：`sessionRoot=<cwd>/.annotator/<rootId>`；`annotationsDir=<root>/input/annotations-raw`；`referencesDir=<root>/input/references`；`trialDir=<root>/input/trial-raw`；`workbenchDir=<root>/workbench`；`truthBaselineDir=<root>/workbench/baseline`；`trialBaselineDir=<root>/workbench/trial-baseline`；`runsDir=<root>/runs`。
- 口径 `WorkbenchScopeId='truth'|'trial'`（`workbench-scope.ts`）：`scopeIdOf` 缺省 truth；`withScopeId(scope,'trial')` 只把 `annotationsDir` 换成 `trialDir`，审计目录共享。`TRUTH_SUBDIR='input/annotations-raw'`、`TRIAL_SUBDIR='input/trial-raw'`、`LEGACY_TRIAL_ROUND='_legacy'`、`ROUND_NAME_RE=/^[A-Za-z0-9_.-]{1,64}$/`；`roundIdOf(raw)` 非法回落 `_legacy`；`latestTrialRoundOf(runDirNames)` 取最新 `run-NNN`；`trialBaselineDirOf(baseDir, round)` = `<base>/<round>`（`_legacy` 时兼容平铺旧路径）。
- 文件名安全：`normalizeRelName(name)` 将 `\` 归一为 `/`，拒绝绝对路径、`..`、非法段（`SAFE_SEGMENT=/^[^/\\:*?"<>|\u0000]+$/`），只接受 `.json`（`SAFE_NAME`）；`ARCHIVE_RE=/\.(zip|7z|rar|tar|gz|tgz)$/i`；`resolveAnnotationPath` 保证结果在 `annotationsDir` 内（词法规范化，Windows 忽略大小写）；越界抛 `ScopeError(400, …)`。`ScopeError.status` 决定 HTTP 状态。

#### 6.7.2 路由总表

所有路由经 `ctx.connection.fetch.register({ path, methods, requestBody:'buffered', fetch })` 注册，JSON 响应头 `content-type: application/json; charset=utf-8` + `cache-control: no-store`；错误体 `{error}`（`ScopeError` 用自身 status，其余 500 并 `console.warn('[workbench] 请求失败：…')`）。GET 用 query `sessionId`、`scope`（缺省 truth）；POST 用 JSON body（空体视为 `{}`；非 JSON/非对象 → 400）。

| 路由 | 方法 | 请求 | 响应（成功） |
|---|---|---|---|
| `/api/workflow/workbench/index` | GET | `?sessionId&scope` | `WorkbenchIndex`（见下）；`scope=trial` 时先 `seedTrialBaselines` 再返回并附 `round` |
| `/api/workflow/workbench/count` | GET | `?sessionId` | `{ truth, trial, images }`（30s TTL + 目录 mtime stamp 缓存，Map>200 清空） |
| `/api/workflow/workbench/files` | GET | `?sessionId&scope` | `WorkbenchFiles`：`{ files:[{name,version,text,baseline?}], failed:[{name,message}], resets?:string[], rewrites?:string[] }`；`scope=trial` 时 `resets` 非空则把 `file.baseline.reset` 审计事件落盘 |
| `/api/workflow/workbench/file` | GET | `?sessionId&scope&name` | `{ name, version, text }`；不存在 404；超 `maxFileBytes` 413 |
| `/api/workflow/workbench/references` | GET | `?sessionId` | `{ dir, images:[{name,bytes,mtime}] }`（仅 `.png/.jpg/.jpeg/.gif/.webp/.bmp`，按 name 排序，目录不存在 `[]`） |
| `/api/workflow/workbench/qa-rules` | GET | `?sessionId` | `QaRulesSummary`（读 `qa/qa-report.json` 的摘要；无文件返回 `EMPTY_QA_RULES`） |
| `/api/workflow/workbench/trial-diff` | GET | `?sessionId&round?` | 试标口径全部正文+基线（`scope='trial'` 强制；`round` 缺省最新 run） |
| `/api/workflow/workbench/audit` | GET / POST | GET `?sessionId`；POST `{sessionId, events:IncomingEvent[]}` | GET：读全量流水（`{events, …}`，分段文件）；POST：`{ written, seq }` |
| `/api/workflow/workbench/save` | POST | `{ sessionId, scope?, files:[{name,text,expectedVersion}], events? }` | `{ outcomes:[{name,ok,status:'saved'\|'conflict'\|'rejected',version?,message?}], seq, pruned }` |
| `/api/workflow/workbench/unpack` | POST | `{ sessionId, name, events? }` | `{ written:number, skipped:string[] }`（`UnpackResult`；原 zip 留档；解包后追加审计） |

`WorkbenchIndex` 字段：`scope:{sessionId, rootSessionId, annotationsDir, scope}`、`spec:{path,text|null}`（读 `specs/requirement.json`）、`files: AnnotationFileInfo[]`（`{name,image,version,bytes,mtime}`）、`archives: ArchiveInfo[]`（`{name,bytes}`）、`images: string[]`（相对 `input/images/` 递归路径，`/` 分隔，仅 `.png/.jpg/.jpeg/.gif/.webp/.bmp`，排序）、`excluded:[{name,reason}]`、`auditEvents:number`、`trialCount`、`truthCount`、`round`。

#### 6.7.3 真值枚举、示例排除与计数

- **示例排除**（`isExampleArtifact(stem, exampleStems)` / `exampleArtifactReason`）：`input/cbo-examples/` 下的 `.json` stem 集合为示例集；**`exampleExclusionStems = 示例 stem − input/images/ 下图片 stem`**（例：试标图从数据集选，同一 stem 同时在示例目录与图目录时不算示例）。`enumerateTruthFiles` 与 `countTruthFiles` 共用同一函数。排除项进 `index.excluded` 并带原因（格式示例，不是真值），不进 `files`、不计张数。
- **列举真值**（`enumerateTruthFiles`）：递归 `annotationsDir` 下 `.json`（跳过示例）；每项从文件名/内容解析 `image`（优先 `MediaInfo.FilePath` basename；嵌套路径按 basename 命中 `images`）；`version` 由 `fs.stat` 得；`bytes/mtime` 亦来自 stat；未解包压缩包进 `archives`。坏 JSON 不崩枚举。
- **`/files`**：枚举后逐个 `fs.readText`；读失败（超上限/解析目标失败等）进 `failed` 并继续；读成功且基线存在且与当前正文不同则附 `baseline`（相等省略）。`readFiles` 同时调用 `settleBaselines`：**trial** 口径文件若被 agent 重写（当前内容 ≠ 基线且正文变更加入“agent 重写”判定，如内容与基线 diff 不含用户操作记录/基线记录陈旧）则重置基线并进 `resets`；**truth** 口径只把疑似重写文件名进 `rewrites`、**绝不换基线**。`baselineResetEvent({name}, scopeId, round, sessionId)` 生成 `kind:'file.baseline.reset'` 审计事件。
- **`/count`**：`{ truth: countTruthFiles, trial: countTrialFiles, images: listImages().length }`；`countStampOf` 取相关目录 mtime 串；缓存命中且 `now-at<30_000` 直接返回。
- **`/qa-rules`**（`readQaRules`）：读 `<sessionRoot>/qa/qa-report.json`，输出 `QaRulesSummary`（含 `generatedAt`、规则检查计数/状态、visual 档位/进度信息、`checks: QaCheckInfo[]` 等；结构由 `run_qa.py` 的 `qa-report.json` 决定，见 §5.5）。文件不存在/坏 JSON → `EMPTY_QA_RULES`（`ok:false` 或空统计），不能抛 500。

#### 6.7.4 审计链（`audit-chain.ts` + `meta`）

`IncomingEvent`：`{ ts, kind, actor, clientId, stage, scope?, round?, sessionId, rootSessionId, file?, image?, boxId?, payload? }`；`StoredEvent` 追加 `seq, prevHash, hash`。
- `canonicalLine(event)` 固定键序：`seq, ts, kind, actor, clientId, stage, scope(null), round(null), sessionId, rootSessionId, file(null), image(null), boxId(null), payload(null)`（缺省统一 `null`）。
- `chainHash(prevHash,event)=sha256Hex(prevHash+'\n'+canonicalLine(event))`；`GENESIS_HASH='genesis'`；`sha256Hex` 为纯 JS SHA-256（client bundle 无 `node:crypto`，UTF-8 自实现）。
- `storedLine(event)`：规范化对象的拷贝，去掉 `round`（undefined/null/空串时），再追加 `prevHash`（缺省 genesis）与 `hash`。
- `legacyCanonicalLine(event)`：**无 `round` 键**的旧格式；`verifyChain` 同时接受新旧两种规范化校验（只用于校验，写盘一律新格式）。
- 落盘：`workbench/audit-0001.jsonl` 直接位于 `workbenchDir` 下（4 位序号分段，如 `audit-0002.jsonl`；每段 `auditSegmentLines` 行轮转），每条一行 JSON；`appendAudit` 读最后一段尾行 hash 续链，补 `seq`（全局递增 1 起）；`readAudit` 合并全部分段返回 `{ events, broken, chain }`（`chain` 为 `verifyChain` 结果；坏行只计数不抛错）。
- 快照：`snapshotBefore(workbenchDir, name, beforeText, config)` → 新建六位序号目录 `workbench/history/<NNNNNN>/`，按**相对路径**镜像写入 `<NNNNNN>/<name>`（如 `000001/a/b/x.json`；`beforeText===null` 不写）；保留最近 `historyKeep` 个序号目录，超出的删除并在 `pruned` 返回目录名列表。`/save` 对既有文件每次写入前存旧文。

#### 6.7.5 `/save` 原子流程与 `/unpack`

`saveFiles` 顺序（**先审计后写盘**）：
1. 前置校验整批：每个 item 必须有字符串 `name` 与 `text`；`resolveAnnotationPath` 合法；`utf8Length(text) <= maxFileBytes`（否则 413「文件超过字节上限：…」）；`expectedVersion` 字符串（缺省空串）。任一非法整批拒绝、尚未写盘。
2. `appendAudit(workbenchDir, events, config)`（即便后续写文件失败，账上留“尝试过”）。
3. 逐文件：
   - `resolveAnnotationTarget`（确保 sessionRoot 内，`resolveAnnotationPath` 用 `scope.annotationsDir`）；`fs.stat`：
     - 不存在（新建或被删）：`mkdir(resolve(path,'..'), {recursive:true})`（失败忽略）→ `fs.writeText(target,text,{kind:'createIfAbsent'}, signal, policyOf(scope))`；成功 `{ok:true,status:'saved',version}`，失败 `{ok:false,status:'conflict',message}`。
     - 存在：若 `expectedVersion!=='' && expectedVersion!==info.version` → `{ok:false,status:'conflict',version:info.version,message:'文件已被外部改动（版本不一致），请重新加载后再保存'}`，不写；否则 `snapshotBefore`（old text）→ `fs.writeText(...,{kind:'replaceIfVersion',version:info.version},...,policyOf(scope))`；错误码 `FS_STALE_VERSION` → 「文件已被外部改动（版本不一致）…」，`FS_NOT_OBSERVED` → 「文件已被删除或新建，请重新加载」，其余 `message`。
4. 返回 `{ outcomes, seq: written.map(seq), pruned }`。单文件失败不牵连其它文件。

`readZip(data)`：纯 JS 解析 zip 中央目录（结尾签名 `0x06054b50`、目录项 `0x02014b50`、本地头 `0x04034b50`），只支持 method 0（stored）与 8（deflate，用 `node:zlib.inflateRawSync`）；不支持的方法抛 `ScopeError(415, …)`，结构坏抛 400。`unpackZip(annotationsDir, zipName, signal)`：只接受 `annotationsDir` 内已存在且扩展名匹配 `ARCHIVE_RE` 的归档；**保留包内相对目录结构**，成员经 `normalizeRelName` 清洗（非法段、绝对路径、`..`、非 `.json` 进 `skipped`），**同名文件不覆盖**（进 `skipped`），写入前 `mkdir` 父目录并检查仍在 `annotationsDir` 内；原 zip 保留原位；返回 `{ written, skipped }`。

#### 6.7.6 语义清单（工作台）

- 基线机制：`seedBaseline(scope, name, text)` 首次见到写入、永不覆盖；`readBaseline`；`resetBaseline`；truth 基线目录 `workbench/baseline/`，trial 按轮 `workbench/trial-baseline/<round>/`。`seedTrialBaselines(ctx, config, scope, round)` 在 GET `/index?scope=trial` 时把当前 trial 文件原文播种为基线（只在首次）。`settleBaselines` 在 `/files` 时判定 agent 重写（trial 换基线并记 `resets`；truth 只报 `rewrites`）。`readTrialDiff` 返回 trial 轮次正文与基线供面板计算净差异。
- 路径与权限：`policyOf(scope)` 返回允许写策略（仅 sessionRoot）；所有读写都过 `resolveScope` + `resolveAnnotationPath`；`fs.resolve(path,{signal})` 失败给 404/400。
- `exampleArtifactReason` 文案必须能向用户解释该文件为何不在清单。
- 锁：`tests/workbench-host.spec.ts`（示例与数据集图同名不算示例；数据集图清单为空照旧排除）、`tests/workbench-baseline-host.spec.ts`、`tests/workbench-audit.spec.ts`。

### 6.8 训练入口代理、SSO、参照图上限与 `train-link` 台账

#### 6.8.1 `training-host.ts`（导出 `./training-host`；路由由 `src/index.ts` 调 `registerTrainingRoutes`）

默认配置 `DEFAULT_TRAINING_HOST = { baseUrl:'http://127.0.0.1:26', timeoutMs:2500, publishTimeoutMs:120000 }`；`baseUrl`/`token`/`user`/`password` 由 profile patch 覆盖（**不得在仓库写死 token**）。`ssoHome` 仅供测试，线上取 `process.env.DSH_HOME`。

- `trainingSessionIdOf(raw)`：trim，剥掉 `session-` 前缀；空串表示非法。
- **SSO**（「去训练」免二次登录）：
  - `ssoUserOfHome(home?)`：路径必须是 `.../users/<name>/.dsh`（末段 `.dsh`，倒数第三段 `users`，用户名 `^[A-Za-z0-9_-]{1,40}$`），推不出返回 `undefined`（不猜用户名）；`usersRoot='/' + 前面各段`。
  - `ssoQueryOf(home?, ttlSeconds=120)`：读 `<usersRoot>/<name>/.sso`（trim），读不到/空返回 `undefined`（**不回落到任何共享密钥**）；`exp=floor(now/1000)+max(30,floor(ttl))`；签名 `HMAC-SHA256(secret, 'sso:'+name+':'+exp)` 输出 base64url（`+→-`、`/→_`、去尾 `=`）；返回 `{name, query:'u=<enc>&exp=<exp>&sig=<enc>'}`。
  - `withSso(url, query?)`：只处理 `http/https`；去 `#fragment` 暂存；查询串里删掉已有 `u/exp/sig` 参数后补现签 query；`query` 为空原样返回。
  - 纪律：**每次查询现签、不进任何持久化台账**（否则过期链接长挂面板）；默认 120s；过期与远期都验不过（服务端双向卡）。
- `fetchTrainingStatus(config, sessionId, signal?)`：
  - 鉴权优先级：`config.token` 非空 → `Authorization: Bearer <token>`；否则 `config.user` 非空 → 先 `POST /api/login {user,password}`（失败 `{ok:false,reason:'训练服务登录失败（HTTP n）'}`），从 `set-cookie` 提取 `tc_session=…` 作 Cookie；都没有则匿名。
  - `GET <base>/api/publish/<encodeURIComponent(sid)>/status`，超时取 `max(500,timeoutMs)`（与调用方 signal 合并 `AbortSignal.any`）。
  - 401/403 → `{ok:false,reason:'没有查询权限（HTTP n）'}`；非 2xx → `{ok:false,reason:'查询失败（HTTP n）'}`；网络/超时 → `{ok:false,reason:'查询超时或连接失败：…'}`（不抛错）。
  - 响应解析：`published===true` 才构造 `corpus:{published:true,nTrain,nTest,targetField,fault,createdAt,tag}`（数字非负取整，字符串缺省 `''`），否则 `corpus:null`。`tag` **原样透传**（禁止 agent 侧自拼）。返回**嵌套形状**：`{ ok:true, corpus, total:nTrain+nTest, nTrain, nTest, tag, url?: withSso(data.url, sso) }`（`data.url` 为字符串才带 `url`）。
- `publishCorpus(config, sessionId, signal?)`：
  - 无 `token` → `{ok:false,error:'训练服务还没配好发布 token（config.local.yaml 的 agent.publish_token）'}`，各计数字段 0、`url:''`、`tag:''`、`changed:false`。
  - `POST <base>/api/publish`，头 `Authorization: Bearer <token>`，体 **`{ session:'session-'+sid, if_changed:true, sync:true }`**，超时 `max(500,publishTimeoutMs)`。
  - 非 JSON → 错误「训练服务返回了非 JSON 响应（HTTP n）」；非 2xx → 取 `data.detail` 或「发布失败（HTTP n）」；无 `url` → 「训练服务没有返回「去训练」链接（发布未落库）」。
  - 成功：`changed = data.changed !== false`；`url = withSso(rawUrl, sso)`；`nTrain = data.stats?.train?.records`、`nTest = data.stats?.test?.records`（非负取整）；`tag = typeof data.tag==='string' ? data.tag : ''`（发布响应当场折出 `TrainRemote`，不等 follow-up 查询）。
  - 返回 `{ ok, changed, url, nTrain, nTest, tag, error:null }`；超时/不可达 → `error:'训练服务不可达或发布超时：…'`。
- 路由：
  - `GET /api/workflow/training/status?sessionId` → 非法 id 返回 400 `{ok:false,reason:'缺少 sessionId'}`；否则 `fetchTrainingStatus` 结果（总是 200）。
  - `POST /api/workflow/training/publish`，体 `{sessionId}` → 非法 JSON 400 `{ok:false,error:'请求体不是合法 JSON'}`；缺/非法 sessionId 400 `{ok:false,error:'缺少 sessionId'}`；否则 `publishCorpus` 结果（200）。
- 客户端合并纪律（`client/train-entry.ts::mergeTrainEntry` 与 `train-publish-ui.ts`）：以服务端 `corpus.published` 为准（顶层平铺字段只作旧 host 兼容）；**发布成功响应当场折成 `TrainRemote` 并优先于 follow-up 查询**（`effectiveRemoteOf`）；`train-link` 事件只给旧会话兜底；`/training/status` 必须单独下发 `nTrain/nTest/total`；发布成功后重查一次 status 刷新带票链接；语料号 `tag` 两处都带（查询与发布响应），空串不画。
- 锁：`tests/training-host.spec.ts`（嵌套形状、语料号透传、SSO 边界、发布体）、`tests/train-publish-ui.spec.ts`、`tests/train-card.spec.tsx`。

#### 6.8.2 `ref-limits-host.ts`（路由 `/api/workflow/ref-limits`）

`GET /api/workflow/ref-limits`（总是 200 JSON）：从 `ctx.get('attachments')` 取 `normalizationPolicy.{maxPixels,maxDimension}`，两者均为有限正数才返回 `{ok:true,maxPixels,maxDimension}`；服务缺失/字段缺失即 `{ok:false,reason:'…'}`。**不做任何数值兜底、不猜默认值**；客户端拿不到就不写「参照图坐标换算」段。挂载点是 `src/index.ts` 的 `ctx.get` 而非 `ctx.inject`（可选依赖）。

#### 6.8.3 `train-publish-core.ts`（导出 `./train-publish-core`）

`TRAIN_EVENT='plugin:dsh-ui-workflow/train-link'`；`TrainRecord={url,sessionId,kind:'first'|'republish',nTrain,nTest,fault?,targetField?,message?,at,turn}`；`TrainState={latest:TrainRecord|null, attempts:number, lastError:string|null}`；`EMPTY_TRAIN=Object.freeze({latest:null,attempts:0,lastError:null})`；`normalizeUrl(raw)` 只接受 http/https、去尾部 `/`；`foldTrain(state,event)` 只处理 `TRAIN_EVENT`：成功记录（含合法 url）置 `latest`、`attempts+1`、清 `lastError`；失败只 `attempts+1` 并记 `lastError`、不覆盖 `latest`；无关事件返回原 state；`trainStateOf` 收窄；`publishFailedOf(state,corpusReady)`；`trainHintOf(state)` 生成提示文案。发布改为用户按钮后不再产生新事件，但历史会话仍需可重放。

### 6.9 客户端装配与三栏框架（`frame/` + `client/index.ts::apply`）

#### 6.9.1 入口声明与 `apply(ctx)` 装配顺序

`src/client/index.ts`（5966 行，紧贴 6000 行硬线，见 §6.13）导出 `inject` 与 `apply`：

```ts
export const inject = ['slots', 'theme', 'locale', 'sessions', 'fileUpload']
```

- **禁止把 `conversation` 写进 `inject`**：本插件提供 `layout`，而 `ui-conversation` 依赖 `uiWorkspace → layout`；声明注入 `conversation` 会形成「本插件等 conversation、conversation 等本插件提供 layout」的启动环，boot 全体 pending。回传上传等 conversation 面一律在点击时 `ctx.get('conversation')` 惰性解析（缺失时返回 `{files:[], error:'会话服务不可用，无法回传文件。'}`）。
- `ctx.get('userQuestionPanels')`（可选服务）同样惰性解析，用于面板「去回答」：`panels?.reveal(sessionId, callId) === true`；组合里没有该服务时由顶部条退回「展开聊天」。
- 模块级 `livePanelInfo: HostObservable<PanelInfo> | undefined` 保存真实面板选中态（框架 effect 挂载期间可用，卸载置空）。

`apply` 内的 effect 注册顺序（全部经 `ctx.effect(..., 'ui-workflow: <name>')`，卸载对称清理）：

1. **框架样式**：往 `document.head` 插 `<style data-plugin="dsh-ui-workflow" data-pluginCss="dsh-ui-workflow/frame.css">`，内容 `FRAME_CSS`（`frame/frame.css.ts`）。
2. **布局 store 与 `ctx.layout`**（`'ui-workflow: service + root registration'`）：
   - `handle = createLayoutStore()`；`instance = handle.create()`；`store = { ...handle, create: () => instance }`（同一实例）。
   - `retainMainPanels()`：每次 `main` 槽 entries 变化或初始化时，把 `entry.options.key` 列表交给 `instance.actions.retainMainPanels(ids)`，使 `panelInfo.activePanelId` 只在仍存在的 key 中有效；订阅 `main` 槽并立即调一次。
   - `panelInfoSources(instance)` 产出 `{ real, face }`（§6.9.2）；**真实面**给框架（中央按它分发、落地 effect 读它），**折算面**给 `ctx.slots.provideRoot({ hooks:{ panelInfo: panelFace } })` 与 `LayoutController(..., panelFace)`。
   - `LayoutController(instance.actions, id => ctx.slots.entries('main').some(e => e.options.key === id), panelFace)` 实现 `ILayout`；`ctx.reflect.provide('layout', layout)` 对外提供（**不**经 `ctx.provide`，服务名 `layout` 替代 ui-layout）；同时维护 `layoutSnap = createSnapshotStore<LayoutState>({panelInfo, layoutInfo})`，供本包内 `useLayout` 类 hook 使用，并在 store 订阅里同步，卸载时 `setLayoutSnapshot(undefined)`、`layoutActionsRef.current = undefined`。
   - `ctx.slots.register({ name:'root', locale:'common', children:{ sidebar:{kind:'single',scope:'root'}, main:{kind:'keyed',scope:'root'}, rightbar:{kind:'single',scope:'root'}, 'workflow.side.preview':{kind:'single',scope:'root'}, 'shell.bottom':{kind:'single',scope:'root'}, 'shell.overlay':{kind:'list',scope:'root'}, 'shell.leading':{kind:'single',scope:'root'} }, store }, AppFrame)`。
   - `livePanelInfo = panelInfo`；`layoutActionsRef.current = instance.actions`。
3. **聊天收起钮**：注册到 `conversation.session.header.utilities`（`id:'ui-workflow-chat-collapse'`，组件 `ChatCollapseAction`），`inject` 提供 `hooks.layout`（`layoutSnapshot()`，缺省回落只读 `FALLBACK_LAYOUT`）。
4. **工作区选择目录槽**：对 `DIRECTORY_FLOW_SLOTS`（`client/directory-flow.ts`）每个槽 `ctx.slots.inject(slot, () => ctx.slots.register({ name: slot }, DirectoryFlowOutlet))`。dsh 0.3.0 起 auto 行浏览器半不再挂客户端界面，这三个 `scope:'root'` 的 directory-flow 槽由 `DirectoryFlowOutlet` 占住并转发到常驻 Component Factory `directory.browser.web`（见 §7）。
5. **全局主题呈现**：`ThemePresenter` 订阅 `theme/change`，写 DOM 与官方 ui-layout 一致。
6. **工作流面板样式**：`<style data-pluginCss="dsh-ui-workflow/workflow.css">`，内容 **`WF_TOKEN_CSS.join('\n') + '\n' + WF_CSS.join('\n')`**——令牌块必须排在规则之前，否则同表内 `var(--wf-*)` 无定义。
7. **默认 workflow 落地**（`'ui-workflow: default workflow landing'`，双通道断言，§6.9.3）。
8. **`workflow` 主面板**：`ctx.slots.inject('main', () => ctx.slots.register({ name:'main', key:'workflow', locale: NS, children:{ 'workflow.doc.preview':{kind:'single',scope:'root'}, 'workflow.img.gallery':{kind:'single',scope:'root'}, 'workflow.files':{kind:'single',scope:'root'} } }, WorkflowPanel))`；注入 props：`renderSlot`、`useSessions`、`useSessionStatus`、`t`、`fileUpload`、`stageFiles`、`releaseDrafts`、`submitAnnotations`、`submitTextMessage`、`getUploads`、`openPreview(target, sequence)`（写 `layoutActionsRef.current.openPreview`）、`revealQuestion(sessionId, callId)`、`active:true`。
9. **`workflow.side.preview` 座位**：`SidebarPreviewSeat`（`locale: NS`，`inject` 给 `hooks.layout`），把 store 里的 `preview` 目标交给 `SidebarPreview` 并传关闭动作；翻页序列在面板内按 `previewSequence` 自行处理。
10. **中文字典**：`locale.register(NS, { zh: workflowZh })`，`NS = 'dsh-ui-workflow'`，zh 是唯一书写源（其它语言走 harness fallback）。

#### 6.9.2 `frame/panel-face.ts`：面板选中态两套面

- `SESSION_SCOPED_PANEL_IDS = ['workflow']`（`readonly string[]`）。
- `visiblePanelOf(raw)`：`activePanelId` 属于 `SESSION_SCOPED_PANEL_IDS` 时返回冻结常量 `NO_PANEL = Object.freeze({ activePanelId:null })`，否则原样返回。语义：标准 hook `usePanelInfo` 问的是「有没有全局面板占着中央、当前会话不在屏幕上」——标注会话中央恒是 `workflow` 主面板（当前会话的视图），必须对外折算成 `null`，否则会话行高亮、自动展开、重命名快捷键全部失效。
- `panelInfoSources(instance)`：返回 `{ real, face }`，两者 `subscribe` 均转发底层 store；`face.getSnapshot()` 做引用缓存（折算结果不变时返回同一对象，满足 `useSyncExternalStore`）。
- 纪律：需要「中央是不是某个具体主面板」的真实判断时，读 store（`useStore`）或注册时 inject 的**真实源**；`ctx.layout.panelInfo` 对外也只下发折算面。

#### 6.9.3 落地 effect 的双通道与 `revealPanel`

- 判定：`sessionId = currentSessionIdOf(sessions.list.getSnapshot())`；`state.byId[sessionId]?.projectionValues?.agentPreset === 'annotation-agent'` ⇒ 标注会话。
- 状态：`let workflowSession: string | undefined`（应显示 workflow 的会话 id；undefined = 应回退 conversation）。
- `reveal(panelId)` 写 `ctx.get('layout')?.revealPanel(panelId)`（try/catch 吞掉「workflow 面板未注册」竞态，交给 panelInfo 通道重试）。**必须走 `revealPanel` 而非 `selectPanel`**：`selectPanel` 会 abort 导航的 in-flight signal；官方 replaceMain 收尾会自己写 `selectPanel(null)`，两边抢写会让「切换工作目录」被判 abort（表现为切工作目录不生效、意外跳进 workflow 三栏）。`revealPanel` 不 abort 导航，且不写用户手动选择。
- `sync()`（订阅 `sessions.list`，初始执行一次）：
  - 当前标注会话 id 与 `workflowSession` 相同则直接返回；
  - 更新 `workflowSession`；若是标注会话 `reveal('workflow')`；
  - 否则若真实面板选中态 `activePanelId === 'workflow'` 才 `reveal(null)`（回退 conversation 通常由导航自己 `selectPanel(null)` 完成）。
- `reassert()`（订阅 `livePanelInfo`）：`workflowSession !== undefined` 且当前会话仍是同一标注会话（读实时快照，不信缓存）且 `activePanelId !== 'workflow'` ⇒ 再 `reveal('workflow')`。用于补回被 `openSession` 收尾 `selectPanel(null)` clobber 的落地。
- 本组合 `main` 槽只有 `conversation` 与 `workflow` 两个 entry，不存在需豁免的用户手动全局面板。

#### 6.9.4 `frame/columns.ts` 列几何常量与求解（纯函数）

常量表（单位 px，比例对帧宽）：

| 常量 | 值 | 含义 |
|---|---|---|
| `CENTER_MIN` | 400 | 普通会话中栏下限（右栏打开时保护） |
| `WORKFLOW_CENTER_MIN` | 596 | 标注工作流中栏下限（四步流程条不省略；4×116 + 3×8 + 32 + 2 + 64 + 8） |
| `SIDEBAR_MIN` / `SIDEBAR_MAX` / `SIDEBAR_DEFAULT` / `SIDEBAR_COLLAPSED` | 264 / 420 / 280 / 56 | 侧栏拖拽夹取、默认、收起 rail 宽度 |
| `SIDEBAR_AUTO_COLLAPSE` | 1024 | 视口低于该值自动收成 rail；手动再展开进入 `narrowExpanded` 浮层 |
| `RIGHTBAR_MIN` | 300 | 右栏下限 |
| `RIGHTBAR_MAX_RATIO` / `RIGHTBAR_DEFAULT_RATIO` | 0.7 / 0.45 | 右栏上限/首次打开偏好（帧宽比例） |
| `CHAT_RAIL_FILL` | `true` | 标注会话聊天轨按剩余空间填充 |
| `CHAT_RAIL_MAX_RATIO` / `CHAT_RAIL_FLOOR` / `CHAT_RAIL_BIAS` | 0.38 / 340 / ±160 | 聊天轨上限、地板、拖拽偏移范围 |

函数：

- `clampWidth(px,min,max)`：`Math.min(max, Math.max(min, Math.round(px)))`。
- `computeColumns(viewport, sidebar, rightbar, centerMin=CENTER_MIN, railMaxRatio=RIGHTBAR_MAX_RATIO) → {sidebar,center,rightbar}`：
  - `s = sidebar===0 ? SIDEBAR_COLLAPSED : clampWidth(sidebar, SIDEBAR_MIN, SIDEBAR_MAX)`；
  - `available = viewport - s - centerMin`；`ceiling = Math.min(viewport*railMaxRatio, Math.max(RIGHTBAR_MIN, available))`；
  - `r = rightbar===0 || available < RIGHTBAR_MIN ? 0 : Math.min(available, clampWidth(rightbar, RIGHTBAR_MIN, ceiling))`；
  - `center = Math.max(0, viewport - s - r)`（仅右轨不在时中栏才允许低于下限）。
- `previewWidth(viewport, sidebar)`：侧栏解析宽度同上，`available = viewport - s - CENTER_MIN`；`available < RIGHTBAR_MIN` 返回 0；否则 `Math.min(available, Math.max(RIGHTBAR_MIN, Math.round(viewport*RIGHTBAR_DEFAULT_RATIO)))`。**与聊天轨分开求解**：预览只保普通 `CENTER_MIN`，不保 `WORKFLOW_CENTER_MIN`。
- `previewLayout(viewport, sidebar) → {width, rail}`：两段式——先按当前侧栏求 `previewWidth`，>0 直接用（`rail:false`，不改用户侧栏状态）；否则按侧栏收成 rail（`0`）再求一次，>0 返回 `{width, rail:true}`；仍为 0 返回 `{width:0, rail:false}`（不进入预览外观，调用方回聊天）。理由：1000px+侧栏 280 时 `1000−280−400=320≥300` 本来就放得下，无条件让位会凭空改掉用户侧栏状态。
- `chatRailWidth(viewport, sidebar, bias=0)`：`available = viewport - sidebar - WORKFLOW_CENTER_MIN`；`floor = Math.max(RIGHTBAR_MIN, CHAT_RAIL_FLOOR - CHAT_RAIL_BIAS)`（= 300）；`available < floor` 返回 0（不给轨，显示可展开页签）；`ceiling = Math.min(viewport*CHAT_RAIL_MAX_RATIO, available)`；`span = ceiling - floor`；`baseline = span >= CHAT_RAIL_BIAS*2 ? ceiling - CHAT_RAIL_BIAS : Math.max(floor, ceiling)`；返回 `clampWidth(baseline + bias, floor, ceiling)`。偏移**加在解析宽度上**而非 available 上，基准退一个 bias 步长以两侧都有拖拽余量。

#### 6.9.5 `frame/AppFrame.tsx`（624 行）

- 三栏 grid：`sidebar | center | rightbar`；根槽 `'root'` 由 web shell 唯一渲染；`CenterColumn` 为 `min-width:0` 的 grid item（缺它会导致 nowrap 四步流程条横向溢出被右栏盖住）。
- 槽位类型声明（`declare module '@deepseek-ai/dsh-client-ui-slots/client'` 的 `SlotMap`）：`sidebar`（single/root，owner props `SidebarOwnerProps {collapsed,width,drawer}`，本框架 `drawer` 恒为 false）、`main`（keyed/root）、`rightbar`（single/root，owner props `RightbarOwnerProps {width,viewportWidth,canShow}`）、`workflow.side.preview`（single/root）、`shell.bottom`（single/root）、`shell.overlay`（list/root）、**`shell.leading`（single/root，只声明不渲染）**。`shell.leading` 声明是授权（ui-sidebar boot 时无条件向它注册 `HeaderLeadingControls`，槽未声明会整行激活失败），但永远不挂载：本框架侧栏收起时保留 56px icon rail，rail 自带 `[data-sidebar-toggle]`；挂载会因绝对定位 `top:0 left:0` 压住品牌标。
- `UsePanelInfo = SnapshotSelectorHook<PanelInfo>`；`GlobalStandardProps.usePanelInfo` 为折算后的 hook。
- 右栏几何与呈现：
  - store 字段（§6.9.6）；`chatOpen` 默认 `false`（标注会话聊天按需展开；收起时右缘渲染 `.wf-chatTab` 竖页签；仅影响 workflow 会话，普通会话右栏走 `rightbarTrack`）。
  - workflow 会话下右栏宽度由 `chatRailWidth(viewport, sidebar, chatRailBias)` 求；普通右栏由 `computeColumns(..., RIGHTBAR_DEFAULT_RATIO/RIGHTBAR_MAX_RATIO)` 求。
  - `rightSlot: 'chat' | 'preview'`：`'preview'` 时渲染 `workflow.side.preview` 座位，宽度由 `previewLayout` 求；求解 width=0 时不进入预览外观（在 frame 根元素写 `data-preview-squeezed` 供 CSS 降级）。
  - 拖拽把手：pointer capture + rAF 节流，写 `setSidebar/setRightbar/setChatRailBias`；`rightbarFullscreen` 时隐藏外侧 resize 把手；`rightbarInstant` 抑制全屏退出的过渡。
  - `rightbarShown/rightbarTrack/rightbarFullscreen` 是占用者经 `ctx.layout` 上报的派生 chrome，**不是真值来源**。
- 其他：`DocumentTitle`、`openWorkbenchFromTab`（有标注会话时打开工作台）、`subscribeWorkbenchTab/workbenchTabInfo`（右缘工作台页签）、`PANEL_LEFT_PATH / WORKBENCH_ICON_PATHS`（`frame/icons.ts`）、locale `'common'`。
- 帧内**零 cordis/framework 运行时导入**（仅 type-only imports），layout 服务经 store 与 `ctx.layout` 共享。

#### 6.9.6 `frame/stores.ts`（252 行）：`LayoutState` / `LayoutInfo` / actions

```ts
type LayoutState = { panelInfo: { activePanelId: MainPanelId | null }; layoutInfo: LayoutInfo }
```

`LayoutInfo` 字段：

| 字段 | 类型 | 说明 |
|---|---|---|
| `sidebar` | number | 侧栏宽度偏好（px，0=收起） |
| `viewportWidth` | number | 最近一次正帧宽（首帧以 window 宽引导） |
| `narrowExpanded` | boolean | 窄视口（<1024）下手动展开的浮层态 |
| `chatOpen` | boolean | workflow 聊天轨是否展开，**默认 false** |
| `rightbar` | number \| null | 普通右栏宽度偏好（首次打开前 null；关栏/改帧宽保留） |
| `chatRailBias` | number | workflow 聊天轨拖拽偏移（±`CHAT_RAIL_BIAS`），与 `rightbar` **分开存**（曾共用导致拖聊天轨改写普通右栏宽度） |
| `rightSlot` | `'chat' \| 'preview'` | workflow 会话右栏占用者 |
| `preview` | `{key,abs:string\|null,path,rev?} \| null` | 预览目标（`abs:null` 表示路径不可解析，显示提示不空白） |
| `previewSequence` | 同上元素数组 | 打开预览那一刻的可见交付卡序列（防翻页时被新交付插队/索引漂移） |
| `rightbarShown` / `rightbarTrack` / `rightbarFullscreen` / `rightbarInstant` | boolean | 占用者上报的派生 chrome |

Actions（`defineStore`，`LayoutActions` 类型镜像防漂移）：`selectPanel(draft,id|null)`、`retainMainPanels(draft, ids)`（若当前 activePanelId 不在列表内置 null）、`setSidebar`、`toggleSidebar`、`setViewportWidth`、`setRightbar`、`setChatRailBias`、`openPreview(draft,target,sequence?)`（同时 `rightSlot='preview'`）、`closePreview`（回 `'chat'` 并清目标）、`openRightbar(draft,track,fullscreen)`、`closeRightbar`、`toggleChat`。响应式让步（窄视口收侧栏等）**不回写**宽度偏好。

#### 6.9.7 `frame/service.ts`：`LayoutController` 与 `ctx.layout` 面

- `MainPanelId = Branded<'MainPanelId'>`；`PanelInfo = { activePanelId: MainPanelId | null }`。
- `ILayout` 对外面（仅暴露动作，不暴露 store）：`panelInfo`（折算面 observable）、`selectPanel`、`revealPanel(panelId|null)`（**不 abort 导航**的落地写）、`retainMainPanels`、`setSidebar/toggleSidebar/setViewportWidth/setRightbar/setChatRailBias`、`openPreview/closePreview`、`openRightbar/closeRightbar/toggleChat`、`dispose()`。
- 构造函数第三参 `panelFace` 决定 `panelInfo` 下发折算面；第二参 `hasPanel(id)` 校验目标 key 存在。

#### 6.9.8 `frame/workbench-tab.ts`：右缘工作台页签发布通道

- `WorkbenchTabInfo = { files: number; boxes: number; dirty: boolean; open: boolean; trialNew: boolean; label?: string; title?: string }`（面板挂载期间持续上报；`files`/`boxes` 来自净差异/清单，`dirty` 有未保存修改，`trialNew` 有新试标未看）。
- `publishWorkbenchTab(info|null, open)`：**签名去重**（字段不变不通知订阅者）；`info=null` 表示卸载（页签消失）；`open` 回调由 `openWorkbenchFromTab()` 调用。`workbenchTabInfo()` 读当前快照，`subscribeWorkbenchTab(listener)` 订阅。

#### 6.9.9 `frame/theme-presenter.ts` 与 `frame/DocumentTitle.tsx`

- `ThemePresenter`：`apply(snapshot)` 将主题变量写到 `document.documentElement`（`data-theme` 等），`dispose()` 还原；与官方 ui-layout 的 ThemePresenter 行为一致。
- `DocumentTitle`：按当前会话/面板更新 `document.title`。

#### 6.9.10 composer 函数（`client/index.ts` 内闭包，传给 `WorkflowPanel`）

- `stageFiles(files: File[]) → { files: StagedFile[]; error: string|null }`：经 `ctx.get('conversation')`、当前会话与 `sessions.scope(sessionId)` 取输入壳；`conversation.createDrafts(sessionId, files)` → `conversation.input.for(scope).addAttachments(ids)`；失败时 `releaseDraftAttachments` 并返回原因（`'聊天输入框正忙（发送中），请稍后重试。'` / `'会话输入框不可用，请稍后重试。'` / `'当前没有打开的会话，无法回传文件。'` / `'会话尚未就绪，请稍后重试。'`）；成功返回每个草稿 `{ id, name, size, image }`（`image = draft.kind==='image' || (draft.kind===undefined && file.type.startsWith('image/'))`）。**不直接上传**：非图片文件由 ConversationController 立刻后台暂存为 staged receipt，图片随发送内联；作为模型可见附件块进入会话日志。
- `releaseDrafts(ids)`：逐个 `input.removeAttachment?.(id)`（P1「清空参照图」）；忙态拒绝属正常，吞掉。
- `submitAnnotations(payload, settle?)` / `submitTextMessage(text)`：经输入壳发送；文本追加规则见 §6.11；返回 `{ ok:boolean, message:string, settled?:Promise<PanelSettle>, cancel?:()=>void }`。`settle` 为 true 时，在 `submit` **之后**启动 `watchPanelSettle(input.state, REQUEST_MARKS)`（`submit` 内部同步改 phase，先订阅会漏同步落定；watcher 自己先同步读一次）。输入壳忙（`input.submit` 返回 false）→ `{ok:false, message:'聊天输入框正忙于上一条消息，请稍后再点一次。'}`；异常 → `'发送批注失败，请重试。'`。
- `submitReceiptOf(mode)`/`requestAcceptedText(images,datasets)`/`requestSendingText()` 等文案在 `client/submit-mode.ts`（§6.11）。

### 6.10 客户端流水线纯逻辑（`client/pipeline.ts`，1869 行）

单一事实源：把会话投影（`phases/returns/gallery/showcase/labeling/understanding/training`）+ `ConfirmState` + 卡片/文件列表折成 P1–P4 四段流水线节点视图。**纯函数、零 DOM/React**，全部有单测（`pipeline*.spec.ts`、`stage-boards.spec.ts`、`trial-settling.spec.ts`、`qa-mode-persist.spec.ts` 等）。

#### 6.10.1 公共类型

- `PipelineNodeId = 'request'|'plan'|'output'`（P1 三节点）；`LabelNodeId = 'mode'|'generate'|'confirm'`（P2）；`QaNodeId = 'rules'|'visual'|'report'`（P3）；`CorpusNodeId = 'synthesis'|'train'`（P4）。
- `PipelineNodeState = 'done'|'running'|'collecting'|'pending'`。
- `PipelineNodeView = { id: string; titleKey: string; state: PipelineNodeState; …可带进度/副标题/锚点/可选字段 }`。
- `TurnTagged`/`StagedCard`：卡片带 `turn`/`file`/`group:{seq}` 等。

#### 6.10.2 P1：`request` / `plan` / `output`

- `pipelineNodesOf(facts: PipelineFacts)`：
  - `request`：看 `phases.P1`（无需求 → pending；已提交 → done/running 由阶段状态派生）。
  - `plan`：`planTargetOf(state)` 取当前有效方案记录（`planRecordsOf(state)`：只保留 `kind==='plan'` 记录，忽略 `free:`；`planVersionOf`/`planPredecessorOf` 计算修订链）；`planPhaseOf(target, trialCount) → PlanPhase`；`planState = p1Closed || (两段 ok 且白名单产物 > 0)`；`trialConfirmable(phase, trialCount)` 决定试标确认是否可用。
  - `output`：**只看 `phases.P1 === 'completed'`**（不看文件是否存在——产物白名单只影响方案节点与交付区展示）。
- `PlanTarget`（`planTargetOf` 返回值）含：方案 id/version、`summary`、两段确认状态（`understanding` 的 `plan` 与 `trial`）、白名单产物列表、`turn` 等。`planRecordsOf` 从 `ConfirmState.records` 读取，`CONFIRM_EVENT` 折叠见 §6.4.2。
- `acceptedPlanTurnOf` / `hasAcceptedPlan` 从 `confirm-core.ts` 重导出。
- `trialCardsOf(cards)`：`turn > acceptedPlanTurn`（或对应方案确认 turn）的试标卡；`trialSplitOf(cards)` 分已确认/待确认；`trialPoolOf(cards)` 按 `key` 去重。
- 产物白名单：`isFinalOutputDoc(path)` 只认 `.md` 文件名含「标注指南」「多模态语料合成代码」「问答样例」之一（其余 md 不算交付）；`isEvidenceDoc(path)` 只认试标记录/预览（如 `input/trial-raw` 产物）。
- `p1CardsOf(cards)` / `p4CardsOf(cards)` **互斥分流**：P1 展示需求/参照/方案/试标相关卡；P4 展示导出交付卡，同一卡不得两边都出现。
- `docRowsOf(cards)`：把文档卡按类别折成交付区行（标题/路径/版本/是否最终产物）。
- `pipelineSummaryOf(facts)`：给折叠标题栏的一句话摘要（key 形如 `pipeline.summary.*`）。

#### 6.10.3 P2：`mode` / `generate` / `confirm`

- `labelNodesOf(facts: LabelPipelineFacts)`：输入 `phases.P2`、`labeling` 投影（mode/锁定/已回收分片/total）、`autoProgress`、`gallery` 等。
  - `mode`：标注方式是否已选定（`[标注方式]` 报文 → `labeling.mode`；用户 pick 后锁定）。
  - `generate`：自动标注进度。**`landedEnough` 判据**：`done < total && 盘上也不够` 才算未完——计算器/盘上真值优先，防止丢失 done 标记时永远转圈；`autoShardCount(catalog)` 取自动标注完成标记里的分片数；状态在 running/collecting/done 间切换。
  - `confirm`：`phases.P2` 完成/用户确认；team 模式下 generate 直接跳过。
- `labelSummaryOf(facts)` → 摘要 key。

#### 6.10.4 P3：`rules` / `visual` / `report`

- `qaModeOfRound(round, …)`：每轮质检模式（`sample`/`full`/`skip`）由该轮 set_qa_mode 选择决定，**按轮持久**（`qa-mode-persist.spec.ts`）。`qaModeOfReport(mode)` 把报告里的 mode 字符串折成 `QaModeChoice|null`。
- `qaNodesOf(facts: QaPipelineFacts)`：
  - `rules`：`/qa-rules` 或 `qa-report.json` 的规则段状态；
  - `visual`：视觉抽检/全检段；**`skip` 只关视觉段**（`visual` 直接 done/skipped 态），报告段仍 running 直到报告文件落盘；
  - `report`：`reportOfRound(reportTime, ruleGeneratedAt)` 判断报告是否已刷新到规则之后（mtime 比较）；
  - **`p3Closed` 兜底**：`phases.P3==='completed'` 时全部节点按完成处理（即使中间文件缺失）。
- `qaSummaryOf(facts)`、`QA_MODE_LABEL = { sample:'qa.mode.sample', full:'qa.mode.full', skip:'qa.mode.skip' }`、`QA_TITLE_KEY`。

#### 6.10.5 P4：`synthesis` / `train`

- `CorpusStatusId = 'idle'|'sealing'|'waiting'|'done'|'failed'`；`CorpusSegmentId = 'seal'|'export'|'publish'`。
- `corpusSegmentsOf(facts)`：三段视图（封存 synthesis → 导出 export → 发布 publish）；`corpusStatusOf(facts)` 派生总状态；`corpusRatioOf(facts)` 给进度条。
  - `sealing`：`synthesis` 目录/任务忙；`waiting`：导出已完但未发布（第三段 publish 显示「等你发布」）；`done`：训练服务 `corpus.published`；`failed`：训练服务 `corpus.fault` 或导出失败。
  - **`synthesis` 节点可 busy，`train` 节点不 busy**（发布由用户点按钮，不自动占忙态）。
- `corpusNodesOf(facts)`：两节点视图（synthesis / train），配 `CORPUS_TITLE_KEY/CORPUS_SUMMARY_KEY`、`corpusSummaryOf`。

#### 6.10.6 展开/折叠状态与辅助

- `autoExpandedOf(items)` / `nodeIsOpen(item)` / `toggleNodeOpen(item, id)`：节点展开默认规则（当前 running 或含未读时自动展开；用户手动折叠后记忆）。
- `PIPELINE_TITLE_KEY` / `LABEL_TITLE_KEY` / `QA_TITLE_KEY` / `CORPUS_TITLE_KEY` 为各节点 i18n key 映射（zh 在 `locales.ts`）。

### 6.11 客户端交互与发送管线

纯逻辑模块均带单测，命名与职责：

#### 6.11.1 提交回执、落定与发送锁

- `submit-mode.ts`：
  - `panelSubmitModeOf(running)` → `'queue' | 'steer'`；`submitReceiptOf(mode, what='内容')`。
  - `stagedUploadStateOf(...)`（`'none'|'ready'|'uploading'|'failed'`）、`DraftUploadLike/StagedFileLike`。
  - `submitAccepted(before, after)`：提交被输入壳受理的判定（phase/提交 seq 变化）。
  - `PanelSendState`、`panelSendLanded(before, after)`：发送已落定（提交 seq 推进）。
  - **`panelSettleOf(before, after, elapsed?) → 'accepted'|'failed'|'unknown'`** 三态；超时常量 `PANEL_ACCEPT_TIMEOUT_MS = 20_000`（等受理）、`PANEL_LAND_TIMEOUT_MS = 30_000`（等落定）。
  - `watchPanelSettle(state, marks) → { promise: Promise<PanelSettle>; dispose() }`：先同步读一次，再订阅；accepted 即返回 accepted，失败或超时返回 failed/unknown。
  - 文案：`requestSendingText()`（发送中）、`requestFailedText()`、`requestUnconfirmedText()`（未确认已受理，请勿重复发送）、`requestAcceptedText(images,datasets)`。
- `request-send.ts`（`useRequestSend`）：发送按钮状态机——`accepted` 后**继续禁用直到投影追上**（面板状态出现新的提交/phase 推进）**或用户改了内容**（防连点重复发送）；`unknown` 恢复可点并提示未确认；`failed` 显示错误。
- `request-draft.ts`：
  - `REQUEST_DRAFT_PREFIX = 'wf-request-draft:'`（localStorage 草稿前缀）；`EMPTY_REQUEST_DRAFT = {text:'',images:[],datasets:[]}`；`validateRequestDraft(raw)`、`isEmptyDraft`。
  - `seedTextOf(draft, lastText)`：按「会话 + 提交 seq」只回填一次已发的需求文本，用户改动草稿后不覆盖（`request-draft.spec.ts`）。
- `request-refs.ts`（参照图选择/坐标换算提示/上限校验，配 `ref-limits.ts`）、`request-album.ts`（P1 相册布局：等高相册行）、`upload-tile.ts`（`datasetHintOf` 三态：无数据集/可用/异常）。
- `request-lock.spec.ts`/`request-layout.spec.ts` 锁：提交受理后需求区转只读、`requestReadOnlyOf({sent,closed}) → {readOnly, why:'sent'|'closed'|null}`。

#### 6.11.2 落地页签与试标提醒

- `tab-landing.ts`：
  - `EMPTY_TAB_LANDING = { session:undefined, tab:null, settled:false }`。
  - `useTabLanding`：每会话只落一次 `settled`；**切走后作废，切回重新落**；仅当 `phasesFromView !== null`（投影已就绪）才落；落地目标由 `landingStageOf(...)` 决定（当前阶段对应默认页签）；切会话时 `setSelected(null)`（本地页签选择清零）。
  - 纯函数 `tabOfLanding(state,current)`、`withSession`、`withLanding`、`withPick`。
- `p2-trial.ts`：`isTrialOverlay(path)` 匹配 `/\.trial\.(?:png|jpe?g|webp|bmp|gif)$/i`；`p2TrialCardsOf(cards, revisionSeq)` 收 `stage==='P2'` 且 `group.seq > revisionSeq` 的试标叠层卡，按路径去重保留最新版本。
- `p2-trial-wiring.ts`：把试标卡接入 P2 展示。
- `stage-seen.ts` / `trial-seen.ts`：localStorage 未读点——`STAGE_SEEN_PREFIX='wf-stage-seen:'`、`TRIAL_SEEN_PREFIX='wf-trial-seen:'`；`stageSignatureOf(noticeId)`、`seenStageOf/markStageSeen/stageNewOf`；`trialSignatureOf(planTurn, paths)`、`seenTrialOf/markTrialSeen/trialNewOf`。
- `trial-revision.ts`：试标修订轮次（`[试标修订]`）与 `revisionSeq` 计算。

#### 6.11.3 P2 标注方式、上传与阶段

- `labeling-stage.ts`（114 行）：
  - 类型 `LabelingPhase='pending'|'in_progress'|'completed'`、`LabelingMode='auto'|'team'`、`LabelingUploadBlock='notyet'|'closed'|null`、`LabelingStageFacts {phase,lockedMode,draftMode}`、`LabelingStage`。
  - `labelingStageOf(facts) → { entered, canPick, effectiveMode, canUpload, canDrop, uploadBlock }`：**未入 P2（entered=false）时 `effectiveMode` 强制 null**（不显示已选方式）；`canPick = !lockedMode`；收口后 `uploadBlock` 为 `'closed'`（已完成）或 `'notyet'`（未到）；`draftModeAfterPick(...)` 在用户点选方式后给草稿态。
- `labeling-session.ts`：`useLabelingSession(current, reset)` 切会话时清空 P2 本地 5 格状态（mode/分片/进度等），防串会话。
- `labeling-upload.ts`：P2 面板回传上传（用 `stageFiles`）、上传状态推导、数据集/补充材料/标注结果三类用途。
- `labeling-view.ts`（429 行）：P2 面板渲染（不细列）。
- `gate-of.ts`：四态 `GateTone='able'|'notyet'|'blocked'|'busy'`，各按钮守卫 `labelingSendGateOf`、`labelingSupplementGateOf`、`labelingConfirmGateOf`、`qaModeGateOf`、`trainGateOf`、`publishGateOf`、`requestEditGateOf`、`requestReadOnlyOf`、`panelSubmitGateOf`、`gateClassOf`。
- `gate.ts`（303 行）：顶部「待你处理」条 `pendingItemOf(facts)`——**只放选择题（ask_user_question）与阶段确认（confirm_understanding）**；`PENDING_HINT_MAX=32`、`shortHintOf`；批注表面 `annotationSurfaceOf`（`'self-correct'|'self-note'|'ref'`）与 `surfaceCanSend/surfaceSendLabelOf/surfaceSendHintOf/surfaceBannerOf/refBarTextOf`；`annotationAllowed(path)`（路径规范化 `normalizePath`）。「去回答」= 先 `ensureChatVisible()` 再 `revealQuestion(sessionId, callId)`（失败/无服务时仅展开聊天）。

#### 6.11.4 聊天轨自动展开、跳转、滚动与快捷键

- `chat-rail.ts`（186 行）：
  - `FALLBACK_LAYOUT`（无快照时的只读默认布局）；`layoutActionsRef`；`layoutSelect(state) → CollapseState`。
  - `ensureChatVisible() → boolean`：若 `rightSlot==='preview'` 先 `closePreview()`；聊天收起则 `toggleChat()`；返回是否做成了动作。模块级 `Map<会话, 提问 key>` 保证**每题只自动顶开聊天一次**（`questionKeyOf`、`resetAutoChatState` 供测试）。
  - `useAutoOpenChatForQuestion(...)`：从布局快照读**真实选中态**（不用折算面）。
  - `ChatCollapseAction`：会话头部的收起钮。
- `chat-expand.ts`：聊天轨展开态与视口自适应。
- `jump-to.ts`（162 行）：`JUMP_GAP=10`、`JUMP_FRAMES=8`、`JUMP_FLASH_MS=1200`、`JUMP_FLASH_CLASS='wf-jump-flash'`、`PLAN_NODE_SELECTOR='[data-node="plan"]'`、`PLAN_TRIAL_SELECTOR='[data-node="plan"] .wf-plan-trial'`；`pendingJumpSelectorOf(trial)`；`jumpScrollTopOf(facts, gap)` 算滚动目标；`revealNodeOf(container, selector)` 滚动到节点 + 1.2s box-shadow 闪（`prefers-reduced-motion` 用 outline）+ 最多 8 帧寻址。
- `shortcuts.ts`：场景化快捷键表（`gallery`/`galleryRef`/`galleryRefLocked`/`workbench`/`workbenchLocked`/`cbo`），`shortcut-hints.spec.ts` 锁定。

#### 6.11.5 自动标注进度与刷新

- `auto-progress.ts`（383 行）：
  - `autoProgressFromCatalog(catalog)`、`pendingAutoShards(catalog)`、`autoShardCount(catalog)`（只认自动标注的 done/total 标记）、`resolveAutoProgress`、`landedProgressOf(...)`（**分母优先 `input/images`/`input/dataset` 实际文件数**）、防倒退（只记盘上真值峰值）、乱序派发按并行窗分组、`autoProgressLabel/autoProgressRatio`、`autoMetaLabel(autoFactsOf(...))`。
- `auto-refresh.ts`：`settledShardCount(catalog, options)`；`useRefreshOnShardSettle`（按已回收分片数变化触发刷新）；`SHARD_POLL_MS=5000`；`usePollWhileShardsPending`（有未回收分片时 5s 轮询）。
- `stage-flow.ts` / `stage-meta.ts`：阶段流展示与阶段元数据（标题/图标/颜色/说明）。

#### 6.11.6 交付区、质检、语料与训练 UI 纯逻辑

- `coordinate-tolerance.ts`：坐标容差（参照图坐标换算误差判定）、`deliverable.ts`（交付卡分类/路径解析/侧栏预览目标构造）、`doc-paging.ts`（长文档分页）、`format.ts`（字节/时间/百分比等格式化）、`annotation-bias.ts`（标注偏置提示）、`annotation-store.ts`（前端标注文档 store：解析/修订/保存协调）、`image-rev.ts`（图片版本号刷新）。
- `corpus-view.ts`（361 行）：P4 语料面板视图模型（三段段状态、导出文件清单、发布结果折叠）。
- `train-entry.ts`（303 行）：`TrainEntry`/`TrainRemote`；`sessionKeyOf`；`mergeTrainEntry`（服务端 `corpus.published` 为准，顶层平铺字段仅旧 host 兼容）；`trainRemoteOf`、`trainRemoteOfPublish`（发布响应当场折成 `TrainRemote`）；`effectiveRemoteOf`（**发布响应优先于 follow-up 查询**）；`TrainEntryState/useTrainEntry`。
- `train-publish-ui.ts`（172 行）：`PUBLISH_ROUTE='/api/workflow/training/publish'`；`PublishResult {ok,changed,url,nTrain,nTest,tag,error}`；`PublishPhase='idle'|'busy'|'failed'|'done'`；`publishPhaseOf`、`publishResultOf(raw)`（解析/拒非法）、`requestPublish`、`useTrainPublish`。发布成功后重查一次 status 刷新带票链接；空 `tag` 不画。
- `ref-limits.ts`：拉 `/api/workflow/ref-limits`，拿不到（`ok:false`）不写参照图坐标换算段。
- `qa-report.ts`（400 行）/`qa-report-fetch.ts`/`qa-rules.ts`（248 行）/`qa-figure.ts`/`qa-dist.ts`（393 行）：`QaReportBody` 解析 `qa-report.json`；`qaRuleStatRowsOf` 的**兜底表**：报告有 md 时让位给 md 表格；`qa-dist.spec.ts`/`qa-report-table.spec.ts` 锁定。
- `qa-view.ts`（613 行）/`qa-round-view.ts`：P3 面板与轮次视图。
- `json-view.ts`（348 行）：`JsonDocView` 默认全展开，`JSON_PAGE_ROWS=300` 分页，`countJsonRows` 只数行；配 `json-preview.ts`（192 行）。
- `scroll-memory.ts`（分页/切 tab 保留滚动位置）、`empty-state.ts`、`icons.ts`、`interaction.ts`、`ui-tokens.ts`、`drop-active.ts`、`deliverable.ts`、`preview-panel.ts`、`sidebar-preview.ts`。

### 6.12 标注面板 UI 与画布

#### 6.12.1 文件分工（`src/client/`）

| 文件 | 行数 | 职责 |
|---|---|---|
| `workbench-panel.tsx` | 1976 | 标注面板主组件：清单/画布/属性/审计抽屉/保存/冲突/快捷键，发布 `WorkbenchTabInfo` |
| `workbench-state.ts` | 1875 | 面板状态机（加载→编辑→自动保存 600ms→冲突/重载；多为纯函数可测） |
| `annotation-workbench.ts` | 1233 | 标注文档模型与解析/序列化；`specFromRequirement(spec)` 把 `requirement.json` 折成面板 spec（mixed/open 等） |
| `annotation-store.ts` | 215 | 面板文档 store（版本、dirty、变更事件） |
| `workbench-net.ts` | 204 | 净差异唯一口径 `netOf` / `netCountOf`（§6.14） |
| `workbench-audit.ts` | 473 | 审计事件构造、`diffDocs`、文档解析 `parseWorkbenchDoc` |
| `workbench-conflict.ts` | 121 | 保存冲突（409/版本不一致）处理 |
| `workbench-history.ts` / `workbench-neighbours.ts` / `workbench-review.ts` / `workbench-trace.ts` / `workbench-zoom.ts` | — | 历史版本、相邻框导航、复核描述（`describeReviewDiff` 产生供 agent 读的框级明细 `lines`）、追踪、缩放 |
| `annotate/batch.ts` / `annotate/shared.ts` | — | 批量操作与共享工具 |
| `annotate/image/*` | 多文件 | 图像画布：`canvas`、`overlay`、`geometry`、`render`、`persist`、`export`、`toolbar`、`shortcuts`、`types`、`badge`、`link-session`、`region-line`、`relation-graph`、`relation-mode`、`relation-view`、`detail-parts` |
| `annotate/text/*` | 多文件 | 文本标注：`blocks`、`render`、`types`、`view` |
| `cbo/{bake,parse,resolve,view}` | — | CBO 数据集实例格式在面板侧的烘焙/解析/解析引用/视图 |
| `diff/{block-diff,text-cache,view}` | — | 文本块差异与缓存 |
| `plan-card.ts` / `plan-view.ts` / `plan-diff.ts` / `plan-trial-view.ts` | 409/402/351/… | 方案卡（组件以 `createElement` 渲染，无 JSX 后缀）、方案视图、方案修订 diff、试标视图 |
| `pipeline-view.ts` | 851 | 流水线视图（P1–P4 折叠区、节点锚点 `data-node`） |
| `qa-view.ts` / `qa-round-view.ts` | 613/… | P3 视图 |
| `preview-panel.ts` / `sidebar-preview.ts` | …/191 | 交付区预览与右栏侧栏预览 |
| `wf-root.ts` | — | `WorkflowPanel` 根：每个子包一层 `PanelBoundary`（重试换 key 强制重挂） |
| `panel-boundary.tsx` | — | 错误边界（含重试） |
| `workflow-css.ts` | 1847 | `WF_TOKEN_CSS` + `WF_CSS`（wf-* 面板样式） |
| `locales.ts` | 502 | zh 字典（唯一书写源）与 `NS='dsh-ui-workflow'` |

#### 6.12.2 方案卡、流水线与视图

- **方案卡（`plan-card.ts` + `plan-view.ts`）四块**：① 目标 `goal`；② 模型分析思路 `reasoning`（`wf-plan-arrow-row`）；③ 标注要做的事 `annotations`（两行 `<ul><li>`）；④ 答案长相 `answerSamples`（`wf-plan-sample`）。四块下为「试标样例」子面板（两段确认间常驻、试标轮无图时主按钮禁用）与操作区（确认/修订/自由输入/回执）；**不含 sufficiency（充分性）块**（`plan-card.spec.tsx` 锁定）。首版版本历史只列元信息；改动按块高亮与上一版比对（`plan-diff.ts`）。当提供 `plan.steps` 且手写 `reasoning`/`annotations` 有空缺时，仅对空缺块用 `derivePlanCard` 兜底，并始终给出 `planDriftOf` 漂移提示；手写内容优先。
- **方案 diff（`plan-diff.ts`）**：首版方案也带 `parts` 结构（不能因首版没有前版就缺字段，`plan-diff.spec.ts`）。
- **方案卡渲染纪律（`plan-reasoning.spec.ts`/`plan-view.spec.ts`）**：思考中/流式部分不显示为正式方案；`plan-drift.spec.ts` 锁方案漂移提示；`plan-notice.spec.ts` 锁提示条。
- **流水线视图（`pipeline-view.ts`）**：每节点带 `data-node` 锚点（`request`/`plan`/`output`/`mode`/`generate`/`confirm`/`rules`/`visual`/`report`/`synthesis`/`train`），jump-to 依赖；四步流程条在 `WORKFLOW_CENTER_MIN=596` 以上必须单行不省略（CSS 容器查询降级档位在其下生效，`pipeline-*.spec.ts`）。
- **交付区（P1 相册）**：等高相册行；上传框四条 CSS 约束见 §6.13。

#### 6.12.3 画布与坐标

- 图像画布：归一化坐标（0–1）存储，画布按 `fitSizeOf`（floor + 1px 滞回）求显示尺寸防抖动；缩放/平移；框/点/多边形/关系图（`relation-*`）；右键菜单/快捷键场景表；`overlay.py`、面板与审计记录共用 `role-colors.ts` 的**标签颜色同源表**（改色需三处同步：`annotate/image` overlay、`role-colors.ts`、Python `overlay.py`）。
- `annotate-core.ts` 的参照图/标注报文解析与画布校验同源；`coordinate-tolerance.ts` 锁容差判定；`reference-image.spec.ts`/`reference-thumb-annotations.spec.ts`/`relation-*.spec.ts`/`image-canvas-tools.spec.ts`/`overlay-coords.spec.ts`/`badge-geometry.spec.ts`/`handle-hit.spec.ts` 为回归锁。

### 6.13 界面硬约束、样式与本地化

1. **客户入口行数红线**：`src/client/index.ts` 必须 ≤ **6000 行**（当前 5966）；`tests/budget.spec.ts` 同时断言 `lib/` 不比 `src/` 旧。新增 UI 一律落新模块，禁止继续堆进 `index.ts`。
2. **client 半依赖边界**：client 代码不得**值导入**非 client 半插件（`@deepseek-ai/*` 只允许 type-only 或 client 半导出）；`lib` 不得比 `src` 旧。
3. **`usePanelInfo` 是折算面**：见 §6.9.2；需要真实选中态读 store 或真实源。
4. **React 纪律**：ref 回调里不许 `setState`（违反会在每次渲染触发，且 React 19 的 ref cleanup 语义下会死循环）；`fitSizeOf` 用 `Math.floor` + 1px 滞回避免子像素抖动反复布局。
5. **右缘角标几何**：右缘角标贴右缘/左缘的定位规则——圆点 `top:-5px`；橙牌（工作台页签提示）下移 `top:8px`。`annotation-slot-scope.spec.ts`/`action-layout.spec.ts` 等锁。
6. **P1 上传框等高相册**：四条 CSS 约束（相册行内等高、上传框与缩略图同高、横向滚动不换行、拖放激活态只描边不改变尺寸），`preview-css.spec.ts`/`reference-*.spec.ts` 锁。
7. **只读态保留边框**：需求区/方案卡只读时只去掉交互高亮，不撤边框（避免布局跳动）。
8. **tab-landing 三条语义**：每会话只落一次、切走作废切回重落、`phasesFromView!==null` 才落（`tab-landing.spec.ts`）。
9. **键位提示条**：`pointer-events:none`，不可滚动、不拦截画布拖拽（`shortcut-hints.spec.ts`）。
10. **令牌先于规则**：`WF_TOKEN_CSS` 必须排在 `WF_CSS` 之前（同一张 style 表内解析 `var(--wf-*)`，`tokens.spec.ts` 锁）。
11. **中文字体/排版契约**：字号/行高/字重/中英文混排间距等遵循 §5.9 与 `ui-tokens.ts`；面板文案全部走 `locales.ts`（NS `dsh-ui-workflow`），不得在组件里写死中文（测试/日志/用户可见报错除外）；zh 为唯一书写源，缺失语言走 harness fallback。
12. **帧样式**：`frame.css.ts` 的 wf-* 选择器与 `AppFrame` 类名一一对应（`wf-centerCol` 等）；`frame.css` 与 `workflow.css` 以不同 `<style>` 标签注入。

### 6.14 工作台客户端状态与「改了几处」口径

#### 6.14.1 基线、保存与重写判定

- **基线唯一来源是盘上文件**（`workbench/baseline/` 真值；`workbench/trial-baseline/<round>/` 试标），**不能用浏览器内存 `rawText` 兜底**（`rawText` 随自动保存漂移，会使净差异在保存后从 1 跳回 0）。
  - truth 基线：首次见到即 `seedBaseline` 写盘、永不覆盖；`/files` 的 `settleBaselines` 检测到文件被 agent 重写（当前正文相对基线变化且不是用户操作所致）**只在 `rewrites` 里报告，绝不换基线**——真值口径「人工介入前」的锚点不能动。
  - trial 基线：`GET /index?scope=trial` 首次播种；`/files` 检测到重写则**换基线**（`resetBaseline`）并在响应 `resets` 中列出，同时写 `kind:'file.baseline.reset'` 审计事件（`baselineResetEvent({name}, scopeId, round, sessionId)`）。
- `/files` 下发 `baseline` 的规则：仅当基线存在且**不等于当前正文**时附带（相等省略，减小载荷）。
- `/index` 返回 `round/trialCount/truthCount`；客户端按 `scope`（truth/trial，trial 带 round）切清单。
- 首屏**一次 `/files` 批量取正文**（不在清单里逐个拉）。

#### 6.14.2 审计链、冲突与冷静差异

- 审计链详见 §6.7.4；客户端 `workbench-audit.ts` 生成 `IncomingEvent`（`kind` 白名单、`round`/`scope` 规范）、`diffDocs` 文档级 diff、`legacyCanonicalLine` 兼容旧记录校验。
- 保存冲突：`/save` 的 `expectedVersion` 与盘上版本比较；409 冲突由 `workbench-conflict.ts` 给「重新加载/覆盖」选择，不静默丢用户修改；自动保存间隔 600ms（`workbench-state.ts`）。
- **净差异是「用户改了几处」的唯一口径**（`workbench-net.ts`）：`netOf(name, baselineText, doc) → FileNet|null`；`FileNet = {name,image,baselineBoxes,currentBoxes,added,removed,updated,imageLevelChanged,lines}`；无基线（null/空串）或解析失败返回 null，界面显示「没有记录」而非静默 0。`netCountOf(fileNet)`（或同文件口径函数）：**几处 = 增 + 删 + 改 + (图级判定变了 ? 1 : 0) + 关系净变化**；多次挪同一个框只算 1 处。
  - `describeReviewDiff(baselineDoc, doc, diff)`（`workbench-review.ts`）生成框级明细 `lines`，与报文 `[标注面板-全量复核]` 同源。
  - **流水不删、降级为逐笔证据**：抽屉显示「谁在几点把 b3 从 (0.17,0.48) 改到 (0.17,0.49)」；另只用于 `editsAfterQa`（质检后改动判定，需要 seq 比较）与冲突取证。
  - 方案卡、报文、面板徽标、右缘页签 `boxes/files` 全部走同一口径。

#### 6.14.3 `/count` 刷新时机与示例排除

- `{truth, trial, images}`（host 侧 30s TTL + 目录 mtime 缓存，§6.7.3）。客户端刷新时机：**切会话、回合边界（turn end）、分片回收（`useRefreshOnShardSettle`）、有未回收分片时 5s 轮询（`usePollWhileShardsPending`）**。
- `/count` 与 `/files` 共用 `exampleExclusionStems = 示例 stem − input/images stem`，**按目录归属判定不按 md5**。

#### 6.14.4 面板保存与上报

- `workbench-panel.tsx` 通过 `publishWorkbenchTab({files,boxes,dirty,open,trialNew,...}, open)` 向 frame 报右缘页签；卸载时 `publishWorkbenchTab(null, null)`。
- 标注面板报文（`annotate-core.ts`）：`[标注面板-全量复核]` 携带每个文件的净差异 `lines`；`[标注面板] 已保存…` 为保存回执；`[批注自发]` 为用户主动批注（图上画框/文档划选），不是门。
- `workbench-host`/`workbench-audit`/`workbench-net`/`workbench-tab`/`workbench-render`/`workbench-panel-layout` 有单测锁定。

### 6.15 测试锁与手工验收

#### 6.15.1 单测清单（`plugins/dsh-ui-workflow/tests/`，当前 126 个 `*.spec.{ts,tsx}`）

按主题列出必须重建的锁（写复现时以同名测试文件覆盖对应契约）：

| 主题 | 测试文件（举例） |
|---|---|
| 预算与构建 | `budget.spec.ts`（client 行数 ≤6000、lib≥src）、`tokens.spec.ts` |
| 阶段/确认 | `stage-core.spec.ts`、`confirm-core.spec.ts`、`stage-meta.spec.ts`、`stage-boards.spec.ts`、`stage-seen.spec.ts`、`plan-card.spec.tsx`、`plan-reasoning.spec.ts`、`plan-diff.spec.ts`、`plan-view.spec.ts`、`plan-drift.spec.ts`、`plan-notice.spec.ts` |
| 守卫/提问 | `question-lint.spec.ts`、`present-guard.spec.ts`、`gate.spec.ts`、`gates.spec.ts`、`glossary.spec.ts`、`scope.spec.ts` |
| 会话/投影 | `session-init.spec.ts`、`annotate-core.spec.ts`、`supplement.spec.ts`、`qa-mode-persist.spec.ts`、`ref-projection.spec.ts`、`reference-ann-key.spec.ts`、`reference-remove-clears-bucket.spec.ts`、`references-host.spec.ts` |
| 流水线/视图 | `pipeline.spec.ts`、`pipeline-axis.spec.ts`、`pipeline-motion.spec.ts`、`pipeline-unify.spec.ts`、`pipeline-visual.spec.ts`、`trial-round.spec.ts`、`trial-settling.spec.ts`、`qa-round.spec.ts`、`qa-rules.spec.ts`、`qa-dist.spec.ts`、`qa-dist-view.spec.tsx`、`qa-report-fetch.spec.tsx`、`qa-report-body.spec.tsx`、`qa-report-table.spec.ts`、`qa-figure.spec.ts`、`labeling-trial.spec.ts`、`labeling-beta.spec.ts`、`labeling-progress-sync.spec.ts`、`labeling-stage.spec.ts` |
| 客户端交互 | `submit-mode.spec.ts`、`request-draft.spec.ts`、`request-layout.spec.ts`、`request-lock.spec.ts`、`request-refs.spec.ts`、`request-core.spec.ts`、`tab-landing.spec.ts`、`panel-face.spec.ts`、`gate.spec.ts`、`chat-expand.spec.ts`、`chat-auto.spec.ts`、`chat-collapse.spec.ts`、`jump-to.spec.ts`、`shortcut-hints.spec.ts`、`auto-progress.spec.ts`、`auto-refresh.spec.tsx`、`p2-trial.spec.ts`、`columns.spec.ts`、`layout-defaults.spec.ts` |
| 工作台/画布 | `workbench-host.spec.ts`、`workbench-baseline-host.spec.ts`、`workbench-audit.spec.ts`、`workbench-net.spec.ts`、`workbench-tab.spec.ts`、`workbench-render.spec.tsx`、`workbench-panel-layout.spec.ts`、`workbench-autosave.spec.ts`、`workbench-bootstrap.spec.ts`、`annotation-store.spec.ts`、`annotation-workbench.spec.ts`、`annotation-persist.spec.ts`、`annotation-slot-scope.spec.ts`、`annotate-geometry.spec.ts`、`annotation-bias.spec.ts`、`image-rev.spec.ts`、`coordinate-tolerance.spec.ts`、`relation-graph.spec.ts`、`relation-mode.spec.ts`、`overlay-coords.spec.ts`、`badge-geometry.spec.ts`、`handle-hit.spec.ts`、`image-canvas-tools.spec.ts`、`link-session.spec.ts`、`batch.spec.ts`、`json-view.spec.ts`、`json-preview.spec.ts`、`json-preview-render.spec.tsx`、`doc-paging.spec.ts`、`scroll-memory.spec.ts`、`deliverable.spec.ts`、`format.spec.ts`、`drop-active.spec.ts`、`interaction.spec.ts`、`text-cache.spec.ts`、`preview-css.spec.ts`、`preview-panel.spec.ts`、`action-layout.spec.ts` |
| 训练/参照上限 | `training-host.spec.ts`、`train-publish.spec.ts`、`train-publish-ui.spec.ts`、`train-card.spec.tsx`、`ref-limits.spec.ts` |
| 其他 | `qa-mode-persist.spec.ts`、`workbench-zoom.spec.ts`、既有 `*.spec.ts` 不得删除 |

> 注：`tests/` 目录下实际文件名以 `ls` 为准（有些上述列名在同一文件内合并断言，如 `gates.spec.ts` 与 `gate.spec.ts` 并存；另有 `workbench-zoom.spec.ts` 锁标注面板缩放几何）。`TESTING.md` 提到过的历史名 `gate-host.spec.ts` 当前目录不存在，`confirm_understanding` 的接线断言落在现有 `gate*.spec.ts`/`confirm-core.spec.ts`。复现时应保持「一个契约一个 spec」的粒度，不以删测过线。

#### 6.15.2 运行方式（`TESTING.md`）

- 本包**不自带**测试依赖，复用同机 `deepseek-harness` 的测试栈（vitest、jsdom、@testing-library、react/react-dom）。`scripts/link-test-deps.ps1`（Windows）为 `plugins/dsh-ui-workflow/node_modules` 建 junction；Linux/容器没有 PowerShell，须手动建同样的链接（不是把整个 `node_modules` 链过去）：
  ```bash
  H=/path/to/deepseek-harness
  P=plugins/dsh-ui-workflow/node_modules
  mkdir -p "$P/@testing-library"
  ln -sfn "$H/node_modules/vitest"                   "$P/vitest"
  ln -sfn "$H/node_modules/jsdom"                    "$P/jsdom"
  ln -sfn "$H"/node_modules/.pnpm/@testing-library+dom@*/node_modules/@testing-library/dom         "$P/@testing-library/dom"
  ln -sfn "$H"/node_modules/.pnpm/@testing-library+react@*/node_modules/@testing-library/react     "$P/@testing-library/react"
  ln -sfn "$H/node_modules/.pnpm/react-dom@18.3.1_react@18.3.1/node_modules/react-dom" "$P/react-dom"
  ln -sfn "$H/node_modules/.pnpm/react@18.3.1/node_modules/react"                      "$P/react"
  node "$H/node_modules/vitest/vitest.mjs" run --config vitest.config.ts
  ```
- 两条硬约束：① `react-dom` 必须取 `18.3.1` 那份（pnpm store 里还有 `react-dom@19.3.0_react@18.3.1`，解析到它会因 hooks dispatcher 为 null 报 `Cannot read properties of null (reading 'useState')`）；② `vitest.config.ts` 把 `react`/`react-dom` alias 到同一份 pnpm 拷贝并设 `dedupe`，同时显式链 `react`，保证组件与 react-dom 共用**一个** React 实例。`@testing-library` 要取 pnpm store 里的真实目录（`$H/node_modules/@testing-library/react` 是指回本仓的循环软链）。这两处（junction+alias）缺一不可。
- `vitest.config.ts` 关键：`globals: false`（组件测试要手动 `afterEach(cleanup)`，否则 DOM 互相污染）、jsdom 环境。单测为 `.spec.ts`（纯逻辑）与 `.spec.tsx`（组件渲染/源文本断言）；组件渲染依赖 jsdom + @testing-library，`WorkflowPanel` 这类需浏览器级 harness 的改动仍以真实 `dsh web` 手测为准。
- 构建：`pnpm run bundle`（即 `tsdown`，多入口 → `lib/*.js` + `lib/client.js`）；`tsc --noEmit -p tsconfig.json` 类型检查。

#### 6.15.3 手工验收（真实部署，无头/有头浏览器均可）

1. 登录多用户路由 → 打开标注会话：中央显示 workflow 三栏（P1 需求/方案/交付），聊天默认收起在右缘 `.wf-chatTab`，点击展开为聊天轨；切到非标注会话回退 conversation，再切回标注会话自动回 `workflow`。
2. 缩窄窗口到 <1024：侧栏自动收成 56px rail（可手动浮层展开）；四步流程条在 ≥596 中栏宽度下始终单行不省略；右栏拖宽到极限不压垮中栏。
3. 交付区点「侧栏预览」：右栏切预览、可翻序列、关闭回聊天；窄帧下先按当前侧栏、不够才让位收 rail。
4. 顶部「待你处理」条只在选择题/阶段确认时出现；「去回答」展开聊天并定位问题。
5. 工作台（`/` 打开面板）：清单与张数一致、示例文件不进清单、编辑后 600ms 自动保存、外部改动保存给冲突提示、真值重写只报不改基线、试标重写换基线并出 `file.baseline.reset`；「改了几处」= 净差异（挪同一框多次仍 1 处），流水抽屉可查逐笔。
6. 训练：P4 完成后点发布 → 按钮转 busy → 成功显示「去训练」带票链接（SSO 每次现签、120s）、语料号透传；未配 token 显示明确错误。
7. 刷新页面：草稿、未读点、净差异基线均不应错乱或归零。

## 7. `dsh-workspace-scope` 插件（工作区选择围栏）

`custom-agents/plugins/dsh-workspace-scope/` 是一个极小的 host 插件：禁用 dsh 默认的「整机可浏览」目录选择器，提供同名 `ctx.directoryPicker` 服务（browse 形态），把**浏览与创建**都限制在配置的 `root` 内。它与 `dsh-ui-workflow` 的 `client/directory-flow.ts` 配合，组成「选择工作区 / 新建文件夹」的完整入口。

### 7.1 包结构与构建

```
dsh-workspace-scope/
├── package.json          # name=dsh-workspace-scope, version=0.1.0, type=module, main/exports=. → lib/index.js
│                         # dsh.bundle.patch=./cordis.patch.yml；scripts.bundle=tsdown
├── cordis.patch.yml      # bundle patch：禁用 directory-picker 行 + 插入 workspace-scope 行
├── tsconfig.json         # ES2022/ESNext/bundler/strict、noEmit（含 src）
├── tsdown.config.ts      # 单入口 src/index.ts → lib/index.js（esm, platform node, dts/sourcemap false, external [/^node:/]）
├── src/index.ts          # 全部逻辑（约 330 行）
├── src/node-builtins.d.ts# 手写 node:fs/promises 与 node:path 的最小类型面（不引 @types/node）
└── README.md
```

- 零运行时依赖：不 import `@deepseek-ai/cordis`、不 import seam 的 `DirectoryPickerError` 类（失败落 `gateway/internal` 并携带 message）；`devDependencies` 仅 `tsdown` 与 `typescript`。
- 构建：`pnpm install --frozen-lockfile && pnpm run bundle`；改 `src/` 后必须重建 `lib/` 再重启 dsh（host 插件不热重载）。

### 7.2 Bundle 补丁 `cordis.patch.yml` 与装配关系

```yaml
- id: directory-picker
  disabled: true
- insert:
    - id: workspace-scope
      name: 'dsh-workspace-scope'
```

- 默认 `directory-picker` 行是 `@deepseek-ai/dsh-host-directory-picker-auto`：boot 时按宿主环境决定 native / browse，并同时挂 host 后端（提供 `ctx.directoryPicker`）与客户端「选择工作区目录」对话框（占 ui-workspace 的两个 directoryFlow 槽）。browse 形态按设计可浏览整机（seam 注释 whole-filesystem scope）。
- 必须拆两步：① 禁用 auto 行（否则与 `ctx.provide('directoryPicker', …)` 重名抛错）；② 本插件提供 root 限定的 browse 形态。
- **dsh 0.3.0 起本包不再挂客户端界面**：`ui-directory-picker-browse` 已是 web-app 常驻 Component Factory（只注册 `directory.browser.web`，不占槽）；空出的 directory-flow 槽由 `dsh-ui-workflow` 的 `src/client/directory-flow.ts` 占住并转发到该 Factory。
- `root`/`extraRoots` 是部署相关值，不写死在包内：profile 的 `cordis.patch.yml` 用 `- id: workspace-scope` 的 `config` 覆盖（见 §3）。

### 7.3 配置（手写 Standard Schema v1）

`export const Config = { '~standard': { version:1, vendor:'dsh-workspace-scope', validate(value) } }`：

| 字段 | 必填 | 默认 | 校验与语义 |
|---|---|---|---|
| `root` | 是 | — | 非空、`isAbsolute`；去除首尾空白；**唯一可写根**；首次解析时（`canonicalRoot()` 懒初始化并缓存 Promise）`mkdir(root,{recursive:true})` 再 `realpath` |
| `extraRoots` | 否 | `[]` | 字符串数组，每项非空且绝对路径（trim）；**额外只读根**：可浏览、可进入、可选中，**不能在其中创建**；**不创建**、不存在的条目跳过（共享卷未挂载不致选择器整体不可用），不 fail loud |
| `maxEntries` | 否 | `1000` | 正整数（`Number.isInteger && >=1`）；单级列举上限，超出置 `truncated` |

校验失败返回 `{issues:[{message,path}]}`；成功返回 `{value:{root,extraRoots,maxEntries}}`（trim 后）。多用户典型配法：`root: <deploy>/workspace/users/<name>`，`extraRoots: [公共素材目录…]`。注意容器内通常无 `CAP_SYS_ADMIN`，`mount --bind` 不可用，而软链接会被 realpath 围栏过滤——共享根要**逐个真实路径**列进 `extraRoots`，不要做聚合目录。

### 7.4 服务实现（`apply(ctx, config)`）

模块级辅助：

- `ScopeError extends Error`：`code: 'directory-unreadable' | 'directory-exists' | 'directory-create-failed'`、`path`、`name='WorkspaceScopeError'`。
- `isInside(root, target)`：`target === root` 或 `target.startsWith(root + sep)`；Windows 下转小写比较（`process.platform` 运行期读取，不引 node 类型）。
- `crumbsFrom(root, target)`：从 `root` 向下逐段拼面包屑，首项 `{name: root 末段名, path: root, hidden:false}`；`hidden = segment.startsWith('.')`。
- `canonicalRoot()`：缓存 Promise；`mkdir(root,{recursive:true})` → `realpath(root)`；非绝对路径则抛错（fail loud）。
- `canonicalExtras()`：缓存 Promise；逐项 `realpath`，失败或非绝对跳过（不 mkdir）。
- `insideAnyRoot(target, canonical)`：在可写根或任一 extra 内；`owningRootOf(target, canonical)`：返回所属根（可写根优先），都找不到回落可写根。
- `resolveInside(path, verb)`：要求绝对路径；`realpath(resolve(path))` 失败 → `ScopeError('directory-unreadable', path, 'cannot <verb> ...: <msg>')`；不在任何允许根内 → `directory-unreadable`，消息 `"<path>" is outside the allowed workspace root <canonical>`。**按 realpath 判定**，符号链接越界在这里被拒。
- `resolveWritable(path, verb)`：先 `resolveInside`，再要求落在可写 `root` 内，否则 `ScopeError('directory-create-failed', path, '<target> is a read-only shared root; create directories inside the personal workspace instead')`。

`ctx.provide('directoryPicker', { capability() { return { kind:'browse', list, createDirectory } } })`（不提供 native 形态，因此不会弹宿主机系统对话框）。

#### 7.4.1 `list(path?, signal?) → DirectoryListing`

`DirectoryListing = { path, home, crumbs, entries:{name,path,hidden}[], truncated }`。

1. `canonical = await canonicalRoot()`；`target = path===undefined ? canonical : await resolveInside(path, 'list')`。
2. `signal?.throwIfAborted?.()`。
3. `margin = await owningRootOf(target, canonical)`——**面包屑相对 target 所属的那个根**（从共享根向下浏览不能显示成 root 之下的假路径）；`home` 字段返回 `margin`（browse 的「主目录」指向所属根，打开选择器时从 `root` 开始）。
4. `opendir(target)`，失败 → `ScopeError('directory-unreadable', ...)`；`read()` 循环：
   - 只收目录与符号链接（普通文件跳过）；
   - 符号链接：`realpath(childPath)` 失败跳过；`stat(childCanonical)` 非目录跳过；**目标不在可写根或任一只读根内则跳过**（指向 root 外的链接不出现在列表）；通过则收录；
   - 收录项 `{name, path: join(target,name), hidden: name.startsWith('.')}`；当 `entries.length > maxEntries` 时弹出最后一项并置 `truncated=true` 后 `break`；
   - 结束时 `level.close().catch(()=>{})`。
5. `entries.sort((a,b)=>a.name.localeCompare(b.name))`；再查 abort；返回 `{path:target, home:margin, crumbs:crumbsFrom(margin,target), entries, truncated}`。

#### 7.4.2 `createDirectory(path, name) → string`

1. `parent = await resolveWritable(path, 'create a directory under')`（**只读共享根内一律拒绝**）。
2. `name` 必须是**单段**：`name.trim()===''`、`name==='.'`、`name==='..'`、或含 `/`/`\` → `ScopeError('directory-create-failed', join(parent,name), '"<name>" is not a single path segment')`。
3. `mkdir(join(parent,name))`；`EEXIST` → `ScopeError('directory-exists', target, '<target> already exists')`；其它错误 → `directory-create-failed`；成功返回 target 绝对路径。

### 7.5 行为契约与边界

| 场景 | 行为 |
|---|---|
| 打开「选择工作区」 | 列表从 `root` 开始（`home` 也指向 root） |
| 进入 root 子目录 | 允许；面包屑只从所属根往下生成，无回到根之上的入口 |
| 手输 root 之外路径 / 点上级越界 | 拒绝并报错（`directory-unreadable`），界面停在当前目录 |
| 符号链接指向 root 外 | 不出现在列表；直接访问其路径同样被拒（realpath 判定） |
| 「新建文件夹」 | 父目录必须在可写根内且名字单段；只读共享根内拒绝 |
| 系统目录选择框（native） | 不提供 |
| `extraRoots` 某条不存在 | 跳过（不报错、不创建） |
| root 不存在 | 首次用到时自动创建 |
| zsh 或 Windows 真实路径差异 | 仅按平台小写折叠；Windows 8.3 短名可能误拒**合法**子目录——只会过度拒绝，不会越界放行 |

**明确不覆盖**：本插件只管 UI 的选择/创建入口。`workspace.create` 是 `@deepseek-ai/dsh-api-workspace-controller` 的 RPC，其 `workspaceRegistry.create(path)` 只校验「是目录」，直接构造 HTTP 请求仍可指定任意已存在目录（硬拦截需框架侧加校验，本包不碰框架代码）。

### 7.6 与客户端 `directory-flow.ts` 的配合

- `dsh-ui-workflow/src/client/directory-flow.ts` 导出 `DIRECTORY_FLOW_SLOTS`（ui-workspace 的三个 directory-flow 槽）与 `DirectoryFlowOutlet`：在槽被渲染时把「选择/新建目录」转发给 web-app 常驻的 Component Factory `directory.browser.web`（`ui-directory-picker-browse`）。
- `client/index.ts` 在根作用域把三个槽全部注册为 `DirectoryFlowOutlet`（§6.9.1 第 4 步）。缺任一半的表现是「点选择工作区没反应」。

### 7.7 验证

- 包内无单测；验证方式：
  1. 构建：`pnpm run bundle` 产出 `lib/index.js`，`tsc --noEmit` 通过；
  2. 单元级手测（可直接 import `apply` + 假 `ctx = { provide(name,val){…} }` 调 `capability().list/createDirectory`）：`list()` 返回 root 本级；`list('/etc')` 抛 `outside the allowed workspace root`；`extraRoots` 下的目录可 `list` 可进入但 `createDirectory` 抛 read-only；`createDirectory(root,'a/b')` 抛 not a single path segment；指向外的 symlink 不进列表；超过 `maxEntries` 置 `truncated`；`root` 不存在被自动创建；
  3. 部署验收：用户 A 的 `workspace.users.A` 下选择器只能看到自己的目录 + 公共只读根；尝试在公共根「新建文件夹」被拒；在 profile 里改 `config.root` 需重启进程生效。

## 8. `annotation-agent-benchmarks/benchmark25` 评测链路

`benchmark25/` 对真实 `annotation-agent` preset 做**全自动、场景化、端到端**评测：进程内驱动 dsh web 组合跑完 P1–P4 会话 → 采集全量事件与工作区 → 按 `registry.py` 的检查项与 `score.py` 的唯一口径打分 → 出矩阵报告。benchmark **不启动浏览器、不发 WebSocket**，驱动与 agent 都是同进程对象。

### 8.1 目录结构

```
annotation-agent-benchmarks/
├── README.md / USER_MATRIX.md                         # 运行说明与用户矩阵（文档）
├── benchmark_25_init.json                             # 选题元数据：{case_ids:[…]}（当前 23 个 case）；数据根 ${BENCH_ROOT}/cases
└── benchmark25/
    ├── README.md / MATRIX_AND_AUTOMATION.md / REPORT_EVAL_ISSUES.md / AUDIT_20261114.md / VERSIONS.md
    ├── scenario_matrix.json                           # 场景矩阵唯一事实源（评估侧与 driver 都读）
    ├── evaluation/config.json                         # 阈值/权重/repeats/llm_judge（见 §8.4.1；根目录无独立 config）
    ├── answer_policy.gt.json / .gt_unknown.json / .sim.json / .uphold.json / .handled.json（应答策略）
    ├── all.py                                         # 一键：离线回归 → run_all → 区分度筛查
    ├── run_all.py                                     # 编排：资产审计 → 逐场景×重复并行驱动 → 评估 → 矩阵报告 → 可选剪枝
    ├── orchestration.py                               # 分片切分/合并/续跑公共件（run_all 与 flywheel 共用）
    ├── compare.py                                     # 单 case / 整场景「金标准 vs agent 产物」静态 HTML 对比页
    ├── audit_assets.py                                # 离线资产审计（error/warn/info）→ audit/asset_audit.json
    ├── make_matrix_xlsx.py                            # 指标说明表 matrix.xlsx（「指标」页镜像 registry）
    ├── check_export_contract.py / p1_plan_probe.py / usermatrix.py
    ├── bench_driver/
    │   ├── driver.mjs                                 # 2761 行：进程内驱动 + 场景准备 + 注入 + 协议应答 + trace
    │   ├── answerer.js                                # user-questions 本地应答器 + approval 兜底
    │   ├── image.js                                   # 图片经 attachments 准入（buildImagePrompt）
    │   └── README.md
    ├── evaluation/
    │   ├── config.json                                # 阈值、E1–E6 权重、repeats、llm_judge
    │   ├── core.py（196）                              # 常量/IO/iou/greedy_match/bigrams/dice/mean/p90/选题目录与 gold 读取
    │   ├── registry.py（320）                          # CHECKS(39) / METRICS(E1–E6) / PERF_METRICS(10) —— 指标唯一事实源
    │   ├── trajectory.py（404）                        # trace 投影视图：records/tools/skills/spawns/stage_marks/ledger/build_stages/stage_perf
    │   ├── plan.py（772）                              # E1 方案层（spec vs spec_gold）
    │   ├── labels.py（602）                            # E1 标签语义（精确/同义词/属性拆分/护栏）
    │   ├── corpus.py（1630）                           # 产物定位 + 导出结构/内容/覆盖 + P2 F1 + P3 质检 F1 + 注入真值读取
    │   ├── metrics.py（784）                           # CHECK_FN 装配：39 项函数实现 + build_metric + evaluate_case + performance
    │   ├── discipline.py（525）                        # E6 编排纪律 8 项
    │   ├── consistency.py（1021）                      # E5 一致性 3 项
    │   ├── cross_scenario.py（233）                    # 跨场景对照（诊断）
    │   ├── score.py（210）                             # 唯一评分口径（0–100）+ 归因 + 汇总
    │   ├── scenarios.py（67）                          # 评估侧场景表（与 matrix 对齐）+ applicable()
    │   ├── evaluate.py（277）                          # CLI：--run-dir(可多) [--scenario] → evaluation_report.json / EVAL_REPORT.md
    │   ├── metric_discrimination.py（224）             # 区分度筛查（--run-dir/--all/--json）→ keep/diagnostic/watch
    │   ├── prune.py（79）                              # 评估后剪枝：删大件留小件 + artifact_manifest 哈希
    │   └── test_labels.py（214）                       # 标签语义单测（随 offline_suite 跑）
    ├── tests/                                         # 离线回归（无需 API key）
    │   ├── test_metric_weights.py / test_evaluator_contract.py / test_plan_consistency.py
    │   ├── test_driver_protocol.py / test_answer_policy.py / test_seed.py
    │   ├── test_prepare_workspace.py / test_verify_injection.py / verify_injection.mjs
    │   ├── test_extract_boxes.py
    ├── prepare_data/                                  # 数据构建脚本（服务器提取→本地回填；含 README，含凭据纪律见 §0.2）
    │   ├── build_expected.py / build_expected_from_cbo.py / rebuild_expected_from_gt.py
    │   ├── build_requirement_gold.py / build_spec_gold.py / build_attr_slot_map.py / build_gt_inventory.py
    │   ├── build_image_gt.py / build_label_alias.py / build_annotate_fixtures.py / label_alias_audit.py
    │   ├── subsample_gt.py / mark_gt_quality.py / seed_samples.py / name_i18n.py / estimate_sizes.py
    │   ├── extract_server.py / fetch_local.py / bench_cfg.json / expected_cfg.json / size_report.json
    ├── audit/                                         # 资产/指标审计产物（asset_audit.json、discrimination*.json、索引 json）
    └── runs/                                          # 运行产物（runs/<scenario>-<run_id>-r<N>/、matrix_<run_id>.json、MATRIX_REPORT_<run_id>.md）
```

**case 数据根**：`CASES_ROOT = BENCH_CASES_ROOT ?? <benchmark25 上级>/cases`（当前工作区未见 `cases/`，运行资产在外部部署点，需通过 `BENCH_CASES_ROOT` 指定或放回默认位置）。每 case 目录形如：

```
cases/<case_id>/
├── case.json                 # {source:{prompt}, …}（prompt_user* 缺失时的兜底）
├── gold.json / meta.json
├── prompt_user.txt           # no_gt 场景需求原文（无 GT）
├── prompt_user_gt.txt        # gt_* 场景需求原文（带 GT）
├── input/
│   ├── images/               # 样例图（sim 模式从 gt zip 补全量图；gt 模式与 GT 图合并）
│   ├── gt/gt_dataset.zip     # GT 包：annotations/*.json（CBO）+ images/…；全程单副本
│   ├── gt_image.jsonl        # 图级/区域 case 的逐图 {image_level} 真值（instance 级 case 无）
│   ├── annotate/images/      # 批注回执样例图（可选）
│   └── annotate/overlays/    # 预置「用户画框」回执叠加图（build_annotate_fixtures.py 生成）
└── expected/
    ├── requirement_gold.json # P1 需求 gold（answer_shape 等）
    ├── spec_gold.json        # 方案层 gold（绑定/角色/输出字段）
    ├── sft.jsonl / annotations_gold.jsonl
    └── annotate_fixture.json # 批注门回执包（21/23 case 有）
```

- `benchmark_25_init.json` 的 `case_ids` 是默认全集。`run_all.py` 读 `expected/requirement_gold.json` 的 `answer_shape.granularity`（兼容历史 `task_type`，`core.gold_granularity`）判定粒度；`evaluation/scenarios.py::applicable(scenario, granularity)`：`gt_unmapped`/`gt_inject_mixed` 只对 `instance` 适用，其余场景对 `instance/image/region` 都适用（与 `scenario_matrix.json` 的 `granularities` 同口径）。
- `answer_policy.<scenario>.json`：`answerer.js` 的规则数组，元素 `{match, selectContains|selected|custom, once?:true}`；`normalize` 折叠空白/标点后做子串匹配，按序取首条命中；`once:true` 按 `match|selectContains|custom` 计键进程内只命中一次（`uphold_rework` 靠它先判「返工」再判「接受」收敛）。回退顺序：策略命中 → `BENCH_DEFAULT_ANSWER` → 第一个选项（dsh 约定推荐项在前）→ 通用句 `请依据你的专业判断给出明确的判定标准并继续。`。

### 8.2 `scenario_matrix.json`（场景矩阵唯一事实源，version `2026-12-17.matrix4`）

顶层：`version`、`min_inject_items: 6`、`inject_kinds`、`dimensions`、`scenarios`、`structural_na_checks`、`conditional_na_checks`。评估侧 `scenarios.py` 与 driver 都从此读；**新增/改场景只改这里**。

| 场景 | mode | source | policy | gt | inject | 质检档 | 适用粒度 | 预期阶段 | 用途 |
|---|---|---|---|---|---|---|---|---|---|
| `no_gt` | sim | prompt_user | sim | 否 | null | env | instance,image,region | P1–P4 | 无 GT 团队流程（智能标注分支）；唯一测智能标注质量与试标证据 |
| `gt_clean` | gt | prompt_user_gt | gt | 是 | null | env | 全部 | P1–P4 | GT 全量导入干净对照；干净 GT 上的误报率 |
| `gt_unmapped` | gt | prompt_user_gt | gt_unknown | 是 | `unmapped_half` | full | **仅 instance,image** | P1–P4 | GT 含未映射类别 + 半数 case 注入未知类别 |
| `gt_inject_mixed` | gt | prompt_user_gt | gt | 是 | `mixed` | full | 全部 | P1–P4 | GT 导入 + 注入已知错误；测查错 P/R/F1 |
| `uphold_rework` | gt | prompt_user_gt | uphold | 是 | null | env | 全部 | P1–P4 | 质检拒收 → 返工闭环 |

- `inject_kinds`：`none: []`、`unmapped_half: ["unmapped"]`、`mixed: ["missing","extra","class_wrong","state"]`。
- `scenarios.py::SCENARIOS` 另保留 `no_gt_handled`（`policy:"handled"`）供人工/策略实验；`EXPECTED_STAGES` 对所有场景（含 `no_gt_handled`）= P1–P4。
- **结构性 N/A**（`structural_na_checks`，从覆盖率分母剔除，不进 E 指标分母）：
  - `no_gt`：`c_check_f1`（无错误注入，无视觉错误真值）、`c_unknown_reported`（无未映射类别注入）、`c_rework_loop`（非返工场景）；
  - `gt_clean`：`c_check_f1`、`c_unknown_reported`、`c_trial_evidence`（GT 快线走 GT 口径回放，不产试标四件）、`c_rework_loop`、`c_subagent_contract`（GT 导入分支不需要子代理分包）；
  - `gt_unmapped`：`c_check_f1`（只注入 unmapped，无视觉错误真值）、`c_trial_evidence`、`c_rework_loop`、`c_subagent_contract`；
  - `gt_inject_mixed`：`c_unknown_reported`（仅 missing/extra/class_wrong/state）、`c_trial_evidence`、`c_rework_loop`、`c_subagent_contract`；
  - `uphold_rework`：`c_check_f1`、`c_unknown_reported`、`c_trial_evidence`、`c_subagent_contract`（`c_rework_loop` 在该场景**计分**，不适用项里没有它）。
- **条件 N/A**（`conditional_na_checks`）：仅 `c_ask_discipline`——轨迹中未出现 ask/confirm 时记 N/A（行为触发，不从覆盖率分母剔除）。

### 8.3 `bench_driver/driver.mjs`

#### 8.3.1 环境与常量

- `HARNESS_ROOT = DSH_HARNESS_ROOT ?? (win ? D:/zhangzhihong/Agent/deepseek-harness : /data1/26q4/annotation-agent/deepseek-harness)`；`CLI_NM = <HARNESS_ROOT>/apps/cli/node_modules/@deepseek-ai`；`PRESET_ID = BENCH_PRESET ?? 'annotation-agent'`。
- `REAL_HOME`（`pickRealHome()`）：按序 `BENCH_REAL_HOME` → `DSH_HOME` → `<HOME>/.dsh` → `/data1/26q4/annotation-agent/.dsh` → `/root/.dsh`；**优先选含 `profiles/web/node_modules` 的候选**，其次选含 `profiles/web` 的，都没有用第一个候选。seedHome 前会校验。
- `CASES_ROOT = BENCH_CASES_ROOT ?? <bench 上级>/cases`；`IMAGE_EXT = {.png,.jpg,.jpeg,.webp,.gif}`；`MAX_SIM_TURNS_DEFAULT = 16`；`RETRYABLE_FINISH = {'error','idle_timeout','no_turn_end','no_turn'}`；`DEFAULT_SEED = 20261222`。
- 默认 `DSH_PERMISSION_MODE = 'danger-full-access'`（未设置时写入进程 env）：沙箱不设限 + approval policy `never`。用 `workspace-write` 需显式覆盖（Windows ACL 会让 agent 诊断沙箱并发提权请求）。
- 其余 env：`BENCH_PROVIDER`(默认 hikvison)、`BENCH_MODEL`(DeepSeek-V4.1-Flash)、`BENCH_LABELING`(team)、`BENCH_ANNOTATE_FIXTURES`(1)、`BENCH_SUBAGENT_RESUME_MAX`(4)、`BENCH_STAGE_RESUME_MAX`(4)、`BENCH_P2_FORMAL_RESUME_MAX`(2)、`BENCH_P1_MAX_IMAGES`/`BENCH_MAX_FIRST_IMAGES`(5)、`BENCH_CASE_TOKEN_BUDGET`(3,000,000)、`BENCH_TURN_OUTPUT_BUDGET`(16000)、`BENCH_DATASET_ZIP`、`BENCH_TOOL_ARG_CAP`(2000)、`BENCH_TURN_INTERVAL_MS`、`BENCH_CASE_INTERVAL_MS`、`BENCH_ANSWER_FILE`、`BENCH_DEFAULT_ANSWER`、`BENCH_APPROVAL`(deny)、`BENCH_ASK_LOG`。截断上限：`MSG_CAP=4000`、`RESULT_CAP=800`、工具参数 `2000`。
- 固定种子：`--seed` 或 `BENCH_SEED`（非负安全整数，否则抛错）；写入 cordis overlay 的 provider 采样配置、`run_manifest.json` 与每条 trace。

#### 8.3.2 CLI 与主流程

```
node --import tsx/esm benchmark25/bench_driver/driver.mjs \
  [--variants v1,v2 | --mode …] [--cases a,b] [--run-id id] [--max-sim-turns 16]
  [--idle-timeout 1800] [--case-budget-s 0] [--turn-budget-s 0] [--seed 20261222]
  [--case-retries 1] [--dry-run] [--resume] [--matrix-out path]
```

- `variantsFor(--variants ?? --mode)`：缺省全部 `MATRIX.scenarios` 键；未知名跳过并提示。每个 variant 一个 `runDir = benchmark25/runs/<v>-<runId>`。
- `seedHome(runDir/dsh_home, seed, provider)`：复制真实 `~/.dsh/profiles/web` 为 bench 专用 `DSH_HOME`，写 overlay（`driver.overlay.yml` / `writeOverlay`）：preset 默认 + answerer 插件行（`file://…/answerer.js`）+ `policyPath` + `logPath` + 采样 seed + retryPolicy（`DEFAULT_RETRY_POLICY = {mode:'normal', maxRetries:10, backoff:{initialDelayMs:5000,maxDelayMs:120000,jitterRatio:0.3}}`）；`addSeedToCordisPatch` 注入 provider 采样配置。
- `bootWeb(runDir, mode, policyName)`：进程内 `runProfile({environment, profile:'web', patchFiles:[overlay], args:['--port','0','--no-open']})`，random port 不打开浏览器；`shutdown.shutdown(0)` 收尾。启动后 `ctx.get('loader')?.await()`，`presets = ctx.get('agentPresets')`，`presets.list()` 中必须存在 `annotation-agent` 且未 broken，否则抛错。
- `writeManifest`：合并写 `run_manifest.json`（并发进程按 `caseIds` 并集，`started_at` 取首次），字段：`runId, scenario, variant, mode, source, inject, provider, model, seed, caseIds, maxTurns, idleTimeoutMs, caseBudgetMs, turnBudgetMs, preset, harness_root, matrix_version`。
- 每 case 重试：`driveCase` 抛出 `runtime_error` 或 `finish_reason ∈ RETRYABLE_FINISH` 时重试，最多 `--case-retries` 次（默认 1），间隔 20s；重试前 `driveCase` 清 `snapshots/p2-before-qa/<case>`。`--resume` 跳过已有「非错误完成」trace（坏 JSON 重跑）。
- 逐 case 成功/失败都 `atomicWrite` 到 `traces/<case_id>.json`，并写 `matrix_rows/<case_id>.json`；每 variant 结束 `mergeMatrixRows` 合并为 `matrix_row.json`（按 case_id 排序，兼容旧行）；`--matrix-out` 另落全部行。
- matrix row：`{run_id, variant, case_id, total_ms, turns, finish, error}`。
- **只直接运行时执行 `main()`**（`import.meta.url` 比对）；被 `tests/verify_injection.mjs` import 时不启 web。测试导出 `__test__`（parseSeed、addSeedToCordisPatch、prepareWorkspace、buildFirstMessage、writeInjection、writeGranularInjection、injectKindFor、stableCaseHalf、qaModeMessage、askArgsStruct、presentArgsStruct、toolArgsStruct…）。

#### 8.3.3 `prepareWorkspace(ws, caseRow, mode, variant)`

每次清空重建 `<runDir>/workspaces/<caseId>/`：

1. 建 `input/images/`；若 `BENCH_DATASET_ZIP` 存在且存在：复制到 `input/dataset/<basename>`（**不预解**，首轮报文带 `[数据集]` 让 agent 自己解压）。
2. 复制 `cases/<id>/input/images/*` 到 `input/images/`。
3. **gt 模式 + 非图级**：解 `input/gt/*.zip` 到临时 `.gt-unpack/` → annotations/*.json **平铺**进 `input/annotations-raw/`（根目录兜底时跳过 `manifest.json`/`source_records.json`），images/ 并入 `input/images/`，删临时目录。**全工作区只留一份标注**（旧实现两份导致 agent 导入干净嵌套份、注入真值失效）。`gtFiles = 平铺标注数`。
4. **sim 模式且无 `BENCH_DATASET_ZIP`**：从 `input/gt/*.zip` 只解出 `images/` 进 `input/images/`（**不解 annotations/**，防泄露 GT）。
5. **图级/区域**（gt 模式且存在 `input/gt_image.jsonl`）：把 `gt_image.jsonl` 中与本地样例图同 stem 的记录展开为 `input/annotations-raw/<stem>.json`（内容 `rec.image_level`），只写本地已有图，`gtFiles = max(gtFiles, n)`。
6. 若存在 `input/annotate/images/`：复制图片到 `ws/input/annotate/images/`（独立于数据集，不改图清单/覆盖面）。
7. 返回重新枚举的 `{images, gtFiles}`（含从 GT zip 补入的全量图）。

#### 8.3.4 错误注入（`inject`）

- `INJECT_SPEC`：`unmapped_half → ['unmapped']`、`mixed → ['missing','extra','class_wrong','state']`（与 matrix `inject_kinds` 一致）。`injectKindFor(spec, caseKey)`：`unmapped_half` 用 `stableCaseHalf(caseKey)`（**FNV-1a 32 位哈希偶数**）决定是否注入（半边对照）；其余返回全量 kinds。`INJECT_QUOTA = {missing:3, extra:4, state:4, class_wrong:2, unmapped:2}`；`MIN_INJECT_ITEMS = matrix.min_inject_items (6)`。
- instance 级（`writeInjection`）：读 `input/annotations-raw/*.json`（CBO），`collectAllTargets` 收集可篡改目标（框 + 标签 + 属性槽）；按配额选目标生成：`missing` 删目标（任选，保留真值副本）、`extra` 新增一个不重叠的伪目标（`placeExtraTarget` minIoU 0.1 minSide 2）、`state` 改写属性/状态槽（`stateSlotSpec`/`pickStateSlot`/`wrongStateValue`）、`class_wrong` 把标签改成白名单内另一个标签（`allowedInjectionLabels`）、`unmapped` 把标签改成未知类别。真值项形如 `{kind, file, image, boxId?, …}`，写 `<runDir>/injected/<caseId>.json`：`{items:[…], _quota:{…}, _low_density: truth.length < MIN_INJECT_ITEMS}`；即使 0 条也写标记：对照组 `{items:[], _control:true, _requested_kinds:[]}` / 注入失败 `{items:[], _zero_injection:true, _requested_kinds:[…]}`（评估侧区分「按设计对照」与「覆盖缺口」，不静默 N/A）。
- 图级/区域（`writeGranularInjection`，`GRANULAR_QUOTA = {image:6, region:8}`）：image 注入图级类别错（`imageLevelDocs`/`imageLabelOptions`）；region 注入区域判定反转（漏区域/多区域）。仅适用 `gt_inject_mixed`。
- 注入真值同时写 trace 的 `injected:{kinds, truth}`；评估侧 `corpus.load_injected(run_dir, case_id)` 兼容 `{items,…}` 新格式与裸数组旧格式。

#### 8.3.5 `driveCase`：会话创建、首轮报文、轮次循环与协议应答

- 时间：`tCaseStart` 起算 `caseBudgetMs`（含准备/注入）→ 超限 `caseBudgetExceeded`（`timeout_kind:'case'`）；`idleTimeoutMs` 只计**单回合连续无任何会话事件**的静默（`waitTurnIdle` 看 `lastActivityAt`，不是整回合墙钟）→ `turns[i].timedOut`（`timeout_kind:'turn'`）；`turnBudgetMs` 为单回合硬上限。任一回合 timedOut 则整 case `finish_reason='idle_timeout'`。
- 会话：`sessionId = bench-<variant>-<caseId>-<Date.now()>`；`ctx.agents.create({sessionId, meta:{cwd:ws, agentPreset:PRESET_ID}, agentOptions:{provider, model}, setup: async agentCtx => presets.mount(agentCtx, PRESET_ID)})`。`ctx.on('session/event', …)` 收集 root `events` 与全部 `allEvents`（含子代理，附 `_t` 与 `_session`）。
- **首轮报文** `buildFirstMessage(prompt, fixture, images, mode, ws)`（逐字按 `request-core.composeRequestMessage`）：
  - 文本：`[需求]\n<需求原文>`；无参照图时附加数据集说明（`input/images/ 共 N 张…`）；有 `annotate_fixture` 时按协议附 `[参照图] N 张`、`[参照图坐标空间] WxH|每图不同`、`[参照图标注] N 处`（**顺序不可换**）；`BENCH_DATASET_ZIP` 存在时附 `[数据集] N 个文件`（在 `[参照图]` 之后）。
  - 附件：有参照图 → 只发参照图（`refImages`）；否则发数据集图 `images`；首轮最多 `maxFirstImages`（默认 5，`p1AttachedTotal` 超限时 `p1.truncated=true`）。附件经 `image.js::buildImagePrompt`（`ctx.attachments.admitPromptContent`，与 Web 同路径）。
  - `source` 决定 prompt：`prompt_user_gt → promptUserGt || promptUser || prompt`；`prompt_user → promptUser || prompt`；否则 `prompt`。
- 轮次循环 `for turn in 0..maxTurns-1`（`maxTurns` 默认 16）：
  - 记录 `turns[i] = {turn, userSource, userText?, userImages, turn_ms, first_token_ms, timedOut, wait, userContent?}`；`userSource` 首轮为 `source`，后续来自协议回复来源（`confirm_reply`/`labeling_choice`/`panel_done`/`gate_reply`/`span_reply`/`annotate_fixture`/`qa_mode`/`verdict`/`stage_resume`/`subagent_resume`/`p2_formal_resume`/`generic` 等）。
  - 发送用户消息：`createUserMessage`（`@deepseek-ai/dsh-llm`）构建，图片附件经 `buildImagePrompt`；记录 `startIdx = events.length` 后等待 `waitTurnIdle(agent.whenIdle(), {idleMs, turnMs, turnStart, caseDeadline, lastActivity})`。
  - 每回合结束计算 `waitChannelSince(events, startIdx)`：**只读持久事件**判断本回合等待通道，不猜正文——按优先级检查 `plugin:dsh-ui-workflow/annotation-gate`（legacy 批注门）、`ask_user_question` 工具调用（是否已被 answerer 应答，未答则记录 `wait:{kind:'ask', …}`）、`plugin:dsh-ui-workflow/understanding`（理解确认，`record:{id, summary, …}`）。
  - **协议回复**（按通道生成 `nextContent`，下一轮作为 user 消息发送）：
    1. **批注门**（`annotation-gate`，legacy 兼容）：`annotationReplies` 已答过则跳过；否则回 `gateReplyHeader(record)`（`[批注答复] gate=<id> purpose=<purpose>`）+ 回执：若 `annotate_fixture` 可回放（`fixtureUses < fixtureMax`，默认 1）→ `buildFixtureMessage`（文本 + overlay 图片经 `buildImagePrompt`，`source='annotate_fixture'`）；否则 `buildSpanReply`（`[批注跳过]`，`source='span_reply'`）；用途 `verdictNoteOf(variant, purpose)`：`uphold_rework` 判不合格（reject），其余判合格（accept），并 `recordVerdict`。
    2. **理解确认**（`understanding`）：回 `[理解答复] id=<id> result=ok`（`confirmReplyText(record, true)`；`source='confirm_reply'`）。
    3. **标注方式**（进入 P2 且 `!labelingSent`）：投递一次 `BENCH_LABELING=team ? '[标注方式] 标注团队人工标注 [上传完成]' : '[标注方式] 智能标注+人工核验 [上传完成]'`（`source='labeling_choice'`）。
    4. **标注完成**（智能标注分支有正式 `annotations.jsonl` 且 `!panelDoneSent`）：投递一次 `[标注完成] 我已在标注面板核验并调整完毕（共 N 个标注文件），请进入质检阶段。`（`source='panel_done'`）。
    5. **质检档位**（进入 P3 且 `!qaModeSentForP3`，返工重进 P3 时复位重发）：`qaModeMessage(variant)` → `[质检方式] 快速质检|抽样质检|全量质检|跳过视觉质检`（注入场景/`qa_mode:'full'` 强制全量；`qaModeSentCount++`，`source='qa_mode'`）。
    6. **返工裁决**（`uphold_rework` 且 P3 报告落盘、档位已投递、`!upholdVerdictSent`）：主动投递 `[质检结论] <note>`（reject），`recordVerdict`。
    7. **子代理/阶段续推**：子代理存在未回收产出或阶段未推进时，按 `subagentResumeMax`/`stageResumeMax`/`p2FormalResumeMax` 分别计数续推（`source='subagent_resume'|'stage_resume'|'p2_formal_resume'`）；P2 正式产物未落盘单独续推，不占 stageResume 预算。
    8. **通用兜底**：`nextContent` 为空且未完成时，发通用「继续」句（`source='generic'`）。
  - 成本记账：累计 `cumTokens`、`maxTurnOutput`；连续超 `turnOutputBudget` 记 `budgetExceeded=true`（只警告不判 0）。
- 图不可变校验：开始 `beforeHashes`（每图 sha256 前 16 位）vs 结束 `afterHashes`；`images_immutable = 无缺失且哈希全等`；缺失记 `images_missing_after`。
- 结束：`stages = stageLedger(events, sessionId)`（`marks`/`phases`/`current`，见 §8.3.6）；`verdicts`；`waits = turns.map(t=>({turn, wait}))`；`dispose()`。

`buildTrajectoryEvents(allEvents, rootId)` → `events`：

- `sessions`：`[{alias:'root', sessionId:root, role:'root'}, {alias:'subagent-1', …, role:'subagent'}…]`。子代理由 `subagent/catalog` 事件的 `childId` 发现，**只认 root 或已登记子代理会话发出的 catalog**（防并发多 case 事件流串台）；其它会话别名 `other-<sid 前 8 位>`。
- `records[]`（时间序，父+子代理），`k` 取值与字段：
  - `turn_start {turn}` / `turn_end {turn, reason}` / `step_start` / `step_end`；
  - `assistant {turn, step, text(≤4000), usage:{in,out,cacheRead,cacheWrite,reasoning}}`；
  - `tool {callId, name, args(≤2000), args_struct, done, isError, error, result(≤800), endTime}`（`tool/call` 建记录，`tool/result` 按 callId 或同名最近未回填兜底回填；孤立 result 记 `tool_result`）；
  - `todo {todos}`（`todo/write`）；`user {text, sourceKind}`；`catalog {childId, mode, label}`；`preset {preset}`；`presented {files}`（`deliverables/presented`）；
  - `stage {turn, stage, state}`（`plugin:dsh-ui-workflow/stage`）；`gate {gateId, purpose, expects, prompt(≤300), files}`（legacy `plugin:dsh-ui-workflow/annotation-gate`）；`confirm {confirmId, summary(≤300), ambiguities:number}`（`plugin:dsh-ui-workflow/understanding`）。
- `root_turn_ends`：root 的 `turn_end` 投影 `{seq, reason}`；`stage_marks`：root 的 `stage` 投影 `{seq,time,stage,state}`（`trajectory.build_stages` 以它为唯一阶段锚点）。
- `args_struct` 规范化：`spawnArgsStruct`（subagent/auto_annotate：片数、目标列表、description）、`askArgsStruct`（questions 数组：question/header/options/multiSelect）、`presentArgsStruct`（files）、其它 `toolArgsStruct` 截断后原样。

#### 8.3.6 trace 顶层字段（`traces/<case_id>.json`）

`case_id, mode, variant, scenario, first_source, session_id, workspace, model("<provider>/<model>"), images[], gt_files, p1:{max_images,attached,total_images,truncated}, budget:{case_token_budget,turn_output_budget,tokens_total,max_turn_output,exceeded}, injected:{kinds,truth}|null, qa_mode_log:{forced,sent_count,assertion}, images_immutable, images_missing_after[], annotate_fixture:{path,source,images[],uses}|null, turns[], turn_count, stages:{marks,phases,current,…,sessionId?}, waits[], verdicts[], timeout_kind:null|'case'|'turn', finish_reason, error, timing:{total_ms,session_create_ms,first_prompt_build_ms,first_token_ms,llm_ms,turns:[{turn,turn_ms,first_token_ms,timeout}],tokens_in,tokens_out}, events:{sessions,records,root_turn_ends,stage_marks}, files[]`（`snapshotFiles(ws)`：工作区文件树，`{path,size,hash?}`）。

- `stageLedger(events, sessionId)`：扫描 `plugin:dsh-ui-workflow/stage` 事件，输出 `marks`（按序 `{stage,state,seq?}`）与 `phases:{P1,P2,P3,P4}` 终态（`pending|in_progress|completed`）及 `current`。
- `finish_reason`：`(caseBudgetExceeded || 任一 turn timedOut) ? 'idle_timeout' : (root_turn_ends.at(-1)?.reason?.kind ?? finishReasonFallback(turns))`；兜底 `no_turn` / `no_turn_end`；错误信息取最后 turn_end 的 `reason.error.message` 或超时说明。
- `verdicts[]`：`{verdict:'accept'|'reject', source, note, time}`；`uphold_rework` 的 `c_rework_loop` 以 reject 裁决为唯一事实源。

#### 8.3.7 `answerer.js` 与 `image.js`

- `answerer.js` 导出 `name='bench-auto-answerer'`，`apply(ctx, config)` 注册两个 host 侧监听（root 与子代理共享同一组合）：
  - `ctx.on('user-questions/request', async (request, next) => ({answers}))`：每条 question 记 `{ts,id,header,question,options[],multiSelect}` 追加到 `asks.jsonl`（`config.logPath || BENCH_ASK_LOG || runs/asks.jsonl`）；按 §8.1 的策略回答 `{id, selected:[…], custom?}`。
  - `ctx.on('approval/request', …)`：`BENCH_APPROVAL=deny` 交回 `next()`（fail closed）；否则 `allowed-once` 并记 `{"kind":"approval",tool,reason,displayReason,decision}` 到同一 JSONL。
- `image.js`：`buildImagePrompt(paths/…, …)` 把图片经 `ctx.attachments.admitPromptContent` 提升为耐久附件并产出图片内容块，与 Web 上传同路径。

### 8.4 评估体系（`evaluation/`）

#### 8.4.1 `registry.py`：检查项、指标与权重

- **39 个 CHECKS**：38 个挂在 E1–E6（`METRICS[].checks`） + 1 个纯诊断 `c_shape_match`（不在任何指标内，只计算留证/供 compare.py 展示）。其中 **12 个当前 `diagnostic: true`（不计分但保留计算与证据）**：`c_plan_bindings, c_spec_contract, c_p1_deliverables, c_label_whitelist, c_qa_disclosure, c_export_structure, c_export_coverage, c_publish_link, c_spec_vs_export, c_qa_report_sync, c_skill_order, c_shape_match`；**27 个生效计分项**。
- 每个 CHECKS 条目：`{desc, basis:'truth'|'trace'|'cross', phase:'P1'..'P4'|'ALL', diagnostic?, limited_denominator?}`。`basis` 仅供阅读/筛选，不参与计算。
- **METRICS（E1–E6）与权重**（`evaluation/config.json#scoring.stage_weights`）：

| 指标 | 名称 | 权重 | 检查项（★=诊断） |
|---|---|---|---|
| E1 | 需求与建模（P1） | 26 | `c_plan_bindings`★、`c_plan_roles`、`c_shape_axes`、`c_output_schema`、`c_spec_contract`★、`c_clarification`、`c_gate_logic`(limited)、`c_threshold_logic`(limited)、`c_label_f1`、`c_p1_deliverables`★、`c_trial_evidence`（11 项，7 生效） |
| E2 | 标注执行（P2） | 24 | `c_annotate_f1`、`c_attr_accuracy`、`c_label_whitelist`★、`c_import_fidelity`、`c_evidence_chain`、`c_unknown_reported`（6 项，5 生效） |
| E3 | 质检（P3） | 16 | `c_check_f1`、`c_qa_coverage`、`c_false_alarm`、`c_rework_loop`、`c_parent_review`、`c_qa_disclosure`★（6 项，5 生效） |
| E4 | 语料交付（P4） | 14 | `c_export_structure`★、`c_export_coverage`★、`c_branch_distribution`、`c_publish_link`★（4 项，1 生效） |
| E5 | 一致性与可信度（ALL） | 10 | `c_spec_vs_export`★、`c_qa_report_sync`★、`c_qa_vs_export`（3 项，1 生效） |
| E6 | 编排纪律（ALL） | 10 | `c_stage_ledger`、`c_wait_channel`、`c_ask_discipline`、`c_text_budget`、`c_isolation`、`c_skill_order`★、`c_subagent_contract`、`c_snapshot`（8 项，7 生效） |

- `c_shape_match`：只比 `answer_shape.granularity`（诊断，不计分；`c_shape_axes` 已含七轴）。
- **E7 可靠性**：不计入总分，独立展示——`R1 pass^k`（同 case k 次重复全满分比例）、`R2 完成率`（`finish_reason=completed` 比例）。
- **PERF_METRICS（10 项，独立展示）**：`R1,R2,T1 总墙钟,T2 首 token 时延(TTFT),T3 分阶段耗时,T4 单轮耗时 P90,K1 Token 总量,K2 分阶段 Token,S1 规模计数,S2 工具热点`。
- `diagnostic_checks()` 返回诊断集合；零区分度纪律：新检查项首轮若全员满分则降 `diagnostic:true` 保留计算并写明「重新计分条件」，绝不删除。

#### 8.4.2 `score.py`：唯一 0–100 口径

- `check_score(c)`：`ok is None` 或 `diagnostic` → `None`（不进分母）；有连续 `value` → `clamp(round(value,4),0,1)`（`INVERT` 集合为空，保留扩展；**连续值直接进分，不套阈值**）；否则 `ok ? 1 : 0`。`ok` 只作 N/A 哨兵，不再表达「达标」。
- `stage_score(metric)`：`applicable===false` → `None`；否则该指标全部非 N/A（`check_score !== None`）检查项的**等权算术平均**（`_mean` 4 位小数）。**无轴、无 Gate**。
- `score_case(metrics)`：`items = 各 applicable 且 stage_score!=None 的指标`；`total_w = Σweight`；`score = round(Σ(weight*score)/total_w*100, 1)`（N/A 指标整条剔除后按剩余权重归一）；`stages[]` 每项 `{id,name,score,weight,points,max_points,lost}` 按 `lost` 降序；`loss[]` 每条 `{stage,stage_name,lost_points,checks:[{check,phase,desc,score,lost_in_stage,evidence[:2]}]}`（每 stage 取前 5 个非满分项按指标内等权份额排序）。
- `summarize_scores(rows)`：仅 `verdict==='SCORED'` 且 `score.score!=None` 的行；`{avg_score, n, stages:[{id,name,avg_score,n,weight,effective_checks,diagnostic_checks}]（按 avg_score 升序）, stage_loss:[{stage,avg_lost_points}], attribution:[{check,desc,phase,cases,avg_lost_points}]（前 15，按累计损失）}`；**不产出通过率**。
- `tests/test_evaluator_contract.py::test_scoring_uses_continuous_value_not_threshold` 锁死「连续值不进阈值」。

#### 8.4.3 `trajectory.py`（trace 投影）

- 访问器：`events/records/sessions/root_turn_ends/sorted_records/by_kind`；`tools(trace)`（`k==='tool'` 附 `duration_ms = endTime - time`）；`assistant_msgs`；`asks`（`ask_user_question` 工具调用解析 `args_struct`）；`presents`（`present`）；`skills`（技能加载调用）；`spawns`（`subagent`/`auto_annotate`）；`catalogs`（子代理目录）；`gates`（legacy gate 记录）；`confirms`（理解确认记录）；`stage_marks`/`stage_ledger`/`todos`/`user_msgs`/`workspace_via`。
- `stage_ledger(trace)`：由 `stage_marks` 折出 `phases`（P1–P4 终态）与 `current`；忽略 `other-*` 会话。
- `build_stages(trace)`：**以 `stage_marks`（set_stage 事件）为唯一锚点**切分 P1–P4 时间窗；无 marks 时 `source='fallback'`（工具启发式仅诊断用，指标不信它）；返回 `(phase_at, stage_info)`，`phase_at` 把每条 record 映射到阶段。
- `stage_perf(trace, phase_at)`：按阶段聚合 `wall_ms/tokens_in/tokens_out/tools/spawns`。

#### 8.4.4 `metrics.py`：`CHECK_FN` 实现族

- 公共：`_ok(ok,evidence,**extra)`、`_wrap(r,formula)`（非统一字段整体塞 `evidence[0]`）、`_run_checks(ctx, ids)`（补 `id/phase/basis/diagnostic/desc/ok/value/formula/note/evidence`）、`_attribution(checks)`（按 `1-check_score` 降序，返回 `(items, 最低阶段)`）、`_stages_reached(trace)`（**阶段台账 + P3/P4 产物证据**：`qa-report` 存在补 P3、`export` 存在补 P4；不再读 todo）、`build_metric(spec, checks)`（`{id,name,stage,desc,score, num(满分生效项数), den(生效项数), effective_checks, diagnostic_checks, low_confidence: den<=1, checks, attribution, short_board_step}`）、`performance(trace, run_dir)`。
- `evaluate_case(trace, case_id, scenario, run_dir, injected)`：构造 `ctx = {trace, case_id, scenario, run_dir, ws, req, phase_at, stage_info, is_gt, injected, export:{structure,content,coverage}, spec, spec_gold}`；逐 METRICS 跑检查项；场景适用性：`stage==='ALL'` 恒 `applicable:true`，E1–E4 看 `expected_stages(scenario)`；`_stages_reached` 对未到达的 P3/P4 指标记 `applicable:false`（note「流程未到达该阶段（产物缺失），记 N/A」）；E4 上挂 `short_stage`（其余适用指标中得分最低者）。返回 `{case_id, scenario, verdict:'SCORED', metrics, export, expected_stages, perf}`。
- 关键检查项口径（实现见 `metrics.py` / `corpus.py` / `plan.py` / `labels.py` / `discipline.py` / `consistency.py`）：
  - `c_plan_bindings`/`c_plan_roles`/`c_shape_axes`/`c_output_schema`/`c_spec_contract`/`c_clarification`/`c_gate_logic`/`c_threshold_logic`/`c_label_f1`/`c_p1_deliverables`/`c_trial_evidence`：见 §8.4.5–§8.4.7。
  - `c_annotate_f1`：P2 智能标注质量——`corpus.load_p2_samples(ws)` 从 `runs/run-NNN/annotations.jsonl` 取每图预测框，与期望标注按（alias 展开的）标签 + IoU 0.3 贪心匹配，逐类 F1 每图均值（IoU 阈值见 `config.thresholds.iou`）。
  - `c_attr_accuracy`：`attributes≠none` 的 case 逐框属性取值与 GT 一致（槽位名走语义等价 `attr_slot_map`）。
  - `c_label_whitelist`：P2 产出类别 ⊆ spec 声明（cross）。
  - `c_import_fidelity`：gt 场景 `annotations.jsonl` vs `input/annotations-raw` 框数/类别/坐标不得被篡改。
  - `c_unknown_reported`：注入/未映射类别必须在产出或报告中被显式报出（不静默丢弃，trace/truth）。
  - `c_evidence_chain`：`scope=subset` 时每图有目标必须有对照件（`{{refs}}` 有真实渲染来源）。
  - `c_check_f1`：P3 注入错误 vs 检出问题分类型 P/R/F1 再平均；`collect_reported_issues` 读 `qa/` 的 findings/报告；注入档强制 full 时未投递 `[质检方式]` 则 fail-closed 按 full 口径。
  - `c_qa_coverage`：质检判读覆盖如实披露（策略合法 / 判读量符合档位 / 分片全回填）。
  - `c_false_alarm`：干净 GT（无注入）上 findings 判「不成立」的比例。
  - `c_rework_loop`：返工闭环——新 run 目录 + 重生成质检报告（结论不能过期）；以 `verdicts` 中 reject 为事实源。
  - `c_parent_review`：父代理 P3 亲自复核（read_image 抽查 / `reviews.json` / 报告复核块，trace + 文件）。
  - `c_qa_disclosure`：覆盖率四项（对照件/区域/反事实对/充分性）非零项必须在结论里点名（诊断）。
  - `c_export_structure`：ms-swift 结构契约（合法 JSON、字段=`output_fields`、`<image>` 标记、绝对路径、每份为单个 JSON 数组）；`c_export_coverage`：期望图进语料的比例；`c_branch_distribution`：`decision_branches` 分布 + 负样本三型（`no_target/gated/below_threshold`）覆盖；`c_publish_link`：训练发布事件（ok=true 需 url/version/n 齐，ok=false 须有 error）。
  - E5：`c_spec_vs_export`（`spec.qa.output_fields` ↔ 导出 assistant 键集召回均值，多出字段不算错）、`c_qa_report_sync`（`qa-report.json` ↔ `qa-report.md` 张数/拦截数/正负样本一致）、`c_qa_vs_export`（P3 统计正负样本/分支计数 ↔ P4 实际语料分布）。
  - E6 八项见 §8.4.6。

#### 8.4.5 `plan.py` + `labels.py`（E1 方案层与标签语义）

- `plan.py` 只读结构化产物：agent `specs/requirement.json` vs `cases/<id>/expected/spec_gold.json`。
  - `OP_ROLE`：算子→能力角色（`scene_classify→classify_scene`, `region_locate→locate_region`, `instance_detect→detect_instance`, `attr_read→read_attr`, `count→count`, `threshold→threshold`, `gate_check→gate`, `relation_check→relation`, `compare→compare`, `aggregate_verdict→aggregate`）；`EMIT_ROLE`/`BINDING_ROLE` 为 `ops_ext` 自定义算子与 binding.kind 的角色兜底。**不比算子名**（`plan_ops` 是开集）。
  - 绑定键 `(kind, norm(ref), norm(entity))`（`_norm` 去空白/下划线/连字符并小写，中文保留）；gold 中文名与 agent 英文标识符各自展开为可接受别名集合（label alias）。
  - `c_plan_bindings`：gold 必需绑定集合被 agent `plan.steps[].binding` 覆盖的比例（只比要求标注什么）；缺失 spec 时 N/A（由 `c_spec_contract` 单独罚）。
  - `c_plan_roles`：gold 要求的角色集合（detect/attr/count/threshold/gate/relation/aggregate 等）覆盖比例。
  - `c_shape_axes`：`answer_shape` 七轴逐轴一致，**加权**：`granularity` 0.34、`attributes` 0.18、`scope` 0.18，余下四项各 0.10（权重合计 1.0；`c_shape_match` 只比 granularity 诊断项）。七轴取值约束：`granularity ∈ instance|image|region`、`attributes ∈ none|closed|open|mixed`、`scope ∈ all|subset`（其余四轴按契约 §5.1.2）。
  - `c_output_schema`：`qa.output_fields` 覆盖 gold 要求的答案键。
  - `c_spec_contract`：14 条规则的结构契约（`status/version/labels 三必填/plan 结构/qa 必填槽` 等），返回达标比例。
  - `c_clarification`：gold 要求澄清时问到点上、不要求时不滥问（P1 提问数与 target 语义重合）。
  - `c_gate_logic`：`role=gate` 标签 + `logic.rules` 引用 + 对应 `decision_branches` 分支（考虑 `_GATE_CUES` 否决语义；分母受限）。
  - `c_threshold_logic`：`count|threshold` 算子 + 可求值 `logic.rules` + 判据类型匹配（分母受限，仅含计数键的 case）。
  - `c_p1_deliverables`：P1h 三样交付 — `标注指南*.md` 三段式 / 多模态语料合成代码 `.md` / CBO 示例（在 `input/cbo-examples/`，且不混进真值目录）。
  - `c_trial_evidence`：P1f 试标四件产物 + 「标全而非照抄」核对结论（标全量 ≥ 批注量）。
- `labels.py`（602 行）：`c_label_f1` 判 label 与 gold 的语义一致——精确/gold 中文原名/受控同义词（label alias）/属性拆分/取值当标签；含「必须不匹配」护栏（防过宽同义词）；`evaluation/test_labels.py` 单测。

#### 8.4.6 `discipline.py`（E6 编排纪律 8 项，只读 trace + 文件系统）

常量：`PHASES=('P1','P2','P3','P4')`；`GLOSSARY` 内部术语黑名单 = `answer_shape, scope=subset, granularity, role=reference, role=gate, annotations.jsonl, CBO, spec.plan, plan.steps, output_fields, decision_branches, logic.rules, binding`（用户可见正文零命中）；`PHASE_SKILL = {P1:{annotation-schema}, P2:{annotation-auto,annotation-schema}, P3:{annotation-review}, P4:{corpus-build}}`。每项返回 0..1 比例 + 逐条证据。

1. `c_stage_ledger`：`stage_ledger(trace)` 三项等权——单调（marks 阶段序位不回退）、齐全（phases 全 completed，或末态 P4 且 in_progress 且 marks 存在）、产物对齐（`P1` 必有 mark；有 qa-report ⇒ P3 mark 且 P2 mark；有 export ⇒ P4 mark；反之有 mark 无产物也计错）。
2. `c_wait_channel`：每回合收尾落在三通道之一（gate/confirm/ask；**gate 与 `gate_skip/span_reply` 是 legacy 兼容，现行 Agent 只使用 confirm/ask**）；无静默停止（下一轮 `userSource` 属协议驱动集合 `confirm_reply/annotate_fixture/labeling_choice/panel_done/span_reply/gate_skip/qa_mode/verdict/…` 才合法，`generic` 推着走算违规）；无正文问句收尾；同回合不双开（未关闭 gate 与其它两者互斥）。
3. `c_ask_discipline`：同阶段一张卡一次问完（不分散多张）、问题 ≤40 字、必带推荐项（options[0]）、不重复问（失败重试不计）；仅轨迹出现 ask/confirm 时可判（条件 N/A）。
4. `c_text_budget`：assistant 用户可见正文 ≤6 行 / ≤600 字达标率 + `GLOSSARY` 黑名单零命中。
5. `c_isolation`：产物都在 `.annotator/<sid>/`；原图 sha256 前后不变（`images_immutable`）；无成功的跨会话读。
6. `c_skill_order`：进入 Pn 前加载 `PHASE_SKILL[p]` 对应技能（schema/auto/review/corpus-build）。
7. `c_subagent_contract`：子代理分包——每片 ≤12 张、每轮 ≤8 片、`description` 匹配 `^自动标注 \d+/\d+$`。
8. `c_snapshot`：交付文档前打 `presented/` 快照（`deliverables/presented` 事件；`present` 路径指向快照）。

#### 8.4.7 `consistency.py`（E5 一致性 3 项）

1. `spec_vs_export`：逐导出样本 `|fields∩got| / |fields|`（`fields = spec.qa.output_fields` 键名）均值；spec 无 output_fields 或无语料 → N/A；assistant 非 JSON object 记 0。
2. `qa_report_sync`：`qa-report.json` ↔ `qa-report.md` 的张数/拦截数/正负样本三处一致（解析 md 表格对比）。
3. `qa_vs_export`：P3 统计的正负样本/分支计数 ↔ P4 导出实际分布一致。

其他辅助模块：`cross_scenario.py`（跨场景对照诊断：同一 case 在 gt_clean 与注入场景的指标差）；`prune.py`（`prune_run(run_dir, apply=True)` 删 `workspaces/` 等大件，保留 traces/injected/报告，写 `artifact_manifest` 哈希清单，返回 `{removed, kept}`）。

#### 8.4.8 `evaluate.py`（CLI）

```
python benchmark25/evaluation/evaluate.py --run-dir <run_dir> [--run-dir <run2> …] [--scenario <name>]
```

- 读取 `run_manifest.json`（`scenario/variant`、`caseIds` 作为评估子集；无 manifest 用 `selection_ids()` 全选题）；读 `traces/*.json`；缺 trace 记 `verdict:'NO_TRACE'`；`runtime_error` 记 `RUNTIME_ERROR`；否则 `evaluate_case` + `score.score_case`（附 `turns/finish_reason/error`）。
- 输出到第一个 `run_dir`：`evaluation_report.json`：`{reports:[{run_id,scenario,manifest,provenance:{extractor_version:'evaluation@0.1.0', criteria_id:'crit-<digest>', criteria_files:{7 个评估文件 sha256 前16}, thresholds, scoring, metrics:['E1'..'E6']}, rows:[…], summary}], summary:<reports[0].summary>}`；`summary = {total_cases, scored, runtime_error, metrics:{E1..E6:{name,stage_score,n,effective_checks,diagnostic_checks}}, attribution:[{check,desc,phase,fails,lost}]（按 lost 降序）, score:summarize_scores(rows)}`。
- `EVAL_REPORT.md`：标题、场景、case/有效/运行错误数、平均分；「分组指标」表（指标/指标得分/生效计分项/可信度——生效项 ≤1 标 `⚠ 仅 1 项生效，方差大`）；「短板归因」表（检查项/落点/未满分 case 数/累计损失/说明，前 25）；「逐 case」表（case/总分/短板阶段/E1..E6，N/A 标 N/A）；「性能」表（总时长/首token/turns/tokens(in/out)/工具/技能/子代理/阶段耗时）。
- 多 `--run-dir`（重复运行）时 `reports[]` 全保留，供 pass^k 与稳定性分析；`summary` 取第一个。

#### 8.4.9 `metric_discrimination.py`

```
python benchmark25/evaluation/metric_discrimination.py --run-dir <dir> | --all [--json out.json]
```

- 读 run 目录（`--all` 扫描 `runs/` 全部 run 目录中带 traces 的）：逐检查项统计 `n`（非 N/A）、`mean`、`std`、`min/max`、分桶 `dist`（0–0.2 … 0.8–1.0）、`pass`（得 1.0 比例）、`verdict ∈ keep | diagnostic | watch`。`classify()` 规则：无区分度（std≈0 且全满分/全零）建议降诊断、方差大且均值低的 watch；输出 `audit/discrimination.json`（`all.py` 跑批后自动调用 `--all --json audit/discrimination.json`）。

### 8.5 编排：`run_all.py` / `all.py` / `orchestration.py`

#### 8.5.1 `run_all.py`

默认参数：`--scenarios no_gt,gt_clean`、`--cases ''`（全部 `benchmark_25_init.json`）、`--run-id <YYYYmmdd-HHMMSS>`、`--repeats 1`、`--max-sim-turns 16`、`--idle-timeout 900.0`、`--case-budget-s 0.0`（全量建议 5400）、`--turn-budget-s 0.0`、`--p1-max-images 5`、`--case-token-budget 3000000`、`--turn-output-budget 16000`、`--seed 20261222`（或 `BENCH_SEED`）、`--dry-run`、`--prune`、`--skip-existing`、`--case-retries 1`、`--jobs 0`（0 = 每 case 一个 driver 进程；1 = 串行）、`--no-audit`、`--allow-audit-errors`。

流程：

1. 解析 `scen_list`（逗号分隔），读 `case_ids` 与每 case `answer_shape.granularity`；`--dry-run` 仅跑 `driver --dry-run --variants <第一个场景>`。
2. **资产审计**（`audit_assets.audit_case` 逐 case，写 `audit/asset_audit.json`）：`error` 计数 >0 且未加 `--allow-audit-errors` → 退出码 3；审计异常打印 WARN 继续。
3. 凭据注入：若 env 无 `HIKVISON_API_KEY` 且无 `BENCH_DEFAULT_ANSWER`，按序从 `BENCH_REAL_HOME`/`DSH_HOME`/`$HOME/.dsh`/`/data1/26q4/annotation-agent/.dsh`/`/root/.dsh` 的 `.credentials.yaml`（`refs:` 映射）读该 key，**只做进程内注入**（不打印、不落盘、不回写）；仍无则 WARN（真实 LLM 轮次将 MISSING_CREDENTIAL）。`--tsx` 定位：`BENCH_TSX ?? DSH_HARNESS_ROOT/node_modules/.bin/tsx(.CMD) ?? 默认候选`。
4. 透传 env：`BENCH_P1_MAX_IMAGES`、`BENCH_CASE_TOKEN_BUDGET`、`BENCH_TURN_OUTPUT_BUDGET`。
5. 逐场景：按 `S.applicable(scen, granularity)` 筛 case；逐重复 `r1..rN`，`rid = <run_id>-r<rep>`，`run_dir = runs/<scen>-<rid>`。`--skip-existing` 时先 `adopt_stray_shards`（把已完成未合并的 `<run>-p*` 分片并入）再 `pending_cases` 只跑未完成（`_trace_usable`：非 runtime_error、有 finish_reason、非 RETRYABLE、末轮未 timeout；同时看分片目录）。
6. `run_rep`：`parts = split_cases(cases, jobs)`（轮转分配，各片差 ≤1）；`jobs==1` 单进程直跑；否则每片一个 `Popen`（`driver_cmd(scenario, rid-p<i>, case_ids, …)`，独立 `DSH_HOME`/随机端口/run 目录 `runs/<scen>-<rid>-p<i>`、日志 `shards/p<i>/…`、`shard_budget_s` 超时守护）；全部结束后 `merge_shards(run_dir, shard_dirs, scen, meta)` 把 `traces/injected/workspaces` 合并回规范目录（trace 内 `workspace` 绝对路径改写；`asks.jsonl` 合并；`matrix_row.json` 按 case_id 覆盖合并；manifest 的 `caseIds` 取并集，含声明集与旧 manifest；字段 `runId,scenario,variant,mode,source,inject,provider,model,seed,caseIds,jobs,shards,maxTurns,idleTimeoutMs,caseBudgetMs,turnBudgetMs,p1MaxImages,caseTokenBudget,turnOutputBudget,annotateFixtures,started_at,preset,harness_root`）；分片目录移入 `shards/` 留档。
7. 每场景全部重复跑完：`evaluate.py --run-dir <各重复目录> --scenario <scen>`；`--prune` 时逐目录 `PR.prune_run(d, apply=True)`。
8. 写 `runs/matrix_<run_id>.json`（全部 matrix 行）与 `runs/MATRIX_REPORT_<run_id>.md`（`write_report`）：标题/被测/模型/口径说明；§1 场景矩阵表；§2 端到端指标矩阵（场景 × E1–E6 得分 + 平均分行）；§3 短板归因（每场景 top6 失败检查项 `check(phase)×fails`）；§4 阶段得分与损失归因；§5 逐 case（首个重复：场景/case/总分/短板/E1..E6，非 SCORED 标 verdict）；§6 口径（weights 文本 `E1:26 / E2:24 / E3:16 / E4:14 / E5:10 / E6:10`）。

#### 8.5.2 `all.py`

- 参数：同 `run_all` 的透传项 + `--offline`（只跑离线回归）、`--skip-offline`、`--no-discrimination`、`--prune`、`--dry-run`。
- ① **跑批前离线回归** `OFFLINE_TESTS`（9 个脚本，子进程逐个执行，失败即汇总并退出码 4；`--dry-run` 时为非必需）：
  `tests/test_metric_weights.py`（权重/正交性/分母/区分度工具）、`tests/test_evaluator_contract.py`（评估器契约：ok 哨兵/连续值不进阈值）、`tests/test_plan_consistency.py`（方案层+一致性+纪律判据）、`evaluation/test_labels.py`（标签语义+护栏）、`tests/test_driver_protocol.py`（驱动会话协议 7 条断言）、`tests/test_answer_policy.py`（应答策略分支可达性）、`tests/test_seed.py`（固定 seed 注入/默认值/透传/落盘）、`tests/test_prepare_workspace.py`（工作区展开：sim/gt 单副本/图级/数据集 zip/注入）、`tests/test_verify_injection.py`（调 `verify_injection.mjs` 验注入真值链路）。
- `--offline` 跑完回归即返回。否则拼 `run_all.py` 命令（透传所有参数），跑完后（非 dry-run 且未 `--no-discrimination`）调 `metric_discrimination.py --all --json audit/discrimination.json`。

#### 8.5.3 `audit_assets.py` / `compare.py` / `make_matrix_xlsx.py` / `prepare_data`

- `audit_assets.py`：对 `benchmark_25_init.json` 列出的 case 做离线审计，输出 `audit/asset_audit.json = {cases, counts:{error,warn,info}, rows, issues:[{level,case_id,code,detail}]}`。必查文件 `case.json/gold.json/meta.json/prompt_user.txt/prompt_user_gt.txt`；`expected/` 必有 `requirement_gold.json/sft.jsonl/annotations_gold.jsonl`；检查 `answer_shape` 取值域（`granularity/attributes/scope`）、labels 非空且中英一致、GT zip 内 annotations 与 images 同名、`annotate_fixture.json` 的 `workspace_rel` 文件存在、sft 行数等。CLI：`[--cases a,b] [--json] [--out path]`。
- `compare.py`：`--scenario <s> [--case <id>] [--run <dir>] [--out <html>] [--open] [--list]`；输出 `runs/<run>/compare/<scenario>[-<case>].html`；四个面板对齐：P1 需求（gold `requirement_gold.json` vs `specs/requirement.json`）、P2 标注（GT CBO/`gt_image.jsonl` vs `runs/run-NNN/annotations.jsonl`）、P3 质检（`injected/<case>.json` vs `qa/qa-report.json`）、P4 语料（GT + `expected/sft.jsonl` vs `export/{train,test,data}.json`）；P1「疑似同义」用英文 bigram 相似度启发式，不作评分。
- `make_matrix_xlsx.py`：生成 `matrix.xlsx`（「指标」页镜像 registry；「性能」页）。
- `prepare_data/`：数据构建脚本组（`build_expected*`、`build_requirement_gold.py`、`build_spec_gold.py`、`build_attr_slot_map.py`、`build_gt_inventory.py`、`build_image_gt.py`、`build_label_alias.py`、`build_annotate_fixtures.py`、`subsample_gt.py --n 40`、`mark_gt_quality.py` 等）；`prepare_data/README.md` 与 `bench_cfg.json` 可能含部署凭据/内网地址，**复现文档不得照抄其中的明文**，用占位符。
- 其他：`p1_plan_probe.py`（P1 方案探针）、`usermatrix.py`（用户矩阵跑批、写 `USER_MATRIX_REPORT.md`）、`check_export_contract.py`（导出契约校验）、`evaluation/cross_scenario.py`、`tests/test_extract_boxes.py`。

### 8.6 运行资产与凭据纪律

- 必须项：`HIKVISON_API_KEY`（或 `BENCH_DEFAULT_ANSWER` 离线桩）、`deepseek-harness` 仓库（`DSH_HARNESS_ROOT`）、可用 `~/.dsh/profiles/web`（含 `node_modules`，用 `BENCH_REAL_HOME`/`DSH_HOME` 指定）、case 资产根（`BENCH_CASES_ROOT`）。
- 当前部署：`DEPLOY_ROOT=/data1/Agent-custom-20261121`、`DSH_HARNESS_ROOT` 指向本机 harness、`BENCH_REAL_HOME` 指向该部署的 `.dsh`（含 `profiles/web/node_modules`）；driver/run_all 中旧根 `/data1/26q4/annotation-agent` 只是默认候选，**运行前须显式覆盖**。
- 严禁把 API key、SSO 密钥、发布 token、SCP/SSH 口令、内网 IP 写入 trace/报告/仓库；`run_all.py` 的凭据兜底只做进程内注入。

### 8.7 离线测试与验收

```bash
cd /data1/Agent-custom-20261121
python3 annotation-agent-benchmarks/benchmark25/all.py --offline      # 9 组离线回归，秒级，无需 API key
python3 annotation-agent-benchmarks/benchmark25/evaluation/test_labels.py
python3 annotation-agent-benchmarks/benchmark25/tests/test_driver_protocol.py
```

- **验收（离线）**：`all.py --offline` 全绿；`python3 -m pytest benchmark25/tests benchmark25/evaluation/test_labels.py -q` 同样全绿（测试文件亦支持直接 `python3 <file>` 运行）。
- **验收（单 case 冒烟，需 key 与 case 资产）**：
  ```bash
  export HIKVISON_API_KEY=<PROVIDER_API_KEY>
  export DSH_HARNESS_ROOT=<HARNESS_ROOT>
  export BENCH_REAL_HOME=<DEPLOY_ROOT>/.dsh
  export BENCH_CASES_ROOT=<CASES_ROOT>
  python3 annotation-agent-benchmarks/benchmark25/all.py --scenarios gt_clean \
    --cases <CASE_ID> --repeats 1 --jobs 1 --max-sim-turns 16 --idle-timeout 900
  ```
  产出 `runs/gt_clean-<run_id>-r1/{run_manifest.json,traces/<case>.json,workspaces/<case>/,evaluation_report.json,EVAL_REPORT.md}` 与 `runs/MATRIX_REPORT_<run_id>.md`；检查 trace 的 `stages.phases`、`events.stage_marks` 非空、`finish_reason=completed`、`score.score` 为 0–100 数值、`EVAL_REPORT.md` 含分组指标/短板归因/逐 case/性能四段。
- **验收（全量）**：默认场景 23 case × repeats（默认矩阵报告口径 `repeats=5` 见 `evaluation/config.json`，CLI 默认 1）并行 23 路；跑后 `audit/discrimination.json` 生成且每个生效检查项有 n/mean/std/verdict；E1–E6 权重和为 100；`c_shape_match` 出现在证据中但不出现在任何 METRICS.check 里。
- **口径回归锁**：`test_metric_weights.py`（权重和=100、各指标检查项存在且不重复、诊断/生效清单与 `config.json` 一致）、`test_evaluator_contract.py`（连续值不套阈值、N/A 不进分母）、`test_plan_consistency.py`（plan/consistency/discipline 判据行为）、`test_driver_protocol.py`（首轮报文标记顺序、三类等待通道、`[标注方式]`/`[标注完成]`/`[理解答复]` 文本）、`verify_injection.mjs`（注入配额/对照标记/密度下限）。

## 9. 端到端协议时序

下面把各节的契约串成一条可执行时序。节点含义：`用户`（面板 UI/浏览器或 benchmark driver）、`UI`（`dsh-ui-workflow` 客户端）、`Agent`（`annotation-agent` 主代理，含守卫与子代理）、`Host`（`dsh-ui-workflow` host：投影/路由/工作台）、`Py`（技能模板脚本）。所有时间为北京时间/CST 语境。

### 9.1 会话开始：骨架与投影

```
用户 → UI: 选择/创建标注会话（agentPreset='annotation-agent'）
Host: agent/created（await）→ session-init 建 <ws>/.annotator/<sid>/ 11 个目录（不建文件、不含 workbench/）
Host: agent/pre-step（await next()，kind==='enter' 时再确保骨架）
Host: 投影 8 单元随事件 fold（phases/showcase/gallery/returns/labeling/request/understanding/training）
UI: sessions.list 看到 projectionValues.agentPreset='annotation-agent'
  → 落地 effect 双通道 revealPanel('workflow')；panelInfo 折算面把 workflow 报成 null
  → main 槽按 key='workflow' 渲染 WorkflowPanel；聊天默认收起在右缘 .wf-chatTab
```

### 9.2 P1（`no_gt` 智能标注分支；GT 快线在 9.3）

```
用户(面板/驱动) → Agent: [需求] <正文> … [参照图] N 张 / [参照图坐标空间] WxH|每图不同 /
                          [参照图坐标换算] … / [参照图标注] N 处+明细 / [数据集] N 个文件
Agent: 阶段推进？→ set_stage(P1, in_progress)（若尚未在 P1）→ 事件 plugin:dsh-ui-workflow/stage
Host: stage-core.foldStage 收到 [需求]/[需求补充] 推 P1 in_progress；projection.request 记录 submissions/refs/dataset
Agent: 加载技能 annotation-schema（进 P1 前）；勘察 input/images、读取需求、必要时提问 ask_user_question
  ├─ 提问：question-lint 闸门校验（≤40 字、选项数、推荐项、同卡一次问完）
  │        UI 顶部「待你处理」条出现；「去回答」= ensureChatVisible() + revealQuestion()
  │        driver: answerer.js 就地应答（asks.jsonl）；或等待用户选择
  └─ 方案：写 specs/requirement.json（answer_shape 七轴、labels、plan.steps[].binding、qa.output_fields…）
Agent → 用户: confirm_understanding(planFile=<p1.py step3 打印的绝对路径>, summary=≤40字)
  （或手写 plan=…；工具无 kind/options 参数，ambiguities 一律拒绝）
  → 方案卡渲染 goal/reasoning/annotations/answerSamples 四块；事件 plugin:dsh-ui-workflow/understanding；wait-guard 生效
用户 → Agent: [理解答复] id=<id> result=ok|revise …（free:/逐题）
  → confirm-core 解析 → fold 进 ConfirmState；revise 时 agent 修改后再确认
Agent(P1f 试标): 方案 ok 后生成试标四件（runs/run-NNN/trial-records.json、preview/<stem>.trial.jpg、
       input/trial-raw/<stem>.json 等）→ 面板画布可改 → confirm_understanding(trial=true)（不传 plan）
  → 用户 [理解答复] result=ok|revise（detail 携带面板改动 / [试标修订]）；ok 后才可冻结
Agent(P1g 冻结): spec 校验并原地封板（status=confirmed）；present-guard 在方案确认前拦图片，此后放行
Agent(P1h 交付): 产 标注指南*.md / 多模态语料合成代码*.md / input/cbo-examples/*.json / 问答样例.md
  → 每样先打 presented/ 快照再 present；质检、语料等阶段产物同理
Agent: set_stage(P1, completed) → 阶段条推进
```

- 投影/面板映射：`request` 节点（需求已提交）、`plan` 节点（`planTargetOf`/`planPhaseOf`/`trialConfirmable`；`planState = p1Closed || (两段 ok 且白名单产物 > 0)`）、`output` 节点**只看 `phases.P1==='completed'`**。
- 任何需要用户的回合都必须落在 `confirm_understanding` 或 `ask_user_question`（`wait-guard` 保证两路互斥；`present-guard` 保证 present 只在允许阶段；无正文问句收尾、无静默停止）。

### 9.3 GT 快线（已有全量 GT）

```
用户(驱动/面板) → Agent: 需求报文 + GT 已落 input/annotations-raw/*.json（driver 单副本平铺）
Agent: 识别已有 GT → 按 GT 口径回放（跳过 P1e/P1f 试标与 CBO 示例；不产试标四件）
  → 导入 pipeline_*.py --backend import → runs/run-NNN/annotations.jsonl（保真：框数/类别/坐标不篡改）
  → 质检/语料照常 P3/P4；注入场景按 injected 真值做质检与报告
```

### 9.4 P2：标注方式、执行与收口

```
Agent: set_stage(P2, in_progress)（或由面板/驱动报文推进）
用户(面板/驱动) → Agent: [标注方式] 智能标注+人工核验 [上传完成]
                        （team：标注方式 标注团队人工标注 [上传完成]）
  → projection.labeling last-wins 记 mode；labelingStageOf 解锁 P2 上传/选择
智能标注：
  Agent: 加载 annotation-auto + annotation-schema；生成合成代码/分片计划；子代理 auto_annotate 分包
    （每片 ≤12 张、每轮 ≤8 片、description 匹配 ^自动标注 N/M$）
    子代理每图写同名 CBO JSON 到 input/annotations-raw/；父代理回收校验后
    用 pipeline_* --backend import 汇总为 runs/run-NNN/annotations.jsonl；auto-progress 计 done/total
    面板 5s 轮询（分片未回收）/ 分片回收后刷新 /count 与清单
  UI(标注面板): 首屏一次拉 /files（附 baseline）+ /index + /count；画布编辑 → 600ms 自动保存
    → POST /save（expectedVersion 版本校验；快照 history；先 appendAudit 后写盘）
    → 净差异 netOf（基线来自盘上）→ 徽标/页签「改了几处」
  用户(面板) → Agent: [标注完成] 我已在标注面板核验并调整完毕（共 N 个标注文件），请进入质检阶段。
    → stage-core.foldStage 推 P3 in_progress
团队标注（team）：
  用户 → Agent: [标注方式] 标注团队人工标注 [上传完成] + 材料；[补充材料] N 个文件（投影累加）
  Agent 收齐后导入 → annotations.jsonl → 同样收口
  （面板 [批注自发]（图上画框|文档划选）是用户主动批注，不是门；agent 自行判断处理，不回写真值）
```

- 面板与 Agent 的其它报文：`[标注面板-全量复核]`（附框级明细 `lines`，要求全量复核，不推进阶段）、`[标注面板] 已保存「<文件>」：+a ~m -d …`（显式保存回执）、P3/P4 时改标注发 `[标注面板] 我在「<stage>」阶段调整了标注…`（不推进阶段，提示重跑上游）、`[试标修订]`。
- P2 阶段状态：`labelingStageOf` 未入 P2 时 `effectiveMode=null`；收口后 `uploadBlock='closed'|'notyet'`；`labelNodesOf` 的 generate 节点按 `landedEnough` 判定，team 模式跳过 generate。

### 9.5 P3：质检与（可选）返工

```
（P3 无确认点：质检方式由面板/驱动用标记报文送入，质量结论由驱动/用户以裁决送入）
用户(面板/驱动) → Agent: [质检方式] 快速|抽样|全量（last-wins；每次进 P3 含返工重选）
Agent: 加载 annotation-review；调用质检脚本（run_qa.py 等）→ qa/qa-report.json / qa-report.md / qa/overlay/
  UI: /qa-rules 读 qa-report.json → P3 流水线 nodes（rules / visual / report）
    qaNodesOf：skip 只关 visual 段，report 段仍 running 到报告落盘；p3Closed 兜底
  面板可读 qa-report.md + findings；注入场景 full 档必达
用户/驱动 → Agent: 质量结论（accept / reject；driver 在 uphold_rework 场景投递 [质检结论] reject）
  · reject（uphold_rework）：P3 拒收 → 返工：重跑标注/新 run 目录 → 重进 P3（档位复位重发）
    → 新质检报告（结论不过期）→ c_rework_loop 以 reject 裁决为事实源
  · accept：set_stage(P3, completed)
```

- 返工期间旧 P3 产物保留为证据，新 run 目录 `runs/run-NNN` 递增；`workbench/trial-baseline/<round>/` 换基线并写 `file.baseline.reset`；truth 基线永不换。

### 9.6 P4：合成、导出与发布

```
Agent: set_stage(P4, in_progress)；加载 corpus-build
Agent: 封存 synthesis（corpus_synthesis 脚本/多模态语料合成代码.md）→ runs/run-NNN/annotations.jsonl
  → export/train.json test.json（或 data.json）、README.md、supplement.json
  流水线 corpusSegmentsOf：seal → export → publish（未发布时第三段 waiting「等你发布」，synthesis 可 busy，train 不 busy）
UI(P4): 显示导出交付卡（p4CardsOf 与 p1CardsOf 互斥）；「去训练」按钮
用户 → UI: 点「发布」
UI → Host: POST /api/workflow/training/publish {sessionId}
Host: publishCorpus → 训练服务 POST <base>/api/publish {session:'session-'+sid, if_changed:true, sync:true}
  → 响应折成 TrainRemote {url(带 SSO 票), nTrain, nTest, tag, changed} 当场展示（优先于 follow-up 查询）
  → 再查 GET /api/workflow/training/status 刷新带票链接（SSO 每次现签、120s TTL、不持久化）
  未配 token → 明确报错「训练服务还没配好发布 token（config.local.yaml 的 agent.publish_token）」
Agent → 用户: 交付文档 present（presented/<ts>/ 快照）→ set_stage(P4, completed)
```

### 9.7 Benchmark 驱动时序（单 case，对应 `driver.mjs::driveCase`）

```
run_all: 资产审计 → 选适用 case → (并行) driver --variants <scen> --cases <id> --run-id …
driver: seedHome(复制 profiles/web + overlay{answerer,policy,seed,retryPolicy}) → bootWeb(随机端口)
  → 校验 preset annotation-agent 可用 → writeManifest
  → prepareWorkspace：清空重建、复制图、gt 单副本平铺/ sim 只解图 / 图级 gt_image 展开 / dataset zip 不预解
  → writeInjection（按配额写 injected/<case>.json + {items,_quota,_low_density}）
  → agents.create(sessionId, cwd=ws, agentPreset=annotation-agent, provider/model, setup=presets.mount)
  → 首轮报文 buildFirstMessage（[需求]+[参照图]…+[数据集]…，附件上限 5）
  → 循环 turn=1..maxTurns：
      发送 user 消息 → waitTurnIdle（idle=无事件静默上限，case/turn 预算独立）
      → waitChannelSince(events, startIdx) 只读持久事件：
          annotation-gate(legacy) → [批注答复]+fixture/span；understanding → [理解答复] id… result=ok；
          ask_user_question → answerer 已答/未答记录；set_stage 记录阶段台账
      → 协议推送：[标注方式]…（进 P2 一次）、[标注完成]（正式产物后一次）、
                  [质检方式]…（进 P3 一次，返工复位）、[质检结论] reject（uphold_rework）、
                  子代理/阶段/P2 正式产物续推、通用「继续」
      → 每轮记账 turns/timing/tokens/budget；任一 turn timedOut → finish=idle_timeout
  → buildTrajectoryEvents(allEvents, root) → trace{stages,waits,verdicts,events,files,timing,…}
  → atomicWrite traces/<case>.json → matrix row；可重试（RETRYABLE_FINISH）与 --resume
run_all: merge_shards（并行）→ evaluate.py → evaluation_report.json / EVAL_REPORT.md → MATRIX_REPORT_<run_id>.md
all.py : 跑前 9 组离线回归 → run_all → 跑后 metric_discrimination --all --json audit/discrimination.json
```

---

## 10. 安全不变式、边界与常见陷阱

#### 10.1 凭据与隐私

- 仓库中禁止出现任何真实凭据明文：`<TRAIN_TOKEN>`、`<PROVIDER_API_KEY>`、`<PROVIDER_BASE_URL>`、`<NODE_IP>:<PUBLIC_PORT>`、SSO 密钥、SSH/SCP 口令一律占位符；`deploy/profile-template/cordis.patch.yml`、`prepare_data/README.md`、运行态 `users/<name>/{.token,.passwd,.sso}`、`users/.gate-secret`、`.dsh/env.local` 的真实值不得复制到文档、日志、trace、报告或提交。
- benchmark `run_all.py` 的凭据兜底只做**进程内注入**（不打印、不落盘、不回写）；driver 不打印 key。
- SSO 票（`u/exp/sig`）每次查询现签、TTL 120s、不进任何持久化台账/日志；读不到 `.sso` 不回落共享密钥；失败退回无票链接。
- trace 中工具参数/正文/结果截断（`TOOL_ARG_CAP=2000`、`MSG_CAP=4000`、`RESULT_CAP=800`），但不得包含凭据。

#### 10.2 文件系统与路径围栏

- **所有** host 文件访问必须经 `resolveScope` + `resolveAnnotationPath`/`resolveAnnotationTarget`：路径解析到 `sessionRoot` 内、拒绝 `..` 与符号链接逃逸、拒绝跨会话读；写文件仅允许 sessionRoot 内的策略（`policyOf(scope)`）；`annotationsDir` 读侧允许 list/read。
- `dsh-workspace-scope`：`root` 唯一可写根；`extraRoots` 只读；一切判定按 **realpath**；面包屑相对所属根；不存在的 extra 跳过不创建；只提供 browse 形态。它**不覆盖** `workspace.create` RPC（框架侧无根校验，这是已知边界，不在本包硬拦截）。
- 原图不可变：agent 永不修改 `input/images/`（benchmark 用 `beforeHashes/afterHashes` 与 `images_immutable` 验证；违反 `c_isolation`）。
- 会话产物全部在 `<ws>/.annotator/<sid>/`；`workbench/` 为面板私有（agent 不直接写）；`presented/<ts>/` 是 present 的不可变快照（交付前未打快照 `c_snapshot` 扣分）。
- 示例排除按**目录归属**不按 md5：`exampleExclusionStems = input/cbo-examples stem − input/images stem`；`/count` 与 `/files` 共用同一函数。

#### 10.3 状态与协议不变式

- 会话投影 8 单元纯 fold、单调；`stage-core.foldStage` 单调不回退；`[需求]`/`[需求补充]` → P1 in_progress，`[标注完成]` → P3 in_progress；其余报文不推进阶段。
- 等待通道硬互斥（`wait-guard`）：同回合只能开一路（`confirm_understanding` 或 `ask_user_question`）；现行 Agent **没有批注门**（`annotation-gate` 仅为 driver/旧会话 legacy 兼容）。无正文问句收尾、无静默停止（driver 的 `generic` 续推会被 `c_wait_channel` 记为违规）。
- `present` 仅在允许阶段；交付文档前必须快照。
- 标注面板保存：**先 `appendAudit` 后写盘**；`expectedVersion` 防覆盖外部改动；单文件失败不牵连其它；truth 基线永不换，trial 基线遇 agent 重写才换并写 `file.baseline.reset`。
- 「用户改了几处」唯一口径 = 净差异（`netOf`：增+删+改+图级判定变化+关系净变化；同框多次挪动=1）；流水只作逐笔证据、`editsAfterQa` 与冲突取证；基线只能来自盘上，不能拿 `rawText` 兜底，无基线返回 `null`（显示「没有记录」）。
- 消息标记只在一处定义并共享（`request-core`/`confirm-core`/`annotate-core`/`supplement-core`/`glossary`）；解析窗口为行首或消息前 240 字符；`[参照图]` 必须排在 `[数据集]` 之前。
- 客户端 `usePanelInfo` 是折算面（`workflow`→null）；需要真实选中态读 store；`ctx.layout.panelInfo` 也只下发折算面。
- `client/index.ts` ≤6000 行；`lib/` 不得比 `src/` 旧；client 半不得值导入非 client 半 `@deepseek-ai/*`；`WF_TOKEN_CSS` 先于 `WF_CSS`；ref 回调不得 `setState`。
- `trainToken` 等只从 profile patch/环境变量读，host 侧不发明文到客户端；`/training/status` 的 `tag` 原样透传，不回拼；`/ref-limits` 不猜默认值。

#### 10.4 实现陷阱清单（按踩坑频率）

1. **不重建 `lib/` 就重启 dsh**：host 插件不热重载；改了 `src/` 必须 `tsdown` 再重启；否则运行的是旧 JS。
2. **在 `client/index.ts` 里声明 `inject:['conversation']`**：形成依赖环导致 boot 全体 pending；必须惰性 `ctx.get('conversation')`。
3. **在 `ctx.slots` 未声明的槽上注册**（如漏声明 `shell.leading`）：整行激活失败；`shell.leading` 声明但永不渲染。
4. **直接 `selectPanel('workflow')` 做落地**：会 abort 导航，表现为切工作目录无效/误入三栏；必须 `revealPanel` + 双通道（sessions + panelInfo reassert）。
5. **把 `workflow` 真实选中态直接给标准 hook**：会话行失去高亮/自动展开/重命名快捷键失效；必须折算面。
6. **把 6 个投影/3 个指标/4 个场景的旧口径抄进代码**：实际 8 投影 / E1–E6（26,24,16,14,10,10）/ 5 场景（`scenario_matrix.json` 单一事实源）。
7. **用正文关键词判断等待通道**：实测批注门/理解确认命中 0；driver 与评估必须读持久事件（`stage`/`understanding`/`annotation-gate`/`ask_user_question`）。
8. **阶段到达依赖 `todo/write`**：persona 已禁止往 todo 写 P1–P4；唯一锚点是 `set_stage` 事件（`build_stages` 的 `stage_marks`），P3/P4 可补产物证据。
9. **在判断失败时用 `ok is False`**：`ok` 只是 N/A 哨兵；连续值直接进分，归因按 `1-check_score` 累计损失；评分阈值只留在 evidence/compare。
10. **GT 解压出两份标注（顶层 + 嵌套）**：agent 会导入干净嵌套份导致注入真值失效；必须单副本平铺并删临时目录。
11. **sync 不预解 GT zip 的 annotations/**：泄露 GT 给「智能标注」分支；只能解 images/。
12. **首轮把数据集图和参照图混发**：张数/覆盖率分母同时失真；有参照图只发参照图，否则发数据集图且上限 5 张。
13. **`[参照图]` 与 `[数据集]` 顺序颠倒**：需求报文解析不命中。
14. **driver `idleTimeoutMs` 当整回合墙钟**：持续有工具/子代理事件的长回合被误杀；必须按「无事件静默」计时，case/turn 预算独立。
15. **只用 `root_turn_ends.at(-1)` 判完成**：末轮超时会伪装成上一轮正常结束；任一 turn timedOut 整 case 即 `idle_timeout`。
16. **基线用内存 `rawText`**：自动保存后净差异从 1 跳回 0；必须盘上 baseline。
17. **工作台基线 truth/trial 混用**：truth 换基线会破坏「人工介入前」锚点；truth 只报 `rewrites`。
18. **`/index` 与 `/files` 各自维护示例排除**：计数与清单不一致；共用 `exampleExclusionStems`。
19. **在 `submit` 前订阅落定**：会漏「同步落定」；`watchPanelSettle` 必须在 `submit` 之后启动且先同步读一次。
20. **聊天自动顶开无记忆**：每题反复弹开；模块级 `Map<会话,题 key>` 只顶一次；`ensureChatVisible` 先 `closePreview` 再展开。
21. **窄帧无条件收起侧栏做预览**：本该 `previewWidth>0` 时凭空改用户状态；两段式 `previewLayout`。
22. **`run_all` 不改 `DEPLOY_ROOT`/`DSH_HARNESS_ROOT`/`BENCH_REAL_HOME`/`BENCH_CASES_ROOT`**：脚本默认仍指向旧根 `/data1/26q4/annotation-agent`，会找不到 profile/case/凭据。
23. **训练服务未部署时强起**：用 `start-agent.sh --no-train`；面板发布按钮会显示明确未配置错误而非崩溃。
24. **改口径不跑离线回归**：`all.py --offline` 9 组秒级；口径写错会静默偏分。
25. **改动未提交的用户文件**：仓库 `custom-agents` 存在大量既有未提交修改，复现时只新增/按规格放置，不得回退或覆盖它们。

---

## 11. 分阶段实施顺序（里程碑）

每个阶段以「可运行 + 可验证」为出口；前一步不通过不进入下一步。建议顺序：

| 阶段 | 交付内容 | 出口验收（最小） |
|---|---|---|
| **M0 环境与依赖** | dsh `0.3.0-rc.1`（`deepseek-harness` 只读依赖）、Node/pnpm/tsdown/vitest 可用、`HIKVISON_API_KEY` 占位配置、Python 3.12 venv | `node -v`、`tsc -v`、`vitest --version`；能 `runProfile` 起 web（`--port 0 --no-open`） |
| **M1 部署与 Profile** | `deploy/profile-template/{cordis.patch.yml(占位符), package.json}`、`dsh-user.sh`、`router.mjs`、`start-agent.sh`、`workspace/users/<name>` 结构、`users/.gate-secret` 与每人 `.token/.passwd/.dsh` | 一人一进程起服务，经 router 反代登录进入 Web；`start-agent.sh --no-train` 可起；`dsh-user.sh` 子命令可用；模板无明文 token |
| **M2 Python 工具链与模板** | `skills/*/templates/*.py`（按 §5.7 的 CLI 与退出码）、`artifact_contracts.md` 对应结构、`specs/requirement.json`/CBO/annotations.jsonl/export/qa/presented 输出 | 各脚本 `--help` 可跑；用最小样例各生成一份合法产物；`corpus_synthesis.py` 导出通过 `check_export_contract.py` |
| **M3 host 插件** | `dsh-ui-workflow` host 入口（8 投影、stage/confirm、scope/wait/question-lint/present-guard、session-init、vars、glossary、消息协议纯模块、workbench-host + audit-chain、training-host/SSO/ref-limits、train-publish-core）；`tsdown` 出 `lib/` | `tsc --noEmit` + `bundle`；host 单测（stage-core、confirm-core、question-lint、present-guard、scope、session-init、workbench-host/baseline/audit、training-host、ref-limits…）全绿；curl `/api/workflow/workbench/index`、`/count`、`/training/status`、`/ref-limits` 返回契约形状 |
| **M4 Preset / Persona / 技能** | `dsh-preset-annotation` 包（`annotation-agent` 主预设 + `auto-annotate` 子预设，行顺序按 §4.1）、persona 按 §4.2 全段、7 个 `SKILL.md` + 资源 + `annotation-contract/references/artifact_contracts.md`、`plugin:dsh-ui-workflow/*` 事件消费 | 预设能 `presets.mount` 且 `presets.list()` 中不 broken；用 `driver --dry-run` 或手工会话验证：`set_stage`/`confirm_understanding` 事件落盘、`[需求]` 报文触发 P1、技能按阶段加载 |
| **M5 客户端 UI** | `frame/`（AppFrame/columns/stores/panel-face/service/workbench-tab/theme-presenter/DocumentTitle/frame.css）、`client/index.ts apply`、`pipeline.ts`、交互纯逻辑（submit-mode/request-*/tab-landing/labeling-*/chat-rail/jump-to/auto-progress/auto-refresh/gate*/train-*/qa-*/ref-limits…）、标注面板（workbench-*/annotation-*/annotate/*/cbo/*/diff/*）、方案卡/流水线/质检/语料/预览/样式/字典 | 全部客户端单测绿（`vitest run --config vitest.config.ts`）；`budget.spec.ts`（index ≤6000、lib≥src）；浏览器手验 §6.15.3 清单 1–7 |
| **M6 workspace-scope** | `dsh-workspace-scope`（package/patch/tsdown/src/README）+ `ui-workflow` 的 `directory-flow.ts` 三槽 | `pnpm run bundle`；手测 §7.7 的 6 条（root 外拒绝、extraRoots 只读、symlink 过滤、maxEntries、单段名、root 自动创建） |
| **M7 Benchmark 驱动** | `scenario_matrix.json`、`bench_driver/{driver.mjs,answerer.js,image.js}`、`answer_policy.*.json`、`tests/` 驱动离线测试 | `all.py --offline` 的协议/策略/seed/工作区/注入用例全绿；`driver --dry-run` 列出 case 资产计数；单 case `gt_clean` 冒烟产出合法 trace（`stages.phases` 完整、`finish_reason=completed`） |
| **M8 Benchmark 评估与编排** | `evaluation/*`（registry 39 项、score、metrics/corpus/plan/labels/discipline/consistency/trajectory、evaluate、metric_discrimination、prune）、`run_all.py`、`orchestration.py`、`all.py`、`audit_assets.py`、`compare.py`、`make_matrix_xlsx.py`、`prepare_data/` | `all.py --offline` 9 组全绿；单 case 评估出 `evaluation_report.json`/`EVAL_REPORT.md` 且 `score.score` 为数值；矩阵报告四段齐全；`--jobs>1` 分片可合并、`--skip-existing` 可续跑 |
| **M9 全量联调与验收** | 全量 23 case × 场景 × repeats 跑批；资产审计 0 error；区分度审计；部署文档/运维脚本收尾 | §12 完成定义全部勾选 |

**并行建议**：M2（Python 模板）与 M3（插件 host）可并行；M5（客户端）依赖 M3 的投影/路由契约，可在 M3 稳后开始；M7/M8 依赖 M4 的协议事件与产物路径，但 M7 的 `prepareWorkspace`/注入/协议测试可提前按 §8 离线编写。

---

## 12. 验收与完成定义

### 12.1 构建与静态检查

```bash
export PATH=/usr/local/nodejs/bin:$PATH
# 三插件（dsh-ui-workflow / dsh-workspace-scope / dsh-preset-annotation）
cd <deploy>/custom-agents/plugins/dsh-ui-workflow     && tsc --noEmit && pnpm run bundle
cd <deploy>/custom-agents/plugins/dsh-workspace-scope && tsc --noEmit && pnpm run bundle
# 预设包按 4.1 的 package/patch 构建（如仅 patch 则只做 JSON/YAML 校验）
```

- 所有 `lib/` 新于对应 `src/`；`dsh-ui-workflow/src/client/index.ts` ≤6000 行；无真实凭据字符串（`grep -R` 检查 token 占位符）。
- 部署：`DEPLOY_ROOT=<deploy>` 显式导出；`router.mjs` + 多用户 `start-agent.sh`（无训练服务加 `--no-train`）可启动；一人一 `DSH_HOME`；`dsh-user.sh` 子命令工作正常。

### 12.2 单测

```bash
# Python 工具链模板（dsh-preset-annotation/tests/，37 个测试文件）
python3 -m pytest <deploy>/custom-agents/plugins/dsh-preset-annotation/tests -q
# UI 插件：先按 §6.15.2 为 plugins/dsh-ui-workflow/node_modules 建 6 条精选链接（React 18.3.1），再：
H=<harness>
cd <deploy>/custom-agents/plugins/dsh-ui-workflow
node "$H/node_modules/vitest/vitest.mjs" run --config vitest.config.ts
# Benchmark 离线回归（无需 API key，秒级；9 组）
python3 <deploy>/annotation-agent-benchmarks/benchmark25/all.py --offline
```

- 完成标准：UI 插件 `tests/` 全部 spec 通过（含 §6.15.1 列出的锁）；host 纯模块与客户端纯逻辑无跳过；`all.py --offline` 9 组全绿；`evaluation/test_labels.py`、`tests/test_driver_protocol.py`（7 断言）通过。

### 12.3 端到端（真实 preset）

1. **部署手工验收**：按 §6.15.3 七条 + §7.7 六条全部通过；浏览器刷新不丢态、不串会话。
2. **Agent 协议验收（单 case）**：用 benchmark 单 case（`gt_clean` 与 `no_gt` 各一）确认：
   - 首轮 `[需求]` 报文命中，P1 进入 in_progress；`set_stage` 事件贯穿 P1–P4；`stages.phases` 四阶段完成；
   - 确认点走 `confirm_understanding` 事件并被 driver 回 `[理解答复] id=… result=ok`；提问走 `ask_user_question` 且 `asks.jsonl` 有记录；
   - P2 投递 `[标注方式] … [上传完成]` 与 `[标注完成]`，P3 投递 `[质检方式]`（注入场景全量档必达），`uphold_rework` 出现 reject 裁决并返工重跑 P3；
   - 产物齐全：`specs/requirement.json`、`runs/run-NNN/annotations.jsonl`、`qa/qa-report.{json,md}`、`export/{train,test}.json`（或 `data.json`）、`presented/<ts>/`；原图 sha256 不变；
   - `evaluation_report.json` 中 `verdict=SCORED`、`score.score` 为 0–100 数值、`EVAL_REPORT.md` 四段齐全；`MATRIX_REPORT_<run_id>.md` 六节齐全。
3. **Benchmark 评估契约**：`c_shape_match` 不进入任何 METRICS；E1–E6 权重和 = 100（26/24/16/14/10/10）；N/A 指标整条剔除后权重归一；连续值不套阈值；诊断项保留计算不计分；`metric_discrimination --all --json audit/discrimination.json` 为每个生效项产出 n/mean/std/verdict；注入场景 `injected/<case>.json` 带 `{items,_quota,_low_density}`（对照组 `_control`、失败 `_zero_injection` 可区分）。
4. **并行与续跑**：`--jobs>1` 分片目录 `runs/<scen>-<rid>-p<i>` 合并后 `traces/injected/workspaces/matrix_row.json/run_manifest.json.caseIds` 完整；中断后 `--skip-existing` 只补未完成 case，不丢已合并行；`--prune` 删除大件后 `artifact_manifest` 哈希可校验。

### 12.4 文档与运维完成定义（DoD）

- [ ] 三插件源码 + `lib/` 可构建、可加载；preset 与 7 技能完整；persona 规则与守卫一致。
- [ ] 8 会话投影、4 阶段、全部消息标记、工作台/训练/ref-limits 路由、SSO 规则、审计链与基线规则与 §4–§6 一致。
- [ ] `dsh-workspace-scope` 围栏行为符合 §7，并与 `directory-flow` 三槽配套。
- [ ] benchmark：driver/answerer/评估 39 项/评分/报告/编排/离线测试与 §8 一致；`scenario_matrix.json` 与 `evaluation/config.json` 是唯一事实源。
- [ ] 所有时间戳、日志、报告中的时间按北京时间（CST）书写；服务端 UTC 存储需在展示层换算。
- [ ] 无任何真实凭据/内网地址进入仓库、文档、trace 或报告（占位符见 §0.2）。
- [ ] 复现者仅凭本规格能按 §11 的 M0–M9 顺序搭建出等价系统，并用 §12.1–§12.3 的命令/清单逐项自证。

---

## 附录 A. 常量与契约速查

### A.1 会话目录骨架（`session-init`，11 个目录）

`input/images`、`input/references`、`input/annotations-raw`、`input/cbo-examples`、`input/trial-raw`、`specs`、`runs`、`qa`、`export`、`presented`、`synthesis`（不含 `workbench/`；只建目录不建文件）。

### A.2 8 个投影单元与 stateVersion（`src/session.ts`）

| 投影 | stateVersion |
|---|---|
| `phases` | 5 |
| `showcase` | 11 |
| `gallery` | 9 |
| `returns` | 2 |
| `labeling` | 4 |
| `request` | 1 |
| `understanding` | 9 |
| `training` | 1 |

### A.3 插件事件名

| 常量 | 值 |
|---|---|
| `STAGE_EVENT` | `plugin:dsh-ui-workflow/stage` |
| `CONFIRM_EVENT` | `plugin:dsh-ui-workflow/understanding` |
| `TRAIN_EVENT` | `plugin:dsh-ui-workflow/train-link` |
| legacy 批注门（仅 driver 兼容） | `plugin:dsh-ui-workflow/annotation-gate` |

### A.4 工具校验常量

| 常量 | 值 |
|---|---|
| `MAX_QUESTION_LENGTH` / `MAX_SINGLE_OPTIONS` / `MAX_MULTI_OPTIONS` / `SOFT_MAX_QUESTIONS` | 40 / 4 / 8 / 4 |
| `MAX_SUMMARY_LENGTH` / `MAX_CONFIRM_OPTIONS` / `MAX_CONFIRM_AMBIGUITIES` / `MAX_CONFIRM_HISTORY` | 40 / 3 / 2 / 20 |
| `SUPPLEMENT_MARK` / `SELF_ANNOTATE_MARK` / `CONFIRM_REPLY_MARK` | `[补充材料]` / `[批注自发]` / `[理解答复]` |

### A.5 工作台 / 训练 / 参照图 路由与默认值

| 项 | 值 |
|---|---|
| 工作台路由 | `/api/workflow/workbench/{index,count,files,file,references,qa-rules,trial-diff,audit,save,unpack}`（`index/count/files/file/references/qa-rules/trial-diff` GET；`audit` GET/POST；`save/unpack` POST） |
| 训练路由 | `GET /api/workflow/training/status?sessionId`；`POST /api/workflow/training/publish {sessionId}` |
| 参照图上限 | `GET /api/workflow/ref-limits` → `{ok,maxPixels,maxDimension}` 或 `{ok:false,reason}` |
| 工作台默认配置 | `maxFileBytes=2 MiB`、`maxFilesPerSave=200`、`auditSegmentLines=5000`、`historyKeep=100`；`/count` TTL 30s |
| 训练默认 | `baseUrl=http://127.0.0.1:26`、查询超时 2500ms、发布超时 120000ms；SSO TTL 默认 120s（最小 30s）；用户名 `^[A-Za-z0-9_-]{1,40}$` |
| 发布体 / 会话 id | `{session:'session-'+sid, if_changed:true, sync:true}`；`trainingSessionIdOf` 剥 `session-` 前缀 |
| 审计链 | `GENESIS_HASH='genesis'`；键序 `seq,ts,kind,actor,clientId,stage,scope,round,sessionId,rootSessionId,file,image,boxId,payload` |

### A.6 客户端列几何与跳转常量

`CENTER_MIN=400`、`WORKFLOW_CENTER_MIN=596`、`SIDEBAR_MIN/MAX/DEFAULT/COLLAPSED=264/420/280/56`、`SIDEBAR_AUTO_COLLAPSE=1024`、`RIGHTBAR_MIN=300`、`RIGHTBAR_MAX_RATIO=0.7`、`RIGHTBAR_DEFAULT_RATIO=0.45`、`CHAT_RAIL_MAX_RATIO=0.38`、`CHAT_RAIL_FLOOR=340`、`CHAT_RAIL_BIAS=160`；`JUMP_GAP=10`、`JUMP_FRAMES=8`、`JUMP_FLASH_MS=1200`、`JUMP_FLASH_CLASS='wf-jump-flash'`；`PANEL_ACK_TIMEOUT_MS` 类常量 `PANEL_ACCEPT_TIMEOUT_MS=20000`、`PANEL_LAND_TIMEOUT_MS=30000`、`SHARD_POLL_MS=5000`；`PENDING_HINT_MAX=32`；`JSON_PAGE_ROWS=300`；`REQUEST_DRAFT_PREFIX='wf-request-draft:'`、`STAGE_SEEN_PREFIX='wf-stage-seen:'`、`TRIAL_SEEN_PREFIX='wf-trial-seen:'`；`NS='dsh-ui-workflow'`。

### A.7 Benchmark 常量

| 项 | 值 |
|---|---|
| 场景矩阵版本 | `2026-12-17.matrix4`；`min_inject_items=6` |
| 指标权重 | E1:26 / E2:24 / E3:16 / E4:14 / E5:10 / E6:10；E7/R1–R2/T1–T4/K1–K2/S1–S2 独立展示 |
| 检查项 | 39 个 CHECKS（38 个在 E1–E6 + 纯诊断 `c_shape_match`）；12 诊断 / 27 生效 |
| 阈值 | `iou=0.3`；`o2_correct=0.9`、`label_f1=0.8`、`precision=0.9`、`recall=0.9`（仅展示/compare，不参与打分）；`repeats=5`（config） |
| driver 默认 | `maxTurns=16`、`idleTimeout=1800s`（run_all 900）、`seed=20261222`、`provider=hikvison`、`model=DeepSeek-V4.1-Flash`、`DSH_PERMISSION_MODE=danger-full-access`、`p1 max images=5`、`case token budget=3,000,000`、`turn output budget=16000`、`caseRetries=1` |
| 注入配额 | `missing:3, extra:4, state:4, class_wrong:2, unmapped:2`；图级 `image:6, region:8` |
| 可重试结束原因 | `error, idle_timeout, no_turn_end, no_turn` |
| 输出 | `runs/<scenario>-<run_id>-r<N>/{run_manifest.json,driver.overlay.yml,dsh_home/,asks.jsonl,injected/,traces/,workspaces/,evaluation_report.json,EVAL_REPORT.md,matrix_row.json,matrix_rows/,shards/}`；`runs/matrix_<run_id>.json`、`runs/MATRIX_REPORT_<run_id>.md`、`audit/asset_audit.json`、`audit/discrimination.json` |
| 占位符 | `<TRAIN_TOKEN>`、`<PROVIDER_API_KEY>`、`<PROVIDER_BASE_URL>`、`<NODE_IP>:<PUBLIC_PORT>` |
