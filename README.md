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

- 官网：[mars3d.cn](https://mars3d.cn)
- 功能示例：[Mars3D 在线示例](https://sdk.mars3d.cn/)
- 开发教程：[Mars3D 开发教程](https://sdk.mars3d.cn/docs/)
- API 文档：[Mars3D API](https://sdk.mars3d.cn/api/)
- 问题反馈：[GitHub Issues](https://github.com/marsgis/mars3d/issues) ｜ [Gitee Issues](https://gitee.com/marsgis/mars3d/issues)
- 更新日志：[CHANGE.md](./CHANGE.md)


##  开源代码

### 主仓库及更新日志
- [https://github.com/marsgis/mars3d](https://github.com/marsgis/mars3d)
- [https://gitee.com/marsgis/mars3d](https://gitee.com/marsgis/mars3d)


### 功能示例仓库
每个功能一个独立案例，效果与官网示例一致：

- 功能示例源码：[GitHub](https://github.com/marsgis/mars3d-example) ｜ [Gitee](https://gitee.com/marsgis/mars3d-example)

<img src="https://marsgis.cn/img/project/mars3d-doc/example1.jpg" width="480" alt="功能示例" />

### 项目模板仓库

项目模板源码：[GitHub](https://github.com/marsgis/mars3d-templates) ｜ [Gitee](https://gitee.com/marsgis/mars3d-templates)

模板仓库提供通用项目、最简模板以及移动端、桌面端和文档实战等工程，可按技术栈与交付形态选择。

| 目录 | 技术栈 | 说明 | 开发启动 |
| --- | --- | --- | --- |
| [mars3d-project-es5](https://gitee.com/marsgis/mars3d-templates/mars3d-project-es5/README.md) | 原生 JS + gulp | 基础项目（widget 模块化，ES5 构建） | `npm run serve` |
| [mars3d-project-react](https://gitee.com/marsgis/mars3d-templates/mars3d-project-react/README.md) | React 19 + TypeScript + Vite 8 | 基础项目（React 版） | `npm run dev` |
| [mars3d-project-vue](https://gitee.com/marsgis/mars3d-templates/mars3d-project-vue/README.md) | Vue 3 + TypeScript + Vite 8 | 基础项目（Vue 版） | `npm run dev` |
| [mars3d-project-vue-app](https://gitee.com/marsgis/mars3d-templates/mars3d-project-vue-app/README.md) | Vue 3 + Vant + Vite 8 | 移动端 H5 / APP 项目 | `npm run dev` |
| [mars3d-template-angular](https://gitee.com/marsgis/mars3d-templates/mars3d-template-angular/README.md) | Angular 22 | 最简模板 | `npm run start` |
| [mars3d-template-electron](https://gitee.com/marsgis/mars3d-templates/mars3d-template-electron/README.md) | Vue 3 + Electron 45 | 桌面端 CS 程序模板 | `npm run dev` |
| [mars3d-template-qt](https://gitee.com/marsgis/mars3d-templates/mars3d-template-qt/README.md) | C++17 + Qt 6.6+（qmake + QWebEngineView） | 桌面端 CS 程序模板（Qt 版） | Qt Creator 构建运行 / `qmake` + `nmake`/`make` |
| [mars3d-template-es5](https://gitee.com/marsgis/mars3d-templates/mars3d-template-es5/README.md) | 原生 JS（静态页面） | 最简模板，无需构建 | `npm run serve` |
| [mars3d-template-react](https://gitee.com/marsgis/mars3d-templates/mars3d-template-react/README.md) | React 19 + Vite 8 | 最简模板 | `npm run dev` |
| [mars3d-template-uni-app](https://gitee.com/marsgis/mars3d-templates/mars3d-template-uni-app/README.md) | uni-app | 移动端模板（HBuilderX） | HBuilderX 运行 |
| [mars3d-template-vue](https://gitee.com/marsgis/mars3d-templates/mars3d-template-vue/README.md) | Vue 3 + TypeScript + Vite 8 | 最简模板 | `npm run dev` |

每个目录都是可独立运行的工程，Gitee 目录路径与上表一致，运行方式见各目录 README。


## 在线体验

### 基础项目

**Vue 基础项目** ｜ [在线体验](http://mars3d.cn/project/vue/)

<img src="https://mars3d.cn/img/product/template/mars3d-vue-project/1.jpg" width="50%" alt="Vue 基础项目 1" /><img src="https://mars3d.cn/img/product/template/mars3d-vue-project/3.jpg" width="50%" alt="Vue 基础项目 2" />

**原生 JS 基础项目** ｜ [在线体验](http://mars3d.cn/project/es5/)

<img src="https://mars3d.cn/img/product/template/mars3d-es5-project/1.jpg" width="50%" alt="原生 JS 基础项目 1" /><img src="https://mars3d.cn/img/product/template/mars3d-es5-project/3.jpg" width="50%" alt="原生 JS 基础项目 2" />

**React 基础项目** ｜ [在线体验](http://mars3d.cn/project/react/)

<img src="https://mars3d.cn/img/product/template/mars3d-react-project/1.jpg" width="50%" alt="React 基础项目 1" /><img src="https://mars3d.cn/img/product/template/mars3d-react-project/4.jpg" width="50%" alt="React 基础项目 2" />

**APP 项目** ｜ [在线体验](http://mars3d.cn/project/app/)

<img src="https://mars3d.cn/img/product/template/mars3d-vue-app/1.jpg" width="50%" alt="APP 项目 1" /><img src="https://mars3d.cn/img/product/template/mars3d-vue-app/2.jpg" width="50%" alt="APP 项目 2" />

### 行业项目

**工厂园区项目** ｜ [在线体验](http://mars3d.cn/project/vue-gcyq/)

<img src="https://mars3d.cn/img/product/template/mars3d-vue-gcyq/1.jpg" width="50%" alt="工厂园区项目 1" /><img src="https://mars3d.cn/img/product/template/mars3d-vue-gcyq/3.jpg" width="50%" alt="工厂园区项目 2" />

**美丽乡村项目** ｜ [在线体验](http://mars3d.cn/project/vue-mlxc/)

<img src="https://mars3d.cn/img/product/template/mars3d-vue-mlxc/1.jpg" width="50%" alt="美丽乡村项目 1" /><img src="https://mars3d.cn/img/product/template/mars3d-vue-mlxc/2.jpg" width="50%" alt="美丽乡村项目 2" />

## 配置工具项目

**图层配置工具** ｜ [在线体验](http://studio.mars3d.cn/project-map/offline-layer.html)

<img src="https://mars3d.cn/img/product/template/mars3d-studio-layer/1.jpg" width="50%" alt="图层配置工具 1" /><img src="https://mars3d.cn/img/product/template/mars3d-studio-layer/4.jpg" width="50%" alt="图层配置工具 2" />

**图上标绘工具** ｜ [在线体验](http://studio.mars3d.cn/project-map/offline-plot.html)

<img src="https://mars3d.cn/img/product/template/mars3d-studio-plot/1.jpg" width="50%" alt="图上标绘工具 1" /><img src="https://mars3d.cn/img/product/template/mars3d-studio-plot/2.jpg" width="50%" alt="图上标绘工具 2" />

**地图场景配置工具** ｜ [在线体验](http://studio.mars3d.cn/project-map/offline-map.html)

<img src="https://mars3d.cn/img/product/template/mars3d-studio-map/1.jpg" width="50%" alt="地图场景配置工具 1" /><img src="https://mars3d.cn/img/product/template/mars3d-studio-map/4.jpg" width="50%" alt="地图场景配置工具 2" />


## 授权协议
[![License](https://img.shields.io/badge/license-Apache--2.0%20%2B%20Mars3D%20Additional%20Terms-blue)](./LICENSE)

Mars3D SDK 提供社区免费和商业授权两种使用方式。商业授权包括随 Server 提供的单服务器授权版，以及按单位和大版本购买的 标准授权版，或按需购买源代码版。四种版本提供相同的引擎功能，可按部署环境、地图标识与源码需求选择。 具体详情可以访问 [SDK版本对比说明](https://mars3d.cn/product-sdk.html#license) 


**社区免费版**须遵守 Apache License 2.0 及《Mars3D 免费版附加条款》，页面 Logo 与控制台版权信息不得移除、遮挡、修改或以技术手段规避。

📘 完整协议：[`LICENSE`](./LICENSE) ｜ [购买授权](http://mars3d.cn/buy.html)

> 再分发提示：以源代码或二进制形式分发本软件或其衍生作品时，须完整随附 `LICENSE`，保留署名标识，并在显著位置注明“基于 Mars3D（https://mars3d.cn）构建”，不得以与附加条款冲突或对署名标识更宽松的条件再分发。
