# facai · TikTok 经营复盘

一个本地运行的单页工具：导入马帮订单 + TikTok Income 结算单 + SKU 成本表，自动算出每个店铺的真实净利润，每周列出漏洞清单，每月看总览。

**所有业务数据只存在你电脑的浏览器里（IndexedDB），不会上传到 GitHub 或任何地方。** 仓库里只有代码。

## 怎么打开

1. 用 GitHub Desktop 把本仓库 clone 到电脑上一个**固定的文件夹**（以后不要挪动这个文件夹）。
2. 用 Chrome 打开文件夹里的 `ops_review.html`，加到浏览器书签。
3. `ops_review.html` 和 `xlsx.full.min.js` 必须在同一个文件夹，工具完全离线可用。

> 浏览器是按"文件所在位置"保存数据的：文件夹不挪、文件名不改，数据就一直在。

## 怎么更新

1. Claude 改好代码后会开一个 Pull Request（PR），里面写清楚改了什么、哪些没动、有没有动数据结构。
2. 你在 GitHub 网页上看一下，点 **Merge pull request**。
3. 在 GitHub Desktop 里点 **Fetch origin → Pull origin**。
4. 刷新浏览器里的工具页面，右上角会显示新版本号。

## 怎么退回旧版本

- **GitHub Desktop**：在 History 里找到出问题的那次合并，右键 → **Revert changes in commit**，再点 **Push origin**。
- 或者在 GitHub 网页上打开那个 PR，点 **Revert**，再合并生成的 PR，然后在 GitHub Desktop 里 Pull。

退回只换代码，不动数据。工具保证旧版本也能打开新版本用过的数据。

## 数据安全规则（每个版本都遵守）

1. 数据结构**只加不删、不改名**：新版本能读旧数据，旧版本也能读新数据。
2. 打开数据库时先按"现有版本"打开，不会因为退回旧版而打不开。
3. 新版本需要升级数据结构时，**先自动下载一份完整备份**，再升级。
4. 任何版本导出的备份文件，新版本都能恢复。
5. 建议每次复盘完，在"⑦ 数据管理"里导出一次备份，存到 Google Drive。

## 文件说明

| 文件 | 说明 |
|---|---|
| `ops_review.html` | 工具本体 |
| `xlsx.full.min.js` | 读取 Excel 的组件（SheetJS 0.18.5，Apache-2.0 许可） |
| `CHANGELOG.md` | 每个版本改了什么 |
| `CLAUDE.md` | 给 Claude 的改代码规则 |
