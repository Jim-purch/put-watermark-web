# Privacy-First Watermark Studio (`put-watermark-web`)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Vite](https://img.shields.io/badge/Vite-7-646CFF.svg)](https://vite.dev/)
[![React](https://img.shields.io/badge/React-19-61DAFB.svg)](https://react.dev/)

一个**纯前端、隐私优先**的批量图片水印与媒体处理工具箱。所有图片、PDF 与 CSV 处理均完全在浏览器本地（Canvas / Web APIs / `pdfjs-dist`）完成，**不上传任何文件到服务器**，开箱即用，支持静态托管与 Docker 一键部署。

---

## 核心功能模块

### 1. 批量图片水印（Batch Watermark）
- 支持多选本地图片（PNG / JPEG / WebP 等），实时基于首图预览水印效果
- **文本水印**：自定义文案、预设样式、多款中英文字体、字号、字重、颜色预设、透明度、旋转角度、阴影模糊
- **图片水印**：内置通用 SVG 预设水印，支持上传自定义 PNG / SVG 水印图，支持缩放、灰度化、透明度与旋转
- **布局模式**：支持九宫格精确定位或全画布平铺（可调水平/垂直间距）
- 一键打包为 ZIP 下载，保留 PNG 透明通道

### 2. PDF 裁剪与多尺寸导出（PDF Converter）
- 基于 `pdfjs-dist` 本地解析渲染 PDF，支持翻页、页码跳转、DPI 调节与滚轮围绕光标缩放、空格/右键拖拽平移
- 交互式裁剪选框，支持自由比例或 `1:1`、`4:3`、`3:2`、`16:9`、`9:16` 及自定义比例约束
- 离屏高分辨率选区渲染（避免整页渲染内存溢出），支持多尺寸（48px–2048px 及自定义）批量导出
- 支持 **PNG / WEBP / JPG / 高分辨率嵌入式 SVG** 格式与可选**去除白底背景**，打包 ZIP 下载

### 3. 文件提取与 URL 验证（File Extractor）
- 本地解析 CSV 文件，自动识别表头与数据行，支持按空格智能分列与预览
- 支持配置 URL 前缀、自定义下载行范围、ZIP 内目标目录路径以及并发下载线程数（1–10）
- 提供**首个 URL 可用性验证**，支持批量并发拉取文件打包 ZIP 或导出文件目录清单

### 4. 图片转 ICO 与画布编辑（Image to ICO Converter）
- 支持上传常见图片格式及解析已有 `.ico` 图标文件
- 交互式画布编辑：拖拽定位、缩放、旋转、背景颜色与透明度、圆角裁切与**一键移除纯色背景**
- 内置常用图标尺寸预设（16px–1024px）与宽高锁定，支持导出 **ICO / PNG / JPG / WEBP**

---

## 技术栈

- **框架**：React 19 + Vite (`rolldown-vite`)
- **图形与文档处理**：HTML5 Canvas API、`pdfjs-dist` v5
- **打包下载**：JSZip、`file-saver`
- **容器化**：Docker Multi-stage Build（Node 20 Alpine → Nginx Alpine）

---

## 本地开发

```bash
# 1. 克隆仓库
git clone https://github.com/Jim-purch/put-watermark-web.git
cd put-watermark-web

# 2. 安装依赖
npm install

# 3. 启动开发服务器
npm run dev
```

浏览器访问终端输出的本地地址（默认 `http://localhost:5173/`）。

### 生产构建与本地预览

```bash
npm run build
npm run preview
```

构建产物位于 `dist/` 目录。

### 自定义预设水印图

项目通过 Vite 插件自动扫描 `public/` 目录中的 `.svg` 和 `.png` 文件（自动排除 `vite.svg`）并生成 `public/preset-pngs.json`。将你的水印图放入 `public/` 目录后，在开发模式下会自动刷新，构建时会自动打包生效。

---

## 部署指南

### 静态托管（Vercel / Cloudflare Pages）

该项目为纯静态单页应用，可直接导入 GitHub 仓库部署：

| 配置项 | 值 |
| --- | --- |
| Framework Preset | `Vite` |
| Build Command | `npm run build` |
| Output Directory | `dist` |
| Node Version | `20` |

> 如需部署到子路径（例如 `/watermark/`），可在构建前设置 `vite.config.js` 中的 `base` 选项。

### Docker Compose 部署

仓库内置 `Dockerfile`（多阶段构建，Nginx 提供静态服务）与 `docker-compose.yml`：

```bash
# 首次构建并后台启动（默认映射宿主机 13924 -> 容器 80）
docker compose up -d --build

# 拉取更新并重新部署
git pull --rebase
docker compose up -d --build

# 查看运行状态与日志
docker compose ps
docker compose logs -f
```

启动后访问 `http://<服务器IP>:13924/`。如需更改端口，修改 `docker-compose.yml` 中的 `ports` 映射后重新执行 `docker compose up -d --build`。

### 单独使用 Docker

```bash
docker build -t put-watermark-web:latest .
docker run -d --name put-watermark-web -p 8080:80 put-watermark-web:latest
```

---

## 注意事项

- 所有处理均在浏览器本地完成，处理大批量高分辨率图片或高 DPI PDF 时受限于浏览器内存，建议按批次处理。
- 透明 PNG 与 SVG 预设水印可保留完整透明通道；JPEG 默认以 92% 质量导出。

---

## License

[MIT License](LICENSE) © 2026 Jim-purch
