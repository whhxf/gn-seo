# gn-seo

一站式 SEO 内容选题工具 —— 抓取全网热点、分析关键词 SEO 价值、智能生成高潜力选题。

## 功能

| 模块 | 功能 | 脚本 |
|------|------|------|
| 热点抓取 | 微博 + 头条 + 百度实时热搜 | `scripts/fetch_hotspots.py` |
| SEO 评分 | 百度 + 360 搜索建议量化 | `scripts/seo_keywords.py` |
| 选题生成 | 基于热点和 SEO 数据生成选题 | 读取 `references/topic-selection.md` |

## 快速开始

安装依赖：
```bash
pip install requests
```

## 使用方法

### 1. 热点抓取
```bash
python3 scripts/fetch_hotspots.py --limit 20
```

### 2. SEO 分析
```bash
python3 scripts/seo_keywords.py "AI大模型" "科技股" --json
```

### 3. 完整工作流（在 Claude Code 中使用）

对 Claude 说：
- "帮我找今天的热点话题"
- "分析这些关键词的 SEO 价值"
- "基于 AI 行业热点生成 10 个选题"

## 文件结构

```
gn-seo/
├── SKILL.md                      # Skill 主文件
├── scripts/
│   ├── fetch_hotspots.py        # 热点抓取
│   └── seo_keywords.py          # SEO 评分
└── references/
    └── topic-selection.md       # 选题评估规则
```

## 数据来源

- 微博热搜：https://weibo.com/ajax/side/hotSearch
- 头条热榜：https://toutiao.com/hot-event/hot-board
- 百度热点：https://top.baidu.com/api/board
- 百度建议：https://suggestion.baidu.com/su
- 360 建议：https://sug.so.360.cn/suggest

## License

MIT
