<p align="center">
  <img src="assets/header.gif" alt="Text to Lottie" width="100%" />
</p>

[![](https://img.shields.io/discord/1115673443141156924?style=flat&logo=discord&logoColor=white&color=5865F2)](https://discord.com/invite/zPQJrNGuFB)
[![](https://img.shields.io/badge/Follow%20for-Updates-black?logo=x&logoColor=white)](https://x.com/diffusionhq)
[![](https://img.shields.io/badge/Combinator-F24-orange?logo=ycombinator&logoColor=white)](https://www.ycombinator.com/companies/diffusion-studio)

[简体中文](README.md) | [繁體中文](README.zh-TW.md)

> **项目来源说明**：本项目基于 [Diffusion Studio](https://github.com/diffusionstudio) 开源的 [diffusionstudio/lottie](https://github.com/diffusionstudio/lottie) 进行修改与本地化适配，面向中国国内开发与使用环境优化了文档（简体中文全量翻译）、国内 CDN 源（BootCDN）及依赖安装方式。原项目版权与致谢归原作者所有，遵循原项目 [MIT License](LICENSE)。

**Text-to-Lottie** 是一套开源框架，可配合 Claude Code、Codex 或其他支持 Agent Skills 的编程助手，直接生成可用于生产环境的 Lottie 动画。

## 使用 Text-to-Lottie 制作的效果

<table>
  <tr>
    <td>
      <img src="assets/demo-1.gif" width="350" />
    </td>
    <td>
      <img src="assets/demo-2.gif" width="350" />
    </td>
  </tr>
</table>

## 快速开始

安装 Skill：

```bash
npx skills add ylfeng250/lottie-skills
```

> 如在国内网络环境下安装依赖较慢，可临时使用国内 npm 镜像源：
> ```bash
> npm install --registry=https://registry.npmmirror.com
> ```

安装完成后，即可让你的编程 Agent 使用 `text-to-lottie` 生成 Lottie 动画。

提示词示例：

> 基于 `https://github.com/JaceThings/SF-Hello/blob/main/SVG/hello-en.svg` 中的 SVG 路径制作一个 Lottie 动画。沿自然路径方向逐步描边显现该路径，并应用高级感的苹果风格渐变。使用 ease-in-out 缓动曲线、透明背景，同时保留原始 SVG 几何结构。

Agent 会自动配置工作区和内置播放器；在项目中，每个动画作为一个场景（scene）存在。场景会自动从 `public/projects/<project>/<scene>/lottie.json` 加载，并在 Agent 编辑时实时热更新到播放器中——你可以随时预览、拖动时间轴并实时微调生成的 Lottie 动画。

## 提示词编写指南

### 1. 提供具体素材作为依据
尽可能提供 SVG、真实数据或截图。基于具体素材生成的动画质量会显著提升。

### 2. 使用动效设计专业术语
使用 `ease-in`、`ease-out`、`ease-in-out` 等动效设计术语来描述时间曲线与运动节奏。

### 3. 像摄影师一样思考镜头运动
专业动态图形往往依赖镜头运动。可以在提示词中加入推镜（push）、平移（pan）、缩放（zoom）及类摄影机绑定的运动效果。

### 4. 明确提出需要的可调控件
默认情况下，输出通常只暴露一个背景色控件。如果你希望在右侧面板自定义其他属性（如文案、主色调、缩放比例等），请在提示词中明确要求 Agent 为这些属性创建控件（controls）。

### 5. 指定帧率（FPS）与时长
如果动画需要特定的帧率或时长，请在提示词中直接说明目标 FPS 和总帧数。

## 使用生成的动画

生成的动画可以直接作为 Lottie JSON 文件使用，也可以导入 After Effects 进行进一步精修。

### Web / 原生 HTML（使用国内 BootCDN）

```html
<script src="https://cdn.bootcdn.net/ajax/libs/bodymovin/5.12.2/lottie.min.js"></script>

<div id="anim"></div>

<script>
  lottie.loadAnimation({
    container: document.getElementById("anim"),
    renderer: "svg",
    loop: true,
    autoplay: true,
    path: "/animations/my-animation.json"
  });
</script>
```

### React Native

使用 [React Native Skia](https://shopify.github.io/react-native-skia/docs/skottie/) 的 Skottie 模块渲染 Lottie 动画。它支持 iOS、Android 和 Web，并允许在运行时动态自定义动画属性、素材与字体排版。

```tsx
import { Skia, Canvas, Skottie, useClock } from "@shopify/react-native-skia";
import { useDerivedValue } from "react-native-reanimated";

const animation = Skia.Skottie.Make(JSON.stringify(require("./animation.json")));

export default function Loader() {
  const clock = useClock();
  const frame = useDerivedValue(
    () => ((clock.value / 1000) % animation.duration()) * animation.fps()
  );
  return (
    <Canvas style={{ width: 200, height: 200 }}>
      <Skottie animation={animation} frame={frame} />
    </Canvas>
  );
}
```

### iOS Swift

```swift
import Lottie

let animationView = LottieAnimationView(name: "animation")
animationView.frame = view.bounds
animationView.contentMode = .scaleAspectFit
animationView.loopMode = .loop
view.addSubview(animationView)
animationView.play()
```

### Android Kotlin

```kotlin
val view = findViewById<LottieAnimationView>(R.id.animationView)
view.setAnimation(R.raw.animation)
view.loop(true)
view.playAnimation()
```

### Flutter

```yaml
dependencies:
  lottie: ^1.0.0
```

```dart
import 'package:lottie/lottie.dart';

Lottie.asset('assets/animation.json')
```

## 致谢

- 原始项目：[diffusionstudio/lottie](https://github.com/diffusionstudio/lottie)（由 [Diffusion Studio](https://github.com/diffusionstudio) 开发与维护）
