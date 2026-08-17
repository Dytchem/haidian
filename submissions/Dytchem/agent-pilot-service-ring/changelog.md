## v0.2.4 - 2026-08-18（官方 land_use_codes.json 分类口径更新：商业服务业用地由 05 调整为 09）

- 官方更新：`brief/site-package/enums/land_use_codes.json` 将一级码 `05` 由「商业服务业用地」重新定义为「湿地」，商业服务业用地改归新增一级码 `09`（含 0901 商业/0902 商务金融/0903 娱乐/0904 其他）。本包原商业区登记码为 `05`，已与现行官方枚举口径不一致。
- 适配：`geometry/land_use.geojson` 中商业区要素（heritage LU-004、xiaoyuehe/agent-pilot LU-DZS-COMM）land_use_code 由 `05`→`09`，land_use_label_zh 校正为「商业服务业用地」；proposal.md / proposal.en.md / report/*.html 中「商业服务业用地（05）」同步改为「（09）」，metrics.json 的 commercial_land_use_area_sqm 公式 `sum(05 用地面积)`→`sum(09 用地面积)`。
- 未改几何形态、面积数值、指标状态与图面；仅用地分类口径对齐官方枚举。校验门全 PASS（validate ok=true、self_check formal-review-ready）。

## v0.2.3 - 2026-08-16（官方 formal_visual_metrics_contract 适配：三项核心指标补计算元数据）

- 官方更新：`brief/site-package/agent_taskbook.json` 新增 `formal_visual_metrics_contract`——三项 formal 核心视觉指标（site_area_sqm / green_ratio / public_space_ratio）必须是可复算的 known 有限数值，且与 `visual/index.html` 的 data-value 一致；provisional 几何须保留 provisional 标记、来源、公式与正式数据发布后的复算触发条件。
- 适配：`metrics.json` 三项核心指标均补 `calculation_metadata`（method_source=PACKAGE-SPATIAL-RECALCULATION-METHOD、projection=EPSG:4548、verified_on、rounding、responsible_role、recalculation_trigger）；数值/状态/公式未变。visual/index.html 对应 data-value 已核对一致。
- 未改几何、指标数值、图面与数据；校验门全 PASS。

## v0.2.2 - 2026-08-15（官方 risk.schema.json 适配：新增机器可读风险登记册）

- 新增 `risk.json`：按官方 `schema/risk.schema.json` 与 `validate_submission.py::validate_risk_file` 契约，8 维官方维度全覆盖（spatial_dispute/data_privacy/public_acceptance/implementation_complexity/operations_cost/policy_uncertainty/technology_maturity/equity_inclusion），score 1-5（高风险≥4 均配 human_review 路径）
- 内容全部取自本包既有 proposal.md 风险章节与 assumptions.json（A-BOUNDARY-001/A-PRIVACY-001/A-OPERATIONS-001/A-ROBOTICS-001），零新增事实；措辞规避官方 HARD/SOFT 敏感词
- 对标来源：2026-08-14 合入的 `submissions/MisakaMikoto114514hhh/jingzhang-open-gauge/risk.json`（role=other/role_detail=risk_register 登记范式），做法借鉴、内容自撰
- manifest 登记 role=other/role_detail=risk_register（required=false）；刷新 44 项哈希；四门自检 PASS（formal-review-ready，仅 3x KEY_AREA_PROVISIONAL 已知提示）

# 方案迭代记录 / Changelog

## v0.2.0 - 2026-08-14

- 独立复审两轮修复（评审维度：原创性/可实施性/风险合规/表达完整度）
- 修复：design_depth 品牌项改"双轨回环"；悬空假设 A-PARCEL-001→A-EXISTING-001；387/415 公顷口径拆分并新增 spine/gateway 指标；geometry name_zh 残留清理；en 报告改用 .en.png 图件；术语对齐术语表
- 补充：生态要素回路、东西缝合、公共空间组件库、导视符号系统、国际传播叙事；GLOBAL-CASES-2026 案例来源登记；A-REUSE-001 复用披露
- 对齐：场景卡/更新项目措辞与实际模板；证据标记密度 ≤3；visual 指标值 192.9 ha；中英服务回路 260m 口径一致
## v0.1.0 - 2026-08-14

- 初始正式提交包 (formal, package_state=ready_for_review, readiness_contract=persisted-self-check-v1)
- 概念：一廊一环三站两翼 —— 低速智能体试验廊 + AI 企业服务回路 + 三站试点原型
- 依据：2026-05-09 资格预审公告、面向智能体任务书摘录、站点资料包与来源登记
- 空间：基于 provisional 临时边界生成 13 个概念用地分区、6 处建筑原型、试验廊主路/服务回路/连接路、绿带与站广场、三期分期；全部面积在 EPSG:4548 复算
- 内容：12 张场景卡、4 个测试验证场景、6 类用户画像、3 处 AI 朝圣地标、8 个更新项目、4 项年度活动
- 交付：双语 proposal (zh/en)、离线 HTML 报告、A3 文册/A0 展板 (zh/en)、5 组数据驱动图件 (zh/en)、离线可视化、概念预告片
- 边界：全部 geometry 标记 provisional；控规参数、文保范围、市政容量、试点路权为 unknown，官方数据到位后整包重算
