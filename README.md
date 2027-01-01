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
- SDK开发者中心：[https://sdk.mars3d.cn/docs/](https://sdk.mars3d.cn/)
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

<img src="https://mars3d.cn/img/product/template/mars3d-vue-project/1.jpg" width="420" alt="Vue 基础项目" />

**原生 JS 基础项目** ｜ [在线体验](http://mars3d.cn/project/es5/)

<img src="https://mars3d.cn/img/product/template/mars3d-es5-project/1.jpg" width="420" alt="原生 JS 基础项目" />

**React 基础项目** ｜ [在线体验](http://mars3d.cn/project/react/)

<img src="https://mars3d.cn/img/product/template/mars3d-react-project/1.jpg" width="420" alt="React 基础项目" />

**APP 项目** ｜ [在线体验](http://mars3d.cn/project/app/)

<img src="https://mars3d.cn/img/product/template/mars3d-vue-app/1.jpg" width="420" alt="APP 项目" />

### 行业项目

**工厂园区项目** ｜ [在线体验](http://mars3d.cn/project/vue-gcyq/)

<img src="https://mars3d.cn/img/product/template/mars3d-vue-gcyq/1.jpg" width="420" alt="工厂园区项目" />

**美丽乡村项目** ｜ [在线体验](http://mars3d.cn/project/vue-mlxc/)

<img src="https://mars3d.cn/img/product/template/mars3d-vue-mlxc/1.jpg" width="420" alt="美丽乡村项目" />

## 在线工具

- [图层配置工具](http://studio.mars3d.cn/project-map/offline-layer.html)
- [图上标绘工具](http://studio.mars3d.cn/project-map/offline-plot.html)
- [地图场景配置工具](http://studio.mars3d.cn/project-map/offline-map.html)

## 通过 Mars3D Server 使用单机授权

免费版可直接使用。未配置 `licenseUrl` 时不发送授权请求。Server 试用和正式授权均包含 SDK 单机版。在 Server 的「系统管理 → 许可证」中添加地图网页地址（如 `https://app.example.com`），再把复制的服务根地址传给地图。

```js
const map = new mars3d.Map("mars3dContainer", {
  licenseUrl: "https://gis.example.com/mars3d-server",
})
```

SDK 自动请求 `/sdk/validate`，请勿在地址后拼接接口路径、令牌或查询参数。每台 Server 最多同时授权 **5 个域名（含 IP 地址）**，子域名分别计数。同一域名不同协议和端口的地址应分别登记，共用一个名额。按协议、主机和端口精确匹配，不填写页面路径，不支持通配符。支持 HTTP 和 HTTPS，浏览器仍可能拦截混合内容。

单机版绑定当前服务器和指定 SDK 大版本（例如 `4.0.x`），有效期与 Server 一致。控制台声明保留，校验不阻塞地图加载。

- 未填地址或地址无效时显示 Logo。填写有效地址后立即校验，首次等待期间暂不显示 Logo。
- 首次等待不设总时限。单次请求最多等 30 秒。遇到网络错误、超时、限流、服务暂不可用或空响应时，等 5 秒再发下一次请求。首次请求计入 5 次，第 5 次结束仍无结果才显示 Logo，此后继续每隔 5 秒重试。任何一次校验通过都自动隐藏 Logo。
- 明确拒绝、验签失败或已知凭证到期立即显示 Logo。同页同一服务共享校验与计数。已授权时约在有效期过半后复查，网络故障只沿用凭证至其截止时间（最长 10 分钟），不重新计算首次等待次数。
- 同一网页来源、SDK 版本与规范化地址短期记住已完成的失败次数。拒绝、到期或连续 5 次无结果后，10 分钟内重建或刷新先显示 Logo 并立即复查。成功立即清除记录。浏览器禁止存储时仅在当前模块内记忆。此记录不授予任何权益。
- 运行期间可用 `map.setOptions({ licenseUrl: "http://gis.example.com/mars3d-server" })` 补入或切换服务。切换时显示 Logo，验签成功后隐藏。传空字符串取消订阅并恢复免费版。

## 授权协议

Mars3D SDK 提供社区免费和商业授权两种使用方式。商业授权包括随 Server 提供的单机版，以及按单位和大版本购买的 SDK 授权版。

[![License](https://img.shields.io/badge/license-Apache--2.0%20%2B%20Mars3D%20Additional%20Terms-blue)](./LICENSE)

- **社区免费版**：基于 **Apache License 2.0** 并附加《Mars3D 免费版附加条款》。可免费用于学习、开发和商业项目，但**必须保留**页面周边的 Mars3D Logo 和 F12 控制台输出的版权信息，不得移除、遮挡、修改或通过任何技术手段规避。
- **SDK 单机版**随 Server 试用及正式授权提供。验证通过后隐藏地图 Logo，保留控制台声明。每台最多授权 5 个域名（含 IP），不限项目数和用户数。
- **SDK 授权版**按单位及 SDK 大版本购买。可去除页面 Logo、替换 F12 控制台信息，提供盖章授权、专属技术支持和缺陷修复。需要源码可另选源代码版。

| 对比项 | 社区免费版 | SDK 单机版 | SDK 授权版 |
| --- | --- | --- | --- |
| 页面 Logo | 保留 | 验证通过后隐藏 | 去除 |
| F12 控制台信息 | 保留版权信息 | 保留声明 | 显示授权单位 |
| 服务器与域名 | 不限 | 绑定一台 Server，最多 5 个域名 | 不限 |
| 期限 | 长期 | 跟随 Server | 对应大版本永久 |
| 运行要求 | 无需 Server | 网页能访问该 Server | 无需 Server |

📘 完整协议：[`LICENSE`](./LICENSE) ｜ [购买授权](http://mars3d.cn/buy.html)
