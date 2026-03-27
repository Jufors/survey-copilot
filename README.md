# survey-copilot

> OpenClaw Skill | 问卷智囊 · 玩家问卷研究全流程助手

覆盖问卷设计 → 回收监控 → 数据洞察 → 完整报告，四大模块一站式完成。

## 功能模块

| 模块 | 能力 |
|------|------|
| 📝 **模块A** 问卷设计 | 生成问卷题目 + 7项质量自动检查 |
| 📡 **模块B** 回收监控 | 调用 dw-query MCP 查询回收进度，自动预警 |
| ⚡ **模块C** 快速洞察 | 5分钟级核心发现 + 数据异常检测 |
| 📊 **模块D** 完整报告 | 结构化分析报告，含原声引用与行动建议 |

> ⚠️ 本 Skill 用于**定量问卷**，如需设计**访谈提纲**请使用 `interview-guide-generator`

## 安装

```bash
npx skills add https://github.com/Jufors/survey-copilot
```

## 触发方式

- "帮我设计问卷" / "出问卷题目"
- "检查问卷质量"
- "查一下问卷回收了多少"
- "分析问卷数据" / "生成问卷报告"
- "快速出结论"

## 协作 Skill

```
survey-copilot（本 Skill）
├── 上游：role-info-match（提供玩家画像数据）
├── 并行：统计假设检验（显著性检验）
├── 下游：interview-guide-generator（定量发现 → 深度访谈）
└── 报告：办公skill套件（报告 → PPT）
```

## License

MIT
