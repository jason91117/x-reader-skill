# x-reader-skill

Read and browse public X/Twitter posts without login or an API key.
无需登录、无需 API Key，读取公开 X/Twitter 帖子。

> Based on [escape9th/x-post-reader](https://github.com/escape9th/x-post-reader) (MIT),
> packaged here as a reusable agent skill + standalone CLI with bilingual docs and examples.
> 本仓库基于 escape9th/x-post-reader（MIT），整理为可复用的 Agent Skill 与独立命令行工具，并补充中英双语文档与示例。

## Why / 为什么

Fetching `x.com` directly returns a JavaScript shell / login wall to plain HTTP clients.
This tool uses the free public FxEmbed (fxtwitter) mirror API instead.
直接抓取 `x.com` 只会得到 JS 空壳或登录墙；本工具改用免费公开的 FxEmbed (fxtwitter) 镜像 API。

Standard library only — no `pip install`. 仅用 Python 标准库，无需安装依赖。Python 3.8+.

## Usage / 用法

```bash
python scripts/xpost.py tweet https://x.com/user/status/1234567890
python scripts/xpost.py thread <url-or-id>          # unroll a thread / 展开串文
python scripts/xpost.py replies <url-or-id> --count 20
python scripts/xpost.py timeline <handle> --count 20
python scripts/xpost.py media <handle>
python scripts/xpost.py user <handle>
python scripts/xpost.py trending --count 20
python scripts/xpost.py search "query" --count 20   # shallow index, may be empty
python scripts/xpost.py batch urls.txt              # one URL/id per line
```

See [examples/](examples/) and [SKILL.md](SKILL.md) for agent usage.
Agent 用法见 [SKILL.md](SKILL.md)，示例见 [examples/](examples/)。

## Limits / 限制

- Read-only: no posting, liking, or following. 只读，不能发帖/点赞/关注。
- Search uses a shallow free index and may return empty; empty does not mean nothing exists.
  搜索为浅索引，可能为空，不代表内容不存在。
- Engagement counts are point-in-time snapshots. 互动数为查询时刻快照。
- Respect the upstream API rate limit (~1000 req/min per IP) and X's terms.
  请遵守上游接口限流与平台条款，只读取公开内容。

## License

MIT. See [LICENSE](LICENSE). Upstream attribution retained in LICENSE.
