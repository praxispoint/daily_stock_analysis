---
name: stock-analysis
description: "Analyze stocks and market reviews. Use when users want to analyze one or more stocks, or request a market recap."
---

# Stock Analyzer

This skill is based on the logic in `analyzer_service.py` and provides capabilities for single-stock analysis, multi-stock analysis, and full market review.

## Output Structure (`AnalysisResult`)

Analysis functions return an `AnalysisResult` object (or a list of them) with rich structure. Key components include:

The `dashboard` property includes four major sections:
1. **`core_conclusion`**: one-sentence summary, signal type, and position suggestion.
2. **`data_perspective`**: technical data including trend status, price position, volume analysis, and chip structure.
3. **`intelligence`**: qualitative info such as news, risk alerts, and positive catalysts.
4. **`battle_plan`**: actionable strategy including trigger levels (buy/sell targets), position strategy, and risk-control checklist.

## Configuration (`Config`)

All analysis functions accept an optional `config` object. It includes app-wide configuration such as API keys, notification settings, and analysis parameters.

If no `config` is provided, functions automatically use the global singleton loaded from `.env`.

**Reference:** [`Config`](src/config.py)

## Functions

### 1. Analyze a single stock

**Description:** Analyze one stock and return a result.

**When to use:** When the user asks for analysis of a specific stock.

**Input:**
- `stock_code` (str): stock code to analyze.
- `config` (Config, optional): configuration object. Default `None`.
- `full_report` (bool, optional): whether to generate a full report. Default `False`.
- `notifier` (NotificationService, optional): notification service object. Default `None`.

**Output:** `Optional[AnalysisResult]`
An `AnalysisResult` object if analysis succeeds; otherwise `None`.

**Example:**
```python
from analyzer_service import analyze_stock

# Analyze a single stock
result = analyze_stock("AAPL")

if result:
    print(f"Stock: {result.name} ({result.code})")
    print(f"Sentiment score: {result.sentiment_score}")
    print(f"Advice: {result.operation_advice}")
```

**Reference:** [`analyze_stock`](./analyzer_service.py)

### 2. Analyze multiple stocks

**Description:** Analyze a list of stocks and return a list of results.

**When to use:** When the user wants to analyze multiple stocks at once.

**Input:**
- `stock_codes` (List[str]): list of stock codes.
- `config` (Config, optional): configuration object. Default `None`.
- `full_report` (bool, optional): whether to generate full reports per stock. Default `False`.
- `notifier` (NotificationService, optional): notification service object. Default `None`.

**Output:** `List[AnalysisResult]`
A list of `AnalysisResult` objects.

**Example:**
```python
from analyzer_service import analyze_stocks

# Analyze multiple stocks
results = analyze_stocks(["AAPL", "TSLA"])

for result in results:
    print(f"Stock: {result.name}, Advice: {result.operation_advice}")
```

**Reference:** [`analyze_stocks`](./analyzer_service.py)

### 3. Perform market review

**Description:** Run a full market review and return a report.

**When to use:** When the user requests a market overview, summary, or recap.

**Input:**
- `config` (Config, optional): configuration object. Default `None`.
- `notifier` (NotificationService, optional): notification service object. Default `None`.

**Output:** `Optional[str]`
A market review report string if successful; otherwise `None`.

**Reference:** [`perform_market_review`](./analyzer_service.py)
