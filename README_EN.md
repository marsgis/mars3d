# Mars3D 3D Globe Client Development Platform

<p align="center">
<img src="http://mars3d.cn/logo.png" width="200px" />
</p>

<p align="center">🌎 A 3D globe client development platform built with WebGL</p>

<p align="center">
  <a target="_blank" href="https://www.npmjs.com/package/mars3d">
    <img alt="Npm version" src="https://img.shields.io/npm/v/mars3d.svg?style=flat&logo=npm&label=version" />
  </a>
  <a target="_blank" href="https://www.npmjs.com/package/mars3d">
    <img alt="Npm downloads" src="https://img.shields.io/npm/dt/mars3d?style=flat&logo=npm&label=downloads" />
  </a>
  <a target="_blank" href="https://github.com/marsgis/mars3d">
    <img alt="GitHub stars" src="https://img.shields.io/github/stars/marsgis/mars3d?style=flat&logo=github" />
  </a>
  <a target="_blank" href="https://gitee.com/marsgis/mars3d">
    <img src="https://gitee.com/marsgis/mars3d/badge/star.svg?theme=dark" alt="star" />
  </a>
</p>

[**English**](./README_EN.md) | [**中文**](./README.md)

## Introduction

Mars3D is a 3D globe client development platform built on [Cesium](https://cesium.com/cesiumjs/) with optimizations. It uses a browser/server (B/S) architecture, requires no installation or plug-ins, and can quickly integrate GIS data and 3D models for 3D visualization and multi-industry applications.

- Website: <http://mars3d.cn>
- SDK Dev Center：[https://sdk.mars3d.cn/docs/](https://sdk.mars3d.cn/)
- Tutorials: <https://sdk.mars3d.cn/docs/>
- API Reference: <https://sdk.mars3d.cn/api/>
- Issues: [GitHub Issues](https://github.com/marsgis/mars3d/issues) | [Gitee Issues](https://gitee.com/marsgis/mars3d/issues)
- Changelog: [CHANGE.md](./CHANGE.md)

## Main Repository

The main repository includes the changelog and open-source repository navigation.

Open-source repository:

- GitHub: <https://github.com/marsgis/mars3d>
- Gitee: <https://gitee.com/marsgis/mars3d>

## Feature Examples

Each feature is a standalone example, with the same results as the official online examples.

Open-source repository:

- GitHub: <https://github.com/marsgis/mars3d-example>
- Gitee: <https://gitee.com/marsgis/mars3d-example>

[Open the online examples](http://mars3d.cn/example.html)

<img src="https://marsgis.cn/img/project/mars3d-doc/example1.jpg" width="480" alt="Feature examples" />

## Project Templates

Open-source repository:

- GitHub: <https://github.com/marsgis/mars3d-templates>
- Gitee: <https://gitee.com/marsgis/mars3d-templates>

The templates fall into two categories:

- **Base projects (`mars3d-project-*`)**: include common map features and business examples, suitable as a starting point for real projects.
- **Minimal templates (`mars3d-template-*`)**: keep only one 3D globe page and the minimum project configuration, suitable for quickly learning how to integrate the SDK into different stacks.

| Template | Stack | Directory | Tutorial / Video |
| --- | --- | --- | --- |
| Vue base project | Vue 3 + Vite | [`mars3d-project-vue`](https://github.com/marsgis/mars3d-templates/tree/master/mars3d-project-vue) | [Tutorial](http://mars3d.cn/docs/guide/project-vue/) / [Video](https://www.bilibili.com/video/BV1JF411q7Ut/), [Advanced](https://www.bilibili.com/video/BV1rM411j78s/) |
| Vanilla JS base project | Vanilla JS + gulp | [`mars3d-project-es5`](https://github.com/marsgis/mars3d-templates/tree/master/mars3d-project-es5) | [Tutorial](http://mars3d.cn/docs/guide/project-es5/) / [Video](https://www.bilibili.com/video/BV1nF41157Rn/) |
| React base project | React + Vite | [`mars3d-project-react`](https://github.com/marsgis/mars3d-templates/tree/master/mars3d-project-react) | [Tutorial](http://mars3d.cn/docs/guide/project-react/) / [Video](https://www.bilibili.com/video/BV1n3411u7Dm/), [Advanced](https://www.bilibili.com/video/BV1d84y1E7gR/) |
| APP project (Vue 3 + H5) | Vue 3 + Vant | [`mars3d-project-vue-app`](https://github.com/marsgis/mars3d-templates/tree/master/mars3d-project-vue-app) | [Tutorial](http://mars3d.cn/docs/guide/project-app/) / [Video](https://www.bilibili.com/video/BV1iY4y1t7jk/), [Advanced](https://www.bilibili.com/video/BV1CD4y137jK/) |
| Vue minimal template | Vue 3 + Vite | [`mars3d-template-vue`](https://github.com/marsgis/mars3d-templates/tree/master/mars3d-template-vue) | — |
| React minimal template | React + Vite | [`mars3d-template-react`](https://github.com/marsgis/mars3d-templates/tree/master/mars3d-template-react) | — |
| Angular minimal template | Angular | [`mars3d-template-angular`](https://github.com/marsgis/mars3d-templates/tree/master/mars3d-template-angular) | — |
| Electron minimal template | Vue 3 + Electron | [`mars3d-template-electron`](https://github.com/marsgis/mars3d-templates/tree/master/mars3d-template-electron) | — |
| Vanilla JS minimal template | Vanilla JS (static page) | [`mars3d-template-es5`](https://github.com/marsgis/mars3d-templates/tree/master/mars3d-template-es5) | — |
| uni-app minimal template | uni-app | [`mars3d-template-uni-app`](https://github.com/marsgis/mars3d-templates/tree/master/mars3d-template-uni-app) | — |

Each directory is a standalone project. Gitee uses the same directory paths as the table above; see each directory's README for run instructions.

## Live Demos

### Base Projects

**Vue base project** | [Live Demo](http://mars3d.cn/project/vue/)

<img src="https://mars3d.cn/img/product/template/mars3d-vue-project/1.jpg" width="420" alt="Vue base project" />

**Vanilla JS base project** | [Live Demo](http://mars3d.cn/project/es5/)

<img src="https://mars3d.cn/img/product/template/mars3d-es5-project/1.jpg" width="420" alt="Vanilla JS base project" />

**React base project** | [Live Demo](http://mars3d.cn/project/react/)

<img src="https://mars3d.cn/img/product/template/mars3d-react-project/1.jpg" width="420" alt="React base project" />

**APP project** | [Live Demo](http://mars3d.cn/project/app/)

<img src="https://mars3d.cn/img/product/template/mars3d-vue-app/1.jpg" width="420" alt="APP project" />

### Industry Projects

**Factory park project** | [Live Demo](http://mars3d.cn/project/vue-gcyq/)

<img src="https://mars3d.cn/img/product/template/mars3d-vue-gcyq/1.jpg" width="420" alt="Factory park project" />

**Beautiful countryside project** | [Live Demo](http://mars3d.cn/project/vue-mlxc/)

<img src="https://mars3d.cn/img/product/template/mars3d-vue-mlxc/1.jpg" width="420" alt="Beautiful countryside project" />

## Online Tools

- [Layer configuration tool](http://studio.mars3d.cn/project-map/offline-layer.html)
- [Map plotting tool](http://studio.mars3d.cn/project-map/offline-plot.html)
- [Map scene configuration tool](http://studio.mars3d.cn/project-map/offline-map.html)

## License

Mars3D SDK uses a dual licensing model: **Community Free Edition + Commercial License**.

[![License](https://img.shields.io/badge/license-Apache--2.0%20%2B%20Mars3D%20Additional%20Terms-blue)](./LICENSE)

- **Community Free Edition**: based on **Apache License 2.0** with the *Mars3D Free Edition Additional Terms*. Free for learning, development, and commercial projects, but you **must retain** the Mars3D logo around the page and the copyright notice in the F12 console. You may not remove, obscure, modify, or circumvent them by any technical means.
- **Commercial License**: licensed per SDK major version. Removes the page logo, replaces the F12 console notice with your organization name, and includes a stamped license, dedicated technical support, and bug fixes. No limit on projects, nodes, users, or duration.

| Item | Community Free | Commercial |
| --- | --- | --- |
| Page logo | ✅ Required | ❌ Removed |
| F12 console notice | Generic copyright (required) | Your organization name |
| License fee | Free | One-time fee per major version |
| Quantity / duration limits | None | None |
| Commercial delivery / bidding | Attribution required | Stamped license provided |

📘 Full license: [`LICENSE`](./LICENSE) | [Buy a license](http://mars3d.cn/buy.html)
