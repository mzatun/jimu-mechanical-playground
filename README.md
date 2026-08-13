# 积木机械原理探索乐园 · Building-Block Mechanical Principles Playground

> 少儿创客 3D 演示平台 —— 用可拼搭的「积木」把抽象机械原理变成看得见、转得动的三维动画。

本项目是两个**自包含、零构建**的网页实验平台，面向中小学创客教育与科普展示：

- **桌面版** `index.html`：面向 PC 浏览器，带完整交互与场景导航。
- **移动版（H5）** `h5.html`：面向手机 / 平板，触摸友好，可直接扫码打开。

---

## ✨ 功能特性

- 🧱 **积木化机械演示**：用 Three.js 实时渲染可拼搭的积木结构，直观呈现齿轮、连杆、传动等机械原理。
- 🖥️ **双端适配**：同一套内容提供桌面交互版与移动 H5 版，手机扫码即看。
- 🎬 **视频讲解内嵌**：关键原理配套演示视频（B 站 / 网易云课堂嵌入 + 1 段本地 AI 生成示例动画）。
- 📦 **零依赖部署**：纯静态 HTML，Three.js 走 CDN，下载即用，**无需 npm / 构建**。

---

## 🛠 技术栈

| 能力 | 实现 |
|------|------|
| 3D 渲染 | [Three.js](https://threejs.org/)（经 jsDelivr CDN 引入） |
| 界面 | 原生 HTML / CSS / JavaScript |
| 视频 | B 站 / 网易云课堂 `<iframe>` 嵌入 + 本地 `mp4` |
| 部署 | 任意静态托管（GitHub Pages / Nginx / 本地双击打开） |

---

## 📁 目录结构

```text
jimu-mechanical-playground/
├── index.html                                      # 桌面版（PC 浏览器）
├── h5.html                                         # 移动版（手机 / 平板 H5）
├── e7581bc07ef72cf748a3ce2b7bf5c038.mp4            # 本地 AI 生成示例动画（两版共用）
├── README.md
└── LICENSE
```

> 注：本地 `mp4` 以**相对路径**引用，仓库根目录直接打开即可加载；视频平台嵌入为外部 `<iframe>`，需联网观看。

---

## 🚀 快速开始

**方式一：直接打开**
双击 `index.html`（桌面版）或 `h5.html`（移动版）即可在浏览器运行。

**方式二：本地静态服务（推荐，避免个别浏览器本地文件限制）**

```bash
# 任选其一，在项目根目录执行
python -m http.server 8080
# 或
npx serve .
```

然后访问 `http://localhost:8080/`（移动版访问 `http://localhost:8080/h5.html`）。

**方式三：部署到 GitHub Pages**

1. Fork / 克隆本仓库；
2. 在仓库 **Settings → Pages** 选择 `main` 分支根目录；
3. 访问 `https://<你的用户名>.github.io/jimu-mechanical-playground/`。

---

## 🌐 在线演示

- 桌面版：<https://mzatun.github.io/jimu-mechanical-playground/>
- 移动版：<https://mzatun.github.io/jimu-mechanical-playground/h5.html>

---

## 📄 开源协议

本项目基于 [MIT License](LICENSE) 开源，可自由用于教学、二次开发与分发，请保留原作者署名。

---

## 👤 作者

**钟广锐（mzatun）** · 嘉应学院双师型教师（GIS / 遥感 / 地理信息科学）· 空间智能与 AI 工程化

- GitHub：<https://github.com/mzatun>
- 个人主页：<https://mzatun.github.io/>
---

## 🏷️ 推荐 GitHub Topics（提升搜索曝光）

> 进入本仓库 **Settings → Topics**（或右侧 About 栏点 ⚙️ 编辑），把下面这行关键词整体粘进去即可一键设置：
>
> `threejs, 3d, webgl, education, mechanical-engineering, physics, interactive, stem, kids-coding, animation`
>
> <small>这些词覆盖 GIS / 遥感 / 教学 / AI 方向的高频搜索词，来自对同类高曝光仓库的检索整理。</small>

