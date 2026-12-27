# PTCG Card Pack Skill (v1.1)

[中文说明](#中文说明) | [English](#english)

---

## 中文说明

一个极简、高质感的通用 Agent Skill：把你的插画或 AI 生成图片，一键封装为 **单个自包含 HTML 文件** 的 PTCG Pocket 风格撕包体验。

### v1.1 核心亮点

- **自动匹配 Prompt 语言**：自动识别用户输入语言（简体/繁体中文、英文、日文、韩文等），动态生成页面全部文案——标题、卡包名、卡牌名、滑动/翻牌提示、`360°` 赏析、自动旋转/回正/导出海报/关闭按钮及提示弹窗（仅保留通用的 `SR` / `SSR` / `UR` 稀有度徽章）。
- **独立平整典藏卡背**：每次单独生成对称、平整硬挺的烫金/雕花实体卡背，严禁直接复用带褶皱的铝箔卡包封面作为卡背。
- **无缺口物理撕包与连续「撕拉」音效**：切割前彻底裁净卡包黑边，撕裂层铰链支点（`transform-origin`）随实时进度同步移动，告别中间缺角；内建 Web Audio 实时合成「撕拉」引擎，叠加金属纤维颗粒感与拖动速度调制，松手即停。
- **非纯黑氛围舞台**：根据卡图风格动态搭配雾面渐变柔光舞台与透视反光地面，拒绝死黑背景。
- **2.5D 四层景深闪卡（`SSR` / `UR`）**：拆分前景主体抠图层（`fg`）与深度背景层（`bg`），在角色背后嵌入细纹暗雕/微晶镭射与缓慢旋转的星盘纹章，边框与文字稳稳钉死表层不做视差；采用 `soft-light` / `overlay` 克制反光，避免廉价彩虹与过曝。
- **360° 自由旋转赏析与一键导出 PNG 海报**：翻牌后正下方直出 `360° 赏析` 按钮（摊牌页点击任意卡片同样进入），带真实金属厚度切面、惯性拖拽旋转、自动旋转（`SSR`/`UR` 默认开启）、回正及原生 Canvas `1080×1508` 高清海报导出。
- **手机陀螺仪倾斜反光**：支持 `DeviceOrientationEvent` 随手势/机身倾斜流动光泽，安全兼容 iOS 13+ 权限申请。

### 使用方法

1. 将 `SKILL.md` 放入你的 Agent 技能目录（例如 `~/.agents/skills/ptcg-card-pack/SKILL.md`）。
2. 上传图片并直接发送指令：
   - `"@ptcg-card-pack 将这组图片做成PTCG风格卡包"`
   - `"@ptcg-card-pack Wrap these illustrations into a PTCG-style booster pack"`
   - `"@ptcg-card-pack このイラストでPTCG風のカードパックを作って"`

### 文件结构

- `SKILL.md` — 技能核心规则与生成流程
- `README.md` — 中英双语说明文档
- `CHANGELOG.md` — 版本更新日志
- `LICENSE` — MIT 开源协议

---

## English

A minimalist, art-first Agent Skill that turns your illustrations or AI-generated images into a luxury, PTCG Pocket-style tear-open booster pack in a **single self-contained HTML file**.

### Highlights in v1.1

- **Automatic Prompt Language Matching**: Automatically detects your prompt language (English, Chinese, Japanese, Korean, etc.) and localizes all UI labels, card names, hints, buttons, tooltips, and toast messages while keeping `SR` / `SSR` / `UR` badges universal.
- **Dedicated Flat Collector Card Back**: Always generates a separate, flat, symmetrical embossed card back—never reusing the wrinkled foil booster pouch.
- **Gap-Free Progressive Tear Physics & Continuous Foil-Rip Audio**: Black margins are tight-cropped before slicing; the torn strip hinges directly at the live drag point (`${pct}% 100%`) so no gap or notch appears mid-tear. Includes real-time Web Audio velocity-driven foil-rip synthesis + soft crystalline chimes.
- **Atmospheric Non-Black Staging**: Replaces flat black backdrops with frosted radial lighting and a subtle perspective floor matched to your artwork's palette.
- **2.5D Layered `SSR` / `UR` Foil Cards**: Separates foreground cutout (`fg`) and atmospheric background (`bg`) behind pinned luxury borders, fine guilloché foil etching, and a rotating celestial crest behind `UR` artwork. Uses balanced `soft-light` / `overlay` sheen without overexposure.
- **360° Rotatable Inspect & One-Click PNG Export**: Shows a sleek `360°` inspect button immediately after flipping each card (and on click in the final spread) with extruded metallic slab edges, inertia rotation, auto-rotate (default on for `SSR`/`UR`), reset, and native Canvas `1080×1508` PNG poster export.
- **Mobile Gyroscope Tilt**: Supports `DeviceOrientationEvent` tilt sheen with safe iOS 13+ permission gating.

### Usage

1. Place `SKILL.md` in your agent's skills directory (e.g., `~/.agents/skills/ptcg-card-pack/SKILL.md`).
2. Upload your artwork and prompt your agent in any language:
   - `"@ptcg-card-pack Wrap these illustrations into a PTCG-style booster pack"`
   - `"@ptcg-card-pack 将这组图片做成PTCG风格卡包"`
   - `"@ptcg-card-pack このイラストでPTCG風のカードパックを作って"`

### Repository Structure

- `SKILL.md` — Core skill instructions and workflow
- `README.md` — Bilingual (Chinese / English) documentation
- `CHANGELOG.md` — Release history
- `LICENSE` — MIT License

## License

MIT
