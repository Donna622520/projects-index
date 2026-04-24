# 项目总览

记录所有创建的项目、工具和自动化系统。

## 📊 项目列表

### 1. AI 日报 (ai-daily-report)
- **功能**: 每日 9:00 自动采集 AI 新闻，生成早报并通过飞书推送
- **本地路径**: `/home/donna/Hermes/workspace/projects/ai-daily-report-V1-0424/`
- **GitHub**: [Donna622520/ai-daily-report](https://github.com/Donna622520/ai-daily-report)
- **定时任务**: 每日 9:00 执行
- **数据来源**: Product Hunt, GitHub Trending, TechCrunch, 官方博客
- **特色**: 交叉验证机制、6 个板块结构、飞书通知

### 2. 工作日报 (work-reports)
- **功能**: 每日 22:00 自动汇总工作内容，支持手动更新
- **本地路径**: `/home/donna/Hermes/reports/`
- **GitHub**: [Donna622520/work-reports](https://github.com/Donna622520/work-reports)
- **定时任务**: 每日 22:00 执行
- **特色**: 自动总结会话记录、手动补充机制、Markdown 格式

### 3. CC Switch
- **功能**: 路由 Claude Code 通过国内模型
- **本地路径**: `/usr/bin/cc-switch`
- **版本**: v3.14.0
- **特色**: 热切换 provider、无需重启 Claude Code

### 4. Hermes Agent Skills
- **功能**: 自动化技能库
- **本地路径**: `/home/donna/.hermes/skills/`
- **特色**: 搜索三遍规则、分段生成策略、飞书通知规范

## 📝 使用指南

### AI 日报
```bash
cd /home/donna/Hermes/workspace/projects/ai-daily-report-V1-0424
./run.sh  # 手动执行
# 或等待每日 9:00 自动执行
```

### 工作日报
```bash
cd /home/donna/Hermes/reports
./generate_report.sh  # 手动执行
# 或等待每日 22:00 自动执行
```

### 手动更新工作日报（22:00 后有新工作）
```bash
/home/donna/Hermes/reports/generate_report.sh
```

## 🔧 技术栈

- **Python**: requests, BeautifulSoup, lxml
- **Bash**: 脚本自动化
- **Git**: 版本控制
- **GitHub CLI (gh)**: 仓库管理
- **飞书**: 通知推送

## 📅 定时任务

| 项目 | 时间 | 脚本 |
|------|------|------|
| AI 日报 | 09:00 | `run.sh` |
| 工作日报 | 22:00 | `generate_report.sh` |

## 📚 相关文档

- [AI 日报 SPEC](https://github.com/Donna622520/ai-daily-report/blob/master/SPEC.md)
- [工作日报模板](https://github.com/Donna622520/work-reports/blob/master/template.md)
- [技能文档](https://github.com/Donna622520/.hermes/tree/main/skills)

## 🤝 贡献

所有项目均为个人使用，欢迎 fork 和修改。

---
*最后更新：2026-04-24*
