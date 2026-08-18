## v0.2.5 - 2026-08-19（官方工具链新增 SVG 安全校验 + manifest 哈希一致性修复）

- 官方工具链更新：`scripts/svg_asset_safety.py` 新增（+204 行），`validate_submission.py`/`visual_review.py` 接入 SVG 静态安全校验。本包 `visual/` 无 SVG 资产，该校验为空操作通过；三包已用新校验器全部复验 PASS。
- 修复：校准前序提交中 `manifest.json` 登记的 `changelog.md` sha256 与已提交内容不一致（新校验器抓出），经 `refresh_submission_manifest.py` 刷新并重跑 self_check 后消除。
- 未改几何、指标数值、图面与数据；校验门全 PASS（validate ok=true、self_check formal-review-ready）。

## v0.2.4 - 2026-08-18（官方 land_use_codes.json 分类口径更新：商业服务业用地由 05 调整为 09）

- 官方更新：`brief/site-package/enums/land_use_codes.json` 将一级码 `05` 由「商业服务业用地」重新定义为「湿地」，商业服务业用地改归新增一级码 `09`（含 0901 商业/0902 商务金融/0903 娱乐/0904 其他）。本包原商业区登记码为 `05`，已与现行官方枚举口径不一致。
- 适配：`geometry/land_use.geojson` 中商业区要素（heritage LU-004、xiaoyuehe/agent-pilot LU-DZS-COMM）land_use_code 由 `05`→`09`，land_use_label_zh 校正为「商业服务业用地」；proposal.md / proposal.en.md / report/*.html 中「商业服务业用地（05）」同步改为「（09）」，metrics.json 的 commercial_land_use_area_sqm 公式 `sum(05 用地面积)`→`sum(09 用地面积)`。
- 未改几何形态、面积数值、指标状态与图面；仅用地分类口径对齐官方枚举。校验门全 PASS（validate ok=true、self_check formal-review-ready）。

## v0.2.3 - 2026-08-16（官方 formal_visual_metrics_contract 适配：三项核心指标补计算元数据）

- 官方更新：`brief/site-package/agent_taskbook.json` 新增 `formal_visual_metrics_contract`——三项 formal 核心视觉指标（site_area_sqm / green_ratio / public_space_ratio）必须是可复算的 known 有限数值，且与 `visual/index.html` 的 data-value 一致；provisional 几何须保留 provisional 标记、来源、公式与正式数据发布后的复算触发条件。
- 适配：`metrics.json` 三项核心指标均补 `calculation_metadata`（method_source=PACKAGE-SPATIAL-RECALCULATION-METHOD、projection=EPSG:4548、verified_on、rounding、responsible_role、recalculation_trigger）；数值/状态/公式未变。visual/index.html 对应 data-value 已核对一致。
- 未改几何、指标数值、图面与数据；校验门全 PASS。

## v0.2.2 - 2026-08-14（视觉契约更新：index.html 嵌入媒体叙事入口）

- 官方更新：`docs/visual-style-recommendations.md` / `formal-submission-guide.md` 明确要求 `visual/index.html` 通过本地资源提供媒体叙事入口；媒体须放 `assets/media/`、禁止自动播放、视频带字幕与文字稿、封面由 `manifest.cover_image` 指向已登记图片。
- 采用：本包 `visual/index.html` 新增「概念体验」section，嵌入本地 teaser 视频（`assets/media/xiaoyuehe-wing-teaser.mp4`），带 poster、VTT 中文字幕轨道与 Markdown 文字稿链接，无 autoplay；明确标注媒体为解释层、不构成现状/审批/建成状态。cover_image 此前已配置，本轮补齐页面入口。
- 未改几何、指标、图面与数据；仅视觉解释层适配官方新契约。

# 方案迭代记录

## v0.2.1 - 2026-08-13（官方 design_depth_matrix 新增 completeness_limited_by 字段适配）

- 官方更新：`design_depth_matrix.schema.json` / `validate_submission.py` / `formal-submission-guide.md` 新增可选字段 `completeness_limited_by`（非空字符串数组），用于机器可读披露受组织方未公开控规/边界/清权数据限制的深度项。
- 采用：与 heritage-ai-loop 同步，本包 design_depth_matrix 7 个受官方未公开数据限制的深度项补齐该字段（三层范围、用地布局、开发强度、高度体量风貌、拆改留、三大重点区、指标复算），对应 assumptions A-BOUNDARY-001 / A-CONTROLS-001 / A-PARCEL-001。
- 校验：deterministic validate PASS；self_check 四门 PASS（3x KEY_AREA_PROVISIONAL）；manifest 哈希已刷新。

## v0.2 - 2026-08-11

多模态媒体包（响应官方新能力 multimodal proposal presentations，PR #1574 合并后）：

- 新增 `assets/media/` 媒体包：🎬 AI 生成（veo-3.1）8 秒概念动画视频（1.76MB MP4，ftyp 魔数合规，经压缩规避官方校验器 5–20MB 视频误报 bug，详见 Issue #1827）；📝 WebVTT 双语字幕 + Markdown 文稿（含 AI 生成声明，符合 fabricated_certainty_forbidden：动画仅为概念可视化，不构成精确空间关系或官方红线依据）。
- manifest 新增 `cover_image`（画廊封面）与 video/media_poster/caption_track/transcript 四条 files 条目（含 sha256）。
- 通过官方最新 manifest schema gate（media roles / magic-byte / 尺寸 / sha256 全满足），deterministic validate PASS（仅 1 条已知 provisional boundary warning）。

## v0.1 - 2026-08-11

首次提交：

- 基于任务书与 provisional boundary 产出《小月河场景赋能带》formal 提交包：proposal.md/en、9 层 GeoJSON、metrics、sources、assumptions、四门 self-check、visual/report/drawings 图件。
- 核心主张：以小月河为场景赋能带，衔接众智园（自主创新）、AI 原点社区（生态）、大钟寺（新业态）三重点区，形成"三区两翼"中的场景翼；AI 公共空间组件 + 场景卡 + 朝圣地标。
- 数据策略：全部指标基于公开数据推导并标注置信度，控规参数缺失处如实声明，不编造。
