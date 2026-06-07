# Orange Hero Section

包含两个版本：

- `index.html`：HTML 预览版，直接打开即可看到橘色背景、偏右人物、动态文字和数字效果，以及桌面端鼠标 spotlight reveal 交互。
- `HeroSection.jsx` + `HeroSection.css`：React 组件版本，可放进 Vite / Next.js / CRA 项目中使用。

## Reveal 交互

默认显示 `hero-person.png`。桌面端鼠标移动时，会用隐藏 canvas 动态绘制 radial gradient mask，并把它作为 `hero-person-reveal.png` 所在 reveal layer 的 `maskImage / webkitMaskImage`，从而在鼠标附近柔和显示第二张图。

移动端通过 `(pointer: coarse), (max-width: 767px)` 关闭该效果，保持默认第一张图。

## React 使用

```jsx
import HeroSection from './HeroSection';
import './HeroSection.css';

export default function App() {
  return <HeroSection />;
}
```

确保 `hero-person.png`、`hero-person-reveal.png` 与 `HeroSection.jsx` 在同一目录，或按项目结构调整 import 路径。
