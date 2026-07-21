# Configuration Examples (Multi-Domain)

This document shows configuration structures across different business domains
to illustrate the configuration-driven approach.

## Example A: Multi-Source Sales ETL

Merging sales data from 3 different platforms into a unified report.

### File Paths Config (`config/settings.py`)

```python
from pathlib import Path

ENVIRONMENT = "dev"
BASE_DIR = Path(r"D:/data")

PATHS = {
    "dev": {
        "input": BASE_DIR / "input",
        "output": BASE_DIR / "output",
        "archive": BASE_DIR / "archive",
    },
    "prod": {
        "input": Path(r"E:/production/input"),
        "output": Path(r"E:/production/output"),
        "archive": Path(r"E:/production/archive"),
    },
}

CURRENT = PATHS[ENVIRONMENT]

# Data source definitions
DATA_SOURCES = {
    "platform_a": {
        "file": CURRENT["input"] / "platform_a_sales.xlsx",
        "sheet": "2026Q2",
        "required_columns": ["order_id", "amount", "customer_id", "date"],
    },
    "platform_b": {
        "folder": CURRENT["input"] / "platform_b",
        "merge_all": True,
        "skip_temp": True,
    },
    "platform_c": {
        "file": CURRENT["input"] / "platform_c_export.csv",
        "encoding": "utf-8-sig",
        "date_columns": ["transaction_date"],
    },
    "customer_roster": {
        "file": CURRENT["input"] / "customer_master.xlsx",
        "sheet": "Active",
    },
}

OUTPUT = {
    "unified_sales": CURRENT["output"] / f"unified_sales_{datetime.now():%Y%m%d}.xlsx",
    "report": CURRENT["output"] / f"sales_report_{datetime.now():%Y%m%d}.html",
}
```

**Design choices:**
- Environment layering: one variable switches all paths
- Each data source has its own entry with format-specific settings
- Output files auto-stamp with date

---

## Example B: Rule Engine Configuration

A configurable rule system for scoring, classification, or pricing.

### Matching Rules (`config/matching_config.py`)

```python
# Simple single-key lookup
CATEGORY_MATCH = {
    "left_keys": ["product_code"],
    "right_keys": ["product_code"],
    "select_cols": ["category", "sub_category"],
    "default_value": "Uncategorized",
}

# Multi-key join with rename
REGION_MATCH = {
    "left_keys": ["city", "district"],
    "right_keys": ["city_name", "district_name"],
    "select_cols": ["region", "zone"],
    "rename_cols": {"region": "sales_region", "zone": "sales_zone"},
}

# Time-based fuzzy join (monthly granularity)
POLICY_MATCH = {
    "asof_left_on": "transaction_date",
    "asof_right_on": "policy_effective_date",
    "left_by": ["product_category"],
    "right_by": ["product_category"],
    "direction": "backward",
    "select_cols": ["base_rate", "multiplier"],
}
```

### Rule Evaluation (`config/calc_config.py`)

```python
# Priority-ordered rule list — first match wins
SCORING_RULES = [
    {
        "name": "vip_high_value",
        "conditions": [
            {"col": "customer_tier", "op": "eq", "value": "VIP"},
            {"col": "order_amount", "op": "gte", "value": 10000},
        ],
        "score": 100,
        "multiplier": 2.0,
    },
    {
        "name": "regular_high_value",
        "conditions": [
            {"col": "order_amount", "op": "gte", "value": 5000},
        ],
        "score": 50,
        "multiplier": 1.5,
    },
    {
        "name": "default",
        "conditions": [],    # Empty = always matches
        "score": 10,
        "multiplier": 1.0,
    },
]

# Formula definitions (evaluated via df.eval())
FORMULAS = {
    "net_revenue": "gross_amount - discount - refund",
    "final_score": "base_score * multiplier * weight",
    "commission": "net_revenue * rate",
}

# Field name constants
FIELDS = {
    "amount": "order_amount",
    "tier": "customer_tier",
    "region": "sales_region",
    "result": "final_score",
}
```

### Range Expression Parsing (`config/calc_config.py`)

```python
# Define patterns once; parser iterates to find match
RANGE_RULES = {
    "N < X":     {"regex": r"^N\s*<\s*(\d+)$"},
    "N <= X":    {"regex": r"^N\s*≤\s*(\d+)$"},
    "A <= N < B": {"regex": r"^(\d+)\s*≤\s*N\s*<\s*(\d+)$"},
    "N = X":     {"regex": r"^N\s*=\s*(\d+)$"},
}

PERCENT_RULES = {
    "N ≤ X%":       {"regex": r"^N≤(-?\d+(?:\.\d+)?)%$", "divisor": 100},
    "A% ≤ N ≤ B%":  {"regex": r"^(-?\d+(?:\.\d+)?)%≤N≤(-?\d+(?:\.\d+)?)%$", "divisor": 100},
}
```

Rules are applied in list order. Adding a new rule means appending one dict — never
touching logic code.

---

## Example C: Report Generator Configuration

### Output & Report Config (`config/output_config.py`)

```python
# Column groups for report sections
REPORT_SECTIONS = {
    "summary": {
        "kpi_cards": [
            {"label": "Total Revenue", "field": "net_revenue", "format": "currency"},
            {"label": "Total Orders", "field": "order_id", "format": "count"},
            {"label": "Avg Order Value", "field": "order_amount", "format": "currency_avg"},
        ],
    },
    "by_region": {
        "group_by": "sales_region",
        "metrics": ["net_revenue", "order_count"],
        "top_n": 10,
        "chart_type": "bar",
    },
    "by_category": {
        "group_by": "category",
        "metrics": ["net_revenue"],
        "chart_type": "pie",
    },
}

# Excel output sheets
EXCEL_SHEETS = [
    {
        "name": "Summary",
        "columns": ["sales_region", "category", "net_revenue", "order_count"],
    },
    {
        "name": "Details",
        "columns": "all",
    },
]

# HTML report settings
REPORT_CONFIG = {
    "title": "Q2 2026 Sales Report",
    "theme": {
        "primary_color": "#7C6CFF",
        "background": "#f5f7fb",
        "font": "Inter, PingFang SC, sans-serif",
    },
    "charts": {
        "library": "chart.js",
        "height": 400,
    },
}
```

---

## Example D: Person Data Extraction Config

A complete config dict that drives an entire extraction class:

```python
EXTRACTOR_CONFIG = {
    # Fields to copy from source DataFrame
    "extract_fields": [
        "employee_id", "employee_name", "department",
        "transaction_id", "amount", "commission",
    ],

    # Computed fields (column name → formula)
    "computed_fields": {
        "adjusted_amount": "amount * adjustment_factor",
        "net_payout": "commission - deduction",
    },

    # Filter rules
    "include_filter": {"col": "status", "value": "active"},
    "exclude_filter": {"col": "is_flagged", "value": True},

    # Hierarchical group extraction
    "group_levels": {
        "level_1": {
            "source_field": "manager_l1",
            "value_field": "l1_commission",
            "split_among_members": True,     # Multiple managers → split evenly
        },
        "level_2": {
            "source_field": "manager_l2",
            "value_field": "l2_commission",
            "split_among_members": False,
        },
    },

    # Enrichment: join with employee roster
    "roster_lookup": {
        "left_keys": ["employee_id"],
        "right_keys": ["id"],
        "select_cols": ["email", "team", "location", "title"],
    },
}
```

A single dict drives the entire extraction behavior. To handle a different data type,
swap the config — zero code changes.

---

## Example E: Data Quality Check Config

```python
QUALITY_CONFIG = {
    # Required columns that must exist
    "required_columns": [
        "transaction_id", "amount", "category", "date",
    ],

    # Null rate thresholds (column → max allowed null rate)
    "null_thresholds": {
        "amount": 0.01,      # 1% max null
        "category": 0.05,    # 5% max null
        "customer_id": 0.02,
    },

    # Value domain constraints
    "value_domains": {
        "status": ["active", "pending", "completed", "cancelled"],
        "category": ["A", "B", "C", "D"],
    },

    # Cross-field consistency rules
    "consistency_checks": [
        {
            "name": "amount_matches_calc",
            "rule": "abs(net_amount - (gross - discount)) < 0.01",
            "severity": "ERROR",
        },
        {
            "name": "date_not_future",
            "rule": "transaction_date <= today",
            "severity": "WARN",
        },
    ],

    # Statistical anomaly detection
    "anomaly_thresholds": {
        "amount": {"min": 0, "max_pct": 99.9},  # Flag top 0.1%
    },
}
```

---

## Key Takeaways

When designing configurations for a new project:

1. **Start with the unified match config shape**: `{left_keys, right_keys, select_cols, rename_cols?, default_value?}`
2. **Group related rules** into named config blocks
3. **Use list-of-dicts** for ordered rule evaluation (priority-based, first match wins)
4. **Store formulas as strings** that can be evaluated via `df.eval()`
5. **Keep all field name constants** in one place
6. **Use environment layering** if you have dev/staging/prod
7. **Consider who will edit configs** when choosing between Python dict and YAML
