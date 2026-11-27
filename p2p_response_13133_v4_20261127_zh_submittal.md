# ClawHunt #1724 · 评标点对点应答（v4 · 四段式，2026-11-27）

> 项目：#1724 Regional Specialty Industry AI Empowerment Phase 1
> 应答对象：客户原始需求（The brief / Delivery Format 5 条 / Acceptance criteria 11 条）+ 平台即时质检 6 项评分点
> 交付基线：零依赖版 **GitHub Release v4.1** — `Task1724_prototype_publish_v4.1.zip`，40,907,646 B，211 文件，SHA256 `328fb231f005974f2449665f1731053f21c21080f5d3ce1968a8ad7ddf3b41f9`
> 本文档格式：**每条严格四段式** — ①客户原文要求 → ②我方实现路径 → ③可复跑命令 → ④证据文件位置

---

## 0. 阅读约定

### 0.1 四段式定义

| 段 | 含义 | 判定标准 |
|---|---|---|
| ① 客户原文要求 | 客户需求原稿中的条款原文（英文原句 + 中文），逐字引用，不改写 | 与 `clawhunt_1724_client_requirements.md` 一致 |
| ② 我方实现路径 | 该条落在哪个模块/函数/数据文件，用什么机制实现，含边界与反例处理方式 | 指向包内真实文件，非描述性承诺 |
| ③ 可复跑命令 | 一条可直接复制执行的命令（含期望输出） | 命令目标在包内存在，退出码可判定 |
| ④ 证据文件位置 | 记录该条实测输出的文件名（命令 / 输入 / 期望 / 实际 / 结论） | 文件存在于包内，内容可逐行核对 |

### 0.2 路径约定

后文路径一律相对于发布包根目录：

```
Task1724_prototype_publish_v4.1/      ← 解压后顶层目录，即「包根」
```

包根本地核验路径在提交版中已脱敏；解压后的 `Task1724_prototype_publish_v4.1` 目录即包根。

### 0.3 一键复跑（评审先跑这一条）

```bash
cd Task1724_prototype_publish_v4.1
python start.py
# 期望：{"tool": "start.py", ..., "all_green": true}，exit=0
```

运行环境：Python ≥ 3.11 标准库；零第三方依赖、零联网、零 GPU、零容器、无需管理员权限（实测 Windows 10 Build 19045 + Python 3.14.7 / Ubuntu + Python 3.14.4）。

---

## 1. 验收标准逐条应答（C-0 ~ C-10）

### C-0 · 成果优先：投标与交付都必须带可运行成果

**① 客户原文要求**
> Deliverables first: Both bidding and delivery must include runnable deliverables (source code repository + startup instructions). Proposals consisting solely of documentation are not accepted.
> 成果优先：投标与交付都必须带可运行成果（源码仓库 + 启动说明），只有方案文档的一律不受理。

**② 我方实现路径**
交付形态为「公开仓库 + 可解压运行包 + 一键启动脚本」三件套：仓库 https://github.com/<owner>/Task1724 提供可浏览源码树；Release v4.1 提供 211 文件完整包（源码 / 配置 / 测试 / 验证记录 / 媒体样片）；启动入口为包根 `start.py`（串行跑 init_check → tests → verify → demo → module_verify → milestone_verify → compliance，聚合为单一 `all_green` 布尔）与 `server.py`（纯标准库 ThreadingHTTPServer，12 页签工作台）。README 同时给出分步命令，便于评审逐项验证。

**③ 可复跑命令**
```bash
python start.py        # 期望：all_green: true，exit=0
python server.py --port 8000   # 期望：服务启动，http://127.0.0.1:8000/ 可打开
```

**④ 证据文件位置**
- `README.md`（启动与验收命令）
- `start.py`、`server.py`、`tests.py`、`verify.py`、`demo.py`
- `verification/start_all_green.txt`（全链路一次跑通记录）
- `verification/env_info.txt`（运行环境实测）

---

### C-1 · 干净机器按 README 可启动，四条主流程可点通

**① 客户原文要求**
> Must be launchable on a clean machine by following the README (container orchestration or equivalent scripts): The four main workflows — AI Creative Workstation, Pattern Resource Library, Pre-sale Ordering, and Factory Dispatch — must be fully navigable end-to-end.
> 干净机器上按 README 可启动（容器编排或等价脚本）：AI 创意工作站、纹样资源库、预售下单、工厂派单四条主流程可点通。

**② 我方实现路径**
以「等价脚本」路径满足要求：`start.py` 为等价脚本，容器编排（`deploy/Dockerfile`、`deploy/docker-compose.yml`）作为可选路径提供，不作为验收前提。界面为原生 HTML/CSS/JS 12 页签（无构建链、无 Node/npm），四主流程对应页签与接口：

| 主流程 | 页签 | 支撑接口 / 逻辑 |
|---|---|---|
| AI 创意工作站 | 01 A 创意工作台 | `/api/industries`、`/api/components/jewelry`、`/api/components/wood` |
| 纹样资源库 | 10 资产库与检索 | `/api/assets` + `module_a/auth_fields.py` 入库校验 |
| 预售下单 | 05 订单与工厂 | `module_a/order_machine.py` 状态机 |
| 工厂派单 | 05 订单与工厂 | `module_a/data/equipment_capabilities.json` + `/api/rules` |

**边界处理**：裸 `GET /media`（不带文件名）返回 404（不开放目录列表，安全约束，属设计预期）；媒体需带文件名访问，Range 请求返回 206。端口可经 `--port` 更换。

**③ 可复跑命令**
```bash
python scripts/cleanroom_verify.py --fresh   # 全新 venv 零安装，README 命令全绿 + /api/health 200，期望 ALL PASS
python start.py                              # 期望 all_green: true
python server.py --port 8000                 # 再访问 http://127.0.0.1:8000/ 逐页签点通
```

**④ 证据文件位置**
- `verification/cleanroom.txt`（干净机器零安装全绿，含 `/api/health` 200）
- `verification/start_all_green.txt`、`verification/docs_readme_check.txt`（README 命令 56/56 可执行）
- `output/零依赖版界面截图_v2/`（12 页签 + 工作流完成态，共 13 张实拍）
- `deploy/Dockerfile`、`deploy/docker-compose.yml`、`deploy/install_windows.ps1`、`deploy/install_ubuntu_onekey.sh`、`deploy/install_linux.sh`、`deploy/install_macos.sh`

---

### C-2 · 纹样/素材入库强制校验授权来源与使用范围，含正反例

**① 客户原文要求**
> Pattern/asset ingestion enforces validation of authorization source and usage scope fields: Missing fields result in rejection, with both positive and negative test cases provided as proof.
> 纹样/素材入库强制校验授权来源与使用范围字段：缺字段被拒绝入库，并有正反例用例证明。

**② 我方实现路径**
入库走 `module_a/auth_fields.py` 的校验管线：先校验必填字段集合（授权来源 `license_source`、使用范围 `usage_scope` 等），再校验字段取值是否在允许模式内、使用范围是否越界、类型是否正确；任一不满足即拒绝入库并返回缺失/非法字段名。校验所用的必填集与允许值全部来自 `module_a/data/pattern_samples.json` 与规则配置，属数据驱动，新增字段不必改代码。

正反例设计：正例 2 组（字段齐全、范围合法即入库）；反例 5 组（缺授权来源 / 缺使用范围 / 范围越界 / 类型错误 / 模式列表为空时全量必填）。反例与正例同时写入用例脚本，由脚本实跑生成记录，非手工撰写。

**③ 可复跑命令**
```bash
python scripts/positive_negative.py --emit     # 期望：22/22 PASS（纹样 8 例 + 可制造性 10 例 + 内容审核 4 例）
python scripts/module_verify.py --module A     # 期望：A-1 {"ok": true, "accepted": 2, "rejected": 5}
python tests.py TestAuthFields TestAuthEdgeCases   # 期望：OK
```

**④ 证据文件位置**
- `module_a/auth_fields.py`（校验实现）
- `module_a/data/pattern_samples.json`（授权字段与样例数据）
- `verification/positive_negative_cases.txt`（22/22 PASS，两轮摘要 `2861db71…` 一致）
- `verification/module_A.txt`（A-1 accepted 2 / rejected 5，两轮摘要 `8cf5ccde…` 一致）
- `verification/unitest_zerodep.txt`（125 例含本项单测）

---

### C-3 · 可制造性评估助手：10 例含 3 反例，判据可复跑

**① 客户原文要求**
> Manufacturability Assessment Assistant: Given at least 10 concept inputs (including 3 clearly non-manufacturable counterexamples), it returns a conclusion, specific reasons for non-manufacturability, and suggested modification directions; 10/10 results must align with the manual craft rules documented in the repository, and the criteria must be reproducible.
> 可制造性评估助手：给定至少 10 个概念输入（含 3 个明确不可制造的反例），返回结论、不可制造的具体原因与可改方向；10/10 与仓库内写明的人工工艺规则预期一致，判据可复跑。

**② 我方实现路径**
两段式判定：`module_a/manufacturability.py` 读取工艺规则 JSON（珠宝 `mfg_rules_jewelry.json`：镶嵌 / 铸造 / 錾刻；木作 `mfg_rules_wood.json`：榫卯 / 雕刻 / 表面处理）与企业设备能力 `equipment_capabilities.json`，对概念图特征（工序组合、材质、最大尺寸、主石尺寸、最小壁厚）逐条比对，输出「结论 + 不可制造原因（含具体阈值）+ 可改方向」；匠人复核结论写回工单，形成 AI 初判 + 人工复核两层。

用例共 10 例（C001–C010），**3 例明确不可制造**：

| 用例 | 行业 | 概念 | 期望 | 原因阈值 |
|---|---|---|---|---|
| C001 | 珠宝 | 18k 金戒指 2.0mm 主石，錾刻回纹 | 可制造 | — |
| C002 | 珠宝 | 925 银吊坠 1.5mm 锆石，铸造 | 可制造 | — |
| **C003** | 珠宝 | 18k 金戒指 5.0mm 主石（爪镶） | **不可制造** | 主石超 3.0mm 爪镶上限 |
| **C004** | 珠宝 | 黄铜大摆件 45mm，铸造 | **不可制造** | 尺寸超 30.0mm 铸造上限 |
| C005 | 珠宝 | 黄铜素圈手镯 28mm，铸造+抛光 | 可制造 | — |
| C006 | 木作 | 红酸枝茶盘 250mm，榫卯+浅浮雕 | 可制造 | — |
| C007 | 木作 | 黑胡桃小凳 180mm，榫卯 | 可制造 | — |
| **C008** | 木作 | 红酸枝 3mm 薄板镂空雕刻 | **不可制造** | 壁厚低于 8.0mm 下限 |
| C009 | 木作 | 白橡收纳盒 200mm，榫卯 | 可制造 | — |
| C010 | 珠宝 | 925 银耳钉 8mm，铸造+1.0mm 镶嵌 | 可制造 | — |

**③ 可复跑命令**
```bash
python scripts/module_verify.py --module A     # 期望：A-2 {"score": 10, "total": 10, "mismatches": []}
python tests.py TestManufacturability TestMfgEdgeCases   # 期望：OK（含 evaluate_deterministic）
```

**④ 证据文件位置**
- `module_a/manufacturability.py`
- `module_a/data/mfg_cases.json`（10 例含期望判定与原因关键词）、`mfg_rules_jewelry.json`、`mfg_rules_wood.json`、`equipment_capabilities.json`
- `verification/module_A.txt`（A-2 10/10、mismatches 空）
- `verification/positive_negative_cases.txt`（可制造性 10 例全 PASS）
- 界面：`output/零依赖版界面截图_v2/11_规则维护.png`（非程序员改规则入口）

---

### C-4 · C2M 订单链路全流程可追溯，退款与争议有例

**① 客户原文要求**
> C2M Order Pipeline: A single custom order must complete the full flow of Order Placement → Craft Work Order → Dispatch → Quality Control → Shipment → Revenue Sharing, with status and amounts traceable in the ledger; refund and dispute paths must be covered by test cases.
> C2M 订单链路：一笔定制单可走完下单→工艺单→派单→品控→发货→分成，状态与金额在台账里可追溯；退款与争议路径有用例覆盖。

**② 我方实现路径**
`module_a/order_machine.py` 以显式状态机实现，非法跃迁直接抛错（不允许跨序），每次状态变更写入台账事件（时间戳 + 操作者 + 状态 + 金额）：
- 前置约束：缺工艺单不得派单；未过品控不得发货
- 分成：按分账规则拆分为多份，**拆分之和恒等于订单金额**（防四舍五入漂移的断言）
- 退款分支：已付款未派单可退；取消态为终态
- 争议分支：独立事件入台账，转人工复核后二选一（重做 / 退款）
- 交期与质量标准来自 `equipment_capabilities.json`，改配置不改代码

**③ 可复跑命令**
```bash
python demo.py                                  # 期望：下单→工艺单→派单→品控→发货→分成全链路 exit=0
python scripts/module_verify.py --module A      # 期望：A-3 {"ok": true, "main_flow_completed": true, "refund_ok": true, "dispute_ok": true}
python verify.py                                # 期望：G4 台账可追溯、结算 1280.0，all_green: true
python tests.py TestOrderMachine TestOrderEdgeCases   # 期望：OK
```

**④ 证据文件位置**
- `module_a/order_machine.py`
- `verification/module_A.txt`（A-3 主流程 / 退款 / 争议三项布尔全 true，两轮一致）
- `verification/demo_run.txt`（全链路实跑输出）
- `verification/verify_all_green.txt`（G4 结算 1280.0、台账事件）
- `verification/unitest_core4.txt`（含 `test_settlement_split_sum_equals_amount`、`test_dispatch_before_work_order_rejected`、`test_pass_qc_before_dispatch_rejected`、`test_refund_branch`、`test_cancelled_state_terminal`）
- 界面：`output/零依赖版界面截图_v2/05_订单与工厂.png`

---

### C-5 · 企业 AI 服务层：2 行业组件 + 配置切换 + FDE 手册与一企一档

**① 客户原文要求**
> Enterprise AI Service Layer: Reusable components for at least 2 industries (knowledge base + agent + one automated workflow), with industry switching via configuration rather than duplicating code; include an FDE on-site delivery manual and a fully populated one-enterprise-one-profile sample.
> 企业 AI 服务层：至少 2 个行业的可复用组件（知识库 + 智能体 + 一条自动化工作流），靠配置切换行业而非复制两份代码；附 FDE 驻企交付手册与一份填满的一企一档样例。

**② 我方实现路径**
一套代码 + 两份行业配置 = 两个行业，零复制：
- 组件注册：`module_b/component_registry.py` 读取 `module_b/data/components.json`（6 个可复用组件：知识库 / 智能体 / 自动化工作流 / 场景展示 / 客户管理 / 经营分析），装配入口 `module_b/enterprise_service.py`
- 行业切换：`industry_config_jewelry.json` 与 `industry_config_wood.json` 只改参数（知识库条目域、工作流触发条件、指标口径），代码不分叉
- 自动化工作流：询盘入库 → 线索评分 → 跟进任务（`crm_cases.json` 驱动），实测产出 `LEAD-0001 / stage=scored`
- FDE 手册：`module_b/fde_handbook.py` 输出 `data/fde_handbook.json`，含一企一档模板、需求拆解、流程与数据边界、上线验收清单、分角色培训材料；一企一档样例 `enterprise_profile_sample.json` 为 43,339 B 的填满件（非空壳模板）

**③ 可复跑命令**
```bash
python scripts/module_verify.py --module B   # 期望：B-1 {"industry":"jewelry","components":6}；B-3 {"lead_id":"LEAD-0001","stage":"scored"}；B-4 {"level":"conditional","blockers_open":0}
python tests.py TestServiceEdgeCases         # 期望：OK
```

**④ 证据文件位置**
- `module_b/component_registry.py`、`module_b/enterprise_service.py`、`module_b/fde_handbook.py`
- `module_b/data/components.json`、`industry_config_jewelry.json`、`industry_config_wood.json`、`fde_handbook.json`、`enterprise_profile_sample.json`、`crm_cases.json`
- `verification/module_B.txt`（B-1~B-4 全 PASS，两轮摘要 `2f32af43…` 一致）
- 界面：`output/零依赖版界面截图_v2/02_B企业AI服务层.png`

---

### C-6 · 出海增长栈：多语言站点 + SEO + 询盘到 CRM 闭环

**① 客户原文要求**
> Global Growth Stack: Multilingual site generation, SEO metadata, and inquiry-to-CRM closed loop, each with at least one passing end-to-end test case.
> 出海增长栈：多语言站点生成、SEO 元数据、询盘到 CRM 闭环，各有一条端到端用例通过。

**② 我方实现路径**
`module_b/export_stack.py` 承担三件事，各自有端到端用例：
- 多语言站点生成：读取 `site_content_zh.json` / `site_content_en.json` / `site_content_de.json` 生成三语静态页，语言不影响模板代码
- SEO 元数据：按 `seo_cases.json` 的规则集（title/description/canonical/hreflang 等）生成并自审，生成结果须通过审计才判通过
- 询盘到 CRM 闭环：询盘入库 → 线索评分 → 分派跟进 → 阶段推进，全链落在 CRM 记录

**③ 可复跑命令**
```bash
python tests.py TestSiteGeneration TestSeoAudit   # 期望：OK（test_three_locales_generated / test_generated_sites_pass_seo_audit）
python verify.py                                  # 期望：G6 三语站点 3 + SEO 通过 + CRM 3/3
```

**④ 证据文件位置**
- `module_b/export_stack.py`
- `module_b/data/site_content_zh.json`、`site_content_en.json`、`site_content_de.json`、`seo_cases.json`、`crm_cases.json`
- `verification/module_B.txt`（B-3 CRM 链路）
- `verification/verify_all_green.txt`（G6 三语站点与 SEO）
- 界面：`output/零依赖版界面截图_v2/12_多语言站点.png`

---

### C-7 · IP 管线：双角色 + 资产库 + 短剧工作流产出样片 + 合同与衍生品规范

**① 客户原文要求**
> IP Pipeline: Dual-character design manual + visual asset library + one complete short-drama workflow (script to final cut) successfully executed, producing 1 sample clip; licensing contract templates and merchandise specifications must be complete.
> IP 管线：双角色设定手册 + 视觉资产库 + 一条完整短剧工作流（剧本到成片）跑通并产出 1 条样片；授权合同模板与衍生品规范齐备。

**② 我方实现路径**
`module_c/pipeline.py` 串起七段流程，每段产物落盘可查：
- 角色：`characters.json` 6 个角色（含"远望""远听"双守护角色原创设定与视觉配方引用），设定手册由 `characters.py` 输出
- 资产库：`asset_registry.json` 登记 8 项资产，`visual_recipes.json` 提供可复现的视觉配方
- 分镜与画面：`script_sample.json` → `output/episode_demo/storyboard.json`（8 分镜）→ 8 张关键帧
- 配音与字幕：配音按配方生成，字幕 `EP-DEMO-001_sample.srt` 8 条、时间轴与分镜逐条对齐
- 审核与标注：`safety_words.json` 拦截，`review_log.json` 留痕 13 条，片头片尾卡带 AI 生成标识
- 成片：`EP-DEMO-001_sample.mp4`，11,931,350 B，1920×1080 h264 含音轨，42.60–42.62 s
- 授权与衍生：`license_matrix.json` 许可 3 类 + 衍生品规格 4 类（珠宝吊坠 / 鞋服联名 / 木雕收藏 / 文创礼品）

**边界处理**：媒体参数校验在 Windows 用 ffprobe 实测；无 ffprobe 主机按渲染日志降级判定，该降级路径已在方案中披露并计入 PASS 口径（不宣称已做 ffprobe 级校验）。

**③ 可复跑命令**
```bash
python scripts/verify_episode_sample.py      # 期望：10/10 PASS
python scripts/module_verify.py --module C   # 期望：C-1 许可 {"license_type": "merchandise_license", "royalty_rate": 0.1}；C-2 违规拒绝 {"ok": false, "decision": "reject"}；C-3 SVG {"ok": true, "svg_ok": true}；C-4 角色 {"characters": 6}
```

**④ 证据文件位置**
- `module_c/pipeline.py`、`module_c/characters.py`、`module_c/assets.py`、`module_c/license.py`
- `module_c/data/characters.json`、`asset_registry.json`、`visual_recipes.json`、`script_sample.json`、`license_matrix.json`、`safety_words.json`
- `output/samples/EP-DEMO-001_sample.mp4`、`output/samples/EP-DEMO-001_sample.srt`、`output/samples/frames_manifest.json`、`output/samples/sample_render_log.json`
- `output/episode_demo/storyboard.json`、`output/episode_demo/pipeline_log.json`、`output/episode_demo/review_log.json`
- `verification/episode_sample.txt`（S-01~S-10 逐项，10/10 PASS）、`verification/module_C.txt`（摘要 `9f7e55c4…`）
- 界面：`output/零依赖版界面截图_v2/08_短剧工作流.png`、`13_短剧工作流_执行完成后.png`

---

### C-8 · 四处核心逻辑单测，一条命令全绿

**① 客户原文要求**
> Automated Testing: Unit tests must exist for four core logic areas — authorization field validation, manufacturability determination, order state machine, and revenue sharing calculation — all passing with a single command.
> 自动化测试：授权字段校验、可制造性判定、订单状态机、分成计算四处核心逻辑有单元测试，一条命令全绿。

**② 我方实现路径**
`tests.py` 基于标准库 `unittest`，四处核心逻辑各有独立测试类，并额外覆盖边界与非法输入：

| 核心逻辑 | 测试类 | 关键用例 |
|---|---|---|
| 授权字段校验 | `TestAuthFields`、`TestAuthEdgeCases` | 正例接受、缺字段拒绝、模式列表为空时全量必填、name 可缺省 |
| 可制造性判定 | `TestManufacturability`、`TestMfgEdgeCases` | 正例可行、反例 id 与期望一致、判定确定性、两行业规则文件齐备 |
| 订单状态机 | `TestOrderMachine`、`TestOrderEdgeCases` | 非法跃迁抛错、未出工艺单不得派单、未过品控不得发货、取消为终态、未知事件拒绝 |
| 分成计算 | `TestOrderMachine.test_settlement_split_sum_equals_amount` | 拆分之和 == 订单金额 |

**③ 可复跑命令**
```bash
python tests.py       # 期望：Ran 125 tests … OK，exit=0
python tests.py TestAuthFields TestManufacturability TestOrderMachine TestAuthEdgeCases TestMfgEdgeCases TestOrderEdgeCases
                      # 期望：Ran 38 tests，OK（四处核心逻辑子集）
```

**④ 证据文件位置**
- `tests.py`
- `verification/unitest_zerodep.txt`（125 例全绿，双平台一致）
- `verification/unitest_core4.txt`（四处核心逻辑子集记录）

---

### C-9 · 文档与实现一致

**① 客户原文要求**
> Documentation-Implementation Consistency: Every command and interface mentioned in the README / deployment guide / API documentation must actually exist.
> 文档与实现一致：README／部署说明／接口文档里写到的每条命令与界面都真实存在。

**② 我方实现路径**
不靠人工比对，靠脚本反查：`scripts/docs_vs_impl.py` 抽取文档中的命令、路径、HTTP 端点、启动脚本、验证记录引用，逐条做存在性校验并出表；`scripts/check_proposal_cmds.py` 针对单份文档（README / 方案）做命令可执行性与路径存在性核查。界面真实性由 12 页签实拍截图佐证，接口真实性由实跑 200 佐证。

**③ 可复跑命令**
```bash
python scripts/docs_vs_impl.py --emit                              # 期望：73/73 ALL PASS
python scripts/check_proposal_cmds.py --file README.md --emit       # 期望：56/56 PASS（命令 18/18、路径 38/38）
python scripts/check_proposal_cmds.py --file proposal_Task1724_zerodep.md --emit   # 期望：39/39 PASS（命令 15/15、路径 24/24）
```

**④ 证据文件位置**
- `verification/docs_vs_impl.txt`（73/73，含命令 23 / 路径 26 / 端点 3 / 启动脚本 7 / 验证记录 14 分组明细）
- `verification/docs_readme_check.txt`（README 56/56）
- `verification/proposal_cmds.txt`（方案 39/39）
- `web/index.html`、`web/assets/app.js`、`web/assets/style.css`（界面本体）

---

### C-10 · 合规：合成/脱敏数据、无真实机密、传统原型与宗教名称不主张独占

**① 客户原文要求**
> Compliance: Sample data must be synthetic or anonymized, with no real customer/patient/factory confidential information; traditional cultural prototypes and religious site names must not be claimed as exclusive rights.
> 合规：示例数据为合成或脱敏，无真实客户/患者/工厂机密；传统文化原型与宗教场所名称未被声明为独占权利。

**② 我方实现路径**
- 数据合规：22 个数据文件逐一打合规标识（合成 / 脱敏 / 授权或自制），PII 正则扫描命中 0；不含真实工厂设备清单与真实客户数据，字段按真实 schema 定义、值域合成
- 内容合规：`safety_words.json` 拦截宗教功效类表述（如"开光""灵验"）与真实品牌词，正反例覆盖
- 真实性标注：AI 生成样片带片头片尾卡标识与 `provenance_note`，`review_log.json` 留痕 13 条
- 权利边界：方案 5.3 明确传统原型与宗教场所名称不作独占声明，`license_matrix.json` 授权条款与之一致
- 门禁：`scripts/compliance_check.py` 作为 `start.py` 必跑环节，不通过则 `all_green` 为 false

**③ 可复跑命令**
```bash
python scripts/compliance_samples.py --emit   # 期望：标识 22/22、PII 0、真实性标注 4/4、审核留痕 13
python scripts/compliance_check.py            # 期望：6/6 PASS，all_green: true
```

**④ 证据文件位置**
- `scripts/compliance_samples.py`、`scripts/compliance_check.py`
- `module_c/data/safety_words.json`、`module_c/data/license_matrix.json`
- `verification/compliance_samples.txt`、`verification/compliance_coverage.txt`、`verification/compliance_samples_emit_log.txt`
- 方案合规章节：`proposal_Task1724_zerodep.md` 第 5.3 节

---

## 2. Delivery Format 硬要求逐条应答（D-1 ~ D-5）

### D-1 · 可运行仓库 + 一键启动说明

**① 客户原文要求**
> A runnable code repository (browsable source tree) + one-click launch instructions. Proposals consisting only of PPTs/documents will not be accepted.
> 可运行的代码仓库（可浏览源码树）+ 一键启动说明；只有 PPT／文档的方案不受理。

**② 我方实现路径**
公开仓库 + Release 包 + `start.py` 一键入口；README 提供分步命令与端口说明。

**③ 可复跑命令**
```bash
python start.py     # 期望 all_green: true
```

**④ 证据文件位置**
`README.md`、`start.py`、`verification/start_all_green.txt`

---

### D-2 · 工艺规则、设备能力、授权字段以配置/数据表达，非程序员可维护

**① 客户原文要求**
> Craft rules, equipment capabilities, and licensing fields must be expressed as configuration or data files, maintainable by non-programmers.
> 工艺规则、设备能力与授权字段必须以配置或数据文件表达，非程序员可维护。

**② 我方实现路径**
全部规则与字段落到 JSON：工艺规则 `mfg_rules_jewelry.json` / `mfg_rules_wood.json`；设备能力 `equipment_capabilities.json`；授权字段与样例 `pattern_samples.json`；行业切换 `industry_config_jewelry.json` / `industry_config_wood.json`；许可 `license_matrix.json`。界面「规则维护」页签提供读取与查看入口，改动只需编辑 JSON，无需改代码、无需发版。

**③ 可复跑命令**
```bash
python scripts/module_verify.py --module A   # 期望：A-3 规则文件齐备且可解析
python scripts/docs_vs_impl.py --emit         # 期望：73/73（含配置路径存在性）
```

**④ 证据文件位置**
`module_a/data/mfg_rules_jewelry.json`、`module_a/data/mfg_rules_wood.json`、`module_a/data/equipment_capabilities.json`、`module_a/data/pattern_samples.json`、`module_b/data/industry_config_jewelry.json`、`module_b/data/industry_config_wood.json`、`module_c/data/license_matrix.json`、`output/零依赖版界面截图_v2/11_规则维护.png`

---

### D-3 · 每模块验证记录：命令、输入、预期输出，重跑同结论

**① 客户原文要求**
> Each module must include verification records: commands, inputs, expected outputs; re-running must yield the same conclusions.
> 每个模块都必须含验证记录：命令、输入、预期输出；重跑须得同一结论。

**② 我方实现路径**
`verification/` 下 30 份记录，每份统一格式「命令 / 输入 / 预期输出 / 实际输出 / 结论」；生成型验证执行两轮并比对摘要，摘要一致才判 PASS（固定随机种子 + 确定性规则引擎，避免跨机器漂移）。

**③ 可复跑命令**
```bash
python scripts/module_verify.py --emit        # 期望：模块 A/B/C/D 全 PASS，两轮摘要一致
python scripts/milestone_verify.py --emit     # 期望：M1–M4 PASS，两轮摘要一致
```

**④ 证据文件位置**
`verification/module_A.txt`、`verification/module_B.txt`、`verification/module_C.txt`、`verification/module_D.txt`、`verification/milestones.txt`、`verification/README.md`（记录索引）

---

### D-4 · 素材授权或自制；涉真人/传统工艺/历史内容须内容审核与真实性标注

**① 客户原文要求**
> All assets must be licensed or self-produced; outputs involving real people, traditional crafts, or historical content must include content review and authenticity labeling steps.
> 素材一律授权或自制；涉及真人、传统工艺或历史内容的产出必须包含内容审核与真实性标注环节。

**② 我方实现路径**
入库即校验授权字段（见 C-2）；产出过审核环节（`safety_words.json` + 人工复核留痕）；标注落到成品（片头片尾卡 AI 标识 + `provenance_note=true`）；无真人素材，角色为原创设定。

**③ 可复跑命令**
```bash
python scripts/compliance_samples.py --emit    # 期望：真实性标注 4/4、审核留痕 13
python scripts/verify_episode_sample.py        # 期望：10/10 PASS（含 S-08 标注检查）
```

**④ 证据文件位置**
`verification/compliance_samples.txt`、`verification/episode_sample.txt`、`output/episode_demo/review_log.json`、`module_c/data/safety_words.json`

---

### D-5 · 不使用真实工厂设备清单与客户数据，接口按真实字段定义

**① 客户原文要求**
> No real factory equipment lists or customer data: use synthetic/anonymized samples for demos, with interfaces defined against real field schemas.
> 不使用真实工厂设备清单或客户数据：演示用合成/脱敏样例，接口按真实字段定义。

**② 我方实现路径**
演示数据全部合成：`equipment_capabilities.json` 为合成能力值，一企一档样例为合成填充（43,339 B 结构完整），CRM 线索为合成线索；接口与数据 schema 保持真实业务字段（工序、材质、尺寸阈值、授权来源、使用范围、交期、分账比例等），中标后替换数据即可，不改代码。

**③ 可复跑命令**
```bash
python scripts/compliance_samples.py --emit   # 期望：PII 疑似命中 0，22/22 合规标识
python scripts/init_check.py                  # 期望：40 py、0 第三方、0 联网导入
```

**④ 证据文件位置**
`module_a/data/equipment_capabilities.json`、`module_b/data/enterprise_profile_sample.json`、`verification/compliance_samples.txt`、`verification/init_check.txt`

---

## 3. 平台 6 项评分点 → 本文条目映射（附）

平台即时质检的 6 项为**语义维度**，不单列客户端条款，故映射到上文条目，避免重复展开：

| 评分点 | 平台建议（原文） | 对应本文条目 |
|---|---|---|
| relevance 需求匹配 | Explain how the proposed work addresses the customer's specific objective. | C-0、C-1、C-3、C-5、C-7（每条的客户原文 + 实现落点即目标对齐） |
| substance 内容完整 | Replace generic promises with concrete steps and deliverables. | 全部条目的②段均为具体模块/函数/数据文件；D-1 给出交付物计数 |
| feasibility 实施可行 | Specify dependencies, access requirements and a feasible implementation path. | C-1（依赖 0 / 网络 0 / GPU 0 / 无管理员权限）、0.3 一键复跑、D-3 双平台记录 |
| acceptance 验收标准 | Address every customer acceptance criterion, including constraints and edge cases. | 第 1 节 C-0~C-10 + 第 2 节 D-1~D-5，逐条含边界与反例 |
| evidence 验证与证据 | Provide reproducible verification steps and the evidence required by the task. | 每条③④段：命令 + 记录文件；D-3 双轮摘要一致 |
| scope 报价与范围 | Clarify priced scope, delivery time, exclusions, and revision boundaries. | C-0 交付形态 + 见下「范围与边界」 |

**范围与边界（回应 scope）**

| 维度 | 内容 |
|---|---|
| 总价与拆分 | 5,000 USD；按模块 A 2,000 / B 1,400 / C 1,100 / D 500；按里程碑 M1 900 / M2 1,600 / M3 1,400 / M4 1,100；付款 20% / 35% / 25% / 20% |
| 交付时间 | 中标后 14 天，每阶段留可运行产物与验证记录 |
| 成本口径 | 模型与算力由我方承担；零依赖版零第三方依赖、零构建、零容器，不新增客户运维成本 |
| 明确不含 | 政策申报材料、财政资金测算、真实医疗诊疗功能、线下空间建设、需本地持牌主体承接的许可类业务；真实工厂设备清单与真实客户数据（由客户提供脱敏材料替换） |
| 修订边界 | 交付日起 30 天内 3 轮缺陷修复（bug fix，不含新增需求）；配置可覆盖的调整不额外收费 |

---

## 4. 证据索引（命令 → 记录文件）

| 命令 | 判据 | 记录文件 |
|---|---|---|
| `python start.py` | `all_green: true` | `verification/start_all_green.txt` |
| `python tests.py` | 125 OK | `verification/unitest_zerodep.txt` |
| `python verify.py` | `VERIFY PASS` | `verification/verify_all_green.txt` |
| `python demo.py` | exit=0 全链路 | `verification/demo_run.txt` |
| `python scripts/init_check.py` | 40 py / 0 第三方 / 0 联网 | `verification/init_check.txt` |
| `python scripts/module_verify.py --emit` | A/B/C/D 全 PASS | `verification/module_A.txt`、`module_B.txt`、`module_C.txt`、`module_D.txt` |
| `python scripts/milestone_verify.py --emit` | M1–M4 PASS | `verification/milestones.txt` |
| `python scripts/positive_negative.py --emit` | 22/22 PASS | `verification/positive_negative_cases.txt` |
| `python scripts/docs_vs_impl.py --emit` | 73/73 PASS | `verification/docs_vs_impl.txt` |
| `python scripts/check_proposal_cmds.py --file README.md --emit` | 56/56 PASS | `verification/docs_readme_check.txt` |
| `python scripts/check_proposal_cmds.py --file proposal_Task1724_zerodep.md --emit` | 39/39 PASS | `verification/proposal_cmds.txt` |
| `python scripts/compliance_samples.py --emit` | 22/22、PII 0、标注 4/4、留痕 13 | `verification/compliance_samples.txt` |
| `python scripts/compliance_check.py` | 6/6 PASS | `verification/compliance_coverage.txt` |
| `python scripts/cleanroom_verify.py --fresh` | ALL PASS | `verification/cleanroom.txt` |
| `python scripts/verify_episode_sample.py` | 10/10 PASS | `verification/episode_sample.txt` |

---

## 5. 边界声明（不作过度承诺）

1. 本文所有结论均可当场复跑自证；我方不主张任何第三方或平台判定通过，本文亦不披露任何内部评审元数据。
2. 零依赖版**不调用外部生成模型**（无 GPU、无联网），文生图与配音以确定性配方 + 渲染日志产出，用于验收与内网演示；真实生成模型接入属中标后演进。
3. **数据全为合成/脱敏**，不含真实工厂设备清单与真实客户、患者数据；中标后按委托方脱敏材料替换，仅改 JSON。
4. **S-10 媒体参数**在无 ffprobe 主机按渲染日志降级判定，该路径计入 PASS 口径但不宣称已做 ffprobe 级校验。
5. 明确不做：政策申报材料、财政资金测算、真实医疗诊疗功能、线下空间建设、需本地持牌主体承接的许可类业务。
6. 修订边界：交付日起 30 天内 3 轮缺陷修复，不含新增需求。
