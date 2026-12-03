# DramaShell（换壳版）路线图

> 版本号按标准语义化版本（semver）从 0.1.0 起算；功能迭代升次版本，修复与纯 UI 调整升补丁版本；
> 每个版本合入前通过 `node scripts/check-version-sync.mjs` 与 `node scripts/check-i18n.mjs` 门禁。

| 迭代 | 版本 | 内容 | 状态 | 计划 |
| --- | --- | --- | --- | --- |
| RS.1 | 0.1.0 | 换壳：改名 DramaShell、版本/标识/配色/logo、版本同步与 i18n 校验 | ✅ 已完成 | 2026-12-03 |
| RS.2 | 0.1.1 | 全套品牌图标（桌面 ico/icns/png + Android mipmap + iOS AppIcon + 启动图）与启动动画换标（纯 UI） | ⬜ 待办 | 2026-12 中旬 |
| RS.3 | 0.2.0 | 真实品牌落地：全局替换占位品牌、存储键 `hghubx_*` 迁移方案（含旧数据迁移与回滚）、关于页与仓库链接 | ⬜ 待办 | 2026-12 下旬 |
| RS.4 | 0.3.0 | 六端打包验证 + 签名环境 + 更新通道指向 + 非商业渠道分发 | ⬜ 待办 | 2027-01 |

## 与自研壳的关系

本仓库是过渡验证品（非商业）。商业化载体为并行推进的**自研壳**
（MIT 许可证、代码独立编写），其路线图见自研壳仓库 `ROADMAP.md`。
两者共用一个占位品牌，正式品牌确定后同步更新。

## 版本门禁（每次迭代）

```sh
node scripts/check-version-sync.mjs   # 五个版本字段 + versionCode 一致性
node scripts/check-i18n.mjs           # 多语言键一致性
npm run build                          # tsc x3 + vite 构建
make check                             # 全部门禁（含测试）
```
