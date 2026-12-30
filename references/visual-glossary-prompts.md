# Visual Glossary & Copy-Paste AI Prompts

Use these exact terms when describing why a UI feels off or what aesthetic you
want any AI coding assistant to build.

## 6 Core Terms (Chinese ↔ English)

| # | Chinese | English | 1-Line Plain Meaning |
| :---: | :--- | :--- | :--- |
| 1 | 沉浸氛围光晕 / 状态栏穿透 | Ambient Aurora Glow / Edge-to-Edge Bleeding | Soft radial light spills behind the status bar and melts into the canvas—no hard-cut header block. |
| 2 | 单焦点主按钮 | Single Focal Point | Only one high-contrast primary action button per screen so the eye knows where to tap immediately. |
| 3 | 渐进式信息披露 / 降权微徽章 | Progressive Disclosure / De-emphasized Badge | Secondary controls shrink into quiet corner badges or inline text links instead of blocking mid-screen. |
| 4 | 轻玻璃拟态 + 顶部微高光边 | Translucent Surface + Specular Rim | Slightly see-through panels with a crisp `0.5px` white edge instead of thick gray/black borders. |
| 5 | 大半径漫射软阴影 / 色调分层 | Diffuse Ambient Shadow / Tonal Elevation | Depth via gentle luminance shifts and wide, ultra-soft shadows (`opacity ≤ 10%`). |
| 6 | 去盒化排版 + 极细发丝线 | Frameless Layout + Hairline Divider | List rows sit directly on the canvas with `0.5px` hairlines—no white boxes inside gray pages. |

---

## Ready-to-Copy Prompts

### Plan A: Ambient Aurora (Default / Modern)
> 请做成 **Edge-to-Edge 沉浸氛围光晕风（Ambient Aurora Glow）**：顶部用 2–3 团低饱和径向渐变自然穿透状态栏并融进整页画布（浅色 `#F5F6FA` / 深色 `#0A0D14`），去掉硬切深色卡片和厚重边框；核心标题直接浮在柔光上，保留唯一高对比实心主按钮；次要入口降权收束到顶部微徽章；卡片全部回正 `0°`，用半透明轻玻璃（Translucent Surface）+ `0.5px` 白色高光边（Specular Rim）+ 大半径极淡漫射柔影；底部列表采用无外框（Frameless）+ `0.5px` 发丝线（Hairline Divider）排版，参考 Apple Music / Endel 的通透克制感。

### Plan B: Quiet Editorial (Magazine / Reading)
> 请做成 **静谧杂志纸感风（Quiet Editorial）**：整页统一暖灰宣纸底 `#F6F4EF`（深色哑光炭黑 `#111214`）配极淡纸纹，参考 Kinfolk / Apple Journal；主标题用 Serif 衬线体，小眉标用等宽大写字母拉开字距；模块间只用 `0.7px` 印刷细线（Editorial Rules）与留白分层，拒绝多余白盒与歪斜装饰卡，底部导航栏与弹窗底色同步保持暖纸/炭黑质感。

### Refactor Prompt for an Existing "AI-Looking" Screen
> 请先按反 AI 味清单诊断当前页面的割裂点：合并互相打架的组件风格、移除硬切色块与套娃白盒、删掉冗余说明小字、把倾斜卡片回正 `0°`、统一浅白/深黑双模式并让状态栏与底部导航栏完全联动。
