# Ambient Editorial UI (`ambient-editorial-ui`)

> 治好 AI 做 UI 爱画「硬切深色方块、满屏彩色药丸、歪斜装饰卡、套娃白盒」的通用高审美设计 Skill。
>
> A cross-platform, anti-AI-slop UI art-direction skill with two cohesive design languages (**Ambient Aurora** + **Quiet Editorial**), exact `2×2` light/dark tokens, copy-ready platform recipes, and an interactive visual glossary lab.

---

## 解决什么痛点？

很多时候你让 AI 生成 App 或网页界面，会觉得“说不上哪里怪，就是一眼 AI、不够高级”。真正的原因通常是**组件语言割裂**：同一个页面里同时塞进了深色科技方块、黑白大药丸、粗描边仪表盘、歪 2° 的拍立得和设置页风格白盒子。

这个 Skill 把经过真机打磨的双风格高审美体系沉淀成可直接复用的工程规范与 Prompt：

| 风格 | 气质参考 | 适用场景 | 浅色底 | 深色底 |
| :--- | :--- | :--- | :--- | :--- |
| **方案 A · 沉浸氛围光晕流 (`AURORA`)** | Apple Music / Endel / VisionOS | 音视频首页、效率工具、个人仪表盘 | `#F5F6FA` | `#0A0D14` |
| **方案 B · 静谧杂志纸感流 (`EDITORIAL`)** | Kinfolk / Things 3 / Apple Journal | 阅读、播客书架、笔记、长期学习 App | `#F6F4EF` | `#111214` |

## 交互式名词 × 视觉效果对照实验室

仓库自带离线自包含网页 **`preview/ui-aesthetic-glossary.html`**：
1. **全景手机定位解剖图**：点击 ①～⑥ 编号，高亮查看每一处效果对应的专业名词与精确参数（支持浅白 / 深黑切换）。
2. **6 组「❌ AI 味反例 vs ✅ 高级感正例」**：直观对比，一键复制对应描述句。
3. **万能审美提示词拼接器**：勾选想要的视觉特征，直接生成发给任意 AI 的重构指令。

## 目录结构

```text
ambient-editorial-ui/
├── SKILL.md                              # Skill 主入口（Agent 按需自动触发）
├── README.md                             # 本说明文档
├── LICENSE                               # MIT 开源协议
├── preview/
│   └── ui-aesthetic-glossary.html        # 离线交互式设计名词对照实验室
└── references/
    ├── design-tokens.md                  # 2×2 完整色值、光晕、阴影、圆角与字阶 Token
    ├── anti-ai-slop-checklist.md         # 12 条「去 AI 味」硬性红线自检表
    ├── platform-recipes.md               # Jetpack Compose / React+Tailwind / SwiftUI 代码模板
    └── visual-glossary-prompts.md        # 中英双语名词表与场景化一键指令
```

## 如何在不同 AI 工具里使用

### 1. Antigravity
将本仓库目录复制到全局技能目录（或项目 `.agents/skills/`）即可自动识别：
```bash
git clone https://github.com/erenyeagerfreedo-eng/ambient-editorial-ui.git ~/.gemini/config/skills/ambient-editorial-ui
```

### 2. Claude Code / Cursor / Codex / 其他支持 SKILL.md 的工具
将其放入对应工具的 `skills/` 目录，或在对话中直接引用 `SKILL.md` 与 `references/`：
```bash
git clone https://github.com/erenyeagerfreedo-eng/ambient-editorial-ui.git
```

### 3. 直接作为 Prompt 复用（无需安装）
双开浏览器打开 `preview/ui-aesthetic-glossary.html`，用底部的「万能审美提示词拼接器」一键复制给 ChatGPT / Claude / Gemini 即可。

## License

MIT © 2026 [erenyeagerfreedo-eng](https://github.com/erenyeagerfreedo-eng)
