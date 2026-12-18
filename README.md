# StarHub

**简体中文** · [English](README.en.md) · [打开 StarHub](https://starstarstars.github.io/StarHub/)

StarHub 是一个中文 GitHub 项目发现工具。你可以按主题、星数和最近推送时间查找 Windows 提效软件、AI 工具和新项目，收藏感兴趣的仓库，稍后再看。

## 从哪里开始

| 栏目 | 默认筛选条件 |
| --- | --- |
| Windows 提效 | 搜索 Windows 生产力工具，至少 1,000 星，近一年有推送 |
| 近 7 天 / 30 天新项目 | 在对应时间内创建，按累计星数排序 |
| AI 工具 | 带有 `ai-agents` 标签，至少 500 星，近 90 天有推送 |
| 小众宝藏 | 带有 `productivity` 标签，100–999 星，近 30 天有推送 |
| 每日精选 | 从近 7 天创建的仓库中，按累计星数选取前 30 个 |

想看今天、本周或本月的热门趋势，可以通过页面顶部的链接打开 [GitHub Trending](https://github.com/trending)。

## 试一次搜索

打开 **我的兴趣**，输入 `topic:automation language:Python`，选择最低星数，点击 **搜索 / 刷新**。点击 **收藏** 保存项目，或通过 **发行版** 查看发布记录和可下载文件。打开项目后，页面会自动将它标为已读。

收藏、已读状态和筛选条件保存在当前浏览器中，清除站点数据会删除这些记录。实时搜索使用 GitHub 公开 API，频繁查询可能触发限流。

## 本地使用与部署

用浏览器打开 [index.html](index.html) 即可实时搜索。每日精选依赖部署时生成的 `daily.json`。

如需部署自己的版本，先 Fork 仓库并启用 GitHub Actions，在 **Settings → Pages → Source** 中选择 **GitHub Actions**，然后手动运行 [StarHub 工作流](.github/workflows/pages.yml)。工作流每 6 小时更新精选并发布网站，推送到 `main` 分支或手动运行也会触发更新。
