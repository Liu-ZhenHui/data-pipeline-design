# Data Pipeline Design Pattern

A battle-tested architecture pattern for building maintainable, configuration-driven data processing pipelines in Python with pandas.

[中文文档](./README.zh-CN.md)

## What This Is

This is a **CodeBuddy Skill** — an AI-assisted design pattern that guides the development of data processing projects. It provides:

- 15 design principles for building robust data pipelines
- Configuration-driven architecture templates
- Universal utility functions for data joining and loading
- Multi-stage pipeline patterns (ETL, rule engines, report generation)
- Data quality validation framework
- Environment-layered configuration

## When to Use

- Multi-source data merging with complex join logic
- Rule-based calculation systems (commission, pricing, scoring)
- Batch ETL workflows processing Excel/CSV data
- Report generation with KPI calculation
- Any project where business rules change frequently

## Quick Start

1. Install this Skill in CodeBuddy
2. Describe your data processing needs in natural language
3. The Skill will guide you through requirement clarification
4. AI generates a complete project following the architecture pattern

## Project Structure

```
project_name/
├── config/              # All configuration — rules, paths, field names
├── src/
│   ├── utils.py         # Universal data loading and join utilities
│   ├── steps/           # Pipeline stages (enrich, calculate, extract)
│   ├── quality/         # Data validation checks
│   └── output/          # Report generation (optional)
├── run.py               # Entry point with STAGES control
└── requirements.txt
```

## Key Principles

1. **Configuration-Driven** — Business rules in config, never hardcoded
2. **Pipeline Stages** — Discrete stages controlled by a simple list
3. **Incremental Enrichment** — Add columns via chainable methods
4. **Strategy Pattern** — Common interface, specialized implementations
5. **Universal Join Utilities** — Single function handles all merge patterns
6. **Data Quality Layer** — Structured validation separate from calculation
7. **Calculation vs Presentation** — Clean separation of concerns
8. **Non-Intrusive Logging** — Toggleable debugging, zero production overhead
9. **Symbolic Field References** — Constants for all column names
10. **Configuration Objects** — Entire component config as a single dict
11. **Registry & Auto-Discovery** — Decorator-based component registration
12. **Context Object** — Structured state across pipeline stages
13. **Environment Layering** — dev/staging/prod with one variable switch
14. **Idempotency & Resume** — Cache intermediate results, re-run selectively
15. **Defensive Error Handling** — Fail loudly with actionable messages, never silently

## License

MIT
