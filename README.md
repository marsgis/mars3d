# Mars3D 三维地球客户端开发平台

<p align="center">
<img src="http://mars3d.cn/logo.png" width="200px" />
</p>

<p align="center">🌎 一款基于 WebGL 技术实现的三维地球客户端开发平台</p>

<p align="center">
  <a target="_blank" href="https://www.npmjs.com/package/mars3d">
    <img alt="Npm version" src="https://img.shields.io/npm/v/mars3d.svg?style=flat&logo=npm&label=版本号" />
  </a>
  <a target="_blank" href="https://www.npmjs.com/package/mars3d">
    <img alt="Npm downloads" src="https://img.shields.io/npm/dt/mars3d?style=flat&logo=npm&label=下载量" />
  </a>
  <a target="_blank" href="https://github.com/marsgis/mars3d">
    <img alt="GitHub stars" src="https://img.shields.io/github/stars/marsgis/mars3d?style=flat&logo=github" />
  </a>
  <a target="_blank" href="https://gitee.com/marsgis/mars3d">
    <img src="https://gitee.com/marsgis/mars3d/badge/star.svg?theme=dark" alt="star" />
  </a>
</p>

[**English**](./README_EN.md) | [**中文**](./README.md)

## 简介

Mars3D 是基于 [Cesium](https://cesium.com/cesiumjs/) 优化提升的三维地球客户端开发平台，采用 B/S 架构，免安装、无插件，可快速接入 GIS 数据与三维模型，支持三维可视化与多行业应用。

- 官网：<http://mars3d.cn>
- 开发教程：<http://mars3d.cn/docs/>
- API 文档：<http://mars3d.cn/api/>
- 问题反馈：[GitHub Issues](https://github.com/marsgis/mars3d/issues) ｜ [Gitee Issues](https://gitee.com/marsgis/mars3d/issues)

- 更新日志：[CHANGE.md](./CHANGE.md)

## 当前主仓库
包含版本更新日志与开源仓库导航。

开源仓库：
- [https://github.com/marsgis/mars3d](https://github.com/marsgis/mars3d)
- [https://gitee.com/marsgis/mars3d](https://gitee.com/marsgis/mars3d)

## 功能示例
每个功能一个独立案例， 效果与官网示例一致：

开源仓库：
- [https://github.com/marsgis/mars3d-example](https://github.com/marsgis/mars3d-example)
- [https://gitee.com/marsgis/mars3d-example](https://gitee.com/marsgis/mars3d-example)

 [打开在线示例](http://mars3d.cn/example.html)

<img src="https://marsgis.cn/img/project/mars3d-doc/example1.jpg" width="480" alt="功能示例" />

## 项目模板

开源仓库：
- [https://github.com/marsgis/mars3d-templates](https://github.com/marsgis/mars3d-templates)
- [https://gitee.com/marsgis/mars3d-templates](https://gitee.com/marsgis/mars3d-templates)

分为两类：
- **通用项目（`mars3d-project-*`）**：包含常用地图功能与业务示例，适合作为实际项目起点。
- **最简模板（`mars3d-template-*`）**：只保留一个三维地球页面和最小工程配置，适合快速了解 SDK 在不同技术栈中的引入方式。

| 模板 | 技术栈 | 目录 | 教程 / 视频 |
| --- | --- | --- | --- |
| Vue 通用项目 | Vue 3 + Vite | [`mars3d-project-vue`](https://github.com/marsgis/mars3d-templates/tree/master/mars3d-project-vue) | [教程](http://mars3d.cn/docs/guide/project-vue/) / [视频](https://www.bilibili.com/video/BV1JF411q7Ut/)、[高级篇](https://www.bilibili.com/video/BV1rM411j78s/) |
| 原生 JS 通用项目 | 原生 JS + gulp | [`mars3d-project-es5`](https://github.com/marsgis/mars3d-templates/tree/master/mars3d-project-es5) | [教程](http://mars3d.cn/docs/guide/project-es5/) / [视频](https://www.bilibili.com/video/BV1nF41157Rn/) |
| React 通用项目 | React + Vite | [`mars3d-project-react`](https://github.com/marsgis/mars3d-templates/tree/master/mars3d-project-react) | [教程](http://mars3d.cn/docs/guide/project-react/) / [视频](https://www.bilibili.com/video/BV1n3411u7Dm/)、[高级篇](https://www.bilibili.com/video/BV1d84y1E7gR/) |
| APP 项目（Vue 3 + H5） | Vue 3 + Vant | [`mars3d-project-vue-app`](https://github.com/marsgis/mars3d-templates/tree/master/mars3d-project-vue-app) | [教程](http://mars3d.cn/docs/guide/project-app/) / [视频](https://www.bilibili.com/video/BV1iY4y1t7jk/)、[高级篇](https://www.bilibili.com/video/BV1CD4y137jK/) |
| Vue 最简模板 | Vue 3 + Vite | [`mars3d-template-vue`](https://github.com/marsgis/mars3d-templates/tree/master/mars3d-template-vue) | — |
| React 最简模板 | React + Vite | [`mars3d-template-react`](https://github.com/marsgis/mars3d-templates/tree/master/mars3d-template-react) | — |
| Angular 最简模板 | Angular | [`mars3d-template-angular`](https://github.com/marsgis/mars3d-templates/tree/master/mars3d-template-angular) | — |
| Electron 最简模板 | Vue 3 + Electron | [`mars3d-template-electron`](https://github.com/marsgis/mars3d-templates/tree/master/mars3d-template-electron) | — |
| 原生 JS 最简模板 | 原生 JS（静态页面） | [`mars3d-template-es5`](https://github.com/marsgis/mars3d-templates/tree/master/mars3d-template-es5) | — |
| uni-app 最简模板 | uni-app | [`mars3d-template-uni-app`](https://github.com/marsgis/mars3d-templates/tree/master/mars3d-template-uni-app) | — |

每个目录都是可独立运行的工程，Gitee 目录路径与上表一致，运行方式见各目录 README。

## 在线体验

### 基础项目

**Vue 基础项目** ｜ [在线体验](http://mars3d.cn/project/vue/)

<img src="https://cdn.marsgis.cn/mars3d-product/template/mars3d-vue-project/1.jpg" width="420" alt="Vue 基础项目" />

**原生 JS 基础项目** ｜ [在线体验](http://mars3d.cn/project/es5/)

<img src="https://cdn.marsgis.cn/mars3d-product/template/mars3d-es5-project/1.jpg" width="420" alt="原生 JS 基础项目" />

**React 基础项目** ｜ [在线体验](http://mars3d.cn/project/react/)

<img src="https://cdn.marsgis.cn/mars3d-product/template/mars3d-react-project/1.jpg" width="420" alt="React 基础项目" />

**APP 项目** ｜ [在线体验](http://mars3d.cn/project/app/)

<img src="https://cdn.marsgis.cn/mars3d-product/template/mars3d-vue-app/1.jpg" width="420" alt="APP 项目" />

### 行业项目

**工厂园区项目** ｜ [在线体验](http://mars3d.cn/project/vue-gcyq/)

<img src="https://cdn.marsgis.cn/mars3d-product/template/mars3d-vue-gcyq/1.jpg" width="420" alt="工厂园区项目" />

**美丽乡村项目** ｜ [在线体验](http://mars3d.cn/project/vue-mlxc/)

<img src="https://cdn.marsgis.cn/mars3d-product/template/mars3d-vue-mlxc/1.jpg" width="420" alt="美丽乡村项目" />

## 在线工具

- [图层配置工具](http://studio.mars3d.cn/project-map/offline-layer.html)
- [图上标绘工具](http://studio.mars3d.cn/project-map/offline-plot.html)
- [地图场景配置工具](http://studio.mars3d.cn/project-map/offline-map.html)

## 授权协议

Mars3D SDK 采用 **“社区免费版 + 商业授权版”** 双重授权。

[![License](https://img.shields.io/badge/license-Apache--2.0%20%2B%20Mars3D%20Additional%20Terms-blue)](./LICENSE)

- **社区免费版**：基于 **Apache License 2.0** 并附加《Mars3D 免费版附加条款》。可免费用于学习、开发和商业项目，但**必须保留**页面周边的 Mars3D Logo 和 F12 控制台输出的版权信息，不得移除、遮挡、修改或通过任何技术手段规避。
- **商业授权版**：按 SDK 大版本付费，可去除页面 Logo、替换 F12 控制台信息，并提供盖章授权、专属技术支持和缺陷修复；不限项目数、节点数、用户数和期限。

| 对比项 | 社区免费版 | 商业授权版 |
| --- | --- | --- |
| 页面 Logo | ✅ 必须保留 | ❌ 已移除 |
| F12 控制台信息 | 通用版权信息（须保留） | 显示贵单位名称 |
| 授权费用 | 免费 | 按大版本一次性付费 |
| 数量 / 期限限制 | 无 | 无 |
| 商业交付 / 招投标 | 须保留署名 | 提供盖章授权 |

📘 完整协议：[`LICENSE`](./LICENSE) ｜ [购买授权](http://mars3d.cn/buy.html)
