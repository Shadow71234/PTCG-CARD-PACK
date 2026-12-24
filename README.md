# PTCG Card Pack Skill (`ptcg-card-pack`)

An open-source AI Agent Skill that transforms any set of user-provided or AI-generated illustrations into a **minimalist, luxury PTCG Pocket-style tear-open booster pack** as a single self-contained HTML file.

这是一个开源的 AI Skill，可以将任意一组 AI 绘画或插画作品，快速打包成一个**极简、典藏级、完全不剧透**的单文件互动 **PTCG 风格铝箔卡包**网页。

## Highlights / 核心特性

- **Dynamic Theme Matching / 动态主题定制**：根据上传图片的题材与配色（古风、赛博朋克、奇幻星空、暗黑哥特、日系清新等）自动生成专属的**完全不透明金属铝箔封面**、背景聚光灯、字体与音效音阶，绝不固定某一种画风。
- **Spoiler-Free Swipe-to-Tear / 零剧透划开撕包**：将铝箔袋无缝切分为可撕开的顶封条与袋身，支持手指/鼠标沿虚线划开，撕开后卡牌全部**背面朝上**并透出对应稀有度的脉冲光晕，再逐张 **3D 翻牌** 揭晓。
- **Distinct `SR` / `SSR` / `UR` Materials / 去曝光三档材质**：摒弃易泛白过曝的 `color-dodge`，采用 `soft-light` / `overlay` 与压稳明度的底图处理，区分三档独立边框、暗纹肌理与光影折射：
  - **`SR`**：哑光拉丝箔，简约细框，克制斜向柔光。
  - **`SSR`**：珠光贝母菱格暗纹，双层渐变框与四角包角，柔和虹彩折射。
  - **`UR`**：博物馆级浮雕厚框、双层内线、皇冠角饰与放射状暗纹。
- **Refined Web Audio SFX / 温润拟真音效**：内建零外部依赖的 Web Audio 合成音效（细腻铝箔颗粒撕裂声 + 五声音阶/水晶泛音清鸣和弦，无刺耳锯齿波与爆音），附带极简静音开关。
- **Single Self-Contained HTML / 单文件即开即玩**：所有图片自动压缩并内联为 Base64 Data URI，无需后端或构建工具，浏览器直接打开即可分享与游玩。

## Repository Structure / 目录结构

```text
ptcg-card-pack/
├── SKILL.md       # Skill instructions & YAML frontmatter
├── README.md      # Bilingual documentation
├── LICENSE        # MIT License
└── .gitignore
```

## Usage / 使用方法

### Install in Agent Platforms / 导入到支持 Skill 的平台
1. Download or clone this repository into your skills directory (e.g., `skills/ptcg-card-pack/`), or upload `SKILL.md` directly via your platform's Skills Manager UI.
2. Attach your images and prompt:

```text
@ptcg-card-pack 将这三张图片弄成 PTCG 风格卡包
```

### Manual Push to GitHub / 手动推送到 GitHub

```bash
cd ptcg-card-pack-skill
git init
git add .
git commit -m "Initial commit: add ptcg-card-pack skill"
git branch -M main
git remote add origin https://github.com/<your-username>/ptcg-card-pack.git
git push -u origin main
```

## License

Released under the [MIT License](./LICENSE).
