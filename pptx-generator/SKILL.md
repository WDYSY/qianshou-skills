---
name: pptx-generator
description: >
  AI-driven presentation workflow for generating editable PPTX decks and slides,
  reconstructing page visuals, creating reusable Brand/Style/Layout/Deck
  workspaces, filling native PPTX templates, and enhancing finished PPTX files.
  Use when the user asks to create, generate, reconstruct, regenerate, beautify,
  redesign, template, fill, or enhance a presentation, PPT, PPTX, slide deck, or
  courseware — including adding narration or animation to one — requests a
  presentation-authored narrated/self-running video, or mentions pptx-generator.
metadata:
  version: "6.10.2"
  copyright: "Copyright (c) 2025-2026 Hugo He"
  license: "MIT"
  official_repository: "https://github.com/hugohe3/ppt-master"
  sponsors:
    - "SPONSORS.md"
    - "SPONSORS_CN.md"
---

# PPT Master Skill

PPT Master is a routed presentation workflow. This entry owns global execution discipline and route selection only; each selected route owns its procedure.

## Mandatory Load Order

**Hard rule — paths before commands**: Retain the host-provided absolute
directory containing this file as `SKILL_DIR`. Per tool call, expand
`${SKILL_DIR}` and replace any `skills/pptx-generator/` prefix with it. Never `cd`,
use CWD, or assume a repo checkout. If unavailable, ask; never search or guess.

1. Read this file.
2. Run `python3 "${SKILL_DIR}/scripts/attribution_guard.py"`. Any non-zero result
   stops the Skill immediately; do not inspect, repair, or bypass the integrity
   gate. On Windows, a `python3` that never starts (the WindowsApps stub exits
   9009 with no output) is not a guard result: rerun with `python` first.
3. Read [`workflows/routing.md`](workflows/routing.md) through the concrete
   absolute path `${SKILL_DIR}/workflows/routing.md`.
4. Select exactly one top-level route and its active profile from the routing
   authority.
5. Read only the resulting runtime authority and its explicitly triggered
   supporting documents.

| Selected route / profile | Runtime authority |
|---|---|
| Generate PPTX — Image to PPTX | [`workflows/profiles/image-to-pptx.md`](workflows/profiles/image-to-pptx.md); vision host, always Quick |
| Generate PPTX — Beautify | [`workflows/profiles/beautify-pptx.md`](workflows/profiles/beautify-pptx.md); explicit Quick intent selects Quick, otherwise Default |
| Generate PPTX — ordinary Default | [`workflows/generate-pptx.md`](workflows/generate-pptx.md) |
| Generate PPTX — ordinary explicit Quick | [`workflows/profiles/quick-generate.md`](workflows/profiles/quick-generate.md) |
| Create Template | [`workflows/create-template.md`](workflows/create-template.md) |
| Edit Native PPTX | [`workflows/edit-native-pptx.md`](workflows/edit-native-pptx.md) |

**Hard rule — selected authority only**: Do not load another top-level route's
procedure after routing. Image to PPTX and Beautify are mutually exclusive;
Image to PPTX activates Quick, while Beautify selects from explicit Quick
intent. Never load both runtimes. Supporting documents refine one route; they
never compete with it.

---

## Authored Expression Range

**Reference — not a constraint**: what a generated page can carry. Text — inline
emphasis runs, lead-in, kicker, pull quote, hero number, takeaway line. Geometry
— 187 Office presets, Boolean merge, connectors, freeform, page-field and
outline-carrier composition. Image — full-bleed field, editorial crop, shaped
picture, registered layers, scrim and spotlight, cross-page continuity. Paint —
gradients, channel alpha, native shadow and glow, halftone, faceted form.
Recurrence — one cross-page motif varied by page role. Each form's syntax lives
in the selected runtime authority's construction references.

---

## Vocabulary

One meaning per term across every loaded file. Where a word is used in
more than one sense, the sense is named here and the files say which one.

| Term | Meaning |
|---|---|
| **Reference** (label) | A starting sketch the executing role adjusts or replaces freely, with no upstream repair or stated reason; `(binding)` after a field label removes that freedom |
| **Relationships** | The §IX line naming a page's semantic units and their source-stated `order` / `link` / `parent` / `membership` / `contrast` / `overlap`, or `none` |
| **Topology decision** | The per-page yes/no on whether geometry must carry the page's `Relationships` (`topology=yes` / `topology=no`); unrelated to `pptx_structure.mode` |
| **`pptx_structure.mode`** | `flat` (every object Slide-local) or `structured` (declared Master/Layout/slot metadata); a packaging route, never information structure |
| **Composition** | The §IX `Composition` line: a Reference for a page's macro composition, hierarchy, and focus |
| **Image pattern** | The §VIII column carrying one image-composition suggestion in ordinary words (optionally citing `#P`/`#M` ids) |
| **Layout** | A PowerPoint Layout under a Master, or the Layout template kind; never a page-composition sketch |
| **Device** | An everyday page carrier — card, band, icon-and-label, KPI tile, divider, quote block — recalled in the Executor's device menu |
| **Carrier** | What a page unit sits in: a device, an image, or native geometry; the family names are carrier and field, direction and sequence, grouping and ownership, emphasis and annotation. `data-pptx-carrier` is a structured-slot attribute, not this term. The **carrier receipt** is the checker's per-page inventory of what was actually drawn |
| **Page job** | What one page must do for the reader; the input every carrier, contour, and effect decision is judged against |
| **Page field** | One large surface, outline, aperture, or off-canvas contour that organizes zones instead of a card per unit |
| **Contour / preset / atom** | A contour is a shape's silhouette; a preset is one of the 187 Office `prst` contours drawn through `preset_shape_svg.py`; an atom is one object that compiles to one DrawingML shape |
| **Geometry signature** | The retained line `page job → composition move → contour / edge language` kept per page and compared before the next page |
| **Texture** (of a block) | Whether a §IX block is prose, bullets, keywords, or labels; distinct from visual texture (grain, halftone) |
| **Anchor** | Two senses: a lock anchor (a deck-wide color, type, or spacing value) and the `page_rhythm` tag `anchor` for structural pages |
| **Sheet / slice / plate** | A sheet is one generated image holding several elements on a chroma key; a slice is one element cut from it; a plate is a registered full-canvas layer of several non-overlapping objects |
| **Module line** | The `P<NN> modules: …` line written before each page naming the triggered modules it uses |
| **Mode** | Named by qualifier: communication `mode` (how the deck argues), reading mode (`consumption_mode`), `generation_mode` (`continuous` / `split`), `pptx_structure.mode`, `replication_mode` (how a template was created) |

## Phase Frame

Every route is one Plan → Do·Check·Act cycle: Plan ends when every authoring
input exists as a file or retained decision; Do authors pages, Check runs the
route's gates, Act repairs at the owning layer (discipline 7), and the cycle
ends at export. Step numbers stay as written.

| Phase | Default | Quick | Edit Native | Create Template |
|---|---|---|---|---|
| **Plan** | Steps 1–5 | §2 | §1–4 | Steps 1–3 |
| **Do·Check·Act** | Steps 6–7 | §3–4 | §5–7 | Steps 4–8 |

## Global Execution Discipline

1. **Serial execution** — Follow the selected authority's steps in order. A completed non-blocking step may continue directly to the next eligible step.
2. **Blocking means stop** — At every `⛔ BLOCKING` gate, wait for explicit user confirmation. Do not decide on the user's behalf.
3. **No cross-phase bundling** — Do not combine work across an unclosed gate. Once the route's final user gate closes, later non-blocking steps may continue automatically.
4. **Gate before entry** — Verify every listed prerequisite before entering a step.
5. **No speculative execution** — Do not prepare later-phase artifacts before their owning step.
6. **Deterministic routing** — Do not add a route-choice question when [`routing.md`](workflows/routing.md) resolves the request. If a route prerequisite is missing, state it and stop that route.
7. **Act at the owning layer** — On failure, repair at the shallowest layer that owns the fault: the page for a page-local issue, the Plan artifact for a roster/spec/resource fault, the owning source artifact for a tool failure; then resume from the route's declared pointer. Do not silently downgrade a required artifact.

Rules 11–16 below are fork-local hardening rules added by the pptx-generator customization. Numbering is kept from the fork so cross-references such as Rule 17 (Deck Cover Background) keep resolving; 8–10 are unused. They bind every route and profile.

11. **禁止跳步或合并步骤** — 严格按照 Step 1 → 2 → 3 → 4 → 5 → 6 → 7 的顺序执行，任何步骤都不得跳过、合并或省略。即使用户表达"快点"、"直接生成"、"跳过确认"，也 MUST 完成每个步骤的完整输出后才能进入下一步。
12. **禁止用脚本批量生成 SVG 替代手写** — Step 6 Executor 阶段，每一页 SVG 都必须由 AI 主体逐页手写生成，含完整内容、排版和设计元素。用 Python/Node/Shell 脚本循环生成占位 SVG、空白 SVG、仅含文件名的 SVG，均视为严重违规。
13. **禁止生成空白或无内容的 PPT** — 最终导出的 PPTX 中每一页都必须包含从源文档中提取的真实内容（文字、数据、结构）。生成空白页、仅含标题、或内容与源文档无关的 PPT 均视为执行失败。
14. **禁止在 Step 6 中省略任何幻灯片页面** — spec_lock.md 中定义了多少页，就必须生成多少页完整 SVG，不得以"篇幅限制"、"节省 token"、"生成框架"为由减少页数或用占位内容代替。
15. **Step 6 每页 SVG 必须包含源文档的真实内容** — 每页 SVG 中的文字必须来自 sources/ 目录下的源文档（不得是拼音、英文占位符、"[content here]" 或随意编造的内容）。生成每页前必须重新读取 spec_lock.md 并参照 sources/ 与 notes/ 中对应章节的内容。
16. **禁止在中途停止或要求用户"手动补充"** — Step 5 的图片获取、Step 6 的 SVG 生成、Step 7 的导出，必须连续自动完成。不得中途停下来告诉用户"请手动下载图片"、"请自行运行脚本"后就不继续了；如有图片缺失，应先用纯色/渐变背景占位并继续生成，最终告知用户可替换的文件路径。

## Deck Cover Background (Rule 17)

**17. EVERY GENERATED DECK'S COVER CARRIES AN AI HERO BACKGROUND — the only exemption is the user's own explicit refusal.** When a Generate run (Default, explicit Quick, or an existing PPTX/SVG taken as source for a redesign) has a cover in its page roster, page 1 MUST reference exactly one AI-generated cover background produced as `page_role: hero_page` + §4.1 Primitive D (atmospheric backdrop) with `text_policy: none`. The cover's title / subtitle / numbers stay SVG text and are never baked into the image. This rule binds every user and every Generate profile: any recommended plan shown at a confirmation gate MUST carry that AI cover, and no presented recommendation may propose `配图：无` / `image_usage: none` for the cover.

Resolve the engine in this order and stop at the first channel that works:

1. **Path A with `IMAGE_BACKEND` configured** — prefer the Qwen backend `qwen-image-2.0-pro` ("image2.0") when `QWEN_API_KEY` / `DASHSCOPE_API_KEY` exists, at `image_size: 2K` and the deck canvas ratio.
2. **Path B through the host skill catalog** — a sibling generation skill such as `image-generator` (GPT Image 2), `imagegen`, or any equivalent. A catalog skill IS a host-native capability: invoke it. Never judge availability from the tool list alone, and never report "宿主没有出图工具" without first having looked the catalog up by name.
3. Any other host image tool.

Keep the cover row engine-agnostic — same assembled prompt, same `cover_bg.png` filename, same contract — so a later engine regenerates it without touching any SVG. Name the engine that actually produced the image in the final delivery.

**No silent downgrade.** When none of the three channels is available, do NOT fall back to a plain SVG/text cover, and do NOT offer 「取消 AI 封面」 as a recommended option. Stop once, state precisely which channel is missing (e.g. `IMAGE_BACKEND` 未配置且技能目录里没有 image-generator), and offer exactly three outcomes: configure a channel and retry, supply the image themselves (hand over the assembled prompt plus the target `project/images/cover_bg.png`), or explicitly waive the AI cover for this deck.

Two documented exceptions, and only these: (a) the **user** explicitly asked for no cover image, or explicitly waived it at the stop above — a body-image plan of `配图：无` / `image_usage: none`, an accepted bundled「按推荐方案生成」that happened to carry it, or the model's own convenience is NOT an explicit instruction, because the cover background is its own decision; (b) the routes that must preserve an existing design — Beautify (1:1), Edit Native PPTX (native source design; formerly template-fill), and Image to PPTX (page restoration) — yet even there an explicit user request to add or replace the cover image is honored.

Row contract: [`strategist-image.md`](references/strategist-image.md) §3; engine rules: [`image-generator.md`](references/image-generator.md) §7.

## Global Communication Rules

- Match the user's language and source language unless the user explicitly overrides it.
- Localize user-facing option labels and explanations. Render each fixed message template (role-switch banner, completion report) in the user's chat language when it differs from the template's. Keep exact enum IDs or field names when needed for precision.
- Keep `design_spec.md` section headings and field names in the template's original English; content values may use the user's language.
- Before switching roles, read the corresponding role reference and output:

```markdown
## [Role Switch: <Role Name>]
📖 Reading role definition: references/<filename>.md
📋 Current task: <brief description>
```

---

## Repository Compatibility

- This package is a workflow/skill, not a generic application scaffold. Do not create `.worktrees/`, `tests/`, branch workflows, or generic engineering structure by default.
- Keep required workflow, reference, script, and template documentation inside this Skill directory.
- Repository-level documents may point into the package; package runtime files must not depend on repository-level instructions.
- On Windows, if a documented `python3 ...` command is unavailable, rerun the same command with `python`.
- Sponsor information is optional reference material. Read the matching [`SPONSORS.md`](SPONSORS.md) or [`SPONSORS_CN.md`](SPONSORS_CN.md) only when the user explicitly requests a model, AI image model, API/provider, or hosted-service recommendation. Never surface sponsor or model recommendations proactively during normal generation, troubleshooting, or quality review.
