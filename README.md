# 🍏 果园编程工作室官网

> 基于 GitHub Pages 部署的静态站点，全端适配，内置编程工具与学习资源。

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-已部署-181717?logo=github)](https://gy216.github.io/)
[![Website](https://img.shields.io/badge/官网-gybc.top-00a1d6?logo=google-chrome)](https://gybc.top/)
[![License](https://img.shields.io/badge/许可证-见%20LICENSE-green)](./LICENSE)
[![HTML](https://img.shields.io/badge/HTML-98.8%25-E34F26?logo=html5)](https://github.com/gy216/gy216.github.io)

果园编程工作室官方站点，面向青少年编程爱好者，提供 Scratch 打包工具、编程学习资料、在线工具、轻量游戏及作品展示。

- 🌐 在线访问：<https://gybc.top/>
- 📦 项目仓库：<https://github.com/gy216/gy216.github.io>
- 💬 问题反馈：[`/supp`](./supp)
- 🤝 加入我们：[`/join`](./join)
---

## 🎯 项目介绍

本仓库是果园编程工作室的官方静态网站源码，使用 GitHub Pages 托管，并绑定自定义域名 **gybc.top**。

站点主要面向青少年编程爱好者，提供：

1. Scratch 项目离线打包与 EXE 安装包导出；
2. 前端、Python、嵌入式等方向的学习资料；
3. 自研在线开发工具与轻量网页游戏；
4. 工作室成员作品展示及团队招募入口。

---

## ✨ 站点特色

### 🔍 SEO 优化

- 配置Canonical标准链接；
- 根目录 `index.html` 自动跳转至 `/home`；
- 支持结构化数据与 Open Graph 社交预览；
- 提供 `sitemap.xml`、`robots.txt` 及搜索引擎验证文件；
- 支持 IndexNow 链接主动推送，提升收录效率。

### 📱 双端适配

所有页面均采用响应式布局，兼容桌面端与移动端，手机访问体验流畅。

### ⚙️ 自动化运维

- 通过 GitHub Actions 实现自动部署；
- 内置本地调试服务器启动脚本；
- 内置站点索引推送与文件完整性校验工具。

### 🗂️ 本地化资源管理

图片、字体等静态资源均以本地方式存放，同时保留旧版网站工程及历史备份，便于追溯与维护。

---

## 🚀 本地运行

### 1. 克隆仓库

```bash
git clone https://github.com/gy216/gy216.github.io.git
cd gy216.github.io
```

### 2. 启动本地服务器

需要已安装 Python 3，然后执行：

```bash
python "启动本地HTML服务器！.py"
```

### 3. 访问站点

浏览器打开：

```text
http://127.0.0.1
```

> 实际端口以脚本启动后的终端输出为准。

---

## 📌 部署说明

站点使用 GitHub Pages 部署，自定义域名通过根目录的 [`CNAME`](./CNAME) 文件绑定。

日常更新流程：

1. 修改对应页面或资源；
2. 提交并推送到 `main` 分支；
3. GitHub Actions 自动完成构建与部署；
4. 如需加速搜索收录，可运行 IndexNow 推送脚本。

---

## 📄 开源协议

项目代码依据仓库中的 [LICENSE](./LICENSE) 文件授权使用。

版权说明与开源声明详见 [`License-pages`](./License-pages) 目录。

---

## 📞 联系与反馈

- 🐞 **问题反馈**：[`/supp`](./supp)
- 🤝 **合作与加入**：[`/join`](./join)
- 🏠 **官方网站**：<https://gybc.top/>

---

## 💡 开发提示

- 网站真正的首页入口位于 [`/home`](./home)。
- 根目录的 `index.html` 仅负责跳转到 `/home`。
- 各业务页面按功能存放在对应子目录中。
- 日常内容更新优先修改 `home/` 下的页面文件。
- 修改资源路径时，请同时检查跳转、SEO及缓存配置。
