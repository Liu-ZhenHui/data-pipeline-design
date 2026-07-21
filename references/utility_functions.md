# Core Utility Functions

The toolkit of generic, reusable functions that power all data joining and loading
operations. These are the building blocks every pipeline project should include.

## `merge_lookup()` — Universal Left Join

The single entry point for all left-join operations. Automatically chooses between
fast `Series.map()` (single key) and `pd.merge()` (multi-key).

```python
def merge_lookup(
    df: pd.DataFrame,
    df_lookup: pd.DataFrame,
    *,
    left_keys: list,
    right_keys: list,
    select_cols: list,
    default_value=None,
    normalize_brackets_cols: list = None,
) -> pd.DataFrame:
```

**Key behaviors:**
- Automatically converts join keys to `str` type (prevents `object vs int64` errors)
- Deduplicates the right table by join keys (keeps first match)
- Supports bracket normalization (fullwidth `（）` → halfwidth `()`)
- Applies `default_value` to fill unmatched rows
- Optimizes single-key joins with `Series.map()` (10x+ faster)

**Usage example:**
```python
df = merge_lookup(
    df, df_lookup,
    left_keys=["category", "region"],
    right_keys=["category", "region"],
    select_cols=["rate", "class"],
    default_value="other",
)
```

## `ensure_str_type()` — Safe Type Conversion

```python
def ensure_str_type(df: pd.DataFrame, cols: list) -> None:
    """Convert specified columns to str in-place, skip missing columns silently."""
    for col in cols:
        if col in df.columns:
            df.loc[:, col] = df[col].astype(str)
```

Use before any join operation to prevent type mismatch errors.

## `cleanup_merge_suffixes()` — Post-Merge Column Cleanup

Handles the `_x` / `_y` suffix problem after pandas merges:

```python
def cleanup_merge_suffixes(df: pd.DataFrame) -> pd.DataFrame:
    """
    For each 'col_y' column:
    - If 'col_x' exists → fill 'col' with left value, NaN fills from right
    - If 'col_x' doesn't exist → rename 'col_y' → 'col'
    """
```

**Why this matters:** When merging two DataFrames with the same column name, pandas adds
`_x` (left) and `_y` (right) suffixes. This function intelligently merges them back,
preserving left-table values when they exist and filling gaps from the right table.

## `left_join_tag()` — Enrichment-Level Left Join with Logging

Wraps `merge_lookup()` with result statistics and match logging:

```python
def left_join_tag(
    df: pd.DataFrame,
    df_lookup: pd.DataFrame,
    match_cfg: dict,       # {left_keys, right_keys, select_cols, rename_cols?, default_value?}
    label_name: str,       # Display name for logging
) -> pd.DataFrame:
```

**Additional features over `merge_lookup()`:**
- Prints match statistics: `[label_name] done: 1000 rows, matched 850`
- Supports `rename_cols` with intelligent conflict resolution
- Auto-records first 10 rows to match log (when logging enabled)

## `merge_asof_tag()` — Time-Based Fuzzy Merge

For monthly granularity matching where exact keys don't align:

```python
def merge_asof_tag(
    df: pd.DataFrame,
    df_lookup: pd.DataFrame,
    match_cfg: dict,       # {asof_left_on, asof_right_on, left_by?, right_by?, direction?, select_cols}
    label_name: str,
) -> pd.DataFrame:
```

**Use case:** Match each month's record to the nearest policy snapshot:
- Left table: `record_date` (e.g., 2026-03-15)
- Right table: `policy_date` (e.g., 2026-02-20, 2026-03-10)
- `direction="backward"`: find most recent right record before or on the left date
- `direction="forward"`: find first right record after the left date

**Key features:**
- Handles NaT gracefully (splits rows with NaT asof keys, keeps them unmatchable)
- Supports `left_by`/`right_by` for group-level matching before asof
- Drops right-table join keys that differ from left keys to keep the DataFrame clean

## `load_lookup_sheet()` — Unified Data Loader

Single function to load any data source identified by a logical key:

```python
def load_lookup_sheet(path_key: str, usecols=None, nrows=None) -> pd.DataFrame:
    """Load data by DATA_SOURCES key. Auto-detects xlsx/csv format."""
```

**Features:**
- Auto-detects `.xlsx` / `.xls` / `.csv` formats
- CSV: tries `utf-8-sig`, `utf-8`, `gbk`, `gb18030`, `gb2312`, `latin-1`
- CSV with wrong extension: `format="xlsx"` overrides detection
- `usecols`: load only needed columns (reduces memory/IO)
- `nrows`: load first N rows for quick testing
- Auto-records intermediate table to match log

## `merge_files()` — Batch File Merger

```python
def merge_files(folder_path: str, usecols=None, dtype=None) -> pd.DataFrame:
    """
    Read all .xlsx/.xls/.csv files from a folder, merge into one DataFrame.
    Adds 'source_file' column to track data provenance.
    """
```

**Features:**
- Skips temp files (`~$` prefix)
- Skips empty files gracefully
- Adds source file tracking column
- `dtype=str`: speeds up reading by skipping type inference

## `parse_key_value_pairs()` — Structured Field Parser

For parsing structured text fields like `name1(id1), name2(id2)`:

```python
def parse_key_value_pairs(text: str) -> list[tuple[str, str]]:
    """
    Parse structured key-value string into [(name, value), ...] list.
    Supports both halfwidth and fullwidth brackets: name(val) or name（val）

    Example:
        "Alice(001), Bob(002)" → [("Alice", "001"), ("Bob", "002")]
        "张三（A01）、李四（B02）" → [("张三", "A01"), ("李四", "B02")]
    """
```

**Why a dedicated parser:** This format appears in many organizational and business
systems (manager lists, account mappings, multi-value fields). Extracting name+value
pairs reliably with regex, handling both bracket types, and returning structured data.

## Non-Intrusive Match Logging System

Three module-level functions that work together:

```python
# Module state (globals)
_match_logs = []            # Per-match sample data (first 10 rows)
_intermediate_tables = []   # Per-table sample data (first 10 rows)
_enable_match_log = False   # Off by default — zero overhead

def enable_match_log(enable=True):
    """Toggle logging on/off. Clears old logs on enable."""

def _log_match_sample(df, match_cfg, label_name, match_type):
    """Called internally by left_join_tag/merge_asof_tag after each match."""

def _log_intermediate_table(df, table_name, source=""):
    """Called internally by load_lookup_sheet/merge_files after each load."""

def save_match_report(output_dir):
    """Export all logs to audit_report.xlsx with per-step sheets."""
```

**Design principle:** The logging is non-intrusive — production `run.py` never calls
`enable_match_log()`, so no logging overhead. Only the debugging script
(`check_enrich_result.py`) enables it.

## Implementation Template

When creating a new pipeline project, copy or adapt these functions into your `src/utils.py`:

```python
# Minimum viable set for a new project
from pathlib import Path
import pandas as pd
import re

def load_lookup_sheet(path_key, usecols=None, nrows=None):
    """Unified data loader — adapt PATHS config structure"""
    ...

def merge_lookup(df, df_lookup, *, left_keys, right_keys, select_cols, default_value=None):
    """Universal left join"""
    ...

# Optional but recommended
def merge_files(folder_path, usecols=None, dtype=None):
    """Batch merge files from folder"""
    ...

def parse_key_value_pairs(text: str) -> list:
    """Field parser (adapt to your format)"""
    ...

# Match logging (add to join functions)
def _log_match_sample(df, match_cfg, label_name, match_type):
    """Auto-called by join functions when logging enabled"""
    ...

def enable_match_log(enable=True):
    """Toggle debugging log on/off"""
    ...

def save_match_report(output_dir):
    """Export match logs to Excel"""
    ...
```

## Adapting Utilities to a New Project

1. **Copy the utility functions** into your `src/utils.py`
2. **Adjust config references** — point `load_lookup_sheet()` to your `DATA_SOURCES` dict
3. **Add your field parser** — `parse_key_value_pairs()` is a template; adapt the regex to your format
4. **Keep the logging system** — it adds zero overhead when off and saves hours of debugging
5. **Don't modify the core join logic** — `merge_lookup()` and `left_join_tag()` are battle-tested and should work as-is
