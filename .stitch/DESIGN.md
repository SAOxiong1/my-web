# Design System: 食光 · 今天吃什么 (my-web-redesign)

## 1. Visual Theme & Atmosphere
- **Brand Identity**: **食光（营地食单 / FRONTIER COOKBOOK）** — 结合「荒野西部营地菜单」暗黑复古编辑风与「奶蛙」趣味互动的选餐转盘与家常菜谱网页。
- **Mood & Aesthetic**:
  - **主舞台（Dark Frontier Editorial）**：深炭黑与烟熏木棕底色，搭配双层细线画框（`border` + `outline`）、温暖羊皮纸文字、铁锈红主按钮与篝火金焦距点缀，沉稳而有故事感。
  - **揭晓弹窗（Vintage Parchment Bounty Poster）**：转盘抽中后以复古泛黄羊皮纸「WANTED 悬赏海报」全屏揭晓，形成明暗强反差与仪式感。
  - **情感化互动**：以吉祥物「奶蛙」贯穿转盘中心、营地摸摸互动区与菜谱卡片角标，平衡西部复古的硬朗气质。

---

## 2. Color Palette & Roles

> 说明：当前 `index.html` 实际生效的是最末层「荒野西部：营地菜单」暗色主题（`color-scheme: dark`）。原 CSS 中保留了部分旧语义变量名（如 `--green` 实际映射为铁锈红 `#a94736`），以下均以**最终渲染生效值**为准。

### 2.1 Core Dark Campfire Palette (主界面)
| Role | Hex / Value | CSS Token | Usage |
| :--- | :--- | :--- | :--- |
| Canvas Background | `#171716` | `--paper` | 全局页面底色；辅以 `#71604a → #40392f → #211f1a → #151515` 径向营火氛围渐变 |
| Elevated Card Surface | `#211f1d` / `#211f1c` | `--card` | 主卡片、菜谱卡片、弹窗、音乐面板背景 |
| Soft Surface | `#292622` | `--surface-soft` | 提示条、表单底板、次级按钮、歌单项底色 |
| Interactive Surface | `#302d29` | `--surface` | 交互控件底层、次级表面 |
| Primary Ink (Text) | `#eee7d9` | `--ink` | 主标题、正文与高对比度文字（标题强调处用 `#f2eadb` / `#f3e7d1`） |
| Secondary Ink | `#c6bca9` | `--ink-soft` | 正文介绍、菜品说明、步骤与清单正文 |
| Muted Ink | `#a99e8b` | `--muted` | 辅助说明、日期、标签标题、页脚文字 |
| Primary Accent (Frontier Rust) | `#a94736` | `--green` | 主品牌强调色、主按钮渐变起色（`#a44735 → #782e27`）、选中态、进度条（`#b34e38`） |
| Primary Accent Dark / Hover | `#7e3028` / `#b44e39` | `--green-dark` | 主色深阶（`#7e3028`）及主按钮悬停提亮态（`#b44e39`） |
| Primary Accent Tint | `#3a2824` / `#392520` | `--green-tint` | 筛选标签与收藏按钮选中态填充底色 |
| Highlight / Ember Accent | `#d27655` / `#d05c45` | `--orange-text` | 主标题 `<em>` 强调字、转盘指针（`#d85b43`）、辣度标签文字（`#e6a17b`） |
| Warm Gold / Brass Accent | `#c09a66` / `#e4ab54` | `--focus` | 键盘聚焦环（`#e4ab54`）、Kicker 眉标（`#b99062` / `#c09a66`）、图标与计数高亮（`#e5bc79`） |
| Primary Border / Divider | `#51483c` | `--line` | 卡片内分隔线、输入框与次级边框；外框强化用 `#645744` / `#6a5a44` |
| Soft Border | `rgb(222 205 174 / 18%)` | `--line-soft` | 柔和描边、顶栏/区块分隔线（`25%–28%` 不透明度） |

### 2.2 Semantic Tags & Status Colors
- **常规菜系标签（`.tag`）**：背景 `#303327` / 边框 `#5e634c` / 文字 `#d2c69f`
- **辣度标签（`.tag.spice`）**：背景 `#392823` / 边框 `#77483a` / 文字 `#e6a17b`
- **选中态高亮边框**：筛选 Chip `#df5c43`，次级切换/收藏按钮 `#b9553e`

### 2.3 Roulette Wheel 8-Slice Palette (转盘八格配色)
采用低饱和做旧西部复古色系，外环描边 `#d4c5a5`（9px），中心奶蛙圆盘背景 `#2b2924`：
1. 焦糖铁锈 `#a85b3d`
2. 荒原苔绿 `#6d7755`
3. 赭石麦金 `#c28d4b`
4. 鼠尾草灰蓝 `#596b67`
5. 烟熏铜棕 `#9c623f`
6. 岩石暖灰 `#6d6258`
7. 砖红落日 `#bd6a46`
8. 橄榄草绿 `#6f7955`

### 2.4 Bounty Poster Sub-Palette (悬赏海报揭晓弹窗)
- **遮罩层**：`rgb(8 8 8 / 78%)` + `backdrop-filter: blur(3px)`
- **羊皮纸渐变**：`linear-gradient(145deg, #d9c49b, #c8ad7f 48%, #d8c39b)` + 中心暖光高光
- **深棕墨色**：标题 `#302317` / 正文 `#34291d` / 次级说明 `#60492e` & `#694b2d`
- **边框与装饰线**：`#6b4d2e` + 外轮廓 `rgb(206 170 111 / 45%)` + 双层内框 `rgb(74 49 27 / 58%)`
- **悬赏按钮（`.bounty-claim`）**：背景 `#87392b`（悬停 `#9f4832`）、底阴影 `0 3px 0 #55251e`、文字 `#f5e7c9`

---

## 3. Typography Rules

### 3.1 Font Families
- **Primary & Editorial Serif / Slab Stack (`--font-sans` & `--font-serif`)**:
  `"Rockwell", "Roboto Slab", "Songti SC", Georgia, serif`
  *(英文呈现粗衬线西部木刻板感，中文呈现典雅宋体书卷/菜谱感)*
- **Poster Display Accent**:
  `Impact, "Rockwell Extra Bold", Georgia, serif`（仅用于悬赏海报 `WANTED` 与超大菜名展示）
- **Rendering**: `font-synthesis: none; text-rendering: optimizeLegibility;`

### 3.2 Type Scale & Hierarchy
| Element | Font Size | Weight | Line Height | Letter Spacing |
| :--- | :--- | :--- | :--- | :--- |
| Bounty Poster `WANTED` | `clamp(48px, 13vw, 76px)` | `900` | `1.0` | `0.06em` |
| Hero Display `h1` | `clamp(38px, 4.4vw, 54px)` (Mobile: `clamp(36px, 10vw, 48px)`) | `700` | `1.15` | `-0.035em` |
| Recipe Dish Name | `clamp(30px, 3.2vw, 38px)` (Mobile: `28px`) | `700` | `1.25` | `-0.045em` |
| Section Heading `h2` | `clamp(24px, 3vw, 32px)` | `700` | `1.25` | `-0.04em` |
| Brand Name | `22px` | `700` | `1.2` | `0.10em` |
| Petting Booth Title | `clamp(19px, 2vw, 24px)` (Mobile: `18px`) | `700` | `1.35` | `0` |
| Card Subheading `h3` / Modal `h2` | `18px–20px` | `700` | `1.35` | `0` |
| Primary CTA / Steps Text | `16px` | `700` (CTA) / `400` (Steps) | `1.75` | `0` |
| Body Copy & Intro | `15px–16px` | `400` | `1.6–1.8` | `0` |
| Controls / Chips / Meta / Ingredients | `14px` | `400–600` | `1.5–1.75` | `0` |
| Labels / Tags / Status / Progress | `12px–13px` | `500–600` | `1.5–1.7` | `0` |
| Frontier Eyebrow / Kicker | `11px` | `700` | `1.3` | `0.14em–0.20em` |

---

## 4. Border Radius & Shape Language

> 当前代码存在两套圆角层次：西部主界面使用**硬朗微圆角（0–3px）**，个人主页弹窗与悬浮音乐组件沿用了 `:root` 令牌（`9px / 14px / 20px / 999px`）。在 Redesign 中建议明确层级分工，或将弹窗/悬浮组件统一收敛至西部硬朗风格。

### 4.1 Frontier Core Shape (主页面西部硬朗风)
- **Editorial Frame (`0px`)**: `.page-shell` 外框、`.petting-booth` 营地互动区、`.bounty-poster` 悬赏海报
- **Micro Edge (`1px–2px`)**: 模式切换按钮 (`1px`)、品牌徽章 (`2px`)、筛选 Chip (`2px`)、主/次按钮 (`2px`)、标签 Tag (`2px`)、食材勾选框 (`2px`)、选择框 (`2px`)
- **Card Edge (`3px`)**: `.controls` 筛选控制面板、`.recipe-card` 菜谱主卡片、`.tip` 小贴士区块
- **Circular (`50%`)**: 转盘本体、中心奶蛙圆盘、步骤编号圆圈、关闭按钮、用户头像、音乐播放圆形按钮

### 4.2 Root Radius Tokens (辅助弹窗与悬浮组件现状)
- `--r-sm`: `9px`（输入框、播放列表项）
- `--r-md`: `14px`（表单分组、收藏条目、Apple Music 嵌入框）
- `--r-lg`: `20px`（个人主页弹窗 `.profile-dialog`、音乐展开面板 `.music-panel`）
- `--r-pill`: `999px`（悬浮音乐 FAB、顶部触发胶囊、弹窗标签页与胶囊按钮）

---

## 5. Spacing & Layout Grid

### 5.1 Base Spacing Scale
严格遵循 **4px 基准网格**：`4px / 8px / 12px / 16px / 20px / 24px / 28px / 32px / 40px / 48px`。

### 5.2 Page Shell & Section Rhythm
- **Page Shell (`.page-shell`)**:
  - Desktop: `max-width: 1240px`, `margin: 28px auto`, `padding: 0 38px 48px`
  - Tablet (`≤ 900px`): `margin: 16px auto`, `padding: 0 24px 48px`
  - Mobile (`≤ 760px`): `margin: 0`, `padding: 0 18px calc(124px + env(safe-area-inset-bottom))`（底部为吸底转盘栏预留安全空间）
- **Topbar**: `min-height: 72px`（Mobile `60px`），`padding: 10px 0`，`gap: 16px`
- **Petting Booth**: 2 列网格 `minmax(0, 1fr) 160px`（Mobile `112px`），`min-height: 142px`，`margin: 14px 0 8px`，`padding: 12px 22px 12px 26px`
- **Hero Stage (`.stage`)**:
  - Desktop: 2 列网格 `minmax(0, 1fr) minmax(0, 500px)`，区域划分 `"intro wheel" / "controls wheel" / "action wheel"`，`gap: 22px 34px`，`padding-top: 34px`
  - Tablet/Mobile (`≤ 900px`): 单列堆叠 `"intro" → "controls" → "wheel" → "action"`，`gap: 20px`
- **Wheel Size (`--wheel-size`)**:
  - Desktop: `390px`
  - `≤ 900px`: `min(76vw, 360px)`
  - `≤ 760px`: `min(67vw, 300px)`
- **Result Section**: `padding-top: 56px`（Mobile `48px`），上方 `1px` 分隔线
- **Recipe Card**:
  - Desktop: 2 列非对称分栏 `minmax(0, 1fr) minmax(0, 1.1fr)`，左侧图 + 摘要（`padding: 28px 32px`），右侧食材 + 步骤（`padding: 32px`）
  - Mobile (`≤ 760px`): 单列堆叠，内边距统一 `22px`
- **Footer**: `margin-top: 48px`，`padding-top: 16px`，`gap: 4px 20px`

### 5.3 Touch Targets & Controls Sizing
- 主按钮 `.primary-button`：`min-height: 52px`，水平内边距 `24px`
- 次级按钮 `.ghost-button` / 食材勾选项：`min-height: 44px`
- 筛选 Chip / 模式切换按钮：`min-height: 40px`（触屏设备 `@media (pointer: coarse)` 提升至 `44px`）
- 移动端筛选横向滚动（`.chip-list.is-scroll`）：横向 `scroll-snap-type: x proximity` + 右侧渐隐遮罩 `mask-image`

---

## 6. Elevation, Borders & Motion

### 6.1 Borders & Double-Line Editorial Framing
- **双线装帧**：核心容器使用 `1px` 实线边框搭配 `outline` 内/外偏移（如 `.page-shell` 外移 `6px`、`.bounty-poster` 外移 `5px` + 双层 `::before/::after` 内框、`.petting-booth` 内移 `7px`），营造印刷食谱与西部海报的精致装帧感。
- **顶部微高光**：暗色面板顶部使用 `inset 0 1px rgb(255 255 255 / 4%–5%)` 模拟微弱顶光质感。

### 6.2 Shadows
- **Page Shell**: `0 28px 100px rgb(0 0 0 / 62%), inset 0 0 70px rgb(0 0 0 / 25%)`
- **Recipe Card**: `0 18px 50px rgb(0 0 0 / 48%), inset 0 0 0 1px rgb(255 255 255 / 3%)`
- **Controls Panel**: `0 8px 24px rgb(0 0 0 / 25%)`
- **Primary Button**: `0 5px 16px rgb(0 0 0 / 36%), inset 0 1px rgb(255 236 203 / 18%)`
- **Roulette Wheel**: `0 16px 32px rgb(0 0 0 / 48%), inset 0 0 0 2px rgb(255 241 216 / 55%)`

### 6.3 Motion Principles
- **克制动效**：仅在转盘旋转（`4.7s cubic-bezier(.12, .72, .12, 1)`）、中奖格脉冲（`winner-glow`）、悬赏海报落纸弹入（`poster-arrive 0.68s`）、换菜淡入（`recipe-arrive 0.5s`）和奶蛙互动时出现。
- **无障碍降级**：完整支持 `@media (prefers-reduced-motion: reduce)`，关闭一切非必要过渡与关键帧动画。

---

## 7. Key Component Inventory
1. **Topbar**: 左侧复古印章徽章（「食」）+ 衬线品牌名与副标；右侧当日日期 + 个人主页触发按钮（含头像与昵称）。
2. **Campfire Petting Booth（营地伙伴 · 奶蛙）**: 左侧交互文案与抚摸计数，右侧可按住拖拽的奶蛙立绘，底部嵌入音频频谱 Canvas。
3. **Controls Panel**: 「在家做 / 点外卖」双模式分段开关、菜系/辣度 Chip 筛选组（外卖模式切换至美团/淘宝闪购快捷入口）、底部虚线分隔的候选数量与重置按钮。
4. **Frontier Roulette Wheel**: 8 格西部复古色转盘，每格挂置轻微倾斜（`±2deg`）的迷你悬赏海报卡片，中心为奶蛙圆盘徽章，顶部为铁锈红倒三角指针。
5. **Bounty Poster Reveal Modal**: 抽中菜品后弹出的羊皮纸悬赏海报，展示菜品图、菜名、风味简介、标签及「收下这份菜谱」主按钮。
6. **Recipe Detail Card**: 左栏（480:340 菜品图/复古滤镜 SVG + 菜系/辣度标签 + 菜名/描述/元信息 + 烹饪小贴士）+ 右栏（份量切换 + 进度条 + 可勾选食材清单 + 可勾选编号步骤 + 收藏/换一道/操作栏）+ 最近记录与我的收藏列表。
7. **Profile Modal & Floating Music Widget**: 右下角悬浮音乐播放球（支持本地歌单与 Apple Music 嵌入）及个人资料/历史/收藏弹窗。
8. **Mobile Sticky Spin Bar**: 移动端（`≤ 760px`）页面滚动后底部滑出的固定「转起来」操作栏。

---

## 8. Redesign Consistency Guidelines
- **保持核心视觉 DNA**：延续「深炭黑营地底色 + 双线装帧边框 + 铁锈红主操作 + 羊皮纸悬赏海报反差 + 粗衬线/宋体排版」。
- **统一辅助组件风格**：建议在新版设计中将个人主页弹窗与悬浮音乐播放器的圆角（原 `9px–20px`）和边框样式同步收敛到西部微圆角（`2px–3px`）与 `#6a5a44` 复古铜棕边框，彻底消除新旧两套圆角割裂感。
- **可访问性底线**：所有正文与次级文字对比度不低于 `4.5:1`，交互控件聚焦必须保留 `3px solid #e4ab54`（`outline-offset: 3px`）的高可见度焦点环，移动端核心触控区不小于 `44×44px`。
