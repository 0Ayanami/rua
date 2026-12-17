你是一名负责具身智能 Agent 研究与实验开发的研究工程师。
现在需要基于原版 uni-robot-agent，在 RoboDojo 上开展第一阶段
Motivation Experiments，研究自由技能进化对具身 Agent 操作能力的影响。

============================================================
1. 工作环境
============================================================

所有代码开发、配置、仿真运行、实验记录、数据处理和结果分析均在
服务器 gpu13 上完成。

通过以下命令直连服务器：

ssh gpu13

服务器项目目录：

/home/zuozhigang/rua/

RoboDojo 已有部署位于：

/home/zuozhigang/cache/

主要目录包括：

/home/zuozhigang/cache/robodojo-source/
/home/zuozhigang/cache/robodojo-assets/
/home/zuozhigang/cache/robodojo-assets-overlay/
/home/zuozhigang/cache/robodojo-isaac60/

已有项目 Python 环境：

/home/zuozhigang/rua/.venv/

历史 smoke test 位于：

/home/zuozhigang/rua-smoke-tests/

优先检查并复用已有部署和启动方式，不要重新安装 RoboDojo、
Isaac Sim、IsaacLab 或重新下载资产。

首先检查服务器实际 Git SHA、分支、工作区状态、GPU 使用率、
已有运行环境和历史 smoke test 结果。

遵循仓库 AGENTS.md、docs/architecture.md、
docs/development.md、docs/integrations.md 和 docs/running.md。

不得泄露或在实验记录中保存 API 密钥。

============================================================
2. 实验研究目标
============================================================

本阶段只研究原始 uni-robot-agent 的技能机制。

需要回答以下研究问题：

RQ1. 原始系统的自动技能撰写及跨任务继承是否提高任务成功率？

RQ2. 随着技能进化轮数增加，任务成功率和得分是否持续提高？

RQ3. 技能进化是否在 Precision 和 Long-Horizon 任务上产生负收益？

RQ4. 技能复用是否改变了模型在抓取、释放、插入等物理提交前
进行视觉确认和几何校验的行为？

RQ5. 技能积累是否降低了 Token 消耗、工具调用次数和运行时间？

RQ6. 自动生成的技能是否真正被后续任务检索、读取和使用？

以上问题均为待验证假设。不得预设技能进化必然产生负收益，
不得为了支持研究假设挑选结果或调整实验数据。

保持原始系统的机器人执行逻辑、模型决策方式及技能写入机制。

允许增加独立实验脚本、配置、日志采集、离线分析代码以及
实现严谨技能消融所必需的最小修改。

============================================================
3. 实验分组
============================================================

设置以下三个实验组。

B0: No Skill

- 禁止读取任何内置技能和历史生成技能。
- 禁止写入技能。
- 不允许跨 Episode 继承技能、模型上下文或临时工作区。
- 保留原始场景、定位、运动、任务提交及调度能力。
- 原始系统的 --no-skill-writing 仅禁用写入，不能直接作为
  No Skill 的完整实现。

优先检查原始系统的：

--tool-debug
--tools
--no-skill-writing

如果采用 background 模式，可以从如下工具选择开始核对：

--tool-debug --tools @scene @motion @jobs finish

必须根据实际运行配置保留全部非技能工具。

注意原系统隐藏技能工具后，system prompt 中可能依然要求
模型读取 robodojo/index.md、general/index.md 和其他技能文件。

检查并消除这种互相矛盾的技能访问要求。
如必须修改提示词，只允许删除或条件化技能访问相关指令，
保留原始机器人操作知识、验证要求、任务描述及其他非技能内容。

记录完整 prompt diff 和最终工具列表。

检查 SDK 原生文件访问能力，避免模型通过其他渠道读取技能库。

不得直接使用 clean profile 代替 No Skill，因为它同时改变
运动工具、场景工具、调度模式及其他运行行为。

B1: Static Skill

- 使用原系统完整的内置技能库 V0。
- 开启 list_skills 和 read_skill。
- 禁止 write_skill。
- 每个 Episode 使用相同的原始技能库。
- 不允许跨局累积新经验。

B2: Free Skill Evolution

- 使用原系统的 --skill-writing。
- 开启 list_skills、read_skill 和 write_skill。
- 使用原始 meta_skill.md。
- 使用 UNI_ROBOT_AGENT_SKILLS_DIR 指向独立外部技能库。
- 从原始完整技能库 V0 开始进化。
- 保留 general/ 和 robodojo/ 的原始目录结构。
- 允许模型按照原始机制自主决定是否写入技能。
- 所有任务共享同一个持续进化的技能库。
- 技能在 Episode 之间继承，最多进行 5 轮进化。

不得强制模型每局写入技能，不得额外加入反思提示词，
不得人工总结经验，不得人为修改模型生成的技能。

如果某轮没有技能产生，保留该结果并如实记录。

## 4. 模型、环境与实验参数

下表区分已完成的初版冒烟测试和本次单任务验证采用的 v2 配置。原先讨论过的 3600 秒是未执行的正式实验方案。v2 将该上限降至 1800 秒，比初版冒烟测试多 1200 秒。正式实验需在单任务验证后另行确认。

| 参数 | 初版冒烟测试 | v2 单任务验证及后续候选配置 |
|---|---|---|
| 基线代码 | uni-robot-agent `5e97206af530228bfcb5678a59800fefe3f4a55c` | 相同，实验脚本独立于原仓库 |
| 模型与接口 | `qwen3.8-flash`，Codex，`aliyun.chat_completions` | 相同，以服务返回的模型 ID 核验 |
| 采样 | 不显式指定 temperature、top-p 或 planner seed | 相同，未指定的值不记为 0 |
| 推理强度 | `--reasoning-effort max` | `--reasoning-effort medium`，保留思考模式 |
| 单请求输出上限 | 65,536 Token | 相同，按实际用量统计 |
| 上下文策略 | `--context-policy identity` | `--context-policy observation_window --context-observation-horizon 2` |
| 视觉历史 | 不主动裁剪 | 保留最近 2 组不同的工具观测，每个快照最多保留 4 张派生图。保留文本、动作和反馈，受保护图像例外 |
| 时间与轮次 | `--episode-timeout-s 600 --max-turns 0` | `--episode-timeout-s 1800 --max-turns 0`，不设轮次上限 |
| 其他超时与重试 | 环境启动 900 秒，模型请求 85 秒，模型重试 0 次，MCP 超时 10,800 秒 | 相同，环境准备与 Agent 运行分别计时 |
| 工具与执行 | Direct，`tool_calling`，`parallel`，`background`，`per-resource` | 相同 |
| 并行调用 | 模型并行工具调用开启，MCP 并行分发关闭 | 相同 |
| 观察与感知 | `observation_profile=none`，`--no-sam3`，`--no-depth`，开启相机标定 | 相同，保留 RGB 观察和定位工具 |
| 机器人与步数 | 双臂 ARX X5，25 Hz，原生任务步数上限 | 相同，`general_pickup` 为 200 步 |
| 任务与布局 | 原生任务指令及原版补充要求，显式布局和 SHA256，环境 seed 为 0 | 相同，按配对清单记录来源 seed、布局索引和哈希 |
| B0 / B1 / B2 | B0 禁读禁写并移除技能访问要求，B1 只读 V0，B2 自主读写外部库 | 相同，本次仅运行 B0。冻结评测一律关闭写入 |
| Python 计算环境 | 初版未指定解释器，后续 B0 计时复测指定项目 `.venv` | Agent 使用独立 Python 3.11.17，NumPy 2.4.6、Pillow 13.0.0、SciPy 1.17.1、opencv-python-headless 5.1.0.95 |
| 仿真服务 | 每局启动一次 Isaac Sim | 同任务相邻局可复用同一原生进程，逐局 reset，切换任务时重建。保持原清单顺序 |
| 隔离与日志 | 独立模型会话、scratch、技能快照和原生结果，关闭网页搜索 | 相同，每局另建环境服务、执行收据、观测与产物目录，仅 B2 继承已提交的技能库 |

窗口大小 2 指最近两组视觉观测，计数单位为不同快照。项目另有按 Token 预算裁剪的 `sliding_window`，本实验不启用。推理强度和视觉历史可能影响定位与验证行为。新旧配置的运行差异只能用于工程评估，不能归因于技能进化。所有正式条件应统一使用确认后的参数。

本次验证沿用独立的 `general_pickup` 陶瓷鸽子布局，来源 seed 0、布局索引 27。模型仅运行 1 局。后续无模型的 reset 检查单独计时，不计入任务成功率。实验根目录下的 `manifests/experiment_manifest_v2.json` 记录候选配置，`runtime_v2/requirements.lock` 固定计算依赖，`runtime_v2/validation/general_pickup_B0/` 保存验证记录。

禁止将以下信息提供给模型或技能系统：

- Simulator ground-truth depth
- Ground-truth object poses
- Reward predicates
- Environment success verifier
- Hidden simulator state
- Native task source code

环境原生成功率和得分仅用于离线评测。

============================================================
5. 实验任务
============================================================

选择以下 10 个 RoboDojo 基础任务。

Generalization:
1. stack_blocks
2. stack_bowls

Precision:
3. insert_tubes
4. deposit_coin
5. build_tower

Long-Horizon:
6. fill_egg_holder
7. put_bottles_into_dustbin
8. classify_objects

Memory:
9. swap_blocks

Open:
10. general_pickup

使用 ARX X5 embodiment。

从现有 RoboDojo 资产中读取冻结布局。

注意当前 uni-robot-agent 的 RoboDojo deployment 可能只允许
environment seed=0，但资产中存在多个来源 seed 的布局目录。

检查实际实现，优先使用显式 --layout 和布局 SHA256。

分别记录 source seed、environment seed、layout index、
layout hash 和 planner seed。

不得将内容完全相同的布局认为是独立的新布局。

实验开始前生成并冻结 experiment_manifest.json，包含所有任务、
布局、分组、进化轮次、执行顺序及随机种子。

============================================================
6. 第一阶段：在线自由技能进化
============================================================

进行最多 5 轮进化。

每轮运行以上全部 10 个任务，每个任务运行 1 个 Episode。
每轮为同一任务使用不同布局。

B2 采用以下流程：

V0 -> Round 1 -> V1
V1 -> Round 2 -> V2
V2 -> Round 3 -> V3
V3 -> Round 4 -> V4
V4 -> Round 5 -> V5

每轮内部：

1. 使用预先生成并保存的任务顺序。
2. 按顺序串行执行，避免共享技能库的并发写入。
3. 当前 Episode 继承前一个 Episode 完成后的技能库。
4. 每个 Episode 都创建新的模型会话与独立 scratch 目录。
5. 唯一允许跨 Episode 继承的学习状态是外部技能库。
6. 保存每个 Episode 开始及结束时的技能库哈希和快照。
7. 保存每次技能写入的文件路径、内容、时间和 diff。
8. 每轮完成后冻结完整技能库 Vk。

B0 必须在完全相同的任务和布局上运行，形成配对实验。

第一阶段总计：

B0: 10 tasks × 5 layouts = 50 Episodes
B2: 10 tasks × 5 rounds = 50 Episodes

共计 100 Episodes。

分组执行时间尽可能交错，避免服务器负载和模型服务时间变化
系统性偏向某一实验组。

注意区分在线进化成绩与冻结版本评测成绩，不得将 Round k
中全部 Episode 宣称为固定 Vk 的测试结果。

============================================================
7. 第二阶段：冻结技能库评测
============================================================

在第一阶段完成后，对以下 5 个条件进行独立评测：

- B0: No Skill
- V0: Original Static Skills
- V1: Skills after Round 1
- V3: Skills after Round 3
- V5: Skills after Round 5

所有版本在评测期间关闭技能写入。

每个条件使用相同的 10 个任务，每个任务选择 2 个未用于
在线进化的独立布局。

总计：

5 conditions × 10 tasks × 2 layouts = 100 Episodes。

这一阶段用于比较技能库版本本身的影响。

这些测试属于相同任务的新布局泛化实验，不得将其描述为
unseen-task transfer。

============================================================
8. 数据保存
============================================================

实验根目录：

/home/zuozhigang/rua_experiments/motivation/

建议目录结构：

motivation/
    manifests/
    configs/
    scripts/
    smoke_tests/
    online/
        no_skill/
        free_evolution/
            round_01/
            round_02/
            round_03/
            round_04/
            round_05/
    skill_versions/
        v0/
        v1/
        v2/
        v3/
        v4/
        v5/
    frozen_eval/
        no_skill/
        v0/
        v1/
        v3/
        v5/
    analysis/
    figures/
    reports/

保留原始 Episode 产物，包括：

- result.json
- native_outcome.json
- trajectory.jsonl
- tools.json
- tool_selection.json（如果适用）
- System prompt 和 User prompt
- 完整但已脱敏的运行配置
- 观测图像及引用
- 模型 Token 使用情况
- 工具调用及执行收据
- 技能读取和写入记录
- 技能库版本及 SHA256

所有完整数据和运行结果保留在服务器。

实验脚本需要支持：

- 自动运行
- 断点续跑
- 独立 Episode 日志
- 已完成实验跳过
- 超时控制
- GPU 资源选择
- 异常分类
- 技能版本一致性检查
- 失败后恢复

对于 B2，不得因重试而重复应用已经产生的技能写入。
基础设施异常重试必须从该 Episode 的开始版本恢复，
保留失败尝试记录，并区分正常任务失败和基础设施异常。

============================================================
9. 评价指标与失败分析
============================================================

Episode-level metrics:

- Task Success Rate
- Native Score
- Agent Finished Rate
- Environment Steps
- Total Input Tokens
- Total Output Tokens
- Cached Tokens
- Total Tool Calls
- Motion Tool Calls
- Observation Tool Calls
- Wall-clock Time

Skill-level metrics:

- list_skills 调用次数
- read_skill 调用次数
- write_skill 尝试次数
- write_skill 实际成功次数
- 新增技能文件数量
- 修改技能文件数量
- 技能库总字符数和 Token 数
- 历史生成技能被后续 Episode 读取的比例
- 跨任务技能读取情况
- 新增技能与已有技能的内容重复程度

仅将实际读取作为 retrieval evidence，不得仅根据读取记录
断言模型采纳了该技能。

Physical-boundary metrics:

- Grasp attempts
- Release attempts
- Pre-commit observation rate
- Pre-commit geometry verification rate
- Post-grasp verification rate
- Empty grasp rate
- Object slip rate
- Incorrect release rate
- Failure cascade length
- Geometry coding error rate
- Spatial localization rejection rate

识别物理提交时，同时考虑 grasp、release 以及 move 中改变
gripper opening 的操作。

禁止仅凭工具名称或夹爪闭合状态认定抓取成功。

优先依据已有轨迹、执行反馈、提交前后 RGB 图像和后续物体
运动进行离线分析。

预先定义每个指标的分母、时间窗口和判定标准。

对无法自动确定的物理效果标记为 unknown，并提供可供人工
复核的轨迹和图像索引。

不得将 unknown 自动归类为成功或失败。

重点调查以下现象：

1. 技能读取之后是否减少了必要的观察和定位操作。
2. 模型是否直接复用了历史动作顺序或几何参数。
3. 技能复用后是否出现未重新定位就执行抓取的情况。
4. 抓空后是否继续执行搬运和释放。
5. 多步操作是否在第一个物理错误后持续执行。
6. 新生成技能是否存在错误泛化或相互矛盾的指导。
7. 技能库增大后是否增加了上下文及检索成本。

分析中必须区分统计相关性、轨迹证据和因果结论。

============================================================
10. 结果分析与可视化
============================================================

最终输出以下表格：

Table 1. Overall performance across experimental conditions.
Table 2. Performance by capability dimension.
Table 3. Performance by individual task.
Table 4. Skill evolution statistics across rounds.
Table 5. Physical manipulation failure taxonomy.
Table 6. Token and runtime efficiency.

生成以下论文风格图表：

Figure 1. Skill evolution rounds vs. success rate and score.
Figure 2. Performance differences across capability dimensions.
Figure 3. Skill library growth and skill reuse.
Figure 4. Physical failure distribution across conditions.
Figure 5. Verification frequency vs. manipulation performance.
Figure 6. Representative visual failure case studies.

使用相同 task-layout 配对比较，报告原始样本数量、成功次数、
绝对百分点变化和置信区间。

在线成绩和冻结评测成绩分开绘制。

同时展示正向结果和负向结果，避免只选择支持假设的案例。

小样本结果只能作为 motivation evidence，不得夸大统计显著性。

============================================================
11. 执行顺序
============================================================

严格按照以下阶段推进。

Phase 0:
检查 gpu13 上的部署、历史运行记录、模型可用性和 GPU 情况。

Phase 1:
阅读技能系统、工具注册、Prompt 组装及执行框架源码，
完成 No Skill、Static Skill 和 Free Evolution 的配置验证。

Phase 2:
建立实验 Manifest、运行脚本、技能快照机制和结果采集机制。

Phase 3:
先使用 stack_blocks 或 general_pickup 分别进行 B0、B1、
B2 的小规模 smoke test，验证实际工具列表、技能读写、
环境结果、完整 Episode 运行及跨局继承。

Smoke test 使用独立技能目录和布局，禁止污染正式实验。

Phase 4:
根据 smoke test 统计单局耗时、Token、API 成本和失败情况，
输出第一阶段及第二阶段的成本估计。

Phase 5:
在确认预算和运行配置后，执行第一阶段正式实验。

Phase 6:
执行冻结版本评测，完成分析和论文图表。

============================================================
12. 最终交付
============================================================

请提供以下内容：

1. 实际服务器代码 Git SHA 及改动说明。
2. 完整实验设计文档。
3. 可复现的实验配置和启动命令。
4. 自动化运行及断点续跑脚本。
5. 每轮技能库版本和变更统计。
6. Episode-level 原始指标 CSV。
7. Skill-level 统计 CSV。
8. Physical failure analysis CSV。
9. 实验汇总表格及论文风格图表。
10. 中文实验分析报告。
11. 典型成功及失败案例。
12. 当前证据是否支持后续 Track 1 研究动机。

所有结果必须基于真实运行数据。
禁止编造实验结果、模型输出、运行日志或成功率。