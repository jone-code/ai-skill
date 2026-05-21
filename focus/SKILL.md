---
name: aw-summary
description: This skill should be used when the user asks to "总结今天的活动", "ActivityWatch 日报", "今天做了什么", "时间统计", "活动总结", "周报", "这周活动", "本周总结", or mentions ActivityWatch summary.
version: 1.3.0
user-invocable: true
---

# ActivityWatch 活动总结

为用户生成 ActivityWatch 记录的日报或周报。

## 使用方法

### 日报
- `/aw-summary` - 总结今天的活动
- `/aw-summary today` - 总结今天的活动
- `/aw-summary yesterday` - 总结昨天的活动
- `/aw-summary 2026-03-10` - 总结指定日期的活动

### 周报
- `/aw-summary week` - 总结本周的活动
- `/aw-summary last-week` - 总结上周的活动

## Instructions

### 1. 解析参数

| 参数 | 类型 | 时间范围 |
|------|------|----------|
| 无参数 / `today` | 日报 | 今天 |
| `yesterday` | 日报 | 昨天 |
| `YYYY-MM-DD` | 日报 | 指定日期 |
| `week` | 周报 | 本周一到今天 |
| `last-week` | 周报 | 上周一到上周日 |

### 2. 获取 ActivityWatch 数据

API 基础地址: `http://127.0.0.1:5600/api/0/`

```bash
curl -s "http://127.0.0.1:5600/api/0/buckets/aw-watcher-window_<hostname>/events?start=<START>T00:00:00&end=<END>T23:59:59&limit=50000"
```

### 3. 生成日报

日报包含以下部分：

#### 总览
- 总活跃时间（带单位，如 "1小时23分钟"）
- 使用应用数
- 活动时段（最早-最晚）

#### 应用详情（重要！使用表格展示）

**使用表格展示每个应用的详细信息，包括窗口标题内容：**

格式示例：
```markdown
### 应用详情

| 排名 | 应用 | 时长 | 占比 | 主要活动 |
|:----:|------|------|:----:|----------|
| 1 | 微信 | 24分钟 | 29.6% | 微信主界面、朋友圈、工作群 |
| 2 | Google Chrome | 15分钟 | 19.1% | GitHub PR #123、Stack Overflow、Google搜索 |
| 3 | iTerm2 | 11分钟 | 14.0% | Claude Code、vim ~/.zshrc、git操作 |
| 4 | 千问 | 12分钟 | 15.4% | Qwen模型体验 |
```

**主要活动列**：提取窗口标题的关键内容，用顿号分隔，显示 Top 3-5 个主要活动。过滤掉无意义的前缀/后缀，合并相似标题。

#### 活动分类
将应用分类并统计（时间带单位）：
- **编码开发**: iTerm2, Terminal, VS Code, Xcode, IntelliJ, PyCharm, Cursor, WebStorm, GoLand
- **浏览器**: Chrome, Safari, Firefox, Arc, Edge, Brave
- **通讯协作**: WeChat, 微信, Slack, Teams, Zoom, DingTalk, 钉钉, Lark, 飞书, Telegram
- **文档办公**: Word, Excel, PowerPoint, Pages, Numbers, Keynote, Notion, Obsidian
- **其他**: 未分类应用

#### 时间分布
按小时展示活动强度（文本柱状图），时间带单位

#### 活动概述（重要！）

**在报告最后生成一段自然语言的活动概述**，总结今天做了什么，例如：

```
### 活动概述

今天上午主要进行了编码开发工作，使用 iTerm2 和 IntelliJ IDEA 进行代码编写，
通过 Chrome 查阅了相关技术文档。期间使用微信和进行了团队沟通协作。
下午尝试了千问和 Ollama 等 AI 工具。整体来看，编码开发占用了约 25% 的时间，
通讯协作占比较高达 40%，建议后续可以适当减少即时通讯的干扰，提高专注度。
```

概述应该：
- 用自然语言描述今天的主要活动
- 按时间顺序或重要性组织
- 提及具体做了什么（根据窗口标题推断）
- 给出简短的效率建议

### 4. 生成周报

周报包含：

#### 总览
- 总活跃时间、活跃天数、日均活跃、使用应用数（时间带单位）

#### 每日活动时长
表格展示每天的活跃时长（带单位）

#### 应用使用排行 (Top 10)
排名、应用名、时长（带单位）、占比，以及每个应用的主要活动内容

#### 活动分类统计
同日报分类，时间带单位

#### 时间分布 (按小时累计)
全周各小时累计活动时间

#### 周度洞察
- 最常用应用及其主要用途
- 最高效时段
- 最忙碌的一天
- 编码/通讯比

#### 周度活动概述
总结本周主要做了哪些工作，有哪些项目进展，效率如何

### 5. 输出格式要求

- 使用 Markdown 格式
- **时间必须带单位**：显示为 "X小时Y分钟" 或 "Y分钟"，不要用 "0:24" 这种格式
- 百分比保留一位小数
- 窗口标题要提取关键信息，去除噪音

## 数据结构参考

```json
{
  "id": 308,
  "timestamp": "2026-03-14T04:07:32.071000+00:00",
  "duration": 0.642,
  "data": {
    "app": "iTerm2",
    "title": "Claude Code"
  }
}
```

## 注意事项

- API 地址使用 `127.0.0.1`
- 时间戳为 UTC，需转换为北京时间（UTC+8）
- **重点分析窗口标题（title 字段）**，提取有意义的内容
- 合并相似标题，避免重复
- 过滤掉无意义的标题（如纯符号、加载中等）
