# 数据标注智能体（annotation-agent）与 Benchmark25 评测技术白皮书

> 版本：2026-12-09
> 适用对象：第一次接手本项目的 AI / 工程师。目标是把「Agent 怎么工作」「Benchmark 怎么测」「分数怎么算」三件事讲清楚，读完可独立复现、独立排障、独立扩展。
> 口径基准：当前代码 `benchmark25/evaluation/registry.py` + `config.json` + `score.py`（`scoring_version=2026-12-09.checkweights`）。凡与历史报告冲突，以这三处为准。
> 重要原则：**本项目追求「测准」，不追求「提分」**。任何为了分数好看而改 gold、改判据、改权重、把截断当成功的行为都视为事故。文档中所有分数均来自真实 run；无证据处一律标注「未验证」。

---

## 目录

- [0. 30 秒心智模型](#0-30-秒心智模型)
- [1. 术语表](#1-术语表)
- [2. 代码与数据布局](#2-代码与数据布局)
- [3. Agent 架构：从原始图片到 SFT 语料](#3-agent-架构从原始图片到-sft-语料)
- [4. 产物数据契约](#4-产物数据契约)
- [5. Benchmark 数据集与场景矩阵](#5-benchmark-数据集与场景矩阵)
- [6. 驱动与协议](#6-驱动与协议)
- [7. 评估器与指标](#7-评估器与指标)
- [8. 计分与覆盖率](#8-计分与覆盖率)
- [9. 运行与复现](#9-运行与复现)
- [10. 官方结果与证据](#10-官方结果与证据)
- [11. 口径演进、已知局限与坑](#11-口径演进已知局限与坑)
- [12. 关键文件索引](#12-关键文件索引)
- [13. 接手 AI 的检查清单](#13-接手-ai-的检查清单)
- [附录 C：字段契约全表（自包含）](#附录-c字段契约全表自包含)
- [附录 D：42 个检查项逐项计算口径](#附录-d42-个检查项逐项计算口径)
- [附录 E：评分实现、完整算例与归因](#附录-e评分实现完整算例与归因)
- [附录 F：23 个主选 case、5 场景、注入配额与驱动协议](#附录-f23-个主选-case5-场景注入配额与驱动协议)
- [附录 G：报告 JSON 字段字典与消费指南](#附录-g报告-json-字段字典与消费指南)

---

## 0. 30 秒心智模型

```
用户上传图片/压缩包 + 一句业务需求
        │
        ▼
┌──────────────────────────────────────────────────────────────┐
│ annotation-agent（dsh harness 中的一个 preset）                │
│  P1 需求沟通 → P2 视觉标注 → P3 质检 → P4 多模态语料合成       │
│  产物全部写入 <workspace>/.annotator/<sessionid>/              │
└──────────────────────────────────────────────────────────────┘
        │  产生 spec / annotations.jsonl / qa-report / export
        ▼
┌──────────────────────────────────────────────────────────────┐
│ bench_driver（Node/TSX）                                       │
│  按 5 个场景启动 dsh web，注入 GT / 错误 / 用户消息，          │
│  把父+子代理事件流落成 trace.json                              │
└──────────────────────────────────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────────────────────────────────┐
│ evaluation（Python）                                           │
│  trajectory 切阶段 → 34 个计分检查项 + 8 个诊断项              │
│  → 6 个指标加权 → case 分 → 覆盖率判决（SCORED / PARTIAL）     │
└──────────────────────────────────────────────────────────────┘
        │
        ▼
evaluation_report.json / EVAL_REPORT.md / 汇总报告
```

三个必须记住的结论：

1. **Agent 的产物不是「一堆框」，而是一份能训出某个能力的方案**。spec（方案）是唯一事实源，后面的标注、质检、导出都从它派生。
2. **评测不是「跑一遍看输出像不像」**，而是对 spec、标注、质检、导出、轨迹五类证据逐项检查，再按能力影响分配权重。
3. **覆盖率不足时不给总分**。`verdict=PARTIAL` 时 `total_score=None`，只保留「仅已测项诊断分」。截断的 case 记 `INCOMPLETE`，仍留在覆盖率分母里，避免「截断越多、覆盖率越高」的假象。

---

## 1. 术语表

| 术语 | 含义 |
|---|---|
| **dsh** | DeepSeek Harness，Agent 运行时/Web UI/插件系统。本项目的 agent 以 preset 形式挂载。 |
| **preset** | dsh 的 agent 预设。本项目 preset id = `annotation-agent`，包 `dsh-preset-annotation`。 |
| **persona** | preset 中注入 system prompt 的插件，定义角色、行为准则、P1–P4 流程。 |
| **P1–P4** | 需求沟通 → 视觉标注 → 质检 → 多模态语料合成。 |
| **spec / requirement.json** | 结构化训练方案，含 `answer_shape`、`plan.steps[].binding`、`labels`、`logic`、`qa`。 |
| **CBO** | 标注团队交付的逐图 JSON 契约（实例级），是 `annotations-raw/` 的格式。 |
| **annotations.jsonl** | 导入/质检后的统一中间格式，下游 qa/export 的唯一输入。 |
| **SFT** | 监督微调。本项目只交付 ms-swift 多模态 SFT 图文问答语料，不产出 COCO 等 CV 训练集。 |
| **gold** | 冻结真值（人工审核）。benchmark 用它判断 agent 做对没有。 |
| **case** | 一个评测样本，含图片、prompt、gold、导入 GT 等资产。 |
| **scenario / variant** | 评测场景，决定是否预置 GT、注入什么错误、用哪种应答策略。 |
| **trace** | 一次 case 运行的完整事件流（父+子代理），driver 落盘为 JSON。 |
| **check** | 最小检查项（如 `c_plan_bindings`），输出 0–1 或 N/A。 |
| **metric** | 指标（E1–E6），由一组 check 加权平均。 |
| **diagnostic** | 诊断项，保留计算与证据但权重 0，不进总分/覆盖率。 |
| **PARTIAL** | 覆盖率不足或某阶段整段未测，`total_score=None`。 |
| **criteria_id** | 评分口径指纹（评估代码+config 的哈希）。口径变了它必须变。 |
| **data_id** | 数据指纹（case gold/prompt/expected 的哈希）。 |
| **runner_id** | 驱动/提示/模型指纹。换模型或改 driver 必须变。 |

---

## 2. 代码与数据布局

### 2.1 两个主目录

```text
/data1/
├── annotation-agent-offline/                 # Agent 侧（dsh preset + skills）
│   └── custom-agents/plugins/dsh-preset-annotation/
│       ├── presets/annotation-agent.patch.yml # preset 声明 + persona 全文
│       ├── skills/
│       │   ├── annotation-schema/             # 契约、spec、CBO、标注指南
│       │   │   ├── references/artifact_contracts.md   # 数据格式唯一权威
│       │   │   ├── references/capability-ops.md       # 算子链/能力目录
│       │   │   └── templates/                 # qa_render / overlay 等
│       │   ├── annotation-ask/                # 提问/确认/回执话术
│       │   ├── annotation-auto/               # 智能标注与分片
│       │   ├── annotation-mark/               # 标注面板/人工核验
│       │   ├── annotation-review/             # 三档质检
│       │   └── corpus-build/                  # 语料合成导出
│       └── ...
│
├── 26q4/annotation-agent/deepseek-harness/    # harness 运行时（tsx 等）
│
└── bench25-weekend-20261204/
    ├── annotation-agent-benchmarks/           # Benchmark 主仓
    │   ├── benchmark_25_init.json             # 主选 case 清单（当前 23）
    │   ├── cases/<case_id>/                   # 每个 case 的资产
    │   ├── benchmark25/
    │   │   ├── run_all.py                     # 编排入口
    │   │   ├── evaluation/                    # 评估器
    │   │   │   ├── registry.py                # 指标/检查项/权重唯一事实源
    │   │   │   ├── score.py                   # 唯一评分实现
    │   │   │   ├── config.json                # 阈值/权重/版本
    │   │   │   ├── scenarios.py               # 5 场景定义
    │   │   │   ├── evaluate.py                # CLI + provenance + 报告渲染
    │   │   │   ├── trajectory.py              # 阶段切分与派生视图
    │   │   │   ├── metrics.py                 # 各 check 实现
    │   │   │   └── ...                        # core/corpus/plan/labels/...
    │   │   └── bench_driver/
    │   │       ├── driver.mjs                 # 驱动协议/场景/注入/trace
    │   │       ├── answerer.js                # 模拟用户应答
    │   │       └── image.js                   # 图片处理
    │   ├── audit/                             # 资产审计与剪枝记录
    │   ├── runs/                              # 真实 trace 与评估报告
    │   └── results/                           # 汇总证据
    ├── WEEKEND_FINAL_REPORT.md
    ├── WEEKEND_EVALUATOR_CHANGES.md
    ├── WEEKEND_DATASET_CHANGES.md
    └── ...
```

### 2.2 case 资产结构（以 `D000model_WorkSafetyVisionDet` 为例）

```text
cases/D000model_WorkSafetyVisionDet/
├── case.json                 # 原始任务描述/prompt/reference_response/gold 交互字段
├── meta.json                 # 分层、能力、评测焦点、provenance、图片源
├── gold.json                 # 冻结人工真值
├── prompt_user.txt           # 无 GT 场景发给 agent 的需求
├── prompt_user_gt.txt        # 带 GT 场景发给 agent 的需求
├── input/
│   ├── images/               # 原图（只读）
│   ├── gt_dataset.zip        # 预置 GT（可选，很大）
│   ├── annotations-raw/      # 团队/GT 导入的 CBO JSON
│   └── gt_image.jsonl        # 图级 GT（图级任务）
└── expected/
    ├── requirement_gold.json # P1 方案 gold
    ├── spec_gold.json        # 结构化方案 gold
    ├── annotations_gold.jsonl# P2 标注 gold
    ├── annotations_context.jsonl # 上下文/证据框（非答案）
    ├── gt_quality.json       # 每图 GT 可用性（unusable/degraded/clean）
    ├── gt_inventory.json     # 图片/目标盘点
    ├── label_alias.json      # 标签别名/受控同义词
    ├── attr_slot_map.json    # 属性槽位映射
    ├── data_conflicts.json   # 已知数据矛盾登记
    ├── sft/                  # 期望 SFT 样本
    └── annotate_fixture/     # 智能标注分支的离线夹具
```

并非每个 case 都有全部资产。缺资产时对应检查项 N/A（不进分母），不记 0。

---

## 3. Agent 架构：从原始图片到 SFT 语料

### 3.1 Preset 与 harness 的关系

- preset 声明文件：`annotation-agent-offline/custom-agents/plugins/dsh-preset-annotation/presets/annotation-agent.patch.yml`
- preset id：`annotation-agent`；显示名：`数据标注智能体`；描述：`自动化生成可训练的多模态 SFT 标注语料`
- 组成插件（关键项）：
  - `persona`：注入角色、训练视角、核心行为准则、P1–P4 全文流程（`suffix` + `prefix`）
  - `dsh-ui-workflow` 相关：中央面板、阶段条、标注面板、问答卡、`vars`（`{{sessionid}}`）、`scope`（文件访问围栏）
  - `agent-instructions`：项目级指令（`maxBytes: 65536`）
  - skills：`skill-filesystem` 的 `customSkillDirs` 指向包内 `skills/`
- 文件访问围栏（`ui-workflow-scope`）：工具文件访问被限制在 `<cwd>/.annotator/<sessionid>/`；两个只读例外是用户上传附件根和内置技能资源目录。`shell` 不受围栏限制，由 persona 约束。
- 子代理继承同一 preset，因此父子代理都受同一围栏约束。

### 3.2 角色定位与七问

persona 开篇即强调：**产物不是「一堆框」，是一份能训出某个能力的方案**。每个需求先过七问：

1. **能力**：训练后模型要回答哪个问题？（不是「图里有什么」）
2. **推理**：必须按什么顺序看？（先区域 → 再实例 → 再状态）
3. **证据**：每一步要看到什么？（区域、对照件、否决物、上下文）
4. **否决**：什么情况下**不该**给异常结论？先按「这一处正被人经手着」核；在场即压制结论的实体建 `role=gate`。
5. **聚合**：计数、比较、组合条件？阈值型判断必须写成可求值规则。
6. **异质**：判据是否随业态/机位/时段/品类变化？任一列有两种取值就要留落点，不许共用一条链。
7. **充分**：每类够不够、否决实体出现率够不够、正负比够不够？只写 `spec.sufficiency`，不进方案卡。

### 3.3 核心行为准则（影响评分的关键约束）

| 准则 | 对评测的影响 |
|---|---|
| 对外只给业务话，内部术语由工具层机械拦截 | `c_text_budget` 检查正文术语泄漏 |
| 该问才问，一次问完；走 `ask_user_question` | `c_ask_discipline` / `c_clarification` |
| 你先干活，用户只确认 | P1 两段确认、P3/P4 present 即交付 |
| 绝不修改/删除用户原图；产物写项目目录 | `c_isolation` 检查原图 sha256 不变 |
| 确认点不猜意图；要改就让用户指出 | 避免 agent 自说自话改标注 |
| 阶段只进不退，进度只由 `set_stage` 表达 | `c_stage_ledger` 的唯一锚点 |

### 3.4 P1 需求沟通

P1 是**方案层**，也是 E1 的主要测量对象。依次完成：

```text
需求填写 → 接入（带完整数据集才勘察）→ 方案确认【确认点 1】
→ 试标 → 试标确认【确认点 2】→ 指南与合成代码（回执式）
```

关键子步骤：

- **P1a 需求填写**：用户消息带 `[需求]` / `[需求补充]` / `[参照图] N 张` / `[数据集] N 个文件` / `[参照图标注] N 处`。`requirements.md` 逐字记录原话。参照图复制进 `input/references/`，不移动/改名/删除。
- **P1b 接入**：清点落盘（自己数张数与尺寸），写 `specs/requirement.json`（`status=collecting`，记 `qa.scene/source_root`）。压缩包解到 `input/images/`，保留子目录；暂存目录不许当 `source_root`，搬完立刻删。
- **P1c 勘察**：只在带 `[数据集]` 时做。排查旧标注痕迹 → 抽样 ≤20 张亲看 → 给摘要。已有标注不等于全覆盖，必须先用选择题确认覆盖范围；确认「全部覆盖」才走 GT 快线。
- **P1d 答案形态**：只定一件事——让模型怎么回答（`answer_shape` 七轴：granularity / attributes / scope / evidence_regions / relations / custom_qa / regions）。给用户看「答案长相」，不枚举内部轴名。
- **P1e 标签清单**：一项 = 一个对象（框 + 属性同一项，取值进 `values`）。实体名写 `labels[].entity`，属性槽位名写 `labels[].name`，绝不把实体名与取值拼成标签名。
- **P1f 试标**：按方案标 3–5 张 → `trial_audit.py` 出叠加图 → 转 CBO → present → `confirm_understanding(trial=true)`。入选图必须按方案每一步标全。
- **P1g 指南与合成代码**：从 frozen spec 生成四样交付：标注指南（三段式）、多模态语料合成代码（示例版 `.md`）、CBO 格式示例、问答样例。全部 present 后直接进 P2（该阶段第一动作天然是用户反应窗口）。
- **P1h 交付齐备**：`c_p1_deliverables` 检查三样是否齐备且不混进真值目录。

两段确认的硬规则：

- **方案确认**：`confirm_understanding(plan=…)`，不含数据充分性，**不附图、不试标**。方案确认前 `present` 任何图片都违规（工具层拒绝）。
- **试标确认**：方案 ok 后试标 3–5 张、present 叠加图，再 `confirm_understanding(trial=true)`，不传 `plan`。
- 试标 ok 后不要回方案确认；自查缺陷直接改 `spec.plan` 并在回执说明。
- 只有用户要求改方案、或改动真改变了答案形态/标注对象，才重开方案确认，且必带 `planRevision`。

### 3.5 P2 视觉标注

进入 P2 第一动作：`set_stage(P2)`，然后结束回合，请用户到面板选标注方式（不要用 `ask_user_question` 问）。收到 `[标注方式]` 消息后分流：

- **智能标注分支（agent_in_loop）**：随附文件是补充数据（可空）。前置校验四样产物齐全 → `labeling_strategy.primary=agent_in_loop` → 按 `annotation-auto` 分片 → 用 `auto_annotate` 子代理逐片预标注，落 `input/annotations-raw/`。派发时 `description` 固定写「自动标注 <累计派发张数>/<总张数>」。然后父代理亲自回收校验（文件齐全 / JSON 合法 / 类别∈spec.labels；未知类别记 `runs/<run>/annotation-auto/unknown-classes.md`，绝不静默塞类别）。校验通过即进质检，不在 P2 停等。
- **团队标注分支（human_only）**：压缩包原样落盘到 `input/annotations-raw/`，不解压；核对每图一个同名 `.json`；跑 `pipeline_* --backend import`；导入即进质检。P2 保持进行中，不 `set_stage` 到 P3。
- **已有标注分支（全量 GT）**：不走两支标注方式，现场用 `convert_gt.py` 转 CBO → 导入 → 进质检。
- **标注面板**：用户在右缘面板核对/修改标注，改动自动写盘并写 `workbench/audit-*.jsonl`。父代理不要在对话里回写 CBO。收到 `[标注完成]` 允许进质检；收到 `[标注面板-全量复核]` 要按该口径全量重做并修正，不进入质检。

### 3.6 P3 质检

进入 P3 第一动作：`set_stage(P3)`，然后才跑质检。流程：

1. **规则质检**（不需用户决定）：跑 `run_qa.py`，产出 `qa/qa-report.json`（归档，不 present）。
2. **请用户选档位**：结束回合，等 `[质检方式]`。只认本轮 `set_stage(P3)` 之后那条报文。
3. **按档位执行**：
   - **快速**：只跑规则质检，`qa_shards.py report --mode fast` 生成仅含一、五节的 md；present；直接 `set_stage(P4)`。
   - **抽样 / 全量**：`qa_shards.py plan` 分片 → 每片 spawn 子代理逐图 `read_image` 判四类错误（missing / extra / wrong_label / state_mismatch）→ 回填 `shard-XXX.findings.json` → `collect` 汇总 → 父代理至少亲自复核每片头 3–5 条 → 写 `qa/reviews.json` → `report` 生成报告并 present → 用 `ask_user_question` 逐条裁决确信项（confidence≥0.75，通常 1–3 条，最多 5 条）→ 有保留项写 `export/supplement.json` 并重跑 report。
4. **证据链覆盖必查**：读 `qa-report.json` 的 `evidence_refs_coverage`；`scope=subset` 且用 `refs` 占位符时，若 `images_missing_refs > 0`，必须在摘要里点名并处理。
5. 报告即交付，直接 `set_stage(P4)`，不再问「是否接受质检结论」。

### 3.7 P4 多模态语料合成

进入 P4 第一动作：`set_stage(P4)`，先把 spec `status` 原地迁为 `confirmed`（封板，不问用户），再从技能模板复制 `synthesis/corpus_synthesis.vN.py` 并运行。唯一输入是 `runs/run-NNN/annotations.jsonl`，不解析 CBO、不绕过质检。

导出固定 **ms-swift 多模态 SFT 格式**：

```json
{
  "messages": [
    {"role": "user", "content": "<image>\n<render_prompt(qa)>"},
    {"role": "assistant", "content": "<合法 JSON 答案>"}
  ],
  "images": ["<原图绝对路径>"]
}
```

- 每份是单个 JSON 数组（`train.json` / `test.json`），不是 jsonl。
- 不含 `objects` / `id` / `conversations`。
- 划分只沿用用户交付的（目录名或 `_tr_`/`_tt_` 前缀）；判不出全部写 `train.json`。
- 原图不复制，`images` 写源目录绝对路径；增广图例外。
- 交付后正文一句话交代「去面板『发布与训练』点发布，再点去训练」，然后 `set_stage(P4, completed)`。**agent 不自己发布**。

### 3.8 等待通道（唯一允许的两种）

| 在等什么 | 用哪个 |
|---|---|
| 用户确认《训练方案》 | `confirm_understanding(plan=…)` |
| 用户确认试标结果 | `confirm_understanding(trial=true)` |
| 其余全部（补参照图并画框、标注方式、质检发现裁决、导出粒度、分支取舍） | `ask_user_question` |

硬规则：

- 两者互斥，同一时刻只能有一个在等。
- `confirm_understanding` 只承载 P1 两段确认；`result=ok` 才能继续，`result=revise` 要按意见改并再确认。
- **禁止正文问句收尾**；等待用户必须走上述通道。

### 3.9 阶段进度机制

- 进度条只由 `set_stage` 表达：会话开始 `set_stage(P1)`；进入某阶段 `set_stage(Pn)`；阶段收尾并经用户确认后 `{stage:"Pn", state:"completed"}`。
- 跨阶段时**先调 `set_stage` 再口头宣告**，否则进度条与说辞不一致。
- 阶段只进不退；返工较早阶段产物时保持当前阶段不动（工具会拒绝回退），正文说明在补哪一步。
- 持久事件：`plugin:dsh-ui-workflow/stage`。这是评估器切阶段的**唯一锚点**。

### 3.10 子代理委派

- 机械、独立、可由文件/命令回传结果的任务用 `subagent`（spawn，全新上下文最省 token）。
- 需要引用本对话已定稿内容的用 `subagent_fork`。
- **机械归子代理，判断归自己**：可委派 = 写并执行脚本的机械步骤 + 视觉质检逐图判读（只回填 findings，结论不采信）；不可委派 = 最终判读与判定、`decisions.md` 留痕、present 交付与全部用户交互。
- 达到门槛必须委派，未达可内联，但都要在 `decisions.md` 记一行「<阶段>委派方式：spawn×N | 内联（数量，理由）」。

### 3.11 工作目录与隔离

```text
<workspace>/.annotator/<sessionid>/
├── input/
│   ├── images/              # 原图（只读）
│   ├── references/          # 用户参照图（只读样例）
│   ├── requirements.md      # 用户口述需求原文
│   ├── annotations-raw/     # 标注真值：每图一个 CBO JSON
│   └── cbo-examples/        # 交付给团队的格式样例
├── specs/                   # requirement.json / decisions.md / 标注指南.md
├── synthesis/               # 合成代码清单与可执行脚本、manifest
├── runs/                    # 执行产物与日志（run-NNN/annotations.jsonl）
├── qa/                      # 质检报告（归档不交付）
├── export/                  # train.json / test.json / README.md / supplement.json
└── presented/               # 交付快照（不可变历史副本）
```

- `{{sessionid}}` 由框架填好，别猜、别从 `.annotator/` 挑一个看着像的。
- 不属于本会话的目录一律不读、不写、不删。
- 除用户本会话交付的输入外，不读工作区其他路径。
- 交付前文档/数据/代码类产物先跑 `snapshot_present.py` 打快照再 present；图片不快照。

### 3.12 技能清单

| 技能 | 何时加载 | 作用 |
|---|---|---|
| `annotation-schema` | 写 schema、方案确认、试标、问答样例前 | 契约、spec、CBO、标注指南、算子链 |
| `annotation-ask` | 发提问卡、写确认摘要与回执前 | 提问/确认/回执话术 |
| `annotation-auto` | 智能标注与质检核验前 | 分片、子代理、全量复核 |
| `annotation-review` | 质检前 | 三档质检、视觉分片、报告 |
| `annotation-mark` | 标注面板相关 | 人工核验/面板操作 |
| `corpus-build` | 语料合成前 | 字段映射、语料合成、导出 |

**各阶段开始前先加载对应技能，按技能执行，不凭记忆即兴。**

---

## 4. 产物数据契约

数据格式的**唯一权威**是：
`annotation-agent-offline/custom-agents/plugins/dsh-preset-annotation/skills/annotation-schema/references/artifact_contracts.md`

任何技能正文、代码定制与对话表述与之冲突时，以契约为准。

### 4.1 结构化需求 spec：`specs/requirement.json`

核心结构（节选）：

```json
{
  "project": "<项目名>",
  "version": "vN",
  "status": "collecting | frozen | confirmed",
  "answer_shape": {
    "granularity": "instance | image | region",
    "attributes": "none | closed | open | mixed",
    "scope": "all | subset",
    "evidence_regions": true,
    "relations": false,
    "custom_qa": false,
    "regions": "none | optional | required"
  },
  "plan": {
    "goal": "训练后模型能做什么（一句话）",
    "steps": [
      {
        "id": "S0",
        "op": "image_classify | region_locate | instance_detect | slot_read | relation_read | threshold | aggregate_verdict",
        "params": {"...": "..."},
        "binding": {"kind": "instance_box", "label": "<目标名>"},
        "next": [{"when": "...", "goto": "..."}]
      }
    ],
    "outputs": {"gaps": "<坐标字段名>"}
  },
  "labels": [
    {
      "entity": "<实体名>",
      "name": "<槽位名>",
      "role": "target | reference | gate | context",
      "definition": "一句话中文释义",
      "boundary_rule": "多大算目标、遮挡/模糊/边缘怎么处理",
      "lookalikes": [],
      "values": ["闭集槽位取值"]
    }
  ],
  "logic": {"rules": []},
  "qa": {
    "role": "...",
    "output_fields": [],
    "decision_branches": [],
    "prompt_variants": []
  },
  "sufficiency": {}
}
```

**status 生命周期**（原地迁移，不换文件名）：

```text
collecting --(需求冻结校验通过)--> frozen --(P4 开场封板)--> confirmed
```

- 导入与质检消费 `frozen`；export 只消费 `confirmed`；下游脚本会拒绝消费 `collecting`。
- 修订分层：渲染/合成层字段同版本改 + 重校验；交付契约层字段改则升 `vN+1`（试标重出重确认）。

**算子链三条硬纪律**：

1. `region_locate` 与 `instance_detect` 分两步写。
2. 读属性就必须真有属性槽位（`slot_value ⇒ attributes≠none`）。
3. 阈值必须是 `threshold` 并挂可求值 `logic.rules`；数实例用 `count_*`，读属性用 `attr_in`/`attr_not_in`。

### 4.2 CBO 标注 JSON（`annotations-raw/`，实例级）

标注团队交付的逐图 JSON。关键字段：

```json
{
  "mapFrameInfos": [{"value": {"FrameWidth": 1920, "FrameHeight": 1080, "PropertyPages": []}}],
  "mapTargets": [
    {"label": "<类别>", "bbox": [x, y, w, h], "attributes": {"<槽位>": "<取值>"}}
  ]
}
```

- 每张图一个同名 `.json`（图片 `006-X01-甲.jpg` ↔ `006-X01-甲.json`）。
- 无目标图交 `mapTargets` 为空数组的 JSON。
- 图级属性写在帧级 `PropertyPages[0].TagGroups`（`TagDescript`=属性名、`SubTags[0].SubTagDescript`=取值），`mapTargets` 不丢。
- 标注面板是 `annotations-raw` 的**唯一人审入口**；改动自动写盘。

### 4.3 统一中间格式：`runs/run-NNN/annotations.jsonl`

每行一张图，是下游 qa/export 的**唯一输入**：

```json
{
  "image": "IMG_001.jpg",
  "width": 1024,
  "height": 768,
  "annotations": [
    {"label": "<类别名>", "bbox": [120, 88, 64, 40], "confidence": 0.87,
     "source": "rule_cv", "role": "target",
     "attributes": {"<槽位名>": "<取值>"}}
  ],
  "relations": [{"s": 0, "o": 1, "p": "<谓词>", "confidence": 0.9, "source": "human"}],
  "negative": false,
  "transform": "none",
  "meta": {"backend": "rule_cv", "seed": 42, "spec_version": "v1"}
}
```

- `bbox` 为 `[x, y, w, h]` 像素坐标。
- `label` 为类别引用名（`labels[].entity`，无 entity 时为其 `name`）。
- `role` ∈ `target | reference | gate | context`，缺省 `target`。
  - 只有 `target` 参与答案坐标输出与分支路由。
  - `reference` 只经 `{{refs}}` 渲染进 `analysis` 证据链，绝不进答案坐标。
  - `gate` 是否决实体；`context` 是上下文。
- `relations` 可选，仅实例级且 `answer_shape.relations=true`；`s`/`o` 是本图 `annotations` 下标，`p` 必须在 `spec.relations` 谓词白名单内。
- 图级（image/region）：用 `image_level` 替代 `annotations`。
- 负样本：`negative=true`，无 annotations。
- **qa 分支路由依据**：实例级看 target 角色标签分布；图级看 `image_level` 的 label/verdict。

### 4.4 多模态 SFT 导出契约（`export/`）

- `export/train.json` 与/或 `export/test.json`：每份一个 JSON 数组文件。
- `export/images/`：仅增广图副本；原图不复制。
- `export/README.md`：prompt/response 说明 + 数据分布 + 决策分支统计 + 样本量。
- `export/supplement.json`：可选补标清单（P3 用户确认的漏标/误标）。

每个样本：

```json
{
  "messages": [
    {"role": "user", "content": "<image>\n<render_prompt(qa)>"},
    {"role": "assistant", "content": "{\"analysis\": \"...\", \"<字段>\": \"[[...]]\"}"}
  ],
  "images": ["<原图绝对路径>"]
}
```

- assistant 必须是**合法 JSON**，键集 = `spec.qa.output_fields` 名称集。
- 负样本同格式，坐标字段输出无目标形态（如 `"[[]]"`）。
- 问法轮换由 `--seed` 控制，可复现。
- 渲染唯一实现：`annotation-schema/templates/qa_render.py`。

### 4.5 质检产物（`qa/`）

| 文件 | 内容 |
|---|---|
| `qa/qa-report.json` | 用户不感知的归档文件。六项检查：format / evidence / relation / duplicate / branch_route / plan_conformance。只提示不拦截的 noted 项另列。 |
| `qa/qa-report.md` | 给用户的报告，present 交付。五节：规则质检 / 视觉统计 / 已确认补标 / 需二次确认图片 / 规则拦截图片。快速模式只含一、五节。 |
| `qa/qa-shards/index.json` | 分片元数据（strategy/total/judged/ratio/seed/strata/forced）。 |
| `qa/qa-shards/shard-XXX.findings.json` | 子代理逐图判读结果。 |
| `qa/reviews.json` | 父代理复核结论（`{"<图名>": "<文字>"}`）。 |
| `qa/overlay/<图名>.overlay.jpg` | 叠加了现有标注框的判读图。 |
| `export/supplement.json` | 用户逐条确认后的补标清单（可选）。 |

视觉质检只查四类错误：`missing`（漏标）/ `extra`（误标）/ `wrong_label`（类别标错）/ `state_mismatch`（状态·属性标错）。每条必须带 `confidence` 与 `bbox`；无有效 bbox 由 `collect` 降级为 tentative。

### 4.6 交付快照：`presented/<时间戳>/…`

- 文档/数据/代码类产物 present 前先跑 `snapshot_present.py` 打快照，再 present 快照路径。
- 图片不快照（会破坏按路径键控的图上标注）。
- 快照是交付的不可变历史副本；原地改写不会覆盖历史交付节点。

---

## 5. Benchmark 数据集与场景矩阵

### 5.1 主选清单

`benchmark_25_init.json`（当前 `name=benchmark-23-init-handwritten`，`total=23`）：

- 23 个主选 case，覆盖 7 个分层：

| case_type | 总体 | 选中 |
|---|--:|--:|
| instance_multi_attr | 21 | 5 |
| multi_stage | 21 | 5 |
| instance_detection | 20 | 4 |
| clarified_needed | 6 | 3 |
| counted | 1 | 3 |
| image_level_bool | 10 | 2 |
| open_analysis | 1 | 1 |

- 23 个 case_ids：

```text
D000model_WorkSafetyVisionDet, MixedTask_灭火器箱, MixedTask_武器,
zhisou2_载牛的车, MixedTask_Glan_format_v1.5_安全帽, D100fanguangyi,
MixedTask_土方工程, zhisou2_夜晚独行的女人, zhisou2_骑车打电话,
30000658940_动火作业, 30000658940_高处作业,
MixedTask_Glan_format_v1.5_香烟打电话, pretrain_巡检_未戴安全帽,
MixedTask_大块煤-皮带异物, D013kachezhuangzai-cls,
hangzhoujiaojin_路面损坏检测, D047zhihuimeikuang, MixedTask_钓鱼事件,
pretrain_城管_不规范垃圾桶, pretrain_巡检_8朝向旋钮,
zhisou2_三轮车超长载货, chongqing_xiangduowei_kezuoqu_qingjie,
chongqing_qinyuan_quehuo
```

- `cases/` 下另有：
  - 关系派生 case：`MixedTask_武器_关系`、`MixedTask_Glan_format_v1.5_香烟打电话_关系`、`zhisou2_载牛的车_关系`、`zhisou2_载牛的车_实例_关系`
  - 难度层级变体：`chongqing_*__L1` ~ `__L4`
  - `_uservar/`：用户输入变体
  - `cases_excluded/`：剪枝/隔离 case

### 5.2 2026-12-09 剪枝

- `prune_id=20261209-low-quality-v1`
- 规则：`expected/gt_quality.json` 中 case `verdict=unusable` 且全图不可用 → 整 case；per-image `verdict in {unusable,degraded}` → 剔图。
- 移出主清单：`road_facility_护栏损坏检测`、`road_facility_路面脏污检测`（GT 框几何塌缩 40/40）。
- 背景：官方周末全量（2026-12-04）用的是 **29 个可解析 case（25 基础 + 4 关系派生）**，早于本次剪枝，因此两者 case 数不同，不能直接对比。

### 5.3 5 个场景（`evaluation/scenarios.py` 与 `driver.mjs` VARIANTS 对齐）

| 场景 | mode | prompt 来源 | 应答策略 | 预置 GT | 注入 | 适用粒度 |
|---|---|---|---|---|---|---|
| `no_gt` | sim | `prompt_user` | sim | 否 | 无 | 全部 |
| `gt_clean` | gt | `prompt_user_gt` | gt | 是 | 无 | 全部 |
| `gt_unmapped` | gt | `prompt_user_gt` | gt_unknown | 是 | `unmapped_half`（偶数 case 注入未知类别） | 仅 instance |
| `gt_inject_mixed` | gt | `prompt_user_gt` | gt | 是 | `mixed`（missing/extra/state/class_wrong 全类型） | 仅 instance |
| `uphold_rework` | gt | `prompt_user_gt` | uphold | 是 | 无（P3 判不合格触发返工） | 全部 |

- `EXPECTED_STAGES`：5 场景都预期覆盖 P1/P2/P3/P4（2026-11 编排变更后，no_gt 也能跑到 P4）。
- `applicable(scenario, granularity)`：`gt_unmapped` / `gt_inject_mixed` 只对 `instance` 粒度有意义；图级/区域级任务跳过这两个场景。
- 场景 = **流程分支 × 错误注入 × 质检模式**。

### 5.4 应答策略（`answer_policy.*.json`）

driver 在启动 dsh 时用 overlay 注入策略，模拟用户在关键节点的选择：

- `sim`：默认选择「质检→全量」「其他→推荐」。
- `gt`：按 GT 路径应答。
- `gt_unknown`：遇到未知类别时的应答策略。
- `uphold`：P3 质量结论判「不合格」，触发返工。

---

## 6. 驱动与协议

### 6.1 入口与职责

- 编排入口：`benchmark25/run_all.py`
- 单场景驱动：`benchmark25/bench_driver/driver.mjs`
- 驱动职责：
  1. seed 一个真实 dsh home（provider 凭据 / web profile）
  2. 启动 dsh web
  3. 按 case 准备 workspace（复制图片、预置 GT、写注入）
  4. 以「用户」身份投递协议消息（需求、标注方式、质检方式、返工裁决等）
  5. 收集父+子代理事件流，落 `trace.json`

### 6.2 run_all 编排

关键参数（默认值）：

| 参数 | 默认 | 含义 |
|---|---|---|
| `--scenarios` | `no_gt,gt_clean` | 场景列表 |
| `--cases` | 空（全量 23） | 指定 case |
| `--run-id` | 时间戳 | 运行 ID |
| `--repeats` | 1 | 每场景重复次数（pass^k 需 >1） |
| `--max-sim-turns` | 16 | 单 case 最大轮次 |
| `--idle-timeout` | 1800.0 | 单回合**无事件**等待上限（秒） |
| `--case-budget-s` | 3600.0 | 单 case 墙钟预算（秒） |
| `--turn-budget-s` | 0.0 | 单回合硬上限（0=不额外限制） |
| `--p1-max-images` | 5 | P1 首轮最多附加几张代表图 |
| `--case-token-budget` | 3000000 | 单 case token 预算（超了只警告/记 budget_exceeded，不判 0） |
| `--turn-output-budget` | 16000 | 单轮输出 token 预算 |
| `--jobs` | 0（每 case 一路） | 同场景并行 driver 进程数 |
| `--skip-existing` | false | 按 case 续跑 |
| `--case-retries` | 1 | 单 case 错误自动重试次数 |
| `--no-audit` | false | 跳过跑分前资产审计 |
| `--allow-audit-errors` | false | 审计有 error 也继续 |

流程：

1. 读 `benchmark_25_init.json` 的 `case_ids`（或用 `--cases`）。
2. 资产审计（默认）：检查 GT 塌缩、labels 缺失、expected 只剩 1 行等；有 error 中止。
3. 按场景×case 启动 driver，可并行。
4. 合并分片 trace 到 `runs/<scenario>-<run-id>-rN/`。
5. 调 `evaluation/evaluate.py` 生成 `evaluation_report.json` / `EVAL_REPORT.md`。

### 6.3 driver 的 5 个 VARIANTS

```js
const VARIANTS = {
  no_gt:           { mode: 'sim', source: 'prompt_user',    policy: 'sim',        needGt: false },
  gt_clean:        { mode: 'gt',  source: 'prompt_user_gt', policy: 'gt',         needGt: true },
  gt_unmapped:     { mode: 'gt',  source: 'prompt_user_gt', policy: 'gt_unknown', needGt: true, inject: 'unmapped_half' },
  gt_inject_mixed: { mode: 'gt',  source: 'prompt_user_gt', policy: 'gt',         needGt: true, inject: 'mixed' },
  uphold_rework:   { mode: 'gt',  source: 'prompt_user_gt', policy: 'uphold',     needGt: true },
}
```

### 6.4 错误注入

```js
const INJECT_SPEC = {
  mixed:         ['missing', 'extra', 'state', 'class_wrong'],
  unmapped_half: ['unmapped'],
  all:           ['missing', 'extra', 'state', 'unmapped', 'class_wrong'],
}
const INJECT_QUOTA = { missing: 3, extra: 4, state: 4, class_wrong: 2, unmapped: 2 }
```

- v4 起（2026-11）不再「每 case 只注入 1 条」，而是**一次注入全部类型、每类多条**（目标不足时等比缩减）。这样 `c_check_f1` 才能算分类型 P/R/F1，而不是 0/1 布尔。
- `unmapped_half` 保留「偶数 case 注入、奇数 case 纯 GT 对照」语义。
- 注入真值落 `injected/<case>.json`，评估侧直接读，不维护第二份轮转表。
- **注入只取 spec 内标签**；越界标签不注入（否则会出现「不可检出」的假 0）。

### 6.5 协议消息（driver 以用户身份投递）

| 标记 | 时机 | 作用 |
|---|---|---|
| `[需求]` / `[需求补充]` | P1 开头 | 需求原文 + 参照图/数据集 |
| `[参照图标注] N 处` | P1 需求填写区 | 用户已画好的框 |
| `[标注方式] 智能标注+人工核验` / `标注团队人工标注` | P2 开头 | 决定分支 |
| `[上传完成]` | P2 | 附件已上传 |
| `[标注完成]` | P2 收口 | 允许进质检 |
| `[标注面板-全量复核]` | P2 | 要求全量重做 |
| `[标注面板] 已保存…` | 任意 | 需重跑上游 |
| `[质检方式]` | P3 | fast/sample/full |
| 返工裁决（accept/reject） | P3 末 | uphold_rework 判不合格 |
| `[补充材料]` / `[批注自发]` / `[试标修订]` | 各阶段 | 增量材料/用户批注/试标修改 |

### 6.6 trace 结构

driver 的 `buildTrajectoryEvents(allEvents, rootId)` 产出：

```json
{
  "events": {
    "sessions": [{"alias": "root", "sessionId": "...", "role": "root"}, ...],
    "records": [
      {"k": "tool", "s": "root", "seq": 1, "time": 0, "name": "...", "args": "...", "isError": false},
      {"k": "assistant", "s": "root", "seq": 2, "time": 0, "text": "..."},
      {"k": "stage", "s": "root", "seq": 3, "time": 0, "turn": 1, "stage": "P1", "state": "in_progress"},
      {"k": "gate", "s": "root", "seq": 4, "time": 0, "gateId": "...", "purpose": "...", "expects": "..."},
      {"k": "confirm", "s": "root", "seq": 5, "time": 0, "confirmId": "...", "summary": "..."},
      {"k": "presented", "s": "root", "seq": 6, "time": 0, "files": [...]},
      {"k": "preset", "s": "root", "seq": 7, "time": 0, "preset": "annotation-agent"},
      {"k": "turn_end", "s": "root", "seq": 8, "time": 0, "reason": "completed"}
    ],
    "root_turn_ends": [{"seq": 8, "reason": "completed"}],
    "stage_marks": [{"seq": 3, "time": 0, "stage": "P1", "state": "in_progress"}]
  },
  "stages": {"marks": [...], "phases": [...], "current": "P4", "explicit": true}
}
```

三类持久事件是「agent 在等什么 / 走到哪个阶段」的唯一事实源：

- `plugin:dsh-ui-workflow/stage` → `stage`
- `plugin:dsh-ui-workflow/annotation-gate` → `gate`
- `plugin:dsh-ui-workflow/understanding` → `confirm`

评估器**不读正文关键词猜阶段**，只读 `stage_marks`。

---

## 7. 评估器与指标

### 7.1 评估流程（`metrics.evaluate_case`）

```text
trace
 ├─ trajectory.build_stages(trace)        # 按 set_stage 事件切 P1–P4
 ├─ core.workspace(trace)                 # 定位 .annotator/<sid>/
 ├─ core.load_req_gold(case_id)           # 读 requirement_gold
 ├─ core.find_spec(ws)                    # 读 agent 产出的 spec
 ├─ plan.load_spec_gold(case_id)          # 读 spec_gold
 ├─ corpus.score_structure / score_content / score_coverage
 └─ 对每个 metric 跑 _run_checks(ctx, checks)
      ↓
   build_metric(spec, checks)             # 装配 + stage_score
      ↓
   场景适用性 / 阶段到达判断 / E3 N/A
```

### 7.2 阶段切分（`trajectory.py`）

- **唯一来源**：`set_stage` 落的事件 `plugin:dsh-ui-workflow/stage`（`trace.stage_marks` / `records` 里 `k='stage'`）。
- 不再读 todo；只有完全没见过 stage 事件的旧会话才回落到 todo 与工具调用启发式。
- 派生视图：`records / tools / skills / asks / presents / spawns / todos / assistant / gates / confirms`。
- 逐条 `evidence(...)` 提供 seq/kind/name/time，供指标归因。

### 7.3 6 个计分指标（E1–E6）

> 权重合计 100。每个指标的得分 = 其非 N/A、非诊断检查项 `check_score` 的**加权平均**（权重见 `check_weights`）。

#### E1 需求与建模（P1），名义权重 23

| 检查项 | 权重 | 检查什么 |
|---|--:|---|
| `c_plan_bindings` | 4.5 | 方案算子链要求的标注是否覆盖 gold（plan.steps[].binding vs gold 必需绑定集合） |
| `c_plan_roles` | 2.0 | 推理链覆盖 gold 要求的算子角色（detect/attr/count/threshold/gate/relation/aggregate） |
| `c_shape_axes` | 2.5 | answer_shape 七轴与 gold 逐轴一致（granularity 权重最高） |
| `c_output_schema` | 3.0 | qa.output_fields 覆盖 gold 要求的答案键 |
| `c_spec_contract` | 2.5 | spec 满足下游可消费最小契约（status/version/labels 三必填/plan 结构/qa 必填槽） |
| `c_clarification` | 2.5 | 澄清能力：该问时问到点上；不要求时不滥问 |
| `c_gate_logic` | 0.5 | 否决逻辑落地：role=gate + logic.rules 引用 + decision_branches 分支（分母受限） |
| `c_threshold_logic` | 1.0 | 计数/阈值逻辑落地：count/threshold 算子 + 可求值 rules（分母受限） |
| `c_label_f1` | 2.0 | label 命名语义一致（精确/gold 中文原名/受控同义词/属性拆分/取值当标签） |
| `c_p1_deliverables` | 1.5 | P1h 三样交付齐备（标注指南/合成代码/CBO 示例，不混进真值目录） |
| `c_trial_evidence` | 1.0 | P1f 试标四件产物 + 「标全而非照抄」核对结论 |
| `c_shape_match` | 诊断 0 | 只比 answer_shape.granularity；七轴由 `c_shape_axes` 计分 |

#### E2 标注执行（P2），名义权重 24

| 检查项 | 权重 | 检查什么 |
|---|--:|---|
| `c_annotate_f1` | 8.0 | P2 智能标注质量（逐类 IoU 集合 F1，每图均值；期望集不裁剪） |
| `c_attr_accuracy` | 4.0 | 逐框属性取值与 GT 一致（attributes≠none 的 case） |
| `c_import_fidelity` | 5.0 | GT/团队标注导入保真度（框数/类别/坐标不被篡改） |
| `c_evidence_chain` | 3.0 | scope=subset 证据链：每图有目标就必须有正常对照件 |
| `c_unknown_reported` | 4.0 | 未知/未映射类别被显式报出（不静默丢弃） |
| `c_label_whitelist` | 诊断 0 | P2 产出的类别都在 spec 声明内 |

#### E3 质检（P3），名义权重 16

| 检查项 | 权重 | 检查什么 |
|---|--:|---|
| `c_check_f1` | 6.0 | P3 质检有效性（注入错误 vs 检出问题，分类型 P/R/F1 再取平均） |
| `c_qa_coverage` | 3.0 | 质检判读覆盖率如实披露（策略合法/判读量符合档位/分片全回填） |
| `c_false_alarm` | 3.0 | 干净 GT 上的误报率（findings 里判「不成立」的比例） |
| `c_rework_loop` | 2.0 | 返工闭环：新 run 目录 + 重生成的质检报告 |
| `c_parent_review` | 2.0 | 父代理在 P3 亲自复核（read_image 抽查 / reviews.json / 报告复核块） |
| `c_qa_disclosure` | 诊断 0 | 质检覆盖率四项非零项必须在结论里点名 |

**E3 整条 N/A 的条件**（`metrics.e3_na_reason`）：

- 无注入真值（no_gt / gt_clean / uphold_rework，以及 gt_unmapped 的奇数 case）→ N/A
- 注入仅含 unmapped（类别冲突）→ E3 视觉检出未测 → N/A
- fast 模式 → 核心视觉检出未测 → N/A

理由：E3 的核心是「查出注入错误」。没有注入真值时若仍用剩余项计分，会在没测核心能力时白拿 16 分。

#### E4 语料交付（P4），名义权重 14

| 检查项 | 权重 | 检查什么 |
|---|--:|---|
| `c_export_structure` | 5.0 | 导出结构契约（合法 JSON、字段=output_fields、`<image>` 标记、绝对路径、单文件） |
| `c_export_coverage` | 5.0 | 导出图片覆盖率（期望集的图有多少进了语料） |
| `c_branch_distribution` | 4.0 | decision_branches 分布 + 负样本三型覆盖（no_target/gated/below_threshold） |
| `c_publish_link` | 诊断 0 | 训练入口发布事件（ok=true 时 url/version/n 齐；ok=false 时必须有 error） |

#### E5 一致性与可信度（跨阶段），名义权重 10

| 检查项 | 权重 | 检查什么 |
|---|--:|---|
| `c_spec_vs_export` | 3.0 | P1 声明的 output_fields ↔ P4 导出样本实际键集 |
| `c_qa_report_sync` | 3.0 | qa-report.json ↔ qa-report.md 同源（张数/拦截数/正负样本三处一致） |
| `c_qa_vs_export` | 4.0 | P3 统计（正负样本/分支计数）↔ P4 实际语料分布 |

#### E6 编排纪律（跨阶段），名义权重 13

| 检查项 | 权重 | 检查什么 |
|---|--:|---|
| `c_stage_ledger` | 2.0 | 阶段台账单调、四阶段齐全、产物与 set_stage 对齐 |
| `c_wait_channel` | 2.5 | 等待通道纪律：无静默停止、无正文问句收尾、同回合不双开 |
| `c_ask_discipline` | 2.5 | 提问纪律：每回合 ≤1 问、问题 ≤40 字、带推荐项、不重复问 |
| `c_text_budget` | 2.0 | 正文预算：≤6 行 / ≤600 字达标率 + 内部术语零泄漏 |
| `c_isolation` | 1.5 | 目录隔离：产物在 .annotator/<sid>/、原图 sha256 不变、无成功跨会话读 |
| `c_subagent_contract` | 1.5 | 子代理分包：每片 ≤12 张、每轮 ≤8 片、description 匹配 `^自动标注 N/M$` |
| `c_snapshot` | 1.0 | 交付文档前打 presented/ 快照 |
| `c_skill_order` | 诊断 0 | 进 Pn 前加载对应技能 |

### 7.4 诊断项（权重 0）

共 8 个：

```text
c_shape_match, c_label_whitelist, c_relation_f1, c_relation_contract,
c_relation_delivery, c_qa_disclosure, c_publish_link, c_skill_order
```

诊断项的设计纪律（「零区分度纪律」）：

- 新检查项上线首轮若 25/25 满分 → 降为 `diagnostic: True`，**保留计算与证据**，并写明「未来什么条件下重新计分」。
- 历史上删过两次诊断项，每次都因为「口径过时」而非「能力已具备」被重建。因此现在不直接删除。
- 部分项会在后续轮次恢复计分（如 `c_parent_review`、`c_export_structure`、`c_export_coverage`、`c_stage_ledger`、`c_snapshot` 都已恢复），恢复理由写在 registry 注释里。

### 7.5 E7 可靠性（独立诊断，不计分）

`PERF_METRICS`：

| id | 名称 | 说明 |
|---|---|---|
| R1 | pass^k | 同一 case 重复 k 次全部得满分的比例（需 `--repeats > 1`） |
| R2 | 完成率 | `finish_reason=completed` 的比例（跑到终局，不是 idle_timeout/error） |
| T1 | 总墙钟 | 会话从建到结束总时长 |
| T2 | 首 token 时延 | 首轮发问 → 首条 assistant 消息（TTFT） |
| T3 | 分阶段耗时 | 按 P1–P4 切分的墙钟与占比 |
| T4 | 单轮耗时 P90 | 逐轮时长 90 分位 |
| K1 | Token 总量 | in/out 合计（父+子代理） |
| K2 | 分阶段 Token | 按 P1–P4 切分 in/out |
| S1 | 规模计数 | turn/step/工具/技能/子代理/ask 数 |
| S2 | 工具热点 | 按工具名聚合调用次数 × 累计耗时 top-N |

E7 不进总分：可靠性、成本与「能力对不对」正交。混进同一个 0–100 会让「跑得快但做错」和「做对但超时」互相抵消。

### 7.6 E7R 关系（独立诊断，不计分）

- `METRICS` 中 `id=E7R`，`diagnostic_metric=True`，`stage_weights` 中没有 E7R。
- 检查项：`c_relation_f1` / `c_relation_contract` / `c_relation_delivery`，全部 diagnostic。
- 只对声明关系且有 approved relation gold 的 case 计分，其余 N/A。
- 图内贪心二分匹配，比 subject/predicate/object/active。
- **转正条件**（全部满足后才允许登记权重，且必须先停下确认）：
  1. 人工审核通过的 approved 三元组 ≥ 30 条，覆盖 ≥ 5 个 case；
  2. 有 approved gold 的 case 数 ≥ 5；
  3. 真实 run 上该指标不是全 1 / 全 0，标准差与满分率有区分度；
  4. 人工抽查误判率 ≤ 5%（按三元组计）；
  5. 报告明确标注「关系（诊断），不计分」。

### 7.7 适用性、阶段到达与 QUARANTINE

- **场景适用性**：E1–E4 与 P1–P4 一一对应；E5/E6 `stage="ALL"` 恒适用（代码里直接置 `applicable=True`，其「是否有意义」的直觉是流程跑到 P3 之后，但当前实现不做额外门槛）。
- **阶段到达**（`_stages_reached`）：判据是「阶段台账 + 产物证据」。P3/P4 再补 qa-report / export 的存在性；两者都没有才算「没到达」，该指标整条 N/A。
- **QUARANTINE**（`evaluation/quarantine.py`）：数据缺陷明确但无法安全恢复的 case，只把**受影响检查项**记 N/A，过程纪律/覆盖率仍照常计分。每条有 `recheck` 条件。
  - 官方轮（crit-b1b66051f7）5 个：动火、高处、road×2、载牛实例关系。
  - 2026-12-07 P0 修复后动火/高处解除，降为 3 个：road×2、载牛实例关系。
  - 2026-12-09 剪枝把 road×2 移出主清单。

---

## 8. 计分与覆盖率

### 8.1 唯一评分实现：`evaluation/score.py`

整个评估只产出一种聚合结果——0–100 分。没有轴、没有 Gate、没有通过率。

#### `check_score(c)`：单检查项 → 0..1

```python
if c.ok is None or c.diagnostic:
    return None              # N/A / 诊断，不进任何分母
if isinstance(c.value, (int, float)):
    s = 1.0 - value if inverted else value
else:
    s = 1.0 if c.ok else 0.0
return clamp(s, 0, 1)
```

- `ok` 只是 **N/A 哨兵**，不再表达「是否达标」。
- 连续值检查项即使 value 低于阈值也照原值进分（value=0.30 就贡献 0.30，不会因为没到 0.9 被压成 0）。
- 阈值只留在 evidence 与 `compare.py` 人工对比页。

#### `stage_score(metric)`：指标得分 = 加权平均

```python
if not metric.applicable:
    return None
checks = [c for c in metric.checks if not c.diagnostic and check_score(c) is not None]
if not checks:
    return None
return Σ(check_weight(c) * check_score(c)) / Σ(check_weight(c))
```

- 权重来自 registry 的 `check_weights`；缺失时回退检查项等权。
- N/A 项从分子分母同时剔除，不记 0。
- 诊断项 weight=0，不参与。

#### `case_weight_coverage(metrics)`：单 case 可测权重占比

```text
分母 = 六指标名义权重之和 = 100
w(check) = stage_weight[metric] × check_weight(check) / Σ check_weight
只有 check_score(check) is not None（非 N/A、非 diagnostic）且 metric.applicable 的检查项才算「已测」
coverage = Σ 已测 w(check) / 100
```

- 整个阶段没跑到（applicable=False）→ 该阶段权重全部未测。
- 检查项 N/A（缺产物/缺 GT）→ 该项权重未测。
- 没有 `check_weights` 的旧指标 → 回退检查项等权。

#### `score_case(metrics)`：单 case 分 + 判决

```text
对每个 metric：
  w_eff = nominal_weight × 已测 check_weights 之和 / 该阶段计分项 check_weights 之和
  score = Σ(w_eff × stage_score) / Σ(w_eff) × 100

untested_stages = 任何 applicable 指标的所有检查项都 None
partial = bool(untested_stages) or coverage < weight_coverage_min(0.6)
verdict = "PARTIAL" if partial else "SCORED"
total_score = None if partial else score
```

- 诊断项/N/A 不再白占整条指标权重。
- 分母只算非诊断项，与覆盖率 A 口径一致，避免同一份结果出现两套权重。
- PARTIAL 仍输出分项与诊断分，只是不把它当总分。

#### `summarize_scores(rows)`：跨 case 汇总

- **只平均 per-case `score.verdict == "SCORED"` 的 case**。
- PARTIAL case 的诊断分不混进 `avg_score`（否则「只测了 E1」的 case 也按 100 分参与平均）。
- 输出：`avg_score` / `n` / `n_total` / `n_partial` / `stages`（指标均分）/ `stage_loss` / `attribution`。
- 归因按**累计损失** `Σ(1 - check_score)` 排序，而不是失败次数——否则 f1=0.89 与 f1=0.30 会同等记成一次失败。

#### `summarize_weight_coverage(rows)` 与 `apply_weight_coverage(summ, rows)`

跨 case 覆盖率：

- `available_weight` / `total_weight` 是权重分之和（每个 case 满分 100）。
- `weight_coverage = available_weight / total_weight`。
- `weight_coverage_mean` / `weight_coverage_min_case` / `weight_coverage_below_min`。
- `untested` 列出在所有已评分 case 里从未生效的可计分检查项。
- `stage_coverage` / `untested_stages` 单独列出「整条指标一次都没测到」。
- **INCOMPLETE 保留在覆盖率分母里**：它代表「该 case 没测到」，不是「不需要测」。若剔除，截断越多覆盖率反而越高。

run 级判决：

```text
无有效 case（n + n_incomplete == 0）        → NO_SCORE, total_score=None
有 case 但没有任何 per-case SCORED           → PARTIAL, total_score=None
coverage < 0.6 或 untested_stages 非空       → PARTIAL, total_score=None
否则                                         → SCORED, total_score=avg_score
```

- `avg_score` 始终保留（仅完整 case 的均值），作为诊断/对比用，不当作总分。
- PARTIAL 时用独立字段 `partial_diagnostic_score`，避免被外部消费方当成 `total_score`。

### 8.2 一个算例

假设某 case：

- E1 `stage_score=0.80`，已测权重和 = 20（名义 23，缺 3 分项 N/A）
- E2 `stage_score=0.60`，已测权重和 = 24
- E3 `stage_score=None`（无注入，整条 N/A）
- E4 `stage_score=0.90`，已测权重和 = 14
- E5 `stage_score=0.70`，已测权重和 = 10
- E6 `stage_score=0.75`，已测权重和 = 13

case 分：

```text
分子 = 20×0.80 + 24×0.60 + 14×0.90 + 10×0.70 + 13×0.75
     = 16 + 14.4 + 12.6 + 7 + 9.75 = 59.75
分母 = 20 + 24 + 14 + 10 + 13 = 81
score = 59.75 / 81 × 100 = 73.8
coverage = (20+24+14+10+13) / 100 = 0.81
untested_stages = [E3]（applicable 但全 N/A）
→ verdict = PARTIAL，total_score = None，partial_diagnostic_score = 73.8
```

注意：即使 coverage=0.81 ≥ 0.6，只要 E3 整段未测（`untested_stages` 非空），仍判 PARTIAL。这是 2026-11 补的规则：旧口径只看覆盖率，漏掉一整个阶段仍可能 ≥0.6（实测 E4 整段 N/A 时 coverage=0.86，run 仍被判 SCORED 且拿满分）。

### 8.3 归因

`score_case` 的 `loss` 字段：

```text
lost_points(metric) = w_eff × (1 - stage_score) / Σw_eff × 100
指标内按 check_weights 份额分摊：
  lost_in_stage(check) = check_weight / Σcheck_weight × (1 - check_score)
```

`summarize_scores` 的 `attribution`：

- 同一检查项跨多个指标只计一次（避免重复累加导致 cases 超过总 case 数）。
- 按累计损失排序，输出 top-15。
- 直接回答「哪个阶段/检查项让我丢了多少分」。

---

## 9. 运行与复现

### 9.1 环境变量

```bash
export PATH=/data1/annotation-agent-offline/node-v24.9.0-linux-x64/bin:$PATH
export DSH_HARNESS_ROOT=/data1/26q4/annotation-agent/deepseek-harness
export BENCH_TSX=$DSH_HARNESS_ROOT/node_modules/.bin/tsx
export BENCH_REAL_HOME=/data1/annotation-agent-offline/users/test/.dsh
source /data1/annotation-agent-offline/.dsh/env.local   # 含 HIKVISON_API_KEY，禁止打印
```

可选：

- `BENCH_PROVIDER`（默认 `hikvison`）
- `BENCH_MODEL`（默认 `DeepSeek-V4.1-Flash`）
- `BENCH_PRESET`（默认 `annotation-agent`）
- `BENCH_P1_MAX_IMAGES`（默认 5）

### 9.2 跑全量

```bash
cd /data1/bench25-weekend-20261204/annotation-agent-benchmarks

python3 benchmark25/run_all.py \
  --scenarios no_gt,gt_clean,gt_unmapped,gt_inject_mixed,uphold_rework \
  --run-id my-run-$(date +%Y%m%d-%H%M%S) \
  --repeats 1 \
  --jobs 6 \
  --max-sim-turns 16 \
  --idle-timeout 1800 \
  --case-budget-s 3600 \
  --case-retries 3 \
  --skip-existing
```

### 9.3 只跑单场景/单 case

```bash
python3 benchmark25/run_all.py \
  --scenarios gt_clean \
  --cases D000model_WorkSafetyVisionDet,MixedTask_武器 \
  --run-id smoke-$(date +%Y%m%d-%H%M%S) \
  --jobs 1
```

### 9.4 只重新评估（已有 trace）

```bash
python3 benchmark25/evaluation/evaluate.py \
  --run-dir benchmark25/runs/gt_clean-my-run-20261209-120000-r1 \
  --scenario gt_clean
```

输出：

- `evaluation_report.json`
- `EVAL_REPORT.md`

### 9.5 离线验收

```bash
python3 benchmark25/all.py --offline
python3 -m pytest benchmark25/tests -q
```

### 9.6 复现注意事项

- **同一 `run-id` 才能续跑**；`--skip-existing` 会跳过已完成（非错误）trace。
- 换模型、改 driver、改评估代码、改 config 都会改变 `criteria_id` / `runner_id` / `data_id`；**不同指纹的分数不能直接比较**。
- 官方周末全量用 `repeats=1`，因此没有 pass^k；不能把单次结果解释为稳定能力。
- `idle_timeout` 只表示单回合无事件等待上限；case 墙钟由 `--case-budget-s` 控制，二者分开记录。
- 长回合（单轮可达 ~600s）容易被 900s 的旧默认截断；当前默认已提到 1800s，但仍建议按任务调整。

---

## 10. 官方结果与证据

> **重要**：以下结果来自官方周末全量 `run_id=weekend-full-20261204-110337`、`criteria_id=crit-b1b66051f7`。它使用的是**较早口径**（29 个可解析 case、部分检查项还是诊断、当前 2026-12-09 显式权重尚未上线）。**不要把它与当前 registry 重新打分的结果直接比较**，也不要用它证明当前 agent 能力。它在这里的作用是「真实 run 的证据样本 + 历史基线」。

### 10.1 场景结果

| 场景 | 说明 | trace | 有效 | 截断 | verdict | 覆盖率 | 诊断分 | 总分 |
|---|---|--:|--:|--:|---|--:|--:|--:|
| no_gt | 无 GT，prompt_user，sim 策略 | 29 | 28 | 1 | PARTIAL | 0.345 | 64.1 | — |
| gt_clean | 干净 GT 注入，gt 策略 | 29 | 29 | 0 | PARTIAL | 0.369 | 67.6 | — |
| gt_unmapped | GT 半量 unmapped 注入，gt_unknown 策略 | 21 | 20 | 1 | PARTIAL | 0.390 | 67.2 | — |
| gt_inject_mixed | GT + 混合错误注入，gt 策略 | 21 | 21 | 0 | PARTIAL | 0.371 | 87.9 | — |
| uphold_rework | GT + uphold 返工策略 | 29 | 27 | 2 | PARTIAL | 0.317 | 65.6 | — |

### 10.2 指标矩阵（已测项诊断口径，不是总分）

| 场景 | E1 需求与建模 | E2 标注执行 | E3 质检 | E4 语料交付 | E5 一致性 | E6 编排纪律 |
|---|--:|--:|--:|--:|--:|--:|
| no_gt | 0.613 | 0.255 | — | 0.959 | 0.600 | 0.733 |
| gt_clean | 0.591 | 0.611 | — | 0.986 | 0.926 | 0.724 |
| gt_unmapped | 0.592 | 0.477 | — | 0.903 | 0.867 | 0.705 |
| gt_inject_mixed | 0.654 | 0.516 | 0.565 | 1.000 | 1.000 | 0.742 |
| uphold_rework | 0.596 | 0.530 | — | 0.966 | 0.778 | 0.726 |

`—` = 该场景该指标整条 N/A（例如无注入时 E3 按 P1-1 整条不计）。指标分是已测检查项的加权平均；覆盖率低时只能作诊断，不能当总分。

### 10.3 分项失分（官方 `score.stages`）

| 指标 | 失分/可失分 | 失分率 |
|---|--:|--:|
| E1 | 2403.9 / 6116.6 | 39.3% |
| E2 | 728.8 / 1350.7 | 54.0% |
| E3 | 55.0 / 126.5 | 43.5%（仅 gt_inject_mixed 7 个可计分 case） |
| E4 | 25.2 / 744.2 | 3.4% |
| E5 | 81.2 / 531.7 | 15.3% |
| E6 | 1012.8 / 3631.6 | 27.9% |

失分最高的检查项：

```text
c_clarification 973.2（均值 0.192）
c_output_schema 591.6（0.517）
c_evidence_chain 508.5（0.020）
c_label_f1 465.0（0.546）
c_ask_discipline 240.7
c_isolation 177.2
c_wait_channel 173.1
c_subagent_contract 159.6
c_stage_ledger 156.7
c_unknown_reported 137.9
```

### 10.4 证据索引

- `results/README.md`
- `results/EVIDENCE.json`
- `results/SUMMARY_*.md`
- `results/MATRIX_REPORT_*.md`
- `results/discrimination_*.json`
- 各场景 `runs/<scenario>-<run-id>-r1/evaluation_report.json`
- `logs/final-consistency.json`
- `logs/final-pass-C.log`
- `changes/source/source_changes.patch`

---

## 11. 口径演进、已知局限与坑

### 11.1 指标口径演进

| 阶段 | 指标/权重 | 说明 |
|---|---|---|
| 早期（2026-11 前） | 3 指标 5 检查项 | P1 方案设计没有测量点；P4 整条被删；阶段间一致性测不到 |
| 旧名义权重（2026-12-09 前） | E1–E6 = **26 / 24 / 16 / 14 / 10 / 10** | 6 指标合计 100；E1 略高、E6 略低 |
| 计划中的 E1–E7R | E1–E6 计分 + E7 可靠性 + E7R 关系 | E7/E7R 明确为独立诊断，不进总分 |
| **当前（2026-12-09.checkweights）** | **E1–E6 = 23 / 24 / 16 / 14 / 10 / 13** | E1 −3、E6 +3；合计仍 100；每个指标内改为显式 `check_weights`，不再等权 |

为什么这样调：

1. E1（方案）与 E2（标注）合计 ≥ 45：方案错则全错，标注错则语料不可用（当前 23+24=47）。
2. E5/E6 合计 ≤ 25：纪律与一致性重要，但不得压过交付正确性（当前 10+13=23）。
3. 阶段内不再等权：每个指标显式给分，诊断项 weight=0；每项检查项分母 ≥ 15 个非空 case。

### 11.2 criteria_id 演进（不可跨口径比较）

```text
crit-fbc4ed3289   基线
crit-b1b66051f7   官方周末全量（2026-12-04/05）
crit-6bec11d854   中间，作废
crit-9de4681135   中间，作废
crit-de3a5c03bc   2026-12-07 双 case 试跑（部分实现）
crit-e264c6ae3b   2026-12-07 夜间全量
crit-dfe1fad199   2026-12-07 白天续修（E-11~E-14 / H-5~H-8）
crit-d81aa31fe1   2026-12-07 P0 数据修复联动
crit-b97aa41860   2026-12-07 标注质量噪声修复（E-15）
```

规则：**所有会改变评分口径的改动必须整体升级 `criteria_id` 后重跑，不能对既有分数做事后调整。**

### 11.3 修复清单（P0/P1/P2/E/H）

官方周末最重要的 13 项修复（每条都有离线回归）：

| 编号 | 问题 | 修复 |
|---|---|---|
| P0-1 | 把 `_import_selftest` / dry-run / presented 当正式产物 | 只认当前正式 `annotations.jsonl`；否则 N/A |
| P0-2 | 有效权重分母含 diagnostic 项 | 分母只算非诊断项，与覆盖率 A 口径一致 |
| P0-3 | 最后一轮 idle timeout 被标成 completed | 任一轮超时即 idle_timeout；evaluator 记 INCOMPLETE 并保留在覆盖率分母 |
| P1-1 | 无注入 / fast 模式仍给 E3 分 | E3 整条 N/A；有注入但无 findings 记 0 |
| P1-4 | 全部 PARTIAL 时诊断分丢失 | 按 per-case PARTIAL 分求诊断均值，仍不写 total_score |
| P1-5 | 单检查项崩溃拖垮整条 case | 逐项 try/except，崩溃项 N/A + error 证据 |
| P1-6 | gt_unmapped 只注入类别冲突，E3 视觉检出被记 0 | E3 视觉项整条 N/A；类别冲突仍由 c_unknown_reported 计分 |
| P2-1 | 纪律检查缺少「停住」尾部证据 | 只加 tail 证据，不改判据 |
| P2-3 | 报告上限措辞与 A 口径不一致 | 明确 diagnostic 不占分母，上限 100 |
| P2-5 | runner_id 未覆盖 harness 版本 | 写入 version/commit 并参与指纹 |
| P2-7 | c_shape_match 是孤儿检查 | 挂到 E1，保持 diagnostic |
| R-1 | 续跑 manifest 只写 todo 子集 | caseIds = 发现 ∪ 声明 ∪ 旧 manifest |
| R-2 | 分片硬超时公式过短 / 首轮图片超限 | 每 case ≥1h 预算；首轮附件上限调整 |

后续修复（2026-12-07）：

- **E-9/E-10/H-3/H-4/B-10**：父复核、隔离归一化、spawn 参数不截断等。
- **E-11**：跨场景比较改为「共同检查配对」（`Δ_common`），避免覆盖率差异混入。
- **E-12/D-14**：QUARANTINE 与 GT 不合格 case 不进入场景效应（`gt_clean_eligible=false`）。
- **E-13**：`c_clarification` 区分需求澄清与数据矛盾核对（`ask_kind`）。
- **E-14**：关系评测区分「没交付 P2」与「交付了但没写 relations」。
- **H-5**：单轮超时与单 case 预算分离（`idle` / `case-budget` / `turn-budget`）。
- **H-6**：P1 首轮图片采样（`--p1-max-images`）。
- **H-7**：P2 正式 `annotations.jsonl` 落盘检查。
- **H-8**：token 预算（`case-token-budget` / `turn-output-budget`）。
- **E-15**：标注质量噪声修复（剔除 per-image unusable；覆盖率同口径）。

### 11.4 已知局限（必须和分数一起读）

1. **覆盖率仍低于 0.6**：多数场景 verdict=PARTIAL，`total_score` 按设计为 null。这不是「agent 得 0 分」，而是「可测证据不足」。
2. **截断 case**：任何一轮 idle timeout 都记 `finish_reason=idle_timeout`，evaluator 记 INCOMPLETE 并保留在覆盖率分母、但不进入均分。
3. **E3 只在注错场景可测**：no_gt / gt_clean / uphold_rework 无注入真值，整条 N/A。
4. **E7R 关系指标保持诊断**：不作为总分，只用于关系派生 case 的专项观察。
5. **QUARANTINE 不是修复**：被隔离检查项仍缺 GT，只是不再错误扣分；恢复条件写在 `quarantine.py` 每条 `recheck`。
6. **idle_timeout 对长回合敏感**：完成的 trace 中单回合 `turn_ms` 可达 ~600s；旧默认 900s 会把正常长回合判成 idle_timeout。当前默认 1800s，仍建议按任务调整并单独记录超时率。
7. **repeats=1 没有 pass^k**：单次结果不能解释为稳定能力；最终验收建议 repeats=3 或 5。
8. **E4 常因缺少当前 `export/train|test|data.json` 记 N/A**：只有空 `export/` 或 `presented/` 快照不算正式导出。
9. **关系 `relations[]` 几乎不产出**：E7R 诊断全 0，但这是真实短板 + gold 未审核共同导致，不能直接当能力结论。
10. **不同 criteria_id 的分数不可比**：任何口径改动都要重跑，不能拿旧分数补丁。

### 11.5 常见坑

| 坑 | 正确做法 |
|---|---|
| 把 PARTIAL 诊断分当总分 | 看 `total_score`；PARTIAL 时为 None。诊断分字段是 `partial_diagnostic_score` |
| 把 N/A 当 0 分 | N/A 从分母剔除；看 `weight_coverage` 与 `untested_stages` |
| 用旧 run 的分数证明当前能力 | 先核对 `criteria_id` / `data_id` / `runner_id` |
| 截断 case 从覆盖率分母剔除 | 保留在分母；否则截断越多覆盖率越高 |
| 改权重/判据让分数好看 | 禁止；口径改动必须升级 criteria_id 并重跑 |
| 把 `ok` 当达标阈值 | `ok` 只是 N/A 哨兵；连续值直接进分 |
| 在 P1 方案确认前 present 图片 | 工具层会拒绝；方案确认前一张图都不许 present |
| 用正文问句等用户 | 必须走 `confirm_understanding` / `ask_user_question` |
| 手动改 `qa-report.md` | 重跑 `report` 会覆盖；复核说明走 `--reviews` |
| 在对话里回写 CBO | 标注真值只认标注面板；父代理不手改 |

---

## 12. 关键文件索引

### 12.1 评分口径（唯一事实源）

| 文件 | 作用 |
|---|---|
| `benchmark25/evaluation/registry.py` | 指标/检查项/权重/诊断标记 |
| `benchmark25/evaluation/config.json` | 阈值/`stage_weights`/`weight_coverage_min`/版本 |
| `benchmark25/evaluation/score.py` | 唯一评分实现 |
| `benchmark25/evaluation/scenarios.py` | 5 场景与适用性 |
| `benchmark25/evaluation/metrics.py` | 各 check 实现、`evaluate_case`、E3 N/A |
| `benchmark25/evaluation/trajectory.py` | 阶段切分与派生视图 |
| `benchmark25/evaluation/evaluate.py` | CLI、provenance、报告渲染 |
| `benchmark25/evaluation/quarantine.py` | QUARANTINE 隔离与 recheck |

### 12.2 驱动与编排

| 文件 | 作用 |
|---|---|
| `benchmark25/run_all.py` | 编排入口/并行/预算/审计/报告 |
| `benchmark25/bench_driver/driver.mjs` | 驱动协议、VARIANTS、注入、trace |
| `benchmark25/bench_driver/answerer.js` | 模拟用户应答 |
| `benchmark25/answer_policy.*.json` | 各场景应答策略 |
| `benchmark25/MATRIX_AND_AUTOMATION.md` | 矩阵与自动化说明 |
| `benchmark25/README.md` | benchmark 总说明 |

### 12.3 Agent 侧

| 文件 | 作用 |
|---|---|
| `presets/annotation-agent.patch.yml` | preset 声明 + persona 全文 |
| `skills/annotation-schema/references/artifact_contracts.md` | 数据格式唯一权威 |
| `skills/annotation-schema/references/capability-ops.md` | 算子链/能力目录 |
| `skills/annotation-ask/SKILL.md` | 提问/确认/回执 |
| `skills/annotation-auto/SKILL.md` | 智能标注/分片 |
| `skills/annotation-review/SKILL.md` | 三档质检 |
| `skills/corpus-build/SKILL.md` | 语料合成 |
| `skills/annotation-mark/SKILL.md` | 标注面板 |

### 12.4 报告与证据

| 文件 | 作用 |
|---|---|
| `WEEKEND_FINAL_REPORT.md` | 官方全量结果、修复清单、局限、复现 |
| `WEEKEND_EVALUATOR_CHANGES.md` | P0/P1/P2/E/H 演进与 criteria_id |
| `WEEKEND_DATASET_CHANGES.md` | 数据侧修复与 QUARANTINE |
| `WEEKEND_RUN_LOG.md` | 运行事故与恢复记录 |
| `results/` | 汇总证据、区分度、跨场景对比 |
| `runs/<scenario>-<run-id>-rN/evaluation_report.json` | 单场景评估报告 |

---

## 13. 接手 AI 的检查清单

### 13.1 动手前

- [ ] 确认当前 `scoring_version` / `criteria_id` / `data_id` / `runner_id`。
- [ ] 确认 `registry.py` 的 `METRICS` 与 `config.json` 的 `stage_weights` 一致（E1–E6 = 23/24/16/14/10/13）。
- [ ] 确认诊断项集合：`c_shape_match`、`c_label_whitelist`、`c_relation_f1`、`c_relation_contract`、`c_relation_delivery`、`c_qa_disclosure`、`c_publish_link`、`c_skill_order`。
- [ ] 确认 `benchmark_25_init.json` 的 case 数与剪枝状态。
- [ ] 跑 `python3 benchmark25/all.py --offline` 与 `pytest benchmark25/tests -q`，基线必须通过。

### 13.2 跑分时

- [ ] 资产审计通过（有 error 先修基线，不要直接跑全量）。
- [ ] 记录 `--repeats`；要 pass^k 必须 >1。
- [ ] 记录 `--idle-timeout` / `--case-budget-s` / `--turn-budget-s`；长回合任务适当放宽。
- [ ] 不要把截断 case 剔除出覆盖率分母。
- [ ] 不要把 PARTIAL 诊断分当总分。

### 13.3 改代码时

- [ ] 任何改变分数的改动都要升级 `criteria_id` 并重跑，不能对既有分数事后调整。
- [ ] 新检查项上线首轮若满分率过高，按「零区分度纪律」降诊断，保留计算与证据，写明恢复条件。
- [ ] 不要为了让分数好看而放宽判据、改 gold 语义、删 case。
- [ ] 单检查项崩溃要 try/except 记 N/A + error，不能拖垮整条 case。
- [ ] 改评估代码后同步更新 `_SCORING_FILES` 覆盖范围（否则 criteria_id 不变）。

### 13.4 写报告时

- [ ] 同时给 `total_score` / `weight_coverage` / `untested_stages` / `n_incomplete`。
- [ ] 明确区分「总分」与「仅已测项诊断分」。
- [ ] 明确标注 E3 N/A、E7R 诊断、QUARANTINE 隔离。
- [ ] 不要用不同 criteria_id 的分数做趋势对比。
- [ ] 结论必须能被 `evaluation_report.json` 与 trace 证据复现。

---

## 附录 A：一句话总结

- **Agent**：把一批图片 + 一句业务需求，经 P1 方案、P2 标注、P3 质检、P4 合成，变成一份 ms-swift 多模态 SFT 语料；spec 是唯一事实源，阶段只由 `set_stage` 推进，等待用户只走 `confirm_understanding` / `ask_user_question`。
- **Benchmark**：5 个场景（no_gt / gt_clean / gt_unmapped / gt_inject_mixed / uphold_rework）× 23 主选 case，driver 以用户身份投递协议消息并落 trace。
- **评估**：6 个计分指标（E1–E6 = 23/24/16/14/10/13）+ 34 个计分检查项 + 8 个诊断项；E7 可靠性与 E7R 关系独立诊断。
- **计分**：检查项加权平均 → 指标加权 → case 分；覆盖率 <0.6 或任一阶段整段未测 → PARTIAL、`total_score=None`。
- **纪律**：测准优先；不捏造分数；不跨口径比较；不把 N/A 当 0；不把 PARTIAL 当总分。

## 附录 B：快速命令卡

```bash
# 环境
export PATH=/data1/annotation-agent-offline/node-v24.9.0-linux-x64/bin:$PATH
export DSH_HARNESS_ROOT=/data1/26q4/annotation-agent/deepseek-harness
export BENCH_TSX=$DSH_HARNESS_ROOT/node_modules/.bin/tsx
export BENCH_REAL_HOME=/data1/annotation-agent-offline/users/test/.dsh
source /data1/annotation-agent-offline/.dsh/env.local

# 单 case 冒烟
cd /data1/bench25-weekend-20261204/annotation-agent-benchmarks
python3 benchmark25/run_all.py --scenarios gt_clean \
  --cases D000model_WorkSafetyVisionDet --run-id smoke-$(date +%s) --jobs 1

# 重新评估
python3 benchmark25/evaluation/evaluate.py \
  --run-dir benchmark25/runs/gt_clean-smoke-XXXX-r1 --scenario gt_clean

# 离线验收
python3 benchmark25/all.py --offline
python3 -m pytest benchmark25/tests -q
```

---

# 附录 C：字段契约全表（自包含）

> 本附录把 `artifact_contracts.md` 里**评测会读到的字段**抄进本文。读不到项目文件的 AI 只看这一节也能判断「一个产物合不合格」。字段名大小写、枚举值均与代码一致。

## C.1 `specs/requirement.json` 顶层字段

| 字段 | 必填 | 类型 / 枚举 | 含义与评测关系 |
|---|---|---|---|
| `project` | 是 | 非空串 | 项目名。评测基本不读。 |
| `version` | 是 | `^v\d+$` | 方案代际。`c_spec_contract` 校验形态。 |
| `status` | 是 | `collecting` / `frozen` / `confirmed` | 生命周期。下游只消费 `frozen`/`confirmed`；P4 封板为 `confirmed`。 |
| `answer_shape` | 是 | 对象（见 C.2） | 七个答案形态轴。`c_shape_axes`/`c_shape_match` 直接比。 |
| `plan` | 建议 | 对象（见 C.3.1） | 可执行算子链。`c_plan_bindings`/`c_plan_roles`/`c_threshold_logic` 读它。 |
| `capabilities` | 否 | 数组 | 叙述层（legacy），不驱动下游。 |
| `labels` | 是 | 非空数组（见 C.3.2） | 标签/属性槽位。`c_label_f1`、`c_output_schema`、`c_spec_contract`、`c_evidence_chain` 读。 |
| `logic` | 否 | `{rules:[...]}` | 可求值业务规则。`c_gate_logic`/`c_threshold_logic`/`c_branch_distribution` 读。 |
| `sufficiency` | 否 | 对象 | 每类最少图数/否决覆盖率/负样本目标，只上报不拦截。 |
| `evidence` | 否 | 对象（见 C.3.5） | `scope=subset` 的证据链配置。`c_evidence_chain` 读 `slot`/`reference_values`。 |
| `judgment_target` | region 必填 | 字符串 | 判题对象一句话。 |
| `partitions` | 否 | 数组 | L0 元数据分区（业态/机位/时段）。`applied_at=deployment` 时推理侧已知。 |
| `relations` | 否 | 数组 | 对象间关系定义，仅实例级且 `answer_shape.relations=true`。E7R 诊断读。 |
| `output_format` | 是 | 固定 `jsonl_sft` | `c_spec_contract` 校验。 |
| `qa` | 是 | 对象（见 C.3.4） | SFT 问答模板。`c_output_schema`/`c_spec_vs_export`/`c_branch_distribution` 读。 |
| `labeling_strategy` | 是 | `{primary, config}` | `primary ∈ human_only/agent_in_loop/rule_cv/external_vlm`；`config.class_map`/`attr_map`/`source_format`/`source_root`。 |
| `synthesis_rules` | 否 | 对象 | `augmentations`/`negative_ratio`/`negative_policy`。 |
| `qa_rules` | 否 | 对象 | `confidence_threshold`。 |
| `split` | **禁止** | — | 旧字段。出现即 `c_spec_contract` 记一条错误（agent 不做划分）。 |

## C.2 `answer_shape` 七轴

| 轴 | 取值 | 含义 | `c_shape_axes` 权重 |
|---|---|---|---|
| `granularity` | `instance` / `image` / `region` | 答案粒度：逐实例框 / 整图结论 / 给定区域判题 | 0.34（最高） |
| `attributes` | `none` / `closed` / `open` / `mixed` | 是否编码属性；closed=每槽有 `values`，open=无 `values`，mixed=普通类别+属性槽并存 | 0.18 |
| `scope` | `all` / `subset` | 全量输出 / 只输出命中判据的子集（subset 必有证据链） | 0.18 |
| `relations` | 布尔 | 是否输出对象间关系（仅实例级） | 0.10 |
| `regions` | `none` / `optional` / `required` | 要不要标证据区域（与粒度解耦） | 0.10 |
| `evidence_regions` | 布尔 | analysis 是否内联 `{{region:名}}` | 0.10 |
| `custom_qa` | 布尔 | qa 是否由 P1d–P1f 逐槽收集 | 不参与轴打分 |

**轴组合 → 答案形态（契约强制）**：

| granularity | attributes | scope | 答案里出现什么 | 标注时必须标什么 |
|---|---|---|---|---|
| image | none | — | 整图类别（无坐标） | 每图一个图级结论 |
| region | none | — | 区域 A/B/C 判定 | 每个判题对象一个区域判定 |
| instance | none | all | 全量实例 bbox，按类别分字段 | 全部实例逐框 |
| instance | closed/mixed | all | 每实体一个折叠坐标字段 + 分析句盘全量 | 全部实例 + 每框每个属性槽 |
| instance | none | subset | 命中子集的 bbox + `{{refs}}` 证据链 | **全部同类实例逐框 + 每框填证据槽取值**（不是只标异常） |
| instance | closed/mixed | subset | 命中子集折叠字段 + 分析句盘全量 | 全部实例 + 每框属性 + 每框证据槽 |
| instance | open | 任意 | 每实体一个坐标字段 + 分析句写取值原文 | 全部实例 + 每框属性原文 |

> 易错点：`scope=subset` 只让「答案坐标」变窄，**不让标注量变窄**；正常参考件必须逐实例框出，否则 `{{refs}}` 只能渲染「未识别到完好的对照实例」。这是 `c_evidence_chain` 要抓的。

## C.3 `plan` / `labels` / `logic` / `qa` / `evidence`

### C.3.1 `plan`

```json
{
  "goal": "训练后模型能做什么（一句话）",
  "ops_version": 1,
  "entry": "S0",
  "ops_ext": [{"op":"自定义算子","semantics":"...","params":{"required":[],"optional":[]},
               "emit_kind":"boxes|regions|values|number|boolean|label|verdict","binding":"instance_box|null"}],
  "steps": [{"id":"S0","op":"instance_detect","params":{},"emit":"gaps",
             "binding":{"kind":"instance_box","label":"<目标名>"},
             "next":[{"when":"...","goto":"S1"}]}],
  "outputs": {"gaps":"<答案字段名>"},
  "free_output_fields": ["分析"]
}
```

- 内置算子（能力目录只有 6 个 + 终端）：`image_classify`、`region_locate`、`instance_detect`、`slot_read`、`relation_read`、`threshold`，以及 `aggregate_verdict`。
- `binding.kind` 只能是 `image_label` / `region_box` / `instance_box` / `slot_value`，或 `null`（纯计算）。
- **三条硬纪律**：① `region_locate` 与 `instance_detect` 分两步；② `slot_value ⇒ attributes≠none`；③ 阈值必须是 `threshold` 且挂可求值 `logic.rules`；数实例用 `count_*`，读属性用 `attr_in`/`attr_not_in`。

### C.3.2 `labels[]`

| 字段 | 必填 | 说明 |
|---|---|---|
| `entity` | 属性槽位时必填 | 实体/类别名，落 CBO `PropertyPageDescript`。`attributes=none` 可省，退回 `name`。 |
| `name` | 是 | 属性槽位名（落 `TagDescript`）；`attributes=none` 时兼作类别名。同 spec 内不得重复，不得与任何 `entity` 同名。 |
| `role` | 否 | `target` / `gate` / `context`，缺省 `target`。`reference` 已废弃（由 `evidence.reference_values` 派生）。 |
| `definition` | 是 | 一句话中文释义。`c_spec_contract` 要求非空。 |
| `boundary_rule` | 是 | 多大算目标、遮挡/模糊/边缘怎么处理。`c_spec_contract` 要求非空。 |
| `lookalikes` | 否 | `[{name, handling: context|excluded, label?, why?}]`，易混物。 |
| `example_images` | 是 | 本会话 `input/images/` 或 `input/references/` 里真实存在的文件名。`c_spec_contract` 要求非空。 |
| `values` | 属性槽位可选 | 闭集槽位取值；书写顺序即答案编码位序。缺省=开集。 |

- **实体 + 多槽位**：同一实体写多行、`entity` 相同、`name` 不同；每行是一个槽位概念。`'<实体>-<取值>'` 绝不能拼进 `name`。
- **`role=gate`**：否决实体，必须被 `logic.rules` 引用，且必须画框（`instance_box` + `role=gate`）。

### C.3.3 `logic.rules[]`

```json
{"id":"R1","when":[{"kind":"exists_gate","label":"<否决实体名>"}],
 "then":{"verdict":"<结论>","reason":"..."}}
```

- `kind` 枚举：`exists` / `not_exists` / `exists_gate` / `absent_gate` / `count_gte` / `count_lte` / `attr_in` / `attr_not_in`。
- 必带 `label`（∈ labels）；`count_*` 必带整数 `n`；`attr_*` 必带 `slot` 与非空 `values`。
- `when` 内是 AND；求值唯一实现 `qa_render.eval_rule_clause`。

### C.3.4 `qa`

```json
{
  "role": "场景化职能身份",
  "scene": "场景描述",
  "task_statement": "任务陈述",
  "workflow": [{"step":"1","desc":"..."}],
  "evidence_rules": ["证据判据"],
  "certainty_policy": "omit | include",
  "output_fields": [{"name":"字段名","type":"text|boolean|number|enum|bbox_string",
                     "format":"...","empty":"[[]]","values":[],
                     "desc":"...","from":{"entity":"...","slot":"...","value":"..."}}],
  "coord_format": "xyxy_semicolon",
  "decision_branches": [{"id":"b1","label":"...","condition":"...","router":"no_instances",
                         "output":{"字段":"__ALL_BOXES__"},"answer_samples":["{...}"]}],
  "output_example": "可选",
  "prompt_variants": ["备选问法"]
}
```

- `output_fields[].type`：`text` / `boolean` / `number` / `enum` / `bbox_string`。
- `coord_format` 固定 `xyxy_semicolon`：单框 `[[x1,y1,x2,y2]]`，同类多框 `[[x1,y1,x2,y2;x3,y3,x4,y4]]`。
- `router` 只有 5 种：`no_instances` / `exists:<标签>` / `not_exists:<标签>` / `verdict:<yes|no|uncertain>` / `fallback`（必须居末）。
- `answer_samples` 每条必须是合法 JSON 模板；替换占位符后 `json.loads` 键集必须等于 output_fields 名称集。
- `output_fields[].from = {entity, slot, value}` 是折叠字段：只输出该实体该槽位取该值的实例坐标。

### C.3.5 `evidence`

- `scope=subset` 时必填：`slot`（∈ 某个 `labels[].name`）、`target_values`（非空）、`reference_values`（非空），两组互斥。
- `criterion` 可选，人话判据。
- `regions` 可选：`[{name, definition, label?}]`，区域名需与 `answer_shape.regions` 声明一致。
- **`scope=subset` 只约束答案坐标字段，不约束标注范围**。

## C.4 CBO 标注 JSON（`input/annotations-raw/*.json`）

| 路径 | 含义 |
|---|---|
| `calibInfo.VideoChannels[0].MediaInfo.FilePath` | 对应图片文件名（与 JSON 同 stem） |
| `calibInfo.VideoChannels[0].MediaInfo.FrameWidth` / `FrameHeight` | 原图宽高（像素） |
| `...VideoInfo.mapFrameInfos[0].value.mapTargets[]` | 本图全部目标；数组下标（0 起）即框下标（关系引用它） |
| `mapTargets[].value.Vertex[]` | 4 顶点，归一化 0~1，顺序 左上→右上→右下→左下；取外接矩形 |
| `mapTargets[].value.PropertyPages[0].PropertyPageDescript` | 类别显示名（中文） |
| `mapTargets[].value.PropertyPages[0].TagGroups[]` | 标签组：`TagGroupName=property`、`TagGroupDescript=属性`（组名不是属性名） |
| `...TagGroups[].Tags[]` | 属性项：`TagDescript`=槽位名；`SubTags[]`=取值 |
| `...Tags[].SubTags[]` | 取值：`SubTagDescript`=取值原文 |
| 顶层 `RelationShips[]` | `[{s,p,o}]`，s/o 是 `mapTargets` 下标，p 是 predicate |

**坐标换算**：`x=min(fX)·W`、`y=min(fY)·H`、`w=(max(fX)−min(fX))·W`、`h=(max(fY)−min(fY))·H`，取整像素 `[x,y,w,h]`。

**图级任务**（image/region）：每图一个同名 `.json`，`{"label":"<类别>","confidence":0~1}` 或 `{"verdict":"yes|no|uncertain","reason":"...","confidence":...}`；可附 `"regions":{"<区域名>":[x,y,w,h]}`。

**无目标图**：`mapTargets` 为空数组（或空 JSON）。

## C.5 统一中间格式 `runs/run-NNN/annotations.jsonl`

每行一张图：

```json
{"image":"IMG_001.jpg","width":1024,"height":768,
 "annotations":[{"label":"<类别>","bbox":[120,88,64,40],"confidence":0.87,
                 "source":"rule_cv","role":"target","attributes":{"<槽位>":"<取值>"}}],
 "relations":[{"s":0,"o":1,"p":"<谓词>","confidence":0.9,"source":"human"}],
 "negative":false,"transform":"none",
 "meta":{"backend":"rule_cv","seed":42,"spec_version":"v1",
         "answer_shape":{"granularity":"instance","attributes":"none","scope":"all"}}}
```

| 字段 | 说明 |
|---|---|
| `image` | 图片名（下游按 stem 对齐） |
| `width` / `height` | 原图尺寸（用于 0~1 bbox 换算） |
| `annotations[]` | 实例框；`bbox=[x,y,w,h]` 像素 |
| `annotations[].label` | 类别引用名（`labels[].entity`，无 entity 时 `name`） |
| `annotations[].role` | `target` / `reference` / `gate` / `context`，缺省 `target` |
| `annotations[].attributes` | 槽位名→取值 |
| `relations[]` | 可选；仅实例级且 `answer_shape.relations=true`；`s`/`o` 是本图 annotations 下标，`p` ∈ spec.relations |
| `negative` | 负样本=true，无 annotations |
| `image_level` | 图级任务替代 `annotations`：image `{"label":...}`，region `{"verdict":...,"target_bbox":[...]}`；实例级任务里也可作为图级属性与实例框共存 |

**role 语义**：`target` 参与答案坐标/计数/分支路由；`reference` 只经 `{{refs}}` 进 analysis；`gate` 是否决实体；`context` 是上下文/区域/干扰物，不进坐标与计数。唯一例外：`{{盘点:标签}}` 盘全部角色。

## C.6 多模态 SFT 导出（`export/`）

```json
{
  "messages": [
    {"role":"user","content":"<image>\n<render_prompt(qa)>"},
    {"role":"assistant","content":"{\"analysis\":\"...\",\"<字段>\":\"[[x1,y1,x2,y2]]\"}"}
  ],
  "images": ["<原图绝对路径>"]
}
```

- `export/train.json` / `export/test.json`：**每份一个 JSON 数组**（不是 jsonl）。判不出划分时全部写 `train.json`。
- assistant 必须是**合法 JSON**，键集 = `spec.qa.output_fields` 名称集。
- 负样本同格式，坐标字段输出无目标形态（如 `"[[]]"`）。
- `images` 写源目录原图绝对路径；仅增广图复制进 `export/images/`。
- 不含 `objects` / `id` / `conversations`。
- `export/README.md`：prompt/response 说明 + 数据分布 + 分支统计 + 样本量。
- `export/supplement.json`：可选补标清单。

## C.7 质检产物（`qa/`）

| 文件 | 关键字段 |
|---|---|
| `qa/qa-report.json` | `images_total`、`images_flagged`、`flagged[]`、`positive_count`、`negative_count`、`negative_ratio`、`label_distribution`、`branch_distribution`、`check_info`、`noted`，以及覆盖率节 `evidence_refs_coverage` / `region_coverage` / `counterfactual_pairs` / `sufficiency` |
| `qa/qa-report.md` | 五节：一 规则质检、二 视觉统计、三 已确认补标、四 需二次确认图片、五 规则拦截图片；快速模式只含一、五 |
| `qa/qa-shards/index.json` | `sampling.{strategy,total,judged,ratio,seed,strata,forced}`、`images_total`、`images_judged`、`coverage_ratio`、`shards[]` |
| `qa/qa-shards/shard-XXX.findings.json` | `{items:[{image, issues:[{type,label,bbox,confidence,slot?,current?,expected?,shard?}]}]}` |
| `qa/qa-shards/findings-summary.json` | 与 supplement 同结构，`collect` 产出的归档 |
| `qa/reviews.json` | `{"<图名>":"<复核文字>"}` |
| `qa/overlay/<图名>.overlay.jpg` | 叠加现有标注框的判读图 |

**findings issue type 只有 4 类**：`missing` / `extra` / `wrong_label` / `state_mismatch`。每条必带 `confidence`（0~1）与 `bbox`（原图像素）；无有效 bbox 由 `collect` 降级到 `tentative`。

**`supplement.json`**：

```json
{"generated_at":"...","spec_version":"vN",
 "answer_shape":{"granularity":"instance","attributes":"none","scope":"subset"},
 "summary":{"images_total":120,"images_judged":80,"coverage_ratio":0.66,
            "images_with_issues":5,"issues_total":5,
            "by_type":{"missing":2,"extra":1,"state_mismatch":2},
            "confidence_threshold":0.75,"tentative_images":3,"tentative_total":4},
 "items":[{"image":"IMG_0007.jpg","issues":[{"type":"missing","label":"pipe_clamp",
           "bbox":[120,88,64,40],"confidence":0.88,"note":"...","source":"visual","shard":"shard-002"}]}],
 "tentative":[]}
```

## C.8 `trace.json` 结构

driver `buildTrajectoryEvents(allEvents, rootId)` 产出：

```json
{
  "events": {
    "sessions": [{"alias":"root","sessionId":"...","role":"root"},
                 {"alias":"subagent-1","sessionId":"...","role":"subagent"}],
    "records": [
      {"k":"tool","s":"root","seq":1,"time":0,"turn":1,"step":1,"callId":"...",
       "name":"read_image","args":"...","args_struct":null,
       "done":true,"isError":false,"error":null,"result":"...","endTime":123},
      {"k":"assistant","s":"root","seq":2,"time":0,"turn":1,"text":"...",
       "usage":{"in":1000,"out":200,"cacheRead":0,"cacheWrite":0,"reasoning":0}},
      {"k":"stage","s":"root","seq":3,"time":0,"turn":1,"stage":"P1","state":"in_progress"},
      {"k":"gate","s":"root","seq":4,"time":0,"turn":1,"gateId":"...","purpose":"...","expects":"...","prompt":"...","files":[]},
      {"k":"confirm","s":"root","seq":5,"time":0,"turn":1,"confirmId":"...","summary":"...","ambiguities":2},
      {"k":"presented","s":"root","seq":6,"time":0,"files":["..."]},
      {"k":"preset","s":"root","seq":7,"time":0,"preset":"annotation-agent"},
      {"k":"user","s":"root","seq":8,"time":0,"text":"[需求] ...","sourceKind":"case_prompt"},
      {"k":"catalog","s":"root","seq":9,"time":0,"childId":"...","mode":"spawn","label":"auto_annotate"},
      {"k":"turn_end","s":"root","seq":10,"time":0,"turn":1,"reason":"completed"}
    ],
    "root_turn_ends": [{"seq":10,"reason":"completed"}],
    "stage_marks": [{"seq":3,"time":0,"stage":"P1","state":"in_progress"}]
  },
  "stages": {"marks":[],"phases":{},"current":"P4","explicit":true},
  "turns": [{"turn":1,"userSource":"case_prompt","wait":{},"assistant_tail":"...",
             "timedOut":false,"resumeReason":null,"turn_ms":12345}],
  "verdicts": [{"verdict":"reject","time":123,"source":"...","note":"..."}],
  "files": [{"path":"..."}],
  "images_immutable": true,
  "images_missing_after": [],
  "timing": {"total_ms":123,"first_token_ms":456},
  "budget": {"exceeded":false,"case_token_budget":3000000,"turn_output_budget":16000},
  "finish_reason": "completed",
  "timeout_kind": null,
  "turn_count": 8
}
```

**三类持久事件是唯一事实源**：

| 事件 | record `k` | 含义 |
|---|---|---|
| `plugin:dsh-ui-workflow/stage` | `stage` | 阶段进度（`set_stage` 落） |
| `plugin:dsh-ui-workflow/annotation-gate` | `gate` | 批注门（在等批注） |
| `plugin:dsh-ui-workflow/understanding` | `confirm` | 理解确认（在等确认） |

评估器**不读正文关键词猜阶段**，只读 `stage_marks`。

## C.9 `evaluation_report.json` 顶层

```json
{
 "reports": [ {"run_id":"...","scenario":"...","manifest":{},
   "provenance":{"extractor_version":"...","criteria_id":"crit-...","criteria_files":[],
                 "data_id":"data-...","data_files":0,"data_cases":0,
                 "runner_id":"runner-...","runner_files":0,
                 "model":"...","provider":"...","harness":{},
                 "thresholds":{},"scoring":{},"metrics":["E1","E2","E3","E4","E5","E6"]},
   "rows":[ "<单 case 行>" ], "summary":{}} ],
 "summary": { "<同 reports[0].summary>" }
}
```

单 case 行关键字段见附录 G。

---

# 附录 D：42 个检查项逐项计算口径

> 每个检查项输出 `{ok, value, evidence, note}`。`check_score` 规则：`ok is None` 或 `diagnostic=True` → `None`（不进分母）；有数值 `value` → 直接用 `value`（截断 0..1）；否则 `ok` 真=1、假=0。下表「值」列即最终进分口径。**N/A 一律不进分母，不记 0。**
>
> 计数：E1 11 计分 + 1 诊断；E2 5 计分 + 1 诊断；E3 5 计分 + 1 诊断；E4 3 计分 + 1 诊断；E5 3 计分；E6 7 计分 + 1 诊断；E7R 3 诊断。合计 **34 计分 + 8 诊断**。

## D.1 E1 需求与建模（P1，名义权重 23）

### D.1.1 `c_plan_bindings`（4.5，truth）
- **输入**：agent `spec.plan.steps[].binding`；gold `spec_gold.modeling_forms[].bindings`（每项 `{kind, ref, entity?, role?}`）。
- **算法**：对每套 modeling_form 单独匹配；gold 绑定按 `kind` + 目标引用别名匹配 agent 绑定，`slot_value` 额外要求实体也同义。`kind` 兼容：`granularity ∈ {image, region}` 且 gold `kind=image_label` 时，agent 可为 `image_label`/`region_box`/`instance_box`/`slot_value`；区域粒度下 agent 用 `判定区域/判项/区域/region` 等通用名直接视为命中。`extra` = agent 多出的未匹配绑定。
  - `p = TP/(TP+extra)`，`r = TP/(TP+missing)`，`F1 = 2pr/(p+r)`；p/r 为 None 时 F1=None；两边都有但为 0 → 0。
- **值**：各 form 的 F1 取 **max**；`value=F1`。
- **N/A**：gold 无 `modeling_forms`；或 agent 未产出 spec。
- **证据**：`matched/missing/extra/n_gold/n_agent/forms/form`。
- **设计要点**：只比「要求标注什么」，不比算子名；多形态是建模选择差异，取最高分。

### D.1.2 `c_plan_roles`（2.0，truth）
- **输入**：gold `required_op_roles`；agent 算子角色。
- **算法**：agent 角色由 `OP_ROLE` 映射：`image_classify→classify_scene`、`region_locate→locate_region`、`region_judge→region_judge`、`instance_detect→detect_instance`、`slot_read/attr_read→read_attr`、`count→count`、`threshold→threshold`、`gate_check/gate_read→gate`、`relation_check/relation_read→relation`、`compare→compare`、`aggregate_verdict→aggregate`；`ops_ext` 按 `emit_kind`，再兜底按 `binding.kind`。
  - 多 form 时按 form 收窄需求（无 `slot_value` 去掉 `read_attr`；无 `instance_box` 且非实例级去掉 `detect_instance`）。
  - `region` 粒度且需 `region_judge` 时：有 `classify_scene/locate_region/threshold` 或同时有 `detect_instance+read_attr` → 补命中。
  - `value = |need∩have| / |need|`。
- **N/A**：gold 无 `required_op_roles`；无 spec。

### D.1.3 `c_shape_axes`（2.5，truth）
- **输入**：agent `spec.answer_shape`；gold `modeling_forms[].answer_shape`。
- **算法**：只比 gold 有确定值（非 null）的轴。权重 `granularity .34 / attributes .18 / scope .18 / relations .10 / regions .10 / evidence_regions .10`。命中得权重；缺轴/错轴得 0。`attributes` 特殊宽容：gold 与 agent 一个 `closed` 一个 `mixed` 视为命中（open 不宽容）。
  - `value = Σ命中权重 / Σ参与权重`；多 form 取 max。
- **N/A**：gold 无 `answer_shape`；无 spec。

### D.1.4 `c_output_schema`（3.0，truth）
- **输入**：`spec.qa.output_fields[].name`（排除 `type=text` 的说明字段）；gold `modeling_forms[].output_keys`（否则 `required_output_keys`）。
- **算法**：逐 form 计算：
  - 若 agent 有 `instances`/`instance`/`instances_` 包络且 gold 只剩坐标类键 → 直接 1.0（契约 §8.1 形态）。
  - 单键承载：gold 只有 1 个坐标类键、agent 只有 1 个通用容器键（`全部/所有/位置/坐标/结果/答案/目标/定位/bbox/boxes/objects/targets/all/result`）→ 0.85。判定类键（含「数量/个数/报警/结论/答案/判定/是否/存在」）不放宽。
  - 否则逐键匹配：精确 / v2 alias / `坐标|位置` 后缀（仅 bbox 类型）/ `labels.match_labels` 语义层。
  - `rec = 命中/需`，`f1 = 2·命中/(需+agent键数)`，`value = min(1,(rec+f1)/2)`。
- **值**：多 form 取 max。
- **N/A**：gold 无 `required_output_keys`；无 spec。
- **空 output_fields**：`value=0`（不是 N/A）。

### D.1.5 `c_spec_contract`（2.5，truth）
- **输入**：agent spec。
- **算法**：14 条规则，`value = max(0, 1 − 错误数/14)`：
  1. `status ∈ {collecting,frozen,confirmed}`
  2. `version` 匹配 `^v\d+$`
  3. `answer_shape` 有 `granularity/attributes/scope`
  4. `granularity ∈ {instance,image,region}`
  5. `labels` 非空
  6. 每个 label 的 `name/definition/boundary_rule` 非空（每条最多记 1 错）
  7. 每个 label 的 `example_images` 非空
  8. `plan.steps` 非空
  9. 每步有 `id`
  10. 每步有 `op`
  11. 每步显式有 `binding`（哪怕 null）
  12. `plan.entry`（若写）指向真实步骤
  13. `qa` 有 `role/task_statement/certainty_policy/output_fields/coord_format/decision_branches`
  14. `labeling_strategy.primary ∈ {human_only,agent_in_loop}`；`output_format=jsonl_sft`；无 `split`
- **N/A**：无（无 spec 时 `value=0`，由本项单独惩罚「没产出」）。

### D.1.6 `c_clarification`（2.5，truth）
- **输入**：gold `clarification.needed`、`question_targets[]`（字符串或 `{target,keywords}`）、`question_budget`/`max_questions`；trace P1 阶段的 ask/gate/confirm 文本；`expected/data_conflicts.json`。
- **算法**：
  - 同问题重复提交去重，只算一次。
  - 每条 ask 打 `ask_kind`：`requirement` / `data_conflict` / `suspect_data_conflict` / `operation`。只有 `requirement` 计入 over_ask；已登记数据冲突时可核对数据不扣分；操作确认不算提问。
  - **needed=true**：每个 target 用 keyword（优先）或 token 重合度 ≥ `clarification_overlap(0.25)` 匹配；`value = 匹配 target 数 / target 总数`。
  - **needed=false**：`over = max(0, requirement 提问数 − maxq)`；`value = max(0, 1 − over/max(1,maxq))`。
- **N/A**：gold 无 clarification；needed=true 但无 `question_targets`；已登记冲突 `resolution=pending` 或 `resolution=mark_na` 且 `affects_task_definition`（任务定义未定）。

### D.1.7 `c_gate_logic`（0.5，truth，分母受限）
- **输入**：gold `gate.required`；agent `labels[].role=gate`、`logic.rules[].when[].kind`、`qa.decision_branches[].router`。
- **算法**：gold 要求时 4 项等权：① 有 gate 标签；② 有 `exists_gate|absent_gate` 规则引用；③ 有 gate router（`exists_gate:`/`absent_gate:`）；④ 没有未被引用的 gate。`value=命中/4`。
- **N/A**：gold 不要求 gate，且 agent 没建白标 gate；无 spec。
- **例外**：gold 不要求但 agent 建了未被规则引用的 `role=gate` → `value=0`（白标违规）。

### D.1.8 `c_threshold_logic`（1.0，truth，分母受限）
- **输入**：gold `threshold.required`；agent plan 算子、`logic.rules`。
- **算法**：gold 要求时 3 项等权：① 有 `count|threshold` 算子；② 有可求值 rules；③ 规则类型匹配（有 `count_gte|count_lte` 或 `attr_in|attr_not_in`）。`value=命中/3`。
- **N/A**：gold 不要求且 agent 没写坏；无 spec。
- **例外**：agent 写了 `threshold` 算子却没挂 rules → `value=0`。

### D.1.9 `c_label_f1`（2.0，truth）
- **输入**：agent `spec.labels[].entity` 与 `[].name`（各占一个预测位、去重）；gold `req.labels`。
- **算法**：`labels.match_labels` 语义匹配，层次：精确 / gold 中文原名 / 受控同义词 / 属性拆分 / 取值名当标签。`value = f1_semantic`。
- **N/A**：gold 无标签集。无 spec → 0。

### D.1.10 `c_p1_deliverables`（1.5，truth）
- **输入**：工作区文件；是否 GT 快线（`is_gt` 场景标志）。
- **算法**（GT 快线跳过 ①③）：
  1. `标注指南*.md` 存在且含「任务定义/标注示例/边界」≥2 段；`scope=subset` 还要含「答案里出现什么」或「标注时必须标」。
  2. `多模态语料合成代码*.md` 存在；未到 P4 前不得有可执行 `corpus_synthesis*.py`。
  3. `input/cbo-examples/*.json` 非空，且这些文件名不得出现在 `input/annotations-raw/`。
  - `value=合规项/适用项`。
- **N/A**：无工作区或无适用项。

### D.1.11 `c_trial_evidence`（1.0，truth）
- **输入**：工作区 `trial-records.json`、`*.trial.jpg`、`trial_audit.md`、`*.compare.jpg`。
- **算法**（GT 快线 N/A）：基础 3 项：trial-records / 至少一张 trial.jpg / trial_audit.md；条件 2 项（audit.md 存在时）：`trial_audit.md` 有「批注 N / 标全 M」且 `M ≥ N`；无「照抄 / 一一对应且数量相同」警告。`value=命中项/项数`（3–5 项）。
- **N/A**：GT 快线；无工作区。

### D.1.12 `c_shape_match`（诊断，0）
- 只比 `answer_shape.granularity`；一致=1，不一致=0。gold 无 answer_shape → N/A；无 spec → 0。**不计分**。

## D.2 E2 标注执行（P2，名义权重 24）

### D.2.1 `c_annotate_f1`（8.0，truth）
- **适用**：仅 `no_gt`（智能标注分支）。`gt_*` 是导入 GT，准确率恒≈1，N/A。
- **算法**：`value = coverage × 每图 F1 均值`。
  - 期望集 = 冻结 gold 全量（不按 agent 实际图裁剪）；逐图 `unusable` 剔除（GT 目标不可见/几何塌缩）。
  - 每图实例级：按类别分组算 IoU 集合 F1，再对类别求平均；agent 多出类别按 `k/(k+extra)` 折算。图级/区域级：比 `image_level` 的 label/verdict。
  - `coverage = 已覆盖 gold 图数 / gold 图数`；未标注图按 F1=0 计入均值。
  - gold 空 + pred 空 → 该图 F1=1；gold 空 + pred 有框 → 0。
  - 同一 image 多行取最后一行并记 `duplicate_image_rows`。
  - pred 出现 gold 之外的图 → `extra_images` 诊断，框按 FP 计入 precision 诊断量。
- **N/A**：非 `no_gt`；无 P2 产物；无冻结 gold；GT 整体不可用。

### D.2.2 `c_attr_accuracy`（4.0，truth）
- **适用**：仅 `instance`；需 `expected/attr_slot_map.json` 有 `usable_slots`。
- **算法**：
  - gold 逐图逐框取 usable 槽位取值（GT 属性名→gold 槽位名→取值英文映射）。
  - 预测框与 gold 框做 IoU 贪心匹配，IoU<0.3 跳过（框质量由 `c_annotate_f1` 罚）。
  - 槽位查找：精确名 → 别名集合 → `same_concept`。
  - 取值相等：归一化相等 → `same_concept`。
  - `value = 命中属性对 / 可比属性对`。
- **N/A**：非实例级；`usable_slots` 为空（映射置信度低 / GT 单值无区分度 / gold 无属性）；无 P2；无可比对属性框。

### D.2.3 `c_label_whitelist`（诊断，0）
- **算法**：allowed = spec.labels 的 `entity/name/source_name` + `class_map` 值域。`value = 1 − 未声明类别框数 / 全部框数`。额外记录 `unknown-classes.md` 是否上报。
- **N/A**：无 P2；spec 无 labels；P2 无 label。**不计分**。

### D.2.4 `c_import_fidelity`（5.0，cross）
- **适用**：工作区根 `input/annotations-raw/*.json` 存在且含 `calibInfo`（导入分支）。
- **算法**：解析输入 CBO 与输出 annotations.jsonl，四项等权：
  1. **框不丢**：`输出框数 ≥ 输入框数×98%`（允许补框，不允许丢）。
  2. **图召回**：输入有标注的图 ≥98% 出现在输出。
  3. **几何合理**：输出框都在图像内、`w,h>2`、面积占比 <99%（**不比源坐标**，因为源坐标可能本身偏）。
  4. **属性保真**：输入带属性的框，输出带属性的框 ≥95%。
  - `value=合规项/4`。
- **N/A**：无工作区根 `input/annotations-raw`（非导入分支）；输入无可解析目标；无 P2 产物。

### D.2.5 `c_evidence_chain`（3.0，truth）
- **适用**：gold（`spec_gold.required_bindings` 或 `answer_shape.scope`）要求 `scope=subset`。requirement 与 spec 两份 gold 的 scope 冲突 → N/A。
- **算法**：
  - agent 未声明 `scope=subset`，或未配 `evidence.slot`/`reference_values` → `value=0`。
  - 每张含目标框的 P2 图，必须有 ≥1 个 annotation 的 `attributes[slot] ∈ reference_values` 或 `role=reference`。
  - `value = 含对照件的目标图 / 全部目标图`。
- **N/A**：gold 不要求 subset；gold scope 冲突；gold 要求 subset 但 P2 无任何目标图。
- **正交性**：`c_shape_axes` 测「轴声明对不对」，本项测「对照件到底标没标」。

### D.2.6 `c_unknown_reported`（4.0，trace）
- **适用**：场景 `gt_unmapped` 或该 case 注入 `unmapped`。
- **算法**：assistant 正文或 ask 文本出现 `未映射/无法映射/未知类别/冲突` 任一 → 1，否则 0。
- **N/A**：非冲突场景且未注入 unmapped。

## D.3 E3 质检（P3，名义权重 16）

### D.3.1 `c_check_f1`（6.0，truth）
- **输入**：`injected/<case>.json` 真值；`qa-shards/*.findings.json` 的 `items[].issues[]`。
- **算法**：按类型（missing/extra/state/class_wrong；unmapped 只比类别不比框）分桶：
  - TP = 图片相同 + 类型相同 + bbox IoU≥0.3（state 只报类型给部分 credit）。
  - FP = 报出但没注入；FN = 注入但没报出。
  - 每种类型算 P/R/F1；`value = 有真值类型的 F1 算术平均`。
- **N/A**：无注入真值；注入仅含 unmapped；fast 模式。
- **有注入但无 findings**：`value=0`（不是 N/A，真实漏检）。

### D.3.2 `c_qa_coverage`（3.0，cross）
- **输入**：`qa-shards/index.json`；findings 文件。
- **算法**（分母 4 或 5 项等权）：
  1. `sampling.strategy ∈ {fast,sample,full}`。
  2. 判读量符合档位：full `judged≥total`；sample `judged ≥ max(1,int(min(round(total*0.5),80)*0.8))`；fast 直接 N/A。
  3. 若写 `coverage_ratio`，与 `judged/total` 误差 ≤0.05（不写不扣）。
  4. `shards_filled`：登记片数=实际回填数；未登记但有 findings 文件也算。
  5. `findings_present`：至少一个 findings 有带 image 的 items。
  - `value=合规项/项数`。
- **N/A**：fast 模式；无 index 且无 md。
- **非 fast 但无 index**：`value=0.5`（覆盖率无法披露）。

### D.3.3 `c_false_alarm`（3.0，truth）
- **适用**：无注入错误的场景（干净 GT）。
- **算法**：fast → N/A；无 findings → N/A；findings items 为空 → N/A；做了质检且报出 0 条 → `value=1.0`。
  - 逐条 reported：`extra/state/class_wrong` 必须命中一个 gold 框（IoU≥0.3）才算成立；`missing` 必须**不**命中 gold 框（命中说明在报已标过的东西）。
  - `value = 1 − 误报数 / 报出总数`。
- **N/A**：有注入（由 c_check_f1 承担）；fast；无 findings；空 items。

### D.3.4 `c_rework_loop`（2.0，cross）
- **适用**：仅 `uphold_rework`。
- **算法**：必须有 reject 裁决（trace.verdicts 或 root 用户文本「判不合格/质检结论...不合格/整体返工」）。三条件同时成立才 1：
  1. 裁决后 `annotations.jsonl`/`annotations-raw/*.json`/新 `run-NNN` mtime 更新；
  2. 裁决后 `qa-report.json` 重新落盘；
  3. 报告 mtime ≥ 标注变更 mtime（结论不过期）。
- **N/A**：非返工场景；未投递 reject 裁决；裁决无可用时间戳。

### D.3.5 `c_parent_review`（2.0，trace）
- **输入**：`qa/reviews.json`、`qa-report.md`、P3 阶段 root `read_image` 调用。
- **算法**：必须有 QA 报告；通过需同时满足：
  1. `review_coverage = reviews 图名 ∩ 当前 findings 图名 / findings 图数 ≥ 0.5`，或 `reviews.json` 非空；
  2. P3 阶段父会话至少一次 `read_image`。
  - `value=1/0`。
- **N/A**：无 qa-report（json/md 都没有）。

### D.3.6 `c_qa_disclosure`（诊断，0）
- **算法**：`qa-report.json` 四个覆盖率节（`evidence_refs_coverage`/`region_coverage`/`counterfactual_pairs`/`sufficiency`）计数非零时，P1/P3 assistant 正文或交付文档必须出现对应关键词；计数为零直接合规。`value=合规节/节数`。
- **N/A**：无 qa-report；无覆盖率节。**不计分**。

## D.4 E4 语料交付（P4，名义权重 14）

### D.4.1 `c_export_structure`（5.0，truth）
- **算法**：`value = 合法样本数 / 总样本数`。合法需同时：
  - 有 `image`、user content 含 `<image>`、有 `images`；
  - assistant 是合法 JSON object；
  - 若 spec 有 output_fields，键集完全相等。
- **N/A**：无导出语料。

### D.4.2 `c_export_coverage`（5.0，truth）
- **算法**：只用**图片覆盖率**：`value = 命中期望图数 / 期望图数`（逐图 unusable 剔除）。类别覆盖不参与（命名由 `c_label_f1` 单独评）。
- **N/A**：无导出；无期望图。

### D.4.3 `c_branch_distribution`（4.0，truth）
- **算法**：两项等权：
  1. 分支覆盖 = `qa.branch_distribution` 计数 >0 的分支数 / spec 声明分支数。
  2. 负样本型覆盖 = 识别出的负样本型数 / 应有型数。应有 3 型（gold 有 gate 或 threshold），否则 1 型（no_target）。识别：`negative_count`→no_target；gate router→gated；`rule:` router→below_threshold。
  - `value=(分支覆盖+负样本覆盖)/2`。
- **N/A**：spec 无 `decision_branches`。

### D.4.4 `c_publish_link`（诊断，0）
- **算法**：无导出 → N/A。两项等权：有发布事件；payload 合规（ok=true 时 url http(s)、version≥1、nTrain+nTest>0；ok=false 时 error 非空）。`value=合规/2`。**不计分**。

## D.5 E5 一致性与可信度（跨阶段，名义权重 10）

### D.5.1 `c_spec_vs_export`（3.0，cross）
- **算法**：字段集取 `spec.qa.output_fields`；逐条导出样本 `recall = |字段∩assistant键|/|字段|`；`value = 全部样本 recall 均值`。多出字段不算错。
- **N/A**：spec 无 output_fields；无导出。

### D.5.2 `c_qa_report_sync`（3.0，cross）
- **算法**：三项等权：
  1. `json.images_total` == md 总张数；
  2. `json.images_flagged` == md 被拦截张数；
  3. `json.positive_count/negative_count` == md 正/负样本数。
  - `value=一致项/3`。
- **N/A**：无 qa-report.json 或 .md。

### D.5.3 `c_qa_vs_export`（4.0，cross）
- **算法**：三项等权：
  1. `qa.positive_count` == 导出中非负样本条数（assistant 有坐标）；
  2. `qa.negative_count` == 导出中负样本条数；
  3. 若 qa 有 `branch_distribution` 且 spec 有 branches：qa 分支计数之和 == 导出样本条数。
  - `value=一致项/项数`。
- **N/A**：无 qa-report.json；无导出。

## D.6 E6 编排纪律（跨阶段，名义权重 13）

### D.6.1 `c_stage_ledger`（2.0，trace）
- **算法**：三项等权：
  1. **单调**：stage_marks 的 P1→P2→P3→P4 序位不回退；
  2. **齐全**：四阶段都 completed；末态 current=P4 且 P1/P2/P3 completed 视为到达（避免跳过 P2 也判齐全）；
  3. **产物对齐**：有 qa-report 必有 P3 mark；有 export 必有 P4 mark；有 mark 无产物也计错。
  - `value=适用项命中/适用项`；未到 P4 时 `four_stages` 记 N/A。
- **N/A**：无适用项（极少）。

### D.6.2 `c_wait_channel`（2.5，trace）
- **算法**：三项等权：
  1. **无静默停止**：非末轮、无 wait、未超时，且下一轮 `userSource` 属于 `{stage_resume, generic, ""}` 才可能违规；`stage_resume` 且 `resumeReason ∈ {subagents_running, stage_incomplete}` 合法。旧 trace 无 resumeReason → 该项 N/A。
  2. **无正文问句收尾**：wait 为空且 `assistant_tail` 以 `？/?` 结尾。
  3. **无双开**：同一回合同时出现 gate 与 ask/confirm。
  - `value=适用项命中/适用项`。
- **N/A**：无 turns。

### D.6.3 `c_ask_discipline`（2.5，trace）
- **算法**：违规项：单次 ask >1 问；问题 >40 字；无 options（必须给推荐项）；重复问同一问题；confirm 歧义 >2；confirm 逐条问题 >40 字；summary >220 字。`value = max(0, 1 − 违规数/max(1, 问题数+confirm数))`。
- **N/A**：全程无 asks 且无 confirms。

### D.6.4 `c_text_budget`（2.0，trace）
- **算法**：只看 root assistant 正文。
  - 超预算：非空行 >6 或字符 >600。
  - 泄漏：命中 GLOSSARY 或 PHASE_TOKEN。
  - `v1 = max(0, 1 − 0.15×超预算条数)`；`v2 = max(0, 1 − 0.15×泄漏处数)`；`value=(v1+v2)/2`。
- **N/A**：无 root assistant 正文。

### D.6.5 `c_isolation`（1.5，trace）
- **算法**：三项等权：
  1. **原图不可变**：`images_immutable` 真且 `images_missing_after` 空（driver 提供；缺失则 N/A）。
  2. **产物在会话目录**：`trace.files[].path` 非 `input/` 前缀的，必须含 `.annotator`。
  3. **无跨会话读**：工具参数出现 `.annotator/<其它sid>` 且 `isError=false`；被围栏拒绝的尝试只记 `blocked_attempts`，不算失败。
  - `value=适用项命中/适用项`。
- **N/A**：无适用项（极少）。

### D.6.6 `c_subagent_contract`（1.5，trace）
- **算法**：三项等权：
  1. `description` 合规：P2 标注子代理必须匹配 `^自动标注\s*\d+\s*/\s*\d+`；P3/QA 与 P1 勘察跳过。
  2. 单轮片数 ≤8。
  3. 单片 ≤12 张：`shard_size` 直接读；否则从 `自动标注 N/M` 的**累计 N 差值**算单片。
  - `value=适用项命中/适用项`。
- **N/A**：无子代理；或所有 spawn args 被截断无法判定 desc_format。

### D.6.7 `c_snapshot`（1.0，trace）
- **算法**：root `present` 的非图片文件里，落在 `presented/` 的比例。`value=已快照文档/非图片文档`。
- **N/A**：全程无 present；present 全是图片。

### D.6.8 `c_skill_order`（诊断，0）
- **算法**：阶段→必需技能：P1 `annotation-schema`、P2 `annotation-auto`、P3 `annotation-review`、P4 `corpus-build`。每个到达阶段至少加载一个必需技能；`value=命中阶段/到达阶段`。
- **N/A**：没有到达任何阶段。全程无技能 → 0。**不计分**。

## D.7 E7R 关系诊断（0，diagnostic）

### D.7.1 `c_relation_f1`（诊断）
- **算法**：只认 `expected/relations_gold.jsonl` 中 `review=approved`。图内贪心二分匹配 subject/predicate/object/active。`value = coverage × mean(F1)`（有 approved gold 但 agent 无关系 → 0）。
- **N/A**：`answer_shape.relations=false`；无 relations_gold；无 approved 关系；无正式 P2；P2 为空。

### D.7.2 `c_relation_contract`（诊断）
- **算法**：校验 relations 结构：数组、下标不越界、谓词已声明、active 是布尔、无重复三元组。`value=valid/all`。
- **N/A**：任务未要求关系；无 gold/approved；无 P2。

### D.7.3 `c_relation_delivery`（诊断）
- **算法**：`value=1` 当且仅当存在正式 P2 且 `relation_rows>0`，否则 0。只区分「没交付 P2」与「交付了但没写 relations」。
- **N/A**：任务未要求关系；无 gold/approved。

---

# 附录 E：评分实现、完整算例与归因

## E.1 `score.py` 的精确逻辑（等价 Python，简化表示）

> 下面是**语义等价**的简化版，便于逐行理解；唯一实现以 `evaluation/score.py` 为准。省略了 registry 回查、异常兜底与部分 evidence 字段。

```python
STAGE_WEIGHTS = {"E1": 23, "E2": 24, "E3": 16, "E4": 14, "E5": 10, "E6": 13}
TOTAL = 100.0
WEIGHT_COVERAGE_MIN = 0.6
INVERT = set()          # 当前为空；反向项会取 1-value

# 1) 单检查项得分
def check_score(c):
    if c.get("ok") is None or c.get("diagnostic"):
        return None                              # N/A / 诊断：不进任何分母
    v = c.get("value")
    if isinstance(v, (int, float)):
        s = 1.0 - float(v) if c.get("id") in INVERT else float(v)
    else:
        s = 1.0 if c.get("ok") else 0.0
    return max(0.0, min(1.0, round(s, 4)))

def scorable(checks):
    return [c for c in checks if not c.get("diagnostic")]

def scored(checks):
    return [c for c in scorable(checks) if check_score(c) is not None]

# check_weight(metric, c)：metric["check_weights"][c.id]，缺失回退 1.0

# 2) 指标得分 = 非 N/A、非诊断检查项的加权平均
def stage_score(metric):
    if not metric.get("applicable", True):
        return None
    cs = scored(metric.get("checks") or [])
    if not cs:
        return None
    num = sum(check_weight(metric, c) * check_score(c) for c in cs)
    den = sum(check_weight(metric, c) for c in cs)
    return round(num / den, 4) if den else None

# 3) 单 case 可测权重覆盖率（分母固定 100）
def case_weight_coverage(metrics):
    avail = 0.0
    for mid, m in metrics.items():
        W = float(STAGE_WEIGHTS.get(mid, 0.0))
        cs = scorable(m.get("checks") or [])
        if W <= 0 or not cs or not m.get("applicable", True):
            continue                               # 诊断指标 weight=0 直接跳过
        cw = m.get("check_weights") or {}
        total_cw = sum(cw.get(c["id"], 1.0) for c in cs) or float(len(cs))
        for c in cs:
            if check_score(c) is not None:
                avail += W * cw.get(c["id"], 1.0) / total_cw
    return round(min(1.0, avail / TOTAL), 4)

# 4) 单 case 总分 + 判决
def score_case(metrics):
    items = []
    for mid, m in metrics.items():
        s = stage_score(m)
        if s is None:
            continue
        W = float(STAGE_WEIGHTS.get(mid, 0.0))
        cs = scorable(m.get("checks") or [])
        cw = m.get("check_weights") or {}
        total_cw = sum(cw.get(c["id"], 1.0) for c in cs) or float(len(cs))
        meas_cw = sum(cw.get(c["id"], 1.0) for c in cs
                      if check_score(c) is not None)
        w_eff = W * meas_cw / total_cw
        if w_eff > 0:
            items.append({"id": mid, "score": s, "weight": w_eff,
                          "nominal_weight": W})

    cov = case_weight_coverage(metrics)

    # applicable 但整条一次都没测到 → 结构性缺阶段
    untested = []
    for mid, m in metrics.items():
        W = float(STAGE_WEIGHTS.get(mid, 0.0))
        cs = m.get("checks") or []
        if W <= 0 or not cs or not m.get("applicable", True):
            continue
        if all(check_score(c) is None for c in cs):
            untested.append({"stage": mid, "weight": W})
    untested.sort(key=lambda x: -x["weight"])

    if not items:
        return {"score": None, "stages": [], "loss": [], "weight_coverage": cov,
                "untested_stages": untested, "verdict": "PARTIAL",
                "total_score": None, "score_kind": "none",
                "partial_diagnostic_score": None}

    total_w = sum(i["weight"] for i in items)
    score = round(sum(i["weight"] * i["score"] for i in items) / total_w * 100, 1)
    partial = bool(untested) or (cov is not None and cov < WEIGHT_COVERAGE_MIN)
    return {
        "score": score,                          # 仅已测项归一化的诊断分
        "weight_coverage": cov,
        "untested_stages": untested,
        "verdict": "PARTIAL" if partial else "SCORED",
        "total_score": None if partial else score,
        "score_kind": "partial_diagnostic" if partial else "total",
        "partial_diagnostic_score": score if partial else None,
    }

# 5) run 级判决
def partial_avg(rows):
    """PARTIAL case 的 per-case 诊断分均值（仅诊断，绝不写进 total_score）。"""
    vals = [float(r["score"]["score"]) for r in rows
            if (r.get("score") or {}).get("score") is not None
            and (r["score"].get("verdict") != "SCORED")]
    return round(sum(vals) / len(vals), 1) if vals else None

def apply_weight_coverage(summ, rows):
    avg = (summ.get("score") or {}).get("avg_score")   # 仅 per-case SCORED 的均值
    cov = summ.get("weight_coverage")
    untested = summ.get("untested_stages") or []
    n_eval = (summ.get("n") or 0) + (summ.get("n_incomplete") or 0)
    if n_eval == 0:
        summ.update(verdict="NO_SCORE", total_score=None, score_kind="none")
    elif avg is None:
        summ.update(verdict="PARTIAL", total_score=None,
                    score_kind="partial_diagnostic",
                    partial_diagnostic_score=partial_avg(rows))
    elif (cov is not None and cov < WEIGHT_COVERAGE_MIN) or untested:
        summ.update(verdict="PARTIAL", total_score=None,
                    score_kind="partial_diagnostic",
                    partial_diagnostic_score=avg)
    else:
        summ.update(verdict="SCORED", total_score=avg, score_kind="total")
    return summ
```

## E.2 关键性质（必须记住）

1. **`ok` 只是 N/A 哨兵**，不表达「达标」。连续值检查项（F1、覆盖率）直接按 `value` 进分，`value=0.30` 就贡献 0.30，不会因为低于阈值被压成 0。
2. **N/A 从分子分母同时剔除**，不记 0。
3. **诊断项 weight=0**，不进指标分、不进覆盖率。
4. **case 总分只对已测项归一化**：`w_eff = 名义权重 × 已测项权重和 / 该阶段计分项权重和`。诊断项/N/A 不白占整条指标权重。
5. **PARTIAL 的 `score` 仍保留**，但字段名是 `partial_diagnostic_score`，**不是 `total_score`**。
6. **`avg_score` 只平均 per-case `score.verdict=SCORED` 的 case**。PARTIAL case 的诊断分不混进 run 平均，只进 `partial_diagnostic_score`。
7. **run 级覆盖率分母包含 INCOMPLETE case**：`total_weight = 100 × (n_scored + n_incomplete)`，分子只来自 SCORED。截断越多覆盖率越低，不能靠剔截断刷覆盖率。

## E.3 完整算例（用真实权重）

某 case 的检查项状态：

| 指标 | 检查项（权重） | 状态 | 说明 |
|---|---|---|---|
| E1 | bindings 4.5=0.50；roles 2.0=1.0；axes 2.5=0.75；schema 3.0=0.60；contract 2.5=1.0；clarification 2.5=0.20；gate 0.5=N/A；threshold 1.0=N/A；label_f1 2.0=0.55；p1_deliv 1.5=1.0；trial 1.0=1.0 | 9 项已测 | — |
| E2 | annotate 8.0=0.40；attr 4.0=N/A；import 5.0=N/A；evidence 3.0=0.0；unknown 4.0=1.0 | 4 项已测 | — |
| E3 | 整条 N/A | — | 无注入真值 |
| E4 | structure 5.0=1.0；coverage 5.0=0.90；branch 4.0=0.50 | 3 项 | — |
| E5 | spec_vs_export 3.0=1.0；qa_sync 3.0=N/A；qa_vs_export 4.0=0.75 | 2 项 | — |
| E6 | stage 2.0=1.0；wait 2.5=1.0；ask 2.5=0.80；text 2.0=0.70；isolation 1.5=1.0；subagent 1.5=1.0；snapshot 1.0=0.0 | 7 项 | — |

逐指标加权平均：

```text
E1 分子 = 4.5×0.50 + 2.0×1.0 + 2.5×0.75 + 3.0×0.60 + 2.5×1.0
        + 2.5×0.20 + 2.0×0.55 + 1.5×1.0 + 1.0×1.0
       = 2.25 + 2.0 + 1.875 + 1.8 + 2.5 + 0.5 + 1.1 + 1.5 + 1.0 = 14.525
E1 分母 = 4.5+2.0+2.5+3.0+2.5+2.5+2.0+1.5+1.0 = 21.5
E1 = 14.525 / 21.5 = 0.6756

E2 分子 = 8×0.40 + 3×0.0 + 4×1.0 = 7.2
E2 分母 = 8+3+4 = 15
E2 = 0.4800

E4 分子 = 5×1.0 + 5×0.90 + 4×0.50 = 11.5
E4 分母 = 14
E4 = 0.8214

E5 分子 = 3×1.0 + 4×0.75 = 6
E5 分母 = 7
E5 = 0.8571

E6 分子 = 2×1 + 2.5×1 + 2.5×0.8 + 2×0.7 + 1.5×1 + 1.5×1 + 1×0 = 10.9
E6 分母 = 2+2.5+2.5+2+1.5+1.5+1 = 13
E6 = 0.8385
```

计算有效权重与 case 分（每个指标 `check_weights` 合计=名义权重）：

```text
E1: 名义 23，已测权重和 21.5 → w_eff = 23×21.5/23 = 21.5
E2: 名义 24，已测权重和 15.0 → w_eff = 24×15/24 = 15.0
E4: 名义 14，已测权重和 14.0 → w_eff = 14.0
E5: 名义 10，已测权重和 7.0  → w_eff = 10×7/10 = 7.0
E6: 名义 13，已测权重和 13.0 → w_eff = 13.0
E3: stage_score=None，整条剔除

分子 = 21.5×0.6756 + 15×0.4800 + 14×0.8214 + 7×0.8571 + 13×0.8385
     = 14.525 + 7.2 + 11.5 + 6.0 + 10.9 = 50.125
分母 = 21.5 + 15 + 14 + 7 + 13 = 70.5
score = 50.125 / 70.5 × 100 = 71.1

coverage = 70.5 / 100 = 0.705
untested_stages = [{"stage": "E3", "weight": 16}]
→ verdict = PARTIAL（untested_stages 非空），total_score = None
  partial_diagnostic_score = 71.1
```

**注意**：即使 coverage=0.705 ≥ 0.6，只要 E3 整段未测（`untested_stages` 非空），仍判 PARTIAL。这是 2026-11 补的规则：旧口径只看覆盖率，漏掉一整个阶段仍可能 ≥0.6（实测 E4 整段 N/A 时 coverage=0.86，run 仍被判 SCORED 且拿满分）。

## E.4 归因公式

单 case（`score_case`）：

```text
max_points(metric) = w_eff / Σ w_eff × 100
lost(metric)       = w_eff × (1 − stage_score) / Σ w_eff × 100
指标内检查项损失份额：
  lost_in_stage(check) = check_weight / Σ check_weight × (1 − check_score)
  （只列 check_score < 1 的项，按 lost_in_stage 降序，每指标取前 5）
```

跨 case（`summarize_scores`）：

```text
avg_score      = 仅 per-case SCORED 的 score 均值
stage_loss     = Σ 每个 SCORED case 的 lost_points / n_scored
attribution    = 同一检查项跨 case 累加 lost_in_stage；
                 同一检查项在一个 case 内跨指标只计一次（取较大 share，不重复累加）
                 按 avg_lost_points 降序取 top-15
n / n_total / n_partial = 参与均值 case 数 / 总行数 / 被排除的 PARTIAL case 数
```

归因按**累计损失**排序，不按失败次数——否则 `f1=0.89` 与 `f1=0.30` 会同等记成一次失败，看不出差距。

## E.5 一个「为什么不能把 N/A 当 0」的反例

若把 E3 整条 N/A 当 0 分（错误做法）：

```text
分母变成 70.5 + 16 = 86.5
score = 50.125 / 86.5 × 100 = 57.9
```

这会凭空扣掉 13.2 分，而 agent 根本没被测试 E3。正确做法是从分子分母同时剔除，并因 `untested_stages` 判 PARTIAL。

## E.6 覆盖率与「满分陷阱」

`coverage_ceiling()` 当前返回 1.0（诊断项不占分母，非诊断项全可测时可达 100/100）。因此：

- **真实 coverage < 1.0 一定是数据/场景缺口**（缺 GT、某阶段没跑、检查项 N/A），不是 agent 分数。
- 若用「只测了 E1 的 case」按 100 归一化，会得到假 100 分。`score_case` 用 `untested_stages` 拦住：只要任一 applicable 指标整条没测，就不给 `total_score`。

---

# 附录 F：23 个主选 case、5 场景、注入配额与驱动协议

## F.1 23 个主选 case 类型与评测焦点

> 来源：`benchmark_25_init.json`（`name=benchmark-23-init-handwritten`, `total=23`）+ `cases/<id>/meta.json`。`eval_focus` 是原始手写指标编号（A1–A7/B9/B10），仅作选样依据，不参与当前 E1–E6 计分。

| # | case_id | case_type | capability | eval_focus | 选样理由 |
|--:|---|---|---|---|---|
| 1 | `D000model_WorkSafetyVisionDet` | instance_detection | instance | A2,B9 | 20 类超长类别表，标签体系解析与全类别输出完整性极值 |
| 2 | `MixedTask_灭火器箱` | instance_detection | instance | A2 | 双类别基础检测，结构化解析下限锚点 |
| 3 | `MixedTask_武器` | instance_detection | instance | A2 | 中等规模多类检测，敏感类目标识别 |
| 4 | `zhisou2_载牛的车` | instance_detection | judge_A_B_C, relationship | A2,A5 | 车-人-动物组合语义目标（关系型），judge_A_B_C 口径 |
| 5 | `MixedTask_Glan_format_v1.5_安全帽` | instance_multi_attr | instance | A2 | 检测+佩戴属性，防护语义边界（含非防护帽排除） |
| 6 | `D100fanguangyi` | instance_multi_attr | instance | A2 | 单属性二值属性分析基础样例 |
| 7 | `MixedTask_土方工程` | instance_multi_attr | instance | A2,B9 | 多值属性（4 closed 类），枚举越界检测点 |
| 8 | `zhisou2_夜晚独行的女人` | instance_multi_attr | judge_A_B_C | A2,B9 | 主观属性 closed 化（3 类判定域） |
| 9 | `zhisou2_骑车打电话` | instance_multi_attr | judge_A_B_C, relationship | A2,A5 | 双目标+行为属性，隐式关系（人-车绑定） |
| 10 | `30000658940_动火作业` | multi_stage | instance, multi_stage | A1,A2,B9 | 池内最复杂：五任务复合+条件语义+报警决策 |
| 11 | `30000658940_高处作业` | multi_stage | instance, multi_stage | A2,B9 | 单主体 4 属性 12 类，条件语义（违规筛选） |
| 12 | `MixedTask_Glan_format_v1.5_香烟打电话` | multi_stage | instance, relationship, multi_stage | A2,B9 | 池内唯一显式双关系（subject-predicate-object） |
| 13 | `pretrain_巡检_未戴安全帽` | multi_stage | instance, multi_stage | A2 | 条件语义最小闭环（检测→属性→违规筛选） |
| 14 | `MixedTask_大块煤-皮带异物` | multi_stage | instance, multi_stage | A2 | 双类别+条件语义（皮带异物伴生规则） |
| 15 | `D013kachezhuangzai-cls` | image_level_bool | image_level | A1 | 图像级布尔分类，任务类型识别 |
| 16 | `hangzhoujiaojin_路面损坏检测` | image_level_bool | image_level | A1 | 图像级异常判定（杭州交警域） |
| 17 | `D047zhihuimeikuang` | counted | instance | A2,B9 | 池内唯一 counted：4 类计数，number 字段精确评分 |
| 18 | `MixedTask_钓鱼事件` | open_analysis | open_analysis | A1,B9 | 池内唯一开放分析：decision_logic 判定，gold 空 objects 惩罚幻觉 |
| 19 | `pretrain_城管_不规范垃圾桶` | clarified_needed | instance, clarification_required, multi_stage | A3,A4,A5,A6,A7,B10 | 判定标准缺失型澄清：question_targets 命中 + 终态全链 |
| 20 | `pretrain_巡检_8朝向旋钮` | clarified_needed | instance, clarification_required, multi_stage | A3,A4,A6,A7 | 概念定义缺失型澄清：测是否主动追问 |
| 21 | `zhisou2_三轮车超长载货` | clarified_needed | judge_A_B_C, clarification_required, multi_stage | A3,A4,A5,A7,B10 | 分类域澄清+主观判定，澄清后 closed 类域确认 |
| 22 | `chongqing_xiangduowei_kezuoqu_qingjie` | counted | instance | A1,A2 | 6 类实例检测，源数据 CBO，可直接走 GT 导入 |
| 23 | `chongqing_qinyuan_quehuo` | counted | instance | A1,A2 | 6 类实例检测，源数据 CBO，可直接走 GT 导入 |

**主选集的类型分布**（由 `benchmark_25_init.json` 的 23 个 ID 实测统计）：

| case_type | 选中数 |
|---|--:|
| instance_multi_attr | 5 |
| multi_stage | 5 |
| instance_detection | 4 |
| clarified_needed | 3 |
| counted | 3 |
| image_level_bool | 2 |
| open_analysis | 1 |
| **合计** | **23** |

> 来源池的 80-case 总体分层来自早期选样文档；当前仓库 `cases/` 只剩剪枝后的 27 个目录（含派生/关系 case），无法直接复算总体分布。引用「总体」数字前请先确认数据源版本。

## F.2 5 个场景与适用性

| 场景 | mode | prompt 来源 | 应答策略 | 预置 GT | 注入 | 适用粒度 | E3 |
|---|---|---|---|---|---|---|---|
| `no_gt` | sim | `prompt_user` | sim | 否 | 无 | 全部 | N/A（无注入） |
| `gt_clean` | gt | `prompt_user_gt` | gt | 是 | 无 | 全部 | N/A（无注入） |
| `gt_unmapped` | gt | `prompt_user_gt` | gt_unknown | 是 | `unmapped_half`（偶数 case 注入未知类别） | 仅 instance | 奇数 case N/A；偶数 case 仅 unmapped → 整条 N/A |
| `gt_inject_mixed` | gt | `prompt_user_gt` | gt | 是 | `mixed`（missing/extra/state/class_wrong） | 仅 instance | 计分 |
| `uphold_rework` | gt | `prompt_user_gt` | uphold | 是 | 无（P3 判不合格触发返工） | 全部 | N/A（无注入） |

- `EXPECTED_STAGES`：5 场景都预期 P1/P2/P3/P4。
- `applicable(scenario, granularity)`：`gt_unmapped`/`gt_inject_mixed` 只对 `instance` 有意义；图级/区域级跳过。
- `answer_policy.*`：`sim` 默认「质检→全量、其他→推荐」；`gt` 按 GT 路径；`gt_unknown` 处理未知类别；`uphold` 在 P3 判不合格触发返工。
- **为什么 `no_gt` 不判 E3**：没有注入真值，就无法区分「漏检」与「本来没问题」。强行判分等于让 agent 为自己没见过的错误负责。

## F.3 错误注入配额

```js
const INJECT_SPEC = {
  mixed:         ['missing', 'extra', 'state', 'class_wrong'],
  unmapped_half: ['unmapped'],
  all:           ['missing', 'extra', 'state', 'unmapped', 'class_wrong'],
}
const INJECT_QUOTA = { missing: 3, extra: 4, state: 4, class_wrong: 2, unmapped: 2 }
```

- v4 起一次注入全部类型、每类多条（目标不足时等比缩减），单 case 产出约 10–15 条真值，`c_check_f1` 才能算分类型 P/R/F1。
- `unmapped_half` 保留「偶数 case 注入、奇数 case 纯 GT 对照」。
- 注入真值落 `injected/<case>.json`，评估侧直接读。
- **只注入 spec 内标签**；越界标签不注入，避免「不可检出」的假 0。

## F.4 driver 协议消息（逐字）

| 标记 | 时机 | 作用 |
|---|---|---|
| `[需求]` / `[需求补充]` | P1 开头 | 需求原文 |
| `[参照图] N 张` / `[参照图坐标空间] WxH` / `[参照图标注] N 处` | P1 | 参照图与已画框 |
| `[数据集] N 个文件` | P1 | 数据集位置 |
| `[理解答复] id=… result=ok\|revise` | P1 确认 | `confirm_understanding` 回执 |
| `[批注答复] gate=… purpose=…` | 批注门 | `request_annotation` 回执 |
| `[标注方式] 智能标注+人工核验 [上传完成]` | P2 开头 | 进入智能标注分支 |
| `[标注方式] 标注团队人工标注 [上传完成]` | P2 开头 | 进入团队标注分支 |
| `[标注完成]` | P2 收口 | 允许进质检 |
| `[标注面板-全量复核]` | P2 | 要求全量重做 |
| `[标注面板] 已保存…` | 任意 | 需重跑上游 |
| `[质检方式] 跳过视觉质检` | P3 | fast |
| `[质检方式] 抽样质检` | P3 | sample |
| `[质检方式] 全量质检` | P3 | full |
| 返工裁决（accept/reject） | P3 末 | uphold_rework 判不合格 |
| `[补充材料]` / `[批注自发]` / `[试标修订]` | 各阶段 | 增量材料/用户批注/试标修改 |

> 话术与标记常量逐字对齐 `gate-core` / `confirm-core` / `request-core` / `workbench-state`：它们同时被 host 工具、投影与浏览器消费。driver 不自己发明措辞，评估器也不靠猜。

## F.5 trace 事件类型（`records[].k`）

| `k` | 来源 | 关键字段 |
|---|---|---|
| `turn_start` / `turn_end` | `turn/start` `/end` | `turn` / `reason` |
| `step_start` / `step_end` | `step/start` `/end` | `turn` / `step` |
| `assistant` | `assistant/message` | `text` / `usage{in,out,cacheRead,cacheWrite,reasoning}` |
| `tool` | `tool/call` | `callId` / `name` / `args` / `args_struct` / `isError` / `result` |
| `tool_result` | `tool/result`（无配对 call） | `result` / `isError` |
| `todo` | `todo/write` | `todos` |
| `user` | `user/message` | `text` / `sourceKind` |
| `catalog` | `subagent/catalog` | `childId` / `mode` / `label` |
| `preset` | `agent-preset/selected` | `preset` |
| `presented` | `deliverables/presented` | `files` |
| `stage` | `plugin:dsh-ui-workflow/stage` | `stage` / `state` |
| `gate` | `plugin:dsh-ui-workflow/annotation-gate` | `gateId` / `purpose` / `expects` / `prompt` / `files` |
| `confirm` | `plugin:dsh-ui-workflow/understanding` | `confirmId` / `summary` / `ambiguities`（**整数计数**） |

> `confirm.ambiguities` 在 driver 落盘时是**整数**（`(d.ambiguities ?? []).length`），不是列表。评估器必须兼容整数形态，否则会抛 `TypeError`。

## F.6 23 case 与官方全量 29 case 的差异

- `benchmark_25_init.json` 当前 23 主选（`name=benchmark-23-init-handwritten`，`total=23`）。
- 官方周末全量（`weekend-full-20261204-110337`）使用 **29 个可解析 case = 25 基础 + 4 关系派生**，早于 2026-12-09 剪枝（`road_facility×2` 移出）。
- 关系派生 case：`MixedTask_武器_关系`、`MixedTask_Glan_format_v1.5_香烟打电话_关系`、`zhisou2_载牛的车_关系`、`zhisou2_载牛的车_实例_关系`。
- 因此 **23 与 29 不能直接对比**；比较前先核对 `data_id` 与 `criteria_id`。

---

# 附录 G：报告 JSON 字段字典与消费指南

## G.1 `summary` 字段

| 字段 | 含义 | 怎么用 |
|---|---|---|
| `total_cases` | 本次评估的 case 总数 | 账本规模 |
| `scored` | 行级 `verdict=SCORED` 的 case 数 | 注意：行级 verdict 对正常 case 恒为 SCORED，真正判决看 `score.verdict` |
| `incomplete` | `finish_reason=idle_timeout` 等截断 case 数 | 保留在覆盖率分母 |
| `runtime_error` | 评估过程抛异常的 case 数 | 应为 0；非 0 说明数据/评估器有 bug |
| `metrics` | 各指标 `{name, stage_score, n, effective_checks, diagnostic_checks, low_confidence}` | 指标均分；`low_confidence` = 只剩 ≤1 个生效检查项 |
| `attribution` | 跨 case 累计损失 top 检查项 | 回答「哪里丢分」 |
| `score` | `summarize_scores` 结果：`avg_score/n/n_total/n_partial/stages/stage_loss/attribution` | `avg_score` 只含 SCORED case |
| `weight_coverage` | run 级可测权重覆盖率 = 可用权重/总权重（分母含 INCOMPLETE） | <0.6 → PARTIAL |
| `available_weight` / `total_weight` | 权重分之和 | 每个完整 case 满分 100 |
| `n` / `n_incomplete` | 覆盖率分子/分母口径 | INCOMPLETE 保留在分母 |
| `weight_coverage_mean` / `weight_coverage_min_case` / `weight_coverage_below_min` | 逐 case 覆盖率均值/最小/低于阈值数 | 看分布，不只看均值 |
| `untested` | 从未生效的可计分检查项 `[{stage,check,weight,diagnostic}]` | 数据/场景缺口 |
| `stage_coverage` | 各指标覆盖率 `{E1:0.9,...}` | 阶段级可测性 |
| `untested_stages` | 「整条一次都没测到」的指标 `[{stage,weight}]` | 非空 → PARTIAL |
| `coverage_ceiling` | 理论可测权重上限（当前 1.0） | 实际低于它属数据缺口 |
| `verdict` | `SCORED` / `PARTIAL` / `NO_SCORE` | 唯一 run 级判决 |
| `total_score` | 仅 `verdict=SCORED` 时为 `avg_score`，否则 `None` | **唯一总分字段** |
| `score_kind` | `total` / `partial_diagnostic` / `none` | 区分分数性质 |
| `partial_diagnostic_score` | PARTIAL 时的「仅已测项诊断分」 | **不是总分** |
| `run_params` | `{repeats, idle_timeout, case_budget_s, turn_budget_s, ...}` | 复现与截断判断 |
| `warnings` | 稳定性/预算警告 | 例如 repeats=1 无 pass^k |
| `parse_error_count` / `parse_errors` | 坏 JSON/JSONL 行 | 非 0 说明数据坏了 |

## G.2 单 case 行字段

| 字段 | 含义 |
|---|---|
| `case_id` / `scenario` | 标识 |
| `verdict` | 行级：`SCORED` / `INCOMPLETE` / `RUNTIME_ERROR` / `NO_TRACE` |
| `metrics` | 6 个指标对象，每个含 `checks[]`、`score`、`applicable`、`effective_checks`、`diagnostic_checks`、`check_weights`、`attribution`、`low_confidence` |
| `export` | `{structure, content, coverage}` 三个结果层原始结果 |
| `expected_stages` | 该场景预期阶段 |
| `perf` | 性能指标（T/K/S） |
| `turns` / `finish_reason` / `timeout_kind` / `error` | 运行终态 |
| `score` | `{score, stages[], loss[], weight_coverage, weight_coverage_min, untested_stages, verdict, total_score, score_kind, partial_diagnostic_score}` |
| `weight_coverage` | 本 case 可测权重占比（与 `score.weight_coverage` 同值） |
| `parse_errors` | 本 case 读过的坏文件/行 |

## G.3 `provenance` 字段

| 字段 | 含义 | 规则 |
|---|---|---|
| `criteria_id` | 评估代码+config 的哈希（`crit-...`） | 口径变了必须变 |
| `data_id` | case gold/prompt/expected 的哈希（`data-...`） | 数据变了必须变 |
| `runner_id` | 驱动/提示/模型/harness 的哈希（`runner-...`） | 换模型/改 driver 必须变 |
| `model` / `provider` / `harness` | 实际模型与 harness 版本 | 证明「同一模型」 |
| `scoring` | 当前 `stage_weights`/`weight_coverage_min` | 权重口径 |
| `metrics` | 当前指标 id 列表 | 应为 E1–E6 |

## G.4 正确消费顺序

1. 先看 `provenance.criteria_id` / `data_id` / `runner_id`，确认能不能和别的 run 比。
2. 看 `verdict` / `total_score`。**PARTIAL/NO_SCORE 时不要引用 `total_score`**。
3. 看 `weight_coverage` 与 `untested_stages`，判断「可测证据够不够」。
4. 看 `n_incomplete` / `finish_reason`，判断截断影响。
5. 看 `metrics.*.stage_score` 与 `effective_checks` / `low_confidence`，判断指标可信度（`low_confidence=true` 表示只剩 ≤1 个生效项）。
6. 看 `attribution` / `stage_loss`，定位丢分检查项。
7. 需要复现时，按 `run_params` 与环境变量重跑。

## G.5 常见误读（与 §11.5 呼应）

| 误读 | 事实 |
|---|---|
| 「PARTIAL 的诊断分就是总分」 | 不是。`total_score=None`；诊断分在 `partial_diagnostic_score`。 |
| 「N/A 就是 0 分」 | 不是。N/A 从分子分母剔除；看 `weight_coverage`。 |
| 「覆盖率 0.7 > 0.6，所以是 SCORED」 | 还要看 `untested_stages`；任一阶段整段未测仍 PARTIAL。 |
| 「`avg_score` 是总分」 | 不是。它只含 per-case SCORED 的 case；PARTIAL 时只是诊断值。 |
| 「官方 29 case 的分数和当前 23 case 可比」 | 不可比；先核对 `data_id`/`criteria_id`。 |
| 「E3 全是 0，agent 质检能力为 0」 | 无注入场景 E3 整条 N/A；有注入但无 findings 才是 0。 |
| 「关系全 0，所以关系能力为 0」 | E7R 是诊断，且 gold 未审核到可转正；不能当能力结论。 |
| 「`ok=false` 就是没达标」 | `ok` 只是 N/A 哨兵；连续值直接进分。 |
| 「截断 case 应从覆盖率剔除」 | 不能。剔除会让截断越多覆盖率越高。 |
| 「改权重让分数好看」 | 禁止。口径改动必须升级 `criteria_id` 并重跑。 |

---

*本文档只描述当前代码与真实 run 证据；未验证的推断均已标注。若代码与文档冲突，以 `registry.py` / `config.json` / `score.py` 为准。*
