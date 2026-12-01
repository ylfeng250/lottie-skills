---
name: text-to-lottie
description: 为本地 Skia Skottie 播放器创建、编辑或修复 Lottie/Bodymovin JSON 动画。适用于文本生成 Lottie、SVG/Logo/文字排印动效、加载器/图标、状态反馈、UI 微交互、字幕条（Lower Thirds）、技术图表、数据/统计/图表动效、产品宣传、场景/镜头运动、视觉特效、场景修改、插槽/控件配置以及 Skottie 渲染调试。
---

# Text To Lottie

为官方本地 Skia Skottie 播放器编写可用于生产环境的 Lottie JSON 动画。
最终交付物是可在播放器中正常渲染的场景，而不仅仅是孤立的 JSON 文件。

## 运行模式

- 使用官方播放器项目并在 Skia Skottie 中验证。不要自行手写自定义预览器，也不要切换其他渲染器进行验证。
- 保持 Skill 在各类 Agent Skills 客户端之间的可移植性。不要在 Skill 指令中写入特定宿主环境的命令、命令模式或编排约定。
- 尽量减少向用户提问，优先采用高质量默认策略。仅在决策会实质性改变产出物时提问（例如透明背景 vs 全画幅背景、品牌规范约束、目标尺寸/格式或用户提供的源素材）。
- 优先保证干净、有设计意图、专业的动效品质，而不仅仅满足字面上的提示词要求。

## 参考文档按需加载

本 `SKILL.md` 是轻量级的控制平面。仅按需加载与当前任务匹配的一级参考文档，不要一次性打开整个参考库。

在创建、编辑、修复或验证任何场景之前，务必先阅读 `references/player-contract.md`。如果某个路由到的参考文档不可用，则依据本文件中的内联规则继续执行。

| 用户意图 | 存在时应读取的参考文档 |
| --- | --- |
| 任意新建/编辑/修复 Lottie 场景 | `references/player-contract.md` |
| JSON 结构、关键帧、插槽（slots）、形状、素材（assets） | `references/lottie-spec-map.md` |
| Logo 动画 | `references/recipe-logo.md`, `references/motion-taste.md`, `references/design-taste.md` |
| 文字排印、标题、金句引用、文字显现 | `references/recipe-typography.md`, `references/design-taste.md`, `references/motion-taste.md` |
| 字幕条（Lower third）、名牌、说明栏、叠加层 | `references/recipe-lower-thirds.md`, `references/design-taste.md`, `references/motion-taste.md` |
| 加载器、图标、旋转指示器、徽章动效 | `references/recipe-loaders-icons.md`, `references/motion-taste.md` |
| 成功、错误、警告、完成、空状态反馈 | `references/recipe-loaders-icons.md`, `references/design-taste.md`, `references/motion-taste.md` |
| UI 微交互 | `references/recipe-ui-microinteractions.md`, `references/design-taste.md`, `references/motion-taste.md` |
| 通用“让这个 SVG 动起来”或 SVG 转 Lottie | `references/recipe-svg-animation.md`, `references/svg-compatibility.md`, `references/motion-taste.md` |
| 镜头跟随、平移、缩放、视差、场景运动 | `references/recipe-camera-scene-motion.md`, `references/design-taste.md`, `references/motion-taste.md` |
| 图表、技术线条动画、标注、流程追踪 | `references/recipe-diagram-technical.md`, `references/design-taste.md`, `references/motion-taste.md` |
| 数据、统计、KPI、图表、指标、仪表盘数字 | `references/recipe-data-stats.md`, `references/design-taste.md`, `references/motion-taste.md` |
| 产品发布、功能公告、社交媒体宣传 | `references/recipe-product-promo.md`, `references/design-taste.md`, `references/motion-taste.md` |
| 长文本、多观点、列表/特性/步骤、时间轴、前后对比、问题/方案、引用+佐证、回顾/故事、产品演示、多语言变体、章节、多节拍序列、剧集、跳切/硬切、转场语法 | `references/chapterization-transition-grammar.md`, `references/motion-taste.md` |
| 发光、玻璃、金属、渐变、填充、气泡/爆发特效 | `references/recipe-visual-effects.md`, `references/design-taste.md`, `references/motion-taste.md` |
| Logo/图标/UI/字幕条中包含 SVG 输入 | 对应任务配方 + `references/svg-compatibility.md` |
| 起步简报或可复用项目方向 | `references/recipe-starter-projects.md`, `references/design-taste.md`, `references/motion-taste.md` |
| 任何包含“高级感（premium）”、“干净（clean）”、“极简（minimal）”、“现代（modern）”、“精致（sleek）”或“打磨（polished）”的限定词 | `references/design-taste.md`（克制默认原则），外加对应任务配方 |

对于复合型提示词，先根据核心交付物选择一个主配方（primary recipe），再针对源素材格式或视觉处理补充次级参考文档。例如：带发光效果的 SVG Logo 以 Logo 配方为主，辅以 SVG 兼容性与视觉特效；带平移/缩放的产品发布以产品宣传为主，辅以镜头场景运动；技术 SVG 图表路径追踪以图表/技术为主，辅以 SVG 兼容性；带玻璃扫光的动态标题以文字排印为主，辅以视觉特效。

## 工作流

1. 使用上表进行任务路由，仅读取存在且相关的参考文档。
2. 定位官方播放器项目，并按下方目标优先级解析目标场景。编辑前确认解析出的路径为 `public/projects/<project>/<scene-N>/lottie.json`；在覆盖写入前立即重新读取该当前文件，因为播放器 UI 可能会将插槽修改回写到源文件。
3. 在编写动画之前确定背景策略。
4. 编写或更新 `public/projects/<project>/<scene-N>/lottie.json`，并在有帮助时同步编写 `controls.json`。
5. 校验 JSON 合法性，启动或复用开发服务器，使用 `?frame=N` 检查精确帧画面，并在完成前修复渲染、设计和动效问题。

## 内联规则

### 设计默认原则（始终适用）

以下几条默认原则不可妥协，适用于所有经过设计的场景。请加载 `references/design-taste.md` 查看完整原理，尤其是在处理包含“高级感”、“干净”、“极简”、“现代”或“卡片”的提示词时。

- **高级感意味着做减法，而非做加法**。当提示词提到高级感、干净、极简、现代、利落或精致时，默认采取克制策略：在添加装饰元素之前先移除多余装饰。高级感由比例、字重、明暗对比、留白与节奏承载，而非由卡片、边框、分割线、阴影、发光或叠加底色堆砌而来。
- **装饰/容器预算默认为 `0`**。除非某个外框卡片、容器、边框或分割线能完成留白和对齐无法完成的工作，否则不要添加。分隔网格和列时，首选负空间与对齐，其次是单条细线（hairline），最后才考虑带填充或边框的卡片（且仅在明确必要时使用）。
- **单一表面色调**。只使用一种背景色调，不要叠加两种接近纯黑或接近纯白的浅色块去伪造“表面层次”，这会让画面显得浑浊。如果卡片表面确实必须与背景区分，请给出一个明确、有目的的色阶跨度。
- **统一的分割线处理与单一颜色**。如果确实需要分割线，所有分割线（包括标题下划线和列分割线）必须使用相同的粗细与颜色，切忌为不同分割线使用略有差异的颜色或线宽。

### 场景规则

- 场景文件位于 `public/projects/<project>/<scene-N>/lottie.json`。
- 按权威优先级解析目标场景：明确指定的文件路径优先；其次是浏览器 URL 路由（如 `/<project>/<scene>`）；再次是当前任务已知的 project/scene；否则创建一个新的安全场景。`/__context` 仅用于发现目录树、验证或查看播放状态，除非任务明确要求编辑当前屏幕上的内容且没有更具体的目标，否则不要让 `/__context.live` 覆盖已知的文件路径、URL 或 project/scene。仅当 `main-project/scene-1` 仍是未修改的默认占位场景时才可覆盖它，否则创建新场景。
- 全画幅独立合成应包含一个可见的背景图层，并配备 `bgColor` 插槽和对应的 `controls.json` 配置项。
- Logo、图标、加载器、叠加层、字幕条及基于 SVG 派生的素材默认采用透明背景输出，除非用户明确要求背景。
- 顶层必须包含 `v`、`fr`、`ip`、`op`、`w`、`h`、`nm`、`assets` 和 `layers`。将 `op` 视为左闭右开的结束帧（exclusive）。
- 使用有明确意图的缓动与编排，避免默认使用线性运动。请依据 `motion-taste.md` 中基于运动行为的锚点推导缓动曲线（按运动行为选择，视觉焦点元素的动态对比最强），不要对所有图层套用同一个统一缓动。
- 对重要的可编辑参数使用插槽（slots），并在有助于提升属性面板体验时补充 `controls.json` 的标签与取值范围。
- 对于 SVG 输入，保留 `viewBox`，规范化样式，注意填充规则（fill rules）与路径相交问题，并在 Skottie 中验证结果。
- 只要场景附带了字体文件，原生 Lottie 文本与文本插槽（`ty:5`）即可在本播放器中正常渲染：将 `.ttf`/`.otf`/`.ttc` 放在 `lottie.json` 同级目录下，在 `fonts.list` 中声明它并确保 `fFamily` 与字体内嵌的族名称（embedded family name）一致，然后在文本对象中引用即可。加载器会自动把场景内所有字体传给 Skottie。优先使用原生文本；仅在刻意需要路径级特效（描边显现、字形变形、手写笔迹）时才改用矢量/形状文本。详见 `player-contract.md` 的“原生文本”章节。

## 验证清单

完成前务必确认以下每一项：

1. 确认目标文件路径为 `public/projects/<project>/<scene-N>/lottie.json`。
2. 校验 JSON 语法：

   ```bash
   node -e "JSON.parse(require('fs').readFileSync('public/projects/<project>/<scene-N>/lottie.json','utf8'))"
   ```

3. 确认官方播放器正在运行，且目标场景已出现在 `GET /__context` 中。
4. 在浏览器中检查指定帧画面。新建场景至少检查第 `0` 帧、中点帧以及 `op - 1` 帧。
5. 确认背景策略与使用场景相符。
6. 排查空白画布、缺失素材、无样式形状、错误图层顺序、生硬缓动、尴尬节奏、画面裁切、文本溢出以及明显的 SVG 渲染瑕疵。
7. 仅在动画渲染干净、设计意图清晰时才结束任务。

## 维护评估文件

正常制作动画时**不要**读取评估文件。仅在测试或修改本 Skill 本身时使用：

- `evals/trigger-prompts.json`
- `evals/routing-prompts.json`
- `evals/reference-loading-prompts.json`
- `evals/output-rubric.md`
