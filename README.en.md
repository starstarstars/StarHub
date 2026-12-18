# StarHub

[简体中文](README.md) · **English** · [Open StarHub](https://starstarstars.github.io/StarHub/)

StarHub is a Chinese-language dashboard for finding Windows utilities, AI tools and new projects on GitHub. Search by topic, filter by stars and recent pushes, and save repositories to revisit later.

## Where to start

| Tab | Default selection |
| --- | --- |
| Windows 提效 | Windows productivity projects with at least 1,000 stars and a push in the past year |
| 近 7 天 / 30 天新项目 | Repositories created in the past 7 or 30 days, ranked by total stars |
| AI 工具 | Projects tagged `ai-agents` with at least 500 stars and a push in the past 90 days |
| 小众宝藏 | Productivity projects with 100–999 stars and a push in the past 30 days |
| 每日精选 | Up to 30 repositories created in the past week, ranked by total stars |

For daily, weekly and monthly trends, follow the [GitHub Trending](https://github.com/trending) links at the top of the dashboard.

## Try a search

Open **我的兴趣** (My interests), enter `topic:automation language:Python`, choose a minimum star count and click **搜索 / 刷新** (Search / Refresh). Use **收藏** to save a project or **发行版** to inspect its releases. Opening a project marks it as read.

Bookmarks, read status and filters stay in your browser. Clearing site data removes them. Live searches use the public GitHub API and may be rate limited.

## Run locally or deploy

Open [index.html](index.html) in a browser for live searches. The curated list requires `daily.json`, generated during deployment.

To host a fork, enable GitHub Actions, select **Settings → Pages → Source → GitHub Actions**, then run [StarHub](.github/workflows/pages.yml). The workflow refreshes the list and publishes the site on pushes to `main`, on manual runs and every six hours.

