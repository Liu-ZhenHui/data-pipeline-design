# Data Pipeline Design Pattern / 数据处理流水线设计模式

A battle-tested architecture pattern for building maintainable, configuration-driven data processing pipelines in Python with pandas.

经过实战验证的 Python pandas 数据处理流水线架构设计模式。

## What This Is / 这是什么

This is a **CodeBuddy Skill** — an AI-assisted design pattern that guides the development of data processing projects. It provides:

这是一个 **CodeBuddy 技能包**，当你在对话中描述数据处理需求时，AI 会自动加载本技能来指导架构设计。

- 15 design principles for building robust data pipelines / 15 条设计原则
- Configuration-driven architecture templates / 配置驱动架构模板
- Universal utility functions for data joining and loading / 通用数据加载和匹配工具
- Multi-stage pipeline patterns (ETL, rule engines, report generation) / 多阶段流水线模式
- Data quality validation framework / 数据质量校验框架
- Environment-layered configuration / 环境分层配置

## When to Use / 适用场景

- Multi-source data merging with complex join logic / 多数据源复杂匹配合并
- Rule-based calculation systems (commission, pricing, scoring) / 规则计算系统（提成、定价、评分）
- Batch ETL workflows processing Excel/CSV data / 批量 ETL 处理 Excel/CSV
- Report generation with KPI calculation / KPI 计算与报表生成
- Projects where business rules change frequently / 业务规则频繁变更的项目

## Quick Start / 快速开始

1. Install this Skill in CodeBuddy / 在 CodeBuddy 中安装本技能
2. Describe your data processing needs in natural language / 用自然语言描述你的数据处理需求
3. The Skill will guide you through requirement clarification / AI 会先进行需求澄清
4. AI generates a complete project following the architecture pattern / AI 按照架构模式生成完整项目

## Project Structure / 项目结构

```
project_name/
├── config/              # Configuration — rules, paths, field names / 配置（规则、路径、字段名）
├── src/
│   ├── utils.py         # Data loading and join utilities / 数据加载与匹配工具
│   ├── steps/           # Pipeline stages (enrich, calculate, extract) / 流水线阶段
│   ├── quality/         # Data validation checks / 数据质量检查
│   └── output/          # Report generation (optional) / 报表生成（可选）
├── run.py               # Entry point / 入口
└── requirements.txt
```

## Key Principles / 核心原则

1. **Configuration-Driven / 配置驱动** — Business rules in config, never hardcoded / 业务规则写在配置里，不硬编码
2. **Pipeline Stages / 流水线阶段** — Discrete stages controlled by a simple list / 各阶段由列表控制
3. **Incremental Enrichment / 增量富化** — Add columns via chainable methods / 通过链式方法添加列
4. **Strategy Pattern / 策略模式** — Common interface, specialized implementations / 统一接口，多样实现
5. **Universal Join Utilities / 通用匹配工具** — Single function handles all merge patterns / 一个函数处理所有匹配
6. **Data Quality Layer / 数据质量层** — Structured validation separate from calculation / 校验与计算分离
7. **Calculation vs Presentation / 计算与展示分离** — Clean separation of concerns / 关注点分离
8. **Non-Intrusive Logging / 非侵入式日志** — Toggleable debugging / 可开关的调试日志
9. **Symbolic Field References / 字段名常量化** — Constants for all column names / 所有列名用常量
10. **Configuration Objects / 配置对象** — Entire component config as a single dict / 整个模块配置用一个 dict
11. **Registry & Auto-Discovery / 注册表与自动发现** — Decorator-based registration / 装饰器注册组件
12. **Context Object / 上下文对象** — Structured state across stages / 跨阶段的状态传递
13. **Environment Layering / 环境分层** — dev/staging/prod with one variable switch / 一键切换环境
14. **Idempotency & Resume / 幂等与续跑** — Cache intermediate results, re-run selectively / 缓存中间结果，选择性重跑
15. **Defensive Error Handling / 防御性异常处理** — Fail loudly with actionable messages / 清晰报错，指明修复方向

## License / 许可证

MIT
