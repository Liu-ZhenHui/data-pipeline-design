# Pipeline Stages Design Pattern

How to structure a multi-stage data processing pipeline with clear separation of concerns.

## Overview

The pipeline processes data through a series of discrete stages:

```
Raw Data
  → [Enrich]        Add business labels, join lookup tables
  → [Calculate]     Apply rules, compute formulas
  → [Quality]       Validate results
  → [Extract]       Extract person-level or dimension-level views
  → [Report]        Generate HTML/Excel reports
→ Final Output
```

Each stage is a self-contained module that reads the previous stage's output and produces
output consumed by the next stage.

## Stage 1: Enrich (Data Preparation)

**Purpose:** Enrich raw data with business labels — adds columns, never filters rows.

### Architecture

```
enrich.py (orchestrator)
├── CommonEnricher      → Shared enrichments for all data rows
├── SourceAEnricher     → Source-specific enrichments
├── SourceBEnricher     ↓
├── SourceCEnricher     ↓ (each processes different subsets of rows)
├── CrossCuttingA       → Cross-cutting concerns
├── PreCalcJoins        → Pre-calculation joins
└── FinalCheck          → Post-enrich cleanup/validation
```

### Enricher Class Pattern

Every enricher class follows this contract:

```python
class CommonEnricher:
    def __init__(self, df: pd.DataFrame):
        self.df = df                              # Accept DataFrame

    def add_row_index(self) -> "CommonEnricher":   # Return self
        self.df.insert(0, "row_id", range(1, len(self.df) + 1))
        return self

    def enrich_from_lookup(self) -> "CommonEnricher":  # Add columns via config
        cfg = LOOKUP_MATCH_CONFIG
        df_lookup = load_lookup_sheet("category_lookup")
        self.df = left_join_tag(self.df, df_lookup, cfg, "category_label")
        return self

    def process(self) -> pd.DataFrame:             # Chain all enrichments
        return self.add_row_index() \
                   .add_time_period() \
                   .enrich_from_lookup() \
                   .df
```

### Specialized Enricher Classes

Source-specific enrichers extend the pattern:

```python
class SourceAEnricher:
    def __init__(self, df: pd.DataFrame):
        self.df = df

    def enrich_source_specific(self) -> "SourceAEnricher":
        """Source A specific: match external data → add custom labels"""
        external_df = merge_files(DATA_SOURCES["source_a_external"]["folder"])
        self.df = left_join_tag(self.df, external_df, SOURCE_A_MATCH, "source_a_label")
        return self

    def process(self) -> pd.DataFrame:
        return self.enrich_source_specific() \
                   .enrich_another() \
                   .df
```

### Orchestrator Pattern

The top-level function coordinates all enricher classes:

```python
def run_enrich() -> pd.DataFrame:
    # 1. Load raw data
    df = load_lookup_sheet("raw_data")

    # 2. Apply common enrichments to all rows
    df = CommonEnricher(df).process()

    # 3. Split by source type, apply specialized enrichments
    mask_a = df["source"] == "A"
    mask_b = df["source"] == "B"
    mask_c = df["source"] == "C"

    result_a = SourceAEnricher(df[mask_a].copy()).process()
    result_b = SourceBEnricher(df[mask_b].copy()).process()
    result_c = SourceCEnricher(df[mask_c].copy()).process()

    other = df[~(mask_a | mask_b | mask_c)]

    # Concatenate all processed subsets
    df = pd.concat([other, result_a, result_b, result_c])

    # 4. Cross-cutting concerns (applied to all rows)
    df = CrossCuttingProcessor(df).process().df

    # 5. Final checks and pre-calc joins
    df = FinalCheck(df).classify().check_rules().df
    df = run_precalc_joins(df)

    return df
```

## Stage 2: Calculate (Core Business Logic)

**Purpose:** Apply business rules — formulas, threshold matching, rate lookups.

```python
def run_calculation() -> pd.DataFrame:
    # 1. Read enriched data + rule tables
    df = read_enriched_data()
    rules = read_rule_tables()

    # 2. Separate data by type (different calculation paths)
    df_type_a = df[df["type"] == "A"].copy()
    df_type_b = df[df["type"] == "B"].copy()

    # 3a. Path A: full calculation chain
    df_type_a = compute_metrics(df_type_a)
    df_type_a = match_rates(df_type_a, read_rate_table("rates_a"))
    df_type_a = compute_results(df_type_a)

    # 3b. Path B: simplified fixed-rate path
    df_type_b["result"] = df_type_b.eval(FIXED_FORMULA)

    # 4. Merge results
    return pd.concat([df_type_a, df_type_b])
```

**Design principle:** Different calculation paths are handled in separate code blocks,
then merged. This keeps each path clean and independently testable.

## Stage 3: Quality Validation

**Purpose:** Automated data quality checks producing structured results.

Each check is a function returning `{"status", "message", "details"}`:

```python
def check_required_columns(df: pd.DataFrame, required: list) -> dict:
    missing = [c for c in required if c not in df.columns]
    if missing:
        return {"status": "ERROR", "message": f"Missing: {missing}", "details": missing}
    return {"status": "OK", "message": "All required columns present", "details": None}

def check_null_rate(df: pd.DataFrame, thresholds: dict) -> dict:
    results = {}
    for col, max_rate in thresholds.items():
        if col in df.columns:
            actual_rate = df[col].isna().mean()
            results[col] = {"max": max_rate, "actual": actual_rate}
    return {"status": "OK", "message": "...", "details": results}

def check_consistency(df: pd.DataFrame, rule: str) -> dict:
    """Verify calculation consistency (e.g., net = gross - discount)"""
    violations = df[~df.eval(rule)]
    if len(violations) > 0:
        return {"status": "WARN", "message": f"{len(violations)} violations", "details": len(violations)}
    return {"status": "OK", "message": "All consistent", "details": None}
```

**Orchestrator:**

```python
def run_quality_checks(df, config):
    checks = [
        ("Required Columns", check_required_columns(df, config["required_columns"])),
        ("Null Rate", check_null_rate(df, config["null_thresholds"])),
        ("Value Domain", check_value_domains(df, config["value_domains"])),
        ("Consistency", check_consistency(df, config["consistency_checks"])),
    ]
    return [{"name": name, "result": result} for name, result in checks]
```

## Stage 4: Data Extraction

**Purpose:** Extract dimension-level views from transaction-level results.

```python
class DataExtractor:
    def __init__(self, config: dict):
        self.cfg = config

    def extract_base(self, df):
        """Extract base fields + compute derived fields."""
        available = [f for f in self.cfg["extract_fields"] if f in df.columns]
        df_extracted = df[available].copy()
        for name, formula in self.cfg.get("computed_fields", {}).items():
            df_extracted[name] = df.eval(formula)
        return df_extracted

    def extract_by_group(self, df):
        """Parse group fields, create one record per group member."""
        all_records = []
        for level_name, level_cfg in self.cfg["group_levels"].items():
            level_df = self._extract_level(df, level_name, level_cfg)
            if level_df is not None:
                all_records.append(level_df)
        return pd.concat(all_records, ignore_index=True) if all_records else pd.DataFrame()

    def enrich_from_roster(self, df):
        """Join with external roster/lookup data."""
        roster = load_lookup_sheet("roster")
        return left_join_tag(df, roster, self.cfg["roster_lookup"], "roster")
```

**Design:** The class is fully configuration-driven. To extract for a different dimension,
just pass a different config dict — zero class code changes.

## Stage 5: Report Generation

**Purpose:** Self-contained HTML reports (no server needed) with Chart.js visualization.

```python
class Report:
    def __init__(self, df: pd.DataFrame, config: dict):
        self.df = df
        self.cfg = config
        self.time = datetime.now().strftime("%Y-%m-%d %H:%M")

    def summary_cards(self) -> dict:
        """KPI cards: total, count, average, etc."""
        return {card["label"]: self._compute_kpi(card) for card in self.cfg["kpi_cards"]}

    def dimension_charts(self) -> list:
        """Chart data for each dimension in config."""
        return [self._build_chart(section) for section in self.cfg["sections"]]

    def render(self) -> str:
        """Generate complete self-contained HTML page."""
        ...

    def save(self, filepath):
        """Write HTML to file."""
        ...
```

## Stage Control (`run.py`)

The entry point uses a simple list to control which stages execute:

```python
STAGES = ["enrich", "calc"]   # Change this to control what runs

if "enrich" in STAGES:
    df = run_enrich()
    save_output(df, "enriched")

if "calc" in STAGES:
    df = run_calculation()

    quality_results = run_quality_checks(df, QUALITY_CONFIG)
    generate_quality_report(quality_results)

    df_extracted = run_extraction(df)
    save_output(df_extracted, "extracted")

    report = Report(df_extracted, REPORT_CONFIG)
    report.save(OUTPUT["report"])
```

**Benefits:**
- Run only enrich when debugging labels: `STAGES = ["enrich"]`
- Skip slow enrich when it's cached: `STAGES = ["calc"]`
- Run full pipeline: `STAGES = ["enrich", "calc"]`

## Pipeline Variants

### Simple ETL
```
Extract (load sources) → Transform (clean + join) → Load (save output)
```
Best for: straightforward data merging with minimal business logic.

### Rule Calculation Pipeline
```
Enrich → Match Rules → Calculate → Validate → Report
```
Best for: commission, pricing, scoring systems with complex business rules.

### Report Generation Pipeline
```
Aggregate → Calculate KPIs → Validate → Render
```
Best for: periodic reports from relatively clean source data.

## Adding a New Stage

1. Create `src/steps/new_stage.py` with a `run_newstage(df) -> df` function
2. Add config to `config/` if needed
3. Add to `STAGES` in `run.py`
4. Chain the output:

```python
STAGES = ["enrich", "newstage", "calc"]

if "newstage" in STAGES:
    df = pd.read_parquet("_cache/enriched.parquet")
    df = run_newstage(df)
    df.to_parquet("_cache/newstage.parquet")
```

## Debugging Pattern

The match logging system provides a dedicated debugging workflow:

```python
# check_enrich_result.py — separate from production run.py
from src.utils import enable_match_log, save_match_report
from src.steps import enrich

enable_match_log(True)            # Activate logging
df = enrich.run_enrich()          # Run with logging
save_match_report(OUTPUT_DIR)     # Export audit workbook
```

This produces an Excel workbook with per-step match samples for manual verification —
without modifying production code.
