# Focus — 个人工作时间追踪工具

利用 ActivityWatch + Claude Code / OpenClaw，自动记录每日工作内容并生成结构化报告，帮助发现重复劳动、提升效率。

## 为什么做这个

想看看自己每天大部分时间在做什么，观察是否有大量重复工作，找到提高效率的思路。

## 效果预览

![](focus.jpg)

## 快速开始

### 1. 安装 ActivityWatch

```bash
brew install --cask activitywatch
```

### 2. 授权配置（macOS）

1. 打开 ActivityWatch
2. 前往 **系统设置** -> **隐私与安全性** -> **辅助功能**
3. 勾选 **ActivityWatch**

> 只有获得辅助功能权限，ActivityWatch 才能读取窗口标题，否则只能看到应用名。

### 3. 查看数据

打开 `http://localhost:5600` 即可查看时间轴和自动分类报告。

### 4. 接入 Claude Code / OpenClaw

通过 ActivityWatch 的 OpenAPI 接口 `http://localhost:5600/api`，让 Claude Code 或 OpenClaw 读取你的活动数据并生成自定义格式的日报/周报。

## 核心特性

| 特性 | 说明 |
|------|------|
| 自动记录 | 后台静默运行，无需手动计时 |
| 完全离线 | 数据存储在本地 SQLite，不上传云端 |
| 隐私安全 | 仅记录应用名和窗口标题，不记录键盘输入 |
| 开源免费 | 基于 AGPL 协议 |
| AI 报告 | 通过 Claude Code / OpenClaw 生成结构化工作总结 |

## 相关链接

- [ActivityWatch 官网](https://activitywatch.net/)
- [ActivityWatch API 文档](https://docs.activitywatch.net/en/latest/api.html)
