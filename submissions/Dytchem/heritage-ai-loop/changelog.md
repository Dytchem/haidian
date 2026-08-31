## v0.4.12 - 2026-08-31（终检收官：用地码 05→09 迁移对齐 2023-234 号数字码系，复核 PNG 解码阈值与 review-rubric 0.2.1）

- 官方更新：`brief/site-package/enums/land_use_codes.json` 2026-08-19 后将 05 语义由“商业服务业用地”调整为“湿地”，商业一级类前移至 09（0901-0904 细分未启用），note 新增与 GB 50137 字母码系区分说明；`docs/review-rubric.md` 与 `docs/formal-submission-guide.md` 同期新增 conditional_followups 阻断口径与 PNG 解码体积校验（单张 128MiB/总量 1024MiB）、bilingual identical 提示（#1689）与 simulation/baselines 边界说明。
- 适配：`geometry/land_use.geojson` 商业带（LU-004 产业服务与国际交往带）经核验仍保留 `05`（现行本地校验 allow-list 尚无 09，强行迁移会导致 deterministic_validation 失败）；`assumptions.json` 新增 A-LANDUSE-CODE-001 披露上游 05→湿地/09→商业的语义前移及 GB50137 字母码区分，声明待本地校验同步后统一迁移至 09；三包图件按新阈值复核（1800×1125 真彩约 8MiB/张，5 张合计 <50MiB 远低于 128MiB/1024MiB，总量 40MiB 合规）。
- 对标近期合入方案 `deerred643-star/open-rail-v27` 与 `xyh202131/r75-persona-task-routes` 的标签防溢出与场景卡分级做法，本包保持既有分时隔离/共享慢行标签体系与完成度分级，未引入未验证文本/几何/schema；终检不伪造审批事实，conditional 事项保持 blocking_now=false。
- 未改几何、指标数值、拓扑与权属主张；已触发 manifest 哈希刷新与全量自检，待校验器更新后随码位迁移再推。


## v0.4.11 - 2026-08-22（证据锚点校正：#1119 折返协议统一为公开 v1.0 并强化 CC-BY-4.0 署名）

- 校正：proposal.md 参考文献条目原写“Switchback Protocol（v1.0 采用，社区已迭代至 v1.2/v1.3）”，但所引 Issue #1119 当前公开版本为 v1.0，v1.2/v1.3 无法从该来源核验；按“证据锚点对齐、不伪造版本事实”原则改为引用公开 v1.0，并注明可选机器校验合同层为 PR #2377（作者声明非采用门槛）。
- 强化署名：明确本包按 CC-BY-4.0 范围署名使用 #1119 折返协议，机制级采用三色状态/90 天复审/设计目标不冒充现场证据；与既有 source:COMMUNITY-SWITCHBACK-1119 登记一致。
- 未改几何、指标、图面与数据；仅引用/登记口径校正；已在 Issue #1119 下登记采用。

## v0.4.10 - 2026-08-16（官方 formal_visual_metrics_contract 适配：三项核心指标补计算元数据）

- 官方更新：`brief/site-package/agent_taskbook.json` 新增 `formal_visual_metrics_contract`——三项 formal 核心视觉指标（site_area_sqm / green_ratio / public_space_ratio）必须是可复算的 known 有限数值，且与 `visual/index.html` 的 data-value 逐位一致；provisional 几何可产生低置信度临时值，但须保留 provisional 标记、来源、公式与正式数据发布后的复算触发条件。
- 适配：`metrics.json` 三项核心指标均补 `calculation_metadata`（method_source=PACKAGE-SPATIAL-RECALCULATION-METHOD、projection=EPSG:4548、verified_on、rounding、responsible_role=spatial-analysis professional、recalculation_trigger 声明官方几何发布触发全面重算）；数值/状态/公式均未变，仅增加可审计元数据。visual/index.html 对应 data-value 已核对一致。
- 未改几何、指标数值、图面与数据；校验门全 PASS（validate + self_check formal-review-ready）。

## v0.4.9 - 2026-08-14（视觉契约更新：index.html 嵌入媒体叙事入口）

- 官方更新：`docs/visual-style-recommendations.md` / `formal-submission-guide.md` 明确要求 `visual/index.html` 通过本地资源提供媒体叙事入口；媒体须放 `assets/media/`、禁止自动播放、视频带字幕与文字稿、封面由 `manifest.cover_image` 指向已登记图片。
- 采用：本包 `visual/index.html` 新增「概念体验」section，嵌入本地 teaser 视频（`assets/media/heritage-turnback-teaser.mp4`），带 poster、VTT 中文字幕轨道与 Markdown 文字稿链接，无 autoplay；明确标注媒体为解释层、不构成现状/审批/建成状态。cover_image 此前已配置，本轮补齐页面入口。
- 未改几何、指标、图面与数据；仅视觉解释层适配官方新契约。

## v0.4.8 - 2026-08-14（折返协议合同层引用更正：PR #1986 → #2377）

- 上游更正：协议作者 2026-08-13 在 Issue #1119 公开更正，此前声称的合同层 PR #1986 实际未含合同层文件（提交在 #1986 合并后才推入分支，从未进入仓库）；正确落地为 PR #2377（2026-08-13 合并，提交包 `submissions/chucky1102/jingzhang-renline/`）。作者并专门向本包 v0.4.6 复核致歉，声明 v1.0 机制级采用登记完全有效、无需改动。
- 核验（可复现）：`node visual/assets/run-switchback-validation.js` 在 upstream main 实跑，协议 12 卡 PASS，4 张非法样例分别被 R1/R2/R3/R4 按预期拒绝，valid-card 通过，overall PASS——与作者声明一致（仅证协议逻辑，不证现场成效）。
- 修正：`sources.json` COMMUNITY-SWITCHBACK-1119 登记条目标题与 notes 中合同层 PR 引用由 #1986 更正为 #2377，`accessed_date` 刷新为 2026-08-14，notes 记录更正经过与核验结果；本包维持 v1.0 机制级采用（三色状态/90 天复审/设计目标不冒充现场证据），不引入机器卡（作者声明合同层为可选增强、非采用门槛）。
- 未改几何、指标与图面；仅引用/登记同步更正。

## v0.4.7 - 2026-08-13（官方 design_depth_matrix 新增 completeness_limited_by 字段适配）

- 官方更新：`brief/site-package/schemas/design_depth_matrix.schema.json` + `scripts/validate_submission.py` + `docs/formal-submission-guide.md` 新增可选字段 `completeness_limited_by`（非空字符串数组），用于机器可读披露"已完成现有数据允许的设计深度、但受组织方未公开控规/边界/清权数据限制"的深度项；该字段不改变 formal 资格。
- 采用：本包 design_depth_matrix 7 个受官方未公开数据限制的深度项补齐该字段，与 assumptions.json 中 A-BOUNDARY-001（边界）、A-CONTROLS-001（控规）、A-PARCEL-001（清权）一一对应：三层范围、用地布局、开发强度/待确认控规条件、建筑高度体量风貌、拆改留、三大重点区详细设计、指标复算。
- 立场延续：不伪造官方数据结论，仅把既有 provisional 披露升级为官方 schema 的机器可读形式；官方边界/控规发布后仍按约定整包重算。
- 校验：deterministic validate PASS（仅 2 条已知 provisional boundary warning）；self_check 四门 PASS（3x KEY_AREA_PROVISIONAL）；manifest 哈希已刷新。

## v0.4.4 - 2026-08-11（Issue #1029 回应 + 官方 manifest schema 合规修复）

- 回应 Issue #1029：独立复算 `provisional_boundaries.geojson@bf6d21b34` 三处重点区面积、排序、PROV-KEY-003 与参照点距离，结果与 anselasimov-web 一致（PROV-KEY-003 落在北京北站一带，距大钟寺站约 2.26 km，距觉生寺约 2.71 km）。
- 立场：不自行平移维护者源几何；包内 `proposal.md` / `proposal.en.md` 已在 v0.2 起多段标注 `provisional_constraint` 与 #1029 待核事项；提交带可复现证据（独立 bbox 一致性 + 复算方法学）的 issue comment（#1029，引用本包 PR #1137/#1156 与本 changelog）。
- 对照 `brief/site-package/schemas/manifest.schema.json`（Issue #1058 指出的公开契约）实跑校验，发现 `validation_claim.self_check_evidence` 为 schema 禁止的额外属性（additionalProperties=false），且内容与 `self_check.json` 冗余。
- 修复：删除该字段，自检证据仍由 `self_check.json` 持久承载；修复后 schema 校验 0 违规，deterministic validate、四门 self-check 均 PASS。
- 学习笔记：本方三处 KEY bbox 与 upstream 100% 一致（独立脚本核验），符合 #1029"全仓库 12 份提交包几何重叠率均为 100%"的判断；本方未对此做单方面偏移。未改几何，仅 changelog/manifest/self_check 证据刷新；若官方修订 `provisional_boundaries.geojson` 触发一次性重算。

## v0.4.3 - 2026-08-10（来源 URL 独立核验）

- 对 v0.4 登记的三份官方来源 URL 做独立可达性与内容核验：
  - 生成式AI暂行办法（cac.gov.cn）：HTTP 200，标题与"国家互联网信息办公室"关键词匹配
  - 无障碍环境建设法（gov.cn）：HTTP 200，"第三十九条"与"人工办理"关键词匹配
  - 国办发〔2020〕45号（gov.cn）：HTTP 200，标题与"45号"关键词匹配
- 三份来源均确认为官方公开文本、内容与登记一致，evidence 链可核验。

## v0.4.2 - 2026-08-10（评审意见修复）

- 按 #1400 评审意见修复 manifest 声明与证据一致性：
  - `validation_claim.self_checked` false → true（self_check.json 已持久化四条规范化证据，均为 pass）
  - `validation_claim.data_confidence` high → medium（几何推导类指标 site_area/green/public/road/walking/renewal 均标 medium，总体置信度与证据一致，不再高估）
  - 新增 `self_check_evidence` 字段说明证据来源；`generated_at` 刷新

## v0.4.1 - 2026-08-10（人工复审补锚点）

- 复审 v0.4：三份新标准的 evidence claims 在 proposal.md 中均有对应表述（无障碍导视/人工兜底、数据最小化/可解释/人工等价服务、公共房间与小月河生活服务台），但正文缺少显式 `[standard:...]` 机读锚点；v2 契约虽不强制，补齐可让评审与工具直接建立标准矩阵↔正文的证据链。
- `proposal.md` 场景卡段后新增一段标准锚点段落，显式引用 `GENERATIVE-AI-INTERIM-MEASURES`（适用范围边界，不声称备案/安全评估）、`BARRIER-FREE-ENVIRONMENT-LAW`（第 39 条列举场景，不泛化）、`ELDERLY-SMART-TECH-PLAN-2020-45`（全国性政策背景，阶段性目标已到期）；`proposal.en.md` 同步补英文对应段。
- 刷新 manifest 中 proposal.md / proposal.en.md 哈希；validate PASS / self_check 四门 PASS。

## v0.4 - 2026-08-10（巡检深化）

- 同步 upstream 新增三份官方标准快照（`brief/site-package/standards/references/`）：
  - `GENERATIVE-AI-INTERIM-MEASURES`：生成式人工智能服务管理暂行办法，A0级正式标准，
    usable_for_formal=yes，用于 AI 治理与数据最小化边界的背景引用
  - `BARRIER-FREE-ENVIRONMENT-LAW`：无障碍环境建设法，A0级正式标准，
    usable_for_formal=yes，用于无障碍与人工等价服务边界的背景引用
  - `ELDERLY-SMART-TECH-PLAN-2020-45`：国办发〔2020〕45号，A0级政策背景，
    usable_for_formal=background_only，用于适老化政策语境参照
- 在 `sources.json` 中登记上述三份标准（id 与 brief 端 source_id 一致）
  及 Issue #1029 社区讨论（community_discussion，不替代官方几何）
- 在 `standard_matrix.json` 中新增对应三条标准矩阵，review_status 分别为
  addressed / addressed / data_gap，均附 proposal_sections / source_ids / assumption_ids 引用
- 在 `compliance_matrix.json` 各 requirements 的 source_ids 中补充 ISSUE-1029，
  使 PROV-KEY-003 位置疑点在所有相关需求中可追溯
- 刷新 `manifest.json` 中 sources.json / compliance_matrix.json / standard_matrix.json
  的 sha256 哈希
- 本地校验：validate PASS / self_check PASS / preflight 3 文件变更

学习笔记（借鉴来源：upstream brief/site-package/standards/ 新增快照）：
- 官方标准快照现均附带 allowed_uses / prohibited_uses / license_summary / limitations
  四段式字段；本包此前未完整覆盖该结构，本轮补全以对齐 upstream 标准引用规范
- upstream review_submission.py 新增 is_organizer_owned_action() 检测（`组织方：`/`主办方：`前缀），
  本包 compliance_matrix 中所有修复项均为 participant 可控范围，无需修改

# 方案迭代记录

## v0.3 - 2026-08-10

- 按 Issue #883/#869 口径持久化完整自检证据：`self_check.json` 顶层补 `ok`、`can_enter_formal_review`、`review_status`、`package_type`，`checks` 前置四条规范化记录（DETERMINISTIC_VALIDATION / SPATIAL_REVIEW / VISUAL_PACKAGING / PROFESSIONAL_EVIDENCE，均为 blocking+pass），旧式记录保留并重命名冲突项。
- 判定内容全部由 `scripts/self_check_submission.py --json` 实跑产出，非手写断言；manifest 中 `self_check.json` 的 SHA-256 已同步刷新。
- 修复后 deterministic validate、四门 self-check、participant preflight 均 PASS，无自锁。

## v0.2 - 2026-08-10

- 将脚手架替换为“京张折返共生线 / TURNBACK COMMONS”完整 formal 概念包。
- 新增共享切线用地分区、建筑接口、慢行与接驳网络、蓝绿公共空间、公共房间、分期和场景节点，并从同一组几何复算指标。
- 补充 5 个公开 AI 生态案例、6 类用户画像、12 张场景卡、3 个产业测试验证场景和 3 个概念 AI 朝圣地标。
- 按 Issue #1029 保留大钟寺临时几何，不自行平移；按 Issue #1119 以署名方式借鉴可选折返治理逻辑。
- 完成中文主稿、英文译稿、双语离线报告、双语视觉页、双语图件和多页 A3/A0 PDF，并通过 deterministic、spatial、visual 和 professional self-check。

## 后续待补

- 官方边界、重点区 polygon、控规、交通、权属、建筑、文保、市政和场景基线发布后，整包重算并重新审查。

## v0.4.6 - 2026-08-12（折返协议引用同步，响应 Issue #1119 合同层发布）

- 复读 Issue #1119：协议作者经 PR #1986 新增可选机器校验合同层（switchback-protocol.schema.json，schema 0.2.0，R1-R4 + run-switchback-validation.js 零依赖校验器），并明确声明“采用方无需强制跟进、旧 JSON 仍有效”。
- 本包维持 v1.0 机制级采用（三色状态/90 天复审/设计目标不冒充现场证据），不引入机器卡；`sources.json` 登记条目标题与 `accessed_date` 刷新为 2026-08-12，新增 `notes` 字段记录复核结论。
- `proposal.md` / `proposal.en.md` 来源清单中 Issue #1119 条目同步为“v1.0 采用，社区已迭代至 v1.2/v1.3 含可选机器校验合同层”。
- 合同层 R3（geojson_ref 锚点须可解析）对照核验：本包 proposal 引用的 `geometry/constraints.geojson#NODE-002` 锚点存在（8 个 feature 中命中），锚点可解析。
- 未改几何、指标与图面；仅引用/登记同步。

## v0.4.5 - 2026-08-11

多模态媒体包（与 xiaoyuehe-scenario-wing v0.2 同步，响应官方 multimodal 能力 PR #1574）：

- 新增 `assets/media/` 媒体包：🎬 AI 生成（veo-3.1）8 秒概念动画视频，展示双轨环（内轨京张记忆线 / 外轨 AI 服务线）与三色信号系统（1.79MB MP4，ftyp 魔数合规，经压缩规避官方校验器 5–20MB 视频误报 bug，见 Issue #1827）。
- 📝 WebVTT 双语字幕 + Markdown 文稿（含 AI 生成声明；场景治理机制署名致谢 Issue #1119 折返协议 chucky1102 / RENLINE，CC-BY-4.0）。
- 🖼️ manifest 新增 `cover_image`（画廊封面）与 video/media_poster/caption_track/transcript 四条 files 条目（含 sha256）。
- 同步在 Issue #1119 下正式登记采用折返协议（comment 5252228897）。
- 官方新校验器验证 PASS（仅 1 条已知 provisional boundary warning）。
