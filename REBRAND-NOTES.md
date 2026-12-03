# DramaShell 换壳说明（REBRAND-NOTES）

本文档记录基于 HGhubX（deislerkk/HGhubX，PolyForm Noncommercial 1.0.0）的换壳改造内容。
**占位品牌名 "DramaShell" 为占位，正式发布前请全局替换为真实品牌。**
**版本号按标准语义化版本（semver）从 0.1.0 起算，与上游 HGhubX 的版本线无关。**

## 已完成的改动（本次换壳）

| 类别 | 文件 | 改动 |
| --- | --- | --- |
| 应用名 | package.json / Cargo.toml / tauri.conf.json / tauri.tv.conf.json / index.html / src/ 全部界面文案 | HGhubX → DramaShell |
| 版本号 | package.json / Cargo.toml / Cargo.lock / tauri.conf.json / tauri.tv.conf.json | 0.1.0 起算（标准 semver） |
| 包标识 | tauri.conf.json / tauri.tv.conf.json | identifier → com.dramashell.app / com.dramashell.tv |
| 版本码 | tauri.conf.json / tauri.tv.conf.json | android versionCode → 1000（同步校验通过） |
| 库名 | Cargo.toml [lib] / src-tauri/src/main.rs | hghubx_lib → dramashell_lib |
| UI 配色 | src/styles/ios.css | 主色蓝色 #74b7ff → 紫色 #a78bfa（暗色主题）、#0065d5 → #6d28d9（亮色主题），glow/tint 同步 |
| 窗口 | tauri.conf.json | 标题 DramaShell，背景色 #101012 |
| Logo | dramashell.svg（新增） | 紫色渐变 DS 字标 |
| 版本同步脚本 | scripts/check-version-sync.mjs / set-version.mjs | 包名 hghubx → dramashell |

验证结果：`node scripts/check-version-sync.mjs` 全部通过（standard + tv）。

## 有意保留未改的项（数据兼容与稳定性优先）

| 项 | 保留原因 |
| --- | --- |
| 本地存储键 `hghubx_*`（约 23 处） | 改名会丢用户收藏/历史/设置，且牵动迁移逻辑；正式品牌化时再统一迁移 |
| TV 端 IndexedDB/本地库名 `hghubx-tv-*` | 同上，TV 片库索引 |
| 自定义协议 `hg:`（CSP 与 Rust 注册） | 改协议名需 Rust 侧注册同步改动，风险高收益低 |
| 图标资源 src-tauri/icons/ | 需要设计师出全套尺寸图标（见"剩余工作"） |
| 关于页"打开项目仓库"链接 | 仍指向上游 zxsos/HGhubX，保留可见署名 |
| 启动动画内联 SVG 几何 | 仍为原几何；仅文案改名，视觉换标待设计师重绘 |
| LICENSE / README | 保持上游原文，未去除任何署名（许可证要求） |

## 剩余工作与工作量估算

| 项 | 估算 |
| --- | --- |
| 全套图标（桌面 ico/icns/png + Android mipmap + iOS AppIcon + 启动图） | 1-2 人天（含设计） |
| 真实品牌全局替换 + 存储键迁移方案 | 0.5 人天 + 迁移测试 1 天 |
| 启动动画/关于页视觉换标 | 0.5 人天 |
| 六端打包验证（Win/macOS/Linux/Android/iOS/TV） | 2-3 人天（含签名环境搭建） |
| 更新通道域名指向自有服务 | 视自有更新服务进度 |
| **合计剩余** | **约 4-6 人天** |

## 合规边界（重要）

1. 本项目许可证为 **PolyForm Noncommercial 1.0.0**：本换壳产物只能用于学习、内部验证或**非商业**分发；禁止接入付费/会员/广告变现，禁止作为收费服务的一部分分发。分发时必须附带 LICENSE 全文与 Required Notice。
2. 上游内容为黄果站点资源：换壳不改变内容依赖，商业使用其内容仍属侵权，成人向内容为绝对红线。
3. 若目标是商业运营，请使用并行推进的**自研壳**（见 outputs/自研短剧客户端设计文档.md），本换壳仅作为快速验证与学习用途。
