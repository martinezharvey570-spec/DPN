# 杜屏霓 · 个人作品集（纯前端静态部署版）

本目录已重构为**纯前端静态网站**，移除了原部署包中的 Cloudflare Workers 后端、D1 数据库、R2 存储及 `/admin/` 后台管理依赖，无需构建命令即可直接部署到 Cloudflare Pages 或 GitHub Pages。

## 目录结构

- `index.html`：网站主页面（内置作品集数据，直接加载 `./app.js`）
- `app.js`：前端交互脚本（含目录分组、大图缩放、收藏、配色切换、文创专题与 3D 互动展厅）
- `assets/`：全部 70 张原始作品、证书与装饰图片（原文件未压缩）
- `_headers`：Cloudflare 静态资源缓存与安全响应头配置

## 部署步骤（GitHub + Cloudflare）

### 1. 上传到 GitHub 仓库

将本文件夹内的**所有文件和 `assets/` 文件夹**直接上传/推送到你的 GitHub 仓库**根目录**（确保仓库根目录能直接看到 `index.html`、`app.js` 和 `assets/`）。

> 提示：如果通过 GitHub 网页上传，可以直接把 `index.html`、`app.js`、`_headers`、`README.md` 和整个 `assets` 文件夹拖进仓库根目录提交。

### 2. 在 Cloudflare 控制台配置

#### 情况 A：你的项目是 Cloudflare Pages（推荐）

在 Cloudflare 控制台打开对应 Pages 项目 → **Settings → Builds & deployments**，确保配置如下：

| 配置项 | 填写内容 |
| --- | --- |
| Framework preset | `None` |
| Build command（构建命令） | **留空**（不需要构建） |
| Build output directory（输出目录） | `/`（或留空） |
| Root directory（根目录） | 留空 |

推送到 GitHub 后，Cloudflare 会自动发布网站，无需配置任何 D1、R2 或环境变量。

#### 情况 B：你的项目是 Cloudflare Workers（Static Assets）

如果你在 Cloudflare 创建的是 Workers 项目并连接了 GitHub：

- Build command：**留空**
- Deploy command：`npx wrangler assets upload .` 或在项目根目录放一个仅含静态资源的 `wrangler.jsonc`：

```jsonc
{
  "name": "你的Worker项目名",
  "compatibility_date": "2026-12-01",
  "assets": {
    "directory": "."
  }
}
```

## 本地预览

- 可以直接双击 `index.html` 浏览大部分页面与作品图片。
- 如需完整体验「直到门关闭」3D 互动展厅（WebGL 纹理需通过 HTTP 加载），部署到 Cloudflare 后或本地任意静态服务器打开即可正常显示。
