# ✨ Neon Stardust · 霓虹星尘万花筒流体

<p align="center">
  <a href="https://chenshiyi947-dotcom.github.io/neon-stardust/">
    <img src="https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-00f5ff?style=for-the-badge&logo=github" alt="Live Demo" />
  </a>
  <img src="https://img.shields.io/badge/Zero%20Dependencies-Single%20HTML-b84dff?style=for-the-badge&logo=html5" alt="Single HTML" />
  <img src="https://img.shields.io/badge/Canvas%202D%20%2B%20Web%20Audio-Interactive%20Art-ff7eb3?style=for-the-badge" alt="Interactive Art" />
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-00ffa3?style=for-the-badge" alt="MIT License" />
  </a>
</p>

> 一款基于纯 **HTML5 Canvas** 与 **Web Audio API** 打造的零依赖、沉浸式交互粒子流体与万花筒光影画布。指尖轻触即可编织极光丝绸、绽放超新星，并伴随空灵水晶竖琴音色。  
> *An interactive kaleidoscope fluid & stardust generative art canvas built with pure HTML5 Canvas and Web Audio API — zero dependencies, single HTML file.*

---

## 🌐 在线体验 (Live Demo)

👉 **[立即打开在线画布](https://chenshiyi947-dotcom.github.io/neon-stardust/)**

---

## ✨ 核心特性

- **三层光学渲染管线**
  1. **深空微星底图**：动态闪烁的宇宙背景星场。
  2. **极细蚕丝轨迹层**：保留发丝级流畅光轨，不污染背景星海。
  3. **1/5 分辨率双线性 Bloom 辉光层**：低开销实现电影级光学柔光。
- **平滑 2D 旋度流场 (CurlNoise)**：基于解析偏导数的无散度流体算法，星尘自然交织如极光丝绸，无网格伪影。
- **三级高密度星尘粒子池**：桌面端 5,400 颗 / 移动端 3,200 颗粒子，分为微尘薄雾、主光丝与十字星芒微星，速度实时驱动色温与亮度。
- **5 种物理流场模式**：
  - `🌌 极光织丝` · `🌸 曼陀罗` · `🪐 银河星轨` · `🌊 液态霓虹` · `🎆 星火烟花`
- **5 套精选霓虹配色**：
  - 赛博极光 · 星海流金 · 樱花星云 · 深海荧光 · 日冕余烬
- **多瓣万花筒对称**：支持 `1x（自由）` / `2x` / `6x` / `8x` / `12x` 对称切换，触碰时浮现精密几何参考轴。
- **空灵水晶竖琴音效**：内置 Web Audio API 五声音阶合成器与空间延迟回声，随划动位置与速度实时奏鸣（支持一键静音）。
- **精微光学调节与壁纸导出**：支持实时调节拖尾长度、Bloom 辉光强度、星丝精细度、自动织梦漫游、禅意隐藏 UI 模式以及一键导出高清 PNG 壁纸。

---

## 🕹️ 交互指南

| 操作 | 效果 |
| --- | --- |
| **划动 / 拖拽** | 拨动星尘流场，编织万花筒光丝并触发空灵音符（支持多指触控） |
| **长按（> 0.5s）后松开** | 持续汇聚星尘能量并在释放瞬间触发超新星绽放 |
| **双击画布 / 点击「✨ 绽放」** | 以黄金角花瓣纹理触发双环超新星冲击波 |
| **静置画面** | 开启「自动织梦漫游」时将沿玫瑰曲线自动绘制流动星轨 |
| **顶部工具栏** | 切换音效静音、禅意纯净模式、打开精微光学调节面板、导出高清壁纸 |

---

## 🚀 本地运行

本项目为**零构建、零依赖**的单文件网页应用：

```bash
git clone https://github.com/chenshiyi947-dotcom/neon-stardust.git
cd neon-stardust
```

直接用任意现代浏览器打开 `index.html` 即可体验。

---

## 📁 项目结构

```text
neon-stardust/
├── index.html   # 完整应用（HTML + CSS + Canvas 流体引擎 + Web Audio 合成器）
├── README.md    # 项目说明文档
└── LICENSE      # MIT 开源许可证
```

---

## 📄 开源许可

本项目采用 [MIT License](./LICENSE) 开源协议。
