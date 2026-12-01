# pptx-generator 定制改动与升级汇报

> 日期：2026-11-30 ｜ 作者：王妍
> 基线：开源 ppt-master **v2.13.0**（2026-07-02）｜ 目标版本：官方最新 **v6.10.1**（2026-11-30 发布）
> 状态：**方案已于 2026-12-01 执行完成**，`qianshou-skills/pptx-generator` 已覆盖为 v6.10.1 + 4 项定制；补丁序列在 `pptx-generator-patches/`，旧版完整备份为 `pptx-generator-v2.13.0-local-backup-20261201.tgz`

---

## 一、结论（一分钟版）

1. **pptx-generator 是在开源 ppt-master v2.13.0 上做了 4 项业务定制的内部版技能**：改名并存、防偷懒硬规则、封面强制 AI 背景、托管宿主下的确认流程修复。4 项全部是提示词层面的约束，没有改任何脚本的行为，每一项都能单独摘出来套到新版本上。
2. **当前基线落后官方 4 个大版本**（v3 → v6，1428 个提交）。官方新增了原生图表/表格、母版与版式、模板体系、图转 PPT 等能力，提示词体量瘦身 32%。
3. **建议升级到 v6.10.1，方式是"以新版为底、重新植入 4 项定制"**，不做代码合并（实测合并产生 125 处冲突，官方已把入口文件整体拆掉，合并结果无法审阅）。预计 1 人日，产出 4 个独立 commit，以后每次升级只需 rebase。
4. **需要拍板 4 件事**（见第七节）：旧版中文模板去留、改名是否继续、配置目录是否共用、升级窗口。

---

## 二、背景

- **开源项目**：`hugohe3/ppt-master`，对话驱动、先规划论证结构再逐页手写 SVG、导出原生可编辑 PPTX 的工作流技能。
- **内部副本**：2026-07 基于当时的 v2.13.0 制作 pptx-generator，部署到托管 agent 平台供 PPT 生成使用。
- **为什么要定制**：
  1. 平台上已装官方 ppt-master 插件，同名技能会冲突，必须改名并存；
  2. 平台上跑生成时出现过跳步、脚本批量生成 SVG、空白页、少生成页面、中途停工让用户"手动补充"等走捷径行为；
  3. 业务要求每份 PPT 的封面带一张 AI 生成的背景图（Qwen image2.0）；
  4. 托管宿主会把"后面还跟着工具调用"的文字折叠，导致八项设计确认的具体推荐值对终端用户不可见。

---

## 三、我做了哪些改动（4 项定制）

| # | 改动 | 业务目的 | 落点 | 形式与规模 |
|---|---|---|---|---|
| 1 | **技能改名** ppt-master → pptx-generator | 与官方插件同名冲突，需并存 | `SKILL.md` frontmatter 的 `name`／触发词；48 个文件里的路径与名称字符串；`~/.pptx-generator` 配置目录 | 纯字符串替换，无逻辑改动 |
| 2 | **六条中文强制规则**（规则 11–16） | 遏制模型走捷径：禁止跳步/合并步骤、脚本批量生成 SVG、空白页、少生成页面、占位假内容、中途停工 | `SKILL.md` 全局纪律 | 新增 16 行提示词 |
| 3 | **封面强制 AI 背景**（Rule 17） | 每份 PPT 封面必须有一张 AI 生成背景图；优先 Qwen `qwen-image-2.0-pro`，未配 key 自动降级、不中断不追问 | `SKILL.md`；`strategist.md`（封面行必填门槛）；`image-generator.md`（引擎偏好） | 新增约 10 行提示词 |
| 4 | **确认流程 chat-fallback 两条规则** | 修复托管平台上确认卡丢失颗粒度：推荐值必须原样写进可见正文；推荐发出后本轮不再调工具/启动确认 UI；无浏览器通道的宿主直接走对话确认 | `SKILL.md` 确认流程段 | 新增 8 行提示词 |

改动时间线：规则 11–16 于 2026-09 上旬加入；封面规则 2026-09-15；chat-fallback 规则 2026-09-16；改名为 2026-09 制作并存副本时完成。

> 说明：以上 4 项的"目的"来自当时的定制记录；"规模与落点"是本次对副本与官方 v2.13.0 逐字节比对的结果（口径见附录 B）。

---

## 四、当前副本的状态与风险

| 项 | 现状 | 影响 | 性质 |
|---|---|---|---|
| 版本基线 | v2.13.0（2026-07-02） | 落后官方 4 个大版本、1428 个提交 | 事实 |
| 文件名乱码 | 58 个中文命名的模板文件（中国电建、招商银行、中汽研、中国电信、重庆大学）目录名已损坏成 `╬úΓòò…` | 这 5 套中文模板/品牌在当前副本里**实际不可用** | 事实（拷贝时经过了不保留 UTF-8 文件名的工具） |
| 完整性文件缺失 | 副本没有 `LICENSE`、`SPONSORS.md`、`SPONSORS_CN.md` | 升级到 v6.4+ 后会被官方完整性门禁拦截，技能直接停止 | 事实（v6.10.1 门禁源码） |
| 误删的参考图库 | `references/ai-image-comparison/`（55 个文件）被整目录删除 | 新版有 11 个文件引用它 | 事实；**删除意图不明**，建议恢复 |
| 混入的旧文件 | 9 个文件是 v2.12.0 的旧状态，不是 v2.13.0 的 | 无业务影响，但说明副本不是干净的 v2.13.0 | 事实 |
| 疑似误删的守卫 | `project_manager.py` 少了 7 行"项目名已带后缀则不再拼接"的守卫 | 传入已带后缀的项目名会重复拼接出 `_ppt169_20260101_ppt169_20260102` | **推测**：置信度中，依据是这 7 行只在 v2.13.0 出现且无业务理由删除；新版已有更完整的两级守卫 |
| 盲目改名的副作用 | 图片搜索的 USER_AGENT 指向不存在的 `github.com/hugohe3/pptx-generator` | 来源标识失真，无功能影响 | 事实 |

---

## 五、官方新版本（v2.13.0 → v6.10.1）改了什么

**量级**：1428 个提交；技能目录 12,143 → 13,099 个文件；+265,756 / −46,897 行；入口 `SKILL.md` 从 73.8KB 单体文件拆成 10.3KB 路由入口 + 23 个 references 模块 + 23 个 workflows 文件。

### 5.1 按大版本

| 版本 | 日期 | 主题 | 关键变化 |
|---|---|---|---|
| v3.0 | 07-03 | 原生图表/表格 | 可选导出**真实可编辑的 PowerPoint 图表**（柱/线/面积/雷达/饼/散点/组合，以及 treemap、sunburst、直方图、瀑布等 chartEx）和原生表格（`--native-objects`）；确认 UI 改为三阶段向导并带可视化预览；日文 UI |
| v4.0 – v4.8 | 07-20 → 08-16 | 原生深度 + 模板体系 | 重复页眉/背景提升为真实**母版与版式**，页码变活字段，继承项目主题色/字体；新增 **Create Template 路由**（从 PPTX、图片、文档、网站生成 Brand／Layout／Deck 模板）；Fill Native PPTX；AI 自定义设计候选与 18 种视觉风格；**Quick 快速生成模式**（v4.3）；**完整性门禁 attribution_guard**（v4.4）；原生公式 LaTeX（v4.7）；超链接往返、视频导出、按页执行上下文、prompt-audit |
| v5.0 – v5.1 | 08-24 → 08-28 | 选择机制重构 + 路线合并 | 取消"强制召回门禁"改为语义匹配；接入 ChatGPT image、Gemini 参考图编辑、图标切片；**运行时路径锚定到技能根目录**（插件/ZIP 安装不再依赖仓库结构，正是我们改名安装的场景）；Fill + Enhance 合并为 **Edit Native PPTX** 路由；`text_measure.py` 写前测字宽 |
| v6.0 – v6.4 | 08-30 → 09-12 | 提示词瘦身 | 提示词 **345K → 233K token（−32%）**，每个文件"先契约后技艺"重写；执行模块按触发加载；按角色一次性校准字宽；腾讯云 TokenHub 生图后端；`apply_template.py` 一键安装模板工作区；Morph 候选规划 |
| v6.6 – v6.10.1 | 09-19 → 11-30 | 图转 PPT + 审阅面 | **Image to PPTX**（把页面图还原成可编辑 PPT，含 OCR 文字层与注册图层）；**Beautify** 1:1 美化剖面；spec-review 浏览器审阅面；Segoe UI／Cambria 等字体度量表；kiosk 循环放映；OpenAI gpt-image-2.5/2.6（含 GIF）、Nano Banana 2.1；OpenAI Realtime 配音；导入图表原位修补 |

### 5.2 对我们有直接价值的点

1. **原生图表/表格 + 母版**：导出的 PPT 更"真"，图表可在 PowerPoint 里直接改数据，重复页眉不必逐页重复。
2. **提示词瘦身 32%**：长文档生成更稳，token 成本明显下降。
3. **运行时路径锚定技能根目录**：我们"改名后安装到任意目录"的用法，正是官方 v5 专门修复的场景。
4. **完整性门禁**：保护作者署名，同时约束了定制方式——不能删署名文件、不能改 frontmatter 的版权三字段，但**不限制改 `name` 和追加规则**（见第六节）。
5. **模板库换血**：brands 4 → 21（新增 accenture、alibaba、aws、bcg、huawei、microsoft、tencent 等）、styles 0 → 14、layouts 7 套全部替换、decks 5 → 2。**注意：旧版中文 deck（招商银行、中国电建、重庆大学）和 7 套旧 layout（含 academic_defense）被官方移除。**

### 5.3 结构变化（升级时要注意的）

- **references/**：Strategist 拆为 `strategist-image`／`strategist-template`；Executor 拆为 9 个 `executor-*` 文件，加上 `shared-standards-core`、`semantic-svg`、`svg-effects`、`topology-assembly`、`native-data-interface`、`pptx-structure-interface`、`video-design` 等。
- **workflows/**：重构为 `routing.md`（路由）+ `generate-pptx.md`（Default 生成）+ `profiles/`（quick、beautify、image-to-pptx）+ `stages/` + `create-template/` + `governance/`；`template-fill`、`native-enhance`、`native-narration` 三个工作流及其 CLI 被移除合并。
- **scripts/**：新增 48 个顶层脚本；重组为 `project_management/`、`svg_quality/`、`spec_review/`、`pptx_to_svg/`、`pptx_ooxml/`、`pptx_shapes/`、`tts_backends/` 等子包；新增 137 个测试文件。
- **依赖**：新增 PyYAML、XlsxWriter、skia-pathops、uharfbuzz；移除 svglib、reportlab；PyMuPDF 标注 AGPL；图转 PPT 的 OCR（rapidocr、onnxruntime）按需安装。
- **配置**：`.env.example` 现随技能分发，247 行、约 68 个 key（各生图/TTS 后端的 KEY／MODEL／BASE_URL、`OPENAI_*` 选项、`IMAGE_BACKEND`、`IMAGE_CONCURRENCY`）。

---

## 六、升级方案

**为什么不走代码合并**：在临时克隆中以 v2.13.0 为底叠加副本并提交，再 `git merge v6.10.1`，得到 **125 个文件冲突**（技能内 35 个），其中 `SKILL.md` 全文冲突——官方把这个文件拆成了路由入口，文本层面没有可合并的基础。

**采用"以 v6.10.1 为底、重新植入 4 项定制"**，做成 4 个 commit 落在官方 tag 之上（已执行；相对 v6.10.1 共 47 个文件、+195／−168 行）：

| commit | 内容 | 新版落点 | 注意 |
|---|---|---|---|
| 1 身份改名 | `name: pptx-generator` + 触发词；文档里的命令路径示例 | `SKILL.md` frontmatter、各 docs | **不改**：frontmatter 的 copyright／license／official_repository／sponsors、`LICENSE` 与 `SPONSORS*.md`、所有 `github.com/hugohe3` URL、`prompt_audit_manifest.json`、`scripts/tests/`、各 `ppt-master.*.v1` schema 字符串 |
| 2 防偷懒硬规则 | 规则 11–16 | `SKILL.md` Global Execution Discipline，**保留原编号 11–16**（Rule 17 的引用才对得上；8–10 空缺） | 官方"主 agent 手写每页 SVG、不用子代理/生成器"的规则已移到 `executor-base.md`，规则 12 是对它的强化，不冲突；规则 15 的 `content.md` 改为 `sources/` 与 `notes/`（新版已无 content.md） |
| 3 封面强制 AI 背景 | Rule 17、封面行必填、引擎偏好 | `SKILL.md`；`references/strategist-image.md` §3；`references/image-generator.md` §7 Path A 之前 | 旧的"three-layer GATE"结构已不存在，改为在 §3 加一段 |
| 4 chat-fallback 规则 | 两条规则 | `workflows/generate-pptx.md` 两阶段确认块之后 | 措辞从"八项确认 tier"改为 Stage 1 / Stage 2 |

**门禁约束**（`scripts/attribution_guard.py`，fail-closed，失败 exit 78）：只检查 frontmatter 三个精确值各出现一次 + `sponsors` 字段、`SKILL.md` 中恰好一次的门禁调用标记、`LICENSE` 的 sha256、9 个入口脚本的 import 与调用形状。**不检查 `name:` 字段，不哈希正文**——以上 4 个 commit 全部兼容。

**验证**：`attribution_guard.py` 在新目录返回 0（已做）；`config.py`／`image_gen.py` 编译通过、`USER_CONFIG_DIR = ~/.pptx-generator`（已做）；小题目跑一次 Quick 确认封面行触发（**未做**，待安装后实测）；安装到程小帮（12,962 个文件仍超 2000 文件上限，沿用"精简副本过接口 + rsync icons"的办法，**未做**）。

**工作量**：约 1 人日（移植 0.5 + 验证与安装 0.5）。

---

## 七、需要拍板

| # | 事项 | 建议 | 理由 |
|---|---|---|---|
| 1 | 旧版中文模板（招商银行、中国电建、重庆大学 deck；中国电建、中汽研、中国电信品牌；7 套旧 layout）已被官方移除，是否保留为本地模板包？ | 先不保留，有业务引用再单独迁移 | 当前副本里这些目录名已乱码、实际不可用，说明近期无人依赖 |
| 2 | 改名 `pptx-generator` 是否继续？ | 继续 | 与官方插件并存的前提 |
| 3 | 配置目录用 `~/.pptx-generator` 还是沿用官方的 `~/.ppt-master`？ | 沿用官方目录 | 目前本机没有 `.env`；共用后配一次 key 两边生效 |
| 4 | 升级窗口 | 本周内 | 官方约 2–3 周发一个小版本，越拖 rebase 成本越高 |

**实际处理（2026-12-01）**：1 不保留旧模板（需要时从官方 v2.13.0 tag 取）；2 继续改名；3 **按原样保留 `~/.pptx-generator`**，保证行为与旧版零变化，日后要共用只需改 `scripts/config.py` 一行；4 已执行。交付目录按官方发布 ZIP 口径不含 `scripts/tests/`。

---

## 附录 A：改动清单（精确到文件）

副本相对 v2.13.0 共 174 个差异文件：61 个修改、55 个删除、58 个重命名（乱码）。

**A. 人工改动（4 个文件）**

| 文件 | 内容 |
|---|---|
| `SKILL.md` | +28 行：规则 11–16（16 行）、Rule 17（4 行）、chat-fallback 内容规则 + 投递规则（8 行）；另 frontmatter `name` 与触发词改名 |
| `references/strategist.md` | §VIII 门槛由 three-layer 改 four-layer，新增第 4 条"封面行强制" |
| `references/image-generator.md` | 新增 `Cover Background — Engine Preference` 小节 |
| `scripts/project_manager.py` | −7 行后缀守卫（疑似误删，不建议保留） |

**B. 纯改名（48 个文件）**

`references/animations.md`、`references/executor-base.md`、`scripts/config.py`（`USER_CONFIG_DIR`）、`scripts/docs/image.md`、`scripts/docs/update_spec.md`、`scripts/generate_examples_index.py`、`scripts/image_backends/backend_*.py`（13 个）、`scripts/image_gen.py`、`scripts/image_sources/provider_*.py`（5 个）、`scripts/notes_to_audio.py`、`scripts/rotate_images.py`、`scripts/source_to_md.py`、`scripts/source_to_md/_conversion_profile.py`（`PROFILE_SCHEMA`）、`scripts/svg_editor/__init__.py`、`scripts/update_repo.py`、`scripts/visual_review.py`、`templates/README.md`、`templates/brands|charts|decks|icons|layouts` 下的 README 与 `CHART_STYLE_GUIDE.md`、`workflows/` 下 10 个文件。

**C. v2.12.0 旧状态文件（9 个，非定制）**

`references/image-base.md`、`references/image-layout-patterns.md`、`scripts/svg_finalize/align_embed_images.py`、`scripts/svg_finalize/embed_images.py`、`scripts/svg_position_calculator.py`、`scripts/svg_to_pptx/drawingml_elements.py`、`scripts/svg_to_pptx/pptx_discovery.py`、`scripts/update_spec.py`（仅丢可执行位）、`templates/design_spec_reference.md`。

**D. 其他**

- 删除 55 个：`references/ai-image-comparison/` 全目录。
- 乱码 58 个：`templates/brands/{中汽研,中国电建}`、`templates/decks/{招商银行,中汽研,中国电建,中国电信,重庆大学}` 下的文件。

## 附录 B：分析口径

- **基线判定**：对副本 12,088 个文件计算 git blob 哈希，与 48 个官方 tag 逐一比对。v2.13.0 命中 212/265 个文本文件，次优 v2.12.0 为 208、v3.0.0 为 181。早先记录的基线提交 `a9ce6759` 已不可解析（官方 v5.0.0 重写历史移除 examples/），v2.13.0 为等价锚点。
- **改动归因**：先按 blob 匹配其他 tag 剔除旧状态文件，再对剩余文件做"改名归一化后逐行配对"，无法配对的行即实质改动。
- **冲突数**：临时克隆中以 v2.13.0 为基叠加副本并提交，`git merge v6.10.1` 统计，随后中止、未留痕。
- **未验证项**：升级方案尚未执行；`PROFILE_SCHEMA` 是否被读取端校验未找到证据，建议不改；新版在托管平台上的表现需升级后实测。
