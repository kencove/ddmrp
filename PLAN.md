# DDMRP AI Module Implementation Plan

## Competitor Reference: Netstock AI

Netstock's AI offering centers on four pillars:
1. **Opportunity Engine** - Continuous scanning of inventory data, surfacing actionable recommendations (stockout risk, excess inventory, reorder suggestions) with financial context
2. **Intelligent SKU Classification** - Automatic ABC/XYZ classification by value, velocity, and variability (replaces static rules with continuous ML-driven reclassification)
3. **AI-Powered Demand Forecasting** - ML models that auto-select the best forecast per item, detect seasonality/trends, and incorporate demand sensing from recent signals
4. **Proactive Risk & Anomaly Detection** - Flags supplier delays, demand spikes, lead time drift, and buffer health degradation before they become problems

Sources:
- https://www.netstock.com/product/ai/
- https://www.netstock.com/solutions/inventory-optimization/
- https://www.netstock.com/solutions/inventory-forecasting/

---

## Current DDMRP Codebase Capabilities (What Exists)

| Capability | Current State |
|---|---|
| Buffer zones (R/Y/G) | Full implementation with override support |
| ADU calculation | Fixed, past-looking, future-looking, blended methods |
| Demand Adjustment Factors (DAF) | Manual per date-range via `ddmrp_adjustment` |
| Lead Time Adjustment Factors (LTAF) | Manual per date-range via `ddmrp_adjustment` |
| Warning system | Rule-based Python expressions via `ddmrp_warning` |
| History tracking | Snapshots of TOR/TOY/TOG/NFP/OHP/ADU via `ddmrp_history` |
| Priority levels | Planning (NFP-based) and Execution (OH-based), Red/Yellow/Green |
| Demand spike detection | Order spike horizon + threshold (50% of red zone) |
| Cron scheduling | `cron_ddmrp_adu` and `cron_ddmrp` for periodic recalculation |
| Charts | Bokeh-based planning, execution, demand, and supply charts |
| Auto-procurement | Configurable auto-procure when NFP < TOY or on stockout |

**Key gaps vs Netstock:**
- No ML/AI forecasting - ADU uses simple averages, no trend/seasonality detection
- No automatic SKU classification by value/velocity/variability
- No proactive opportunity/risk engine that surfaces prioritized recommendations
- No anomaly detection on demand patterns, lead times, or supplier reliability
- No demand sensing (short-term signal adjustment)
- No what-if scenario simulation
- DAF/LTAF adjustments are manual, not auto-computed
- Warning system is rule-based, not data-driven

---

## Proposed Module: `ddmrp_ai`

A new Odoo module that layers AI/ML capabilities on top of the existing DDMRP infrastructure, following the same addon architecture pattern as `ddmrp_adjustment`, `ddmrp_warning`, etc.

### Phase 1: Intelligent SKU Classification

**New model: `ddmrp.sku.classification`**

Auto-classify buffers using ABC (by annual consumption value), XYZ (by demand variability/coefficient of variation), and velocity categories. Runs on a scheduled basis using `ddmrp_history` data and stock move history.

**Files:**
- `models/sku_classification.py` - Classification model and computation engine
- `models/stock_buffer.py` - Extends buffer with classification fields
- `views/sku_classification_views.xml` - Dashboard showing classification matrix
- `data/ir_cron.xml` - Scheduled reclassification cron

**Key fields on `stock.buffer`:**
- `abc_class` (Selection: A/B/C) - Based on annual consumption value (Pareto: A=80%, B=15%, C=5%)
- `xyz_class` (Selection: X/Y/Z) - Based on coefficient of variation of demand (X=<0.5, Y=0.5-1.0, Z=>1.0)
- `velocity_class` (Selection: fast/medium/slow/non-moving) - Based on demand frequency
- `sku_classification` (Char, computed) - Combined e.g. "AX", "BY", "CZ"
- `annual_consumption_value` (Float, computed)
- `demand_coefficient_of_variation` (Float, computed)
- `last_classification_date` (Date)

**Logic:**
- Uses `ddmrp_history` records and past stock moves over configurable lookback period
- Computes CoV = std_dev(daily_demand) / mean(daily_demand)
- ABC thresholds configurable at company level
- Classification stored and updated by cron (daily or weekly configurable)

---

### Phase 2: AI Demand Forecasting & ADU Enhancement

**New ADU calculation method: `"ai_forecast"`**

Extends `product.adu.calculation.method` with an ML-powered option that auto-selects the best model per buffer.

**Files:**
- `models/product_adu_calculation_method.py` - Adds `ai_forecast` method type
- `models/ai_forecast_engine.py` - Core forecasting engine
- `models/stock_buffer.py` - Override `_calc_adu` for AI method

**Forecasting approaches (lightweight, no heavy ML frameworks required):**
1. **Simple Exponential Smoothing** - For stable demand (XYZ class X)
2. **Holt's Linear Trend** - For items with trend
3. **Holt-Winters Seasonal** - For items with seasonality (using `statsmodels` or pure Python)
4. **Weighted Moving Average with Demand Sensing** - Weights recent periods more heavily

**Auto-selection logic:**
- Analyze last 12 months of demand history
- Detect seasonality via autocorrelation at lag 7, 30, 90, 365 days
- Detect trend via linear regression slope significance
- Select model based on detected pattern + SKU classification
- Fall back to blended ADU if insufficient history (<90 days)

**New fields on `stock.buffer`:**
- `ai_forecast_model` (Selection) - Which model was auto-selected
- `ai_forecast_confidence` (Float) - Forecast confidence score (0-1)
- `ai_forecast_adu` (Float) - AI-computed ADU for comparison
- `demand_trend` (Selection: increasing/stable/decreasing)
- `demand_seasonality` (Boolean)
- `forecast_accuracy_mape` (Float) - Mean Absolute Percentage Error of recent forecasts

**Demand Sensing (short-term adjustment):**
- Compare last 7-14 days of actual demand vs. forecast
- If actual >> forecast, apply a sensing multiplier to near-term ADU
- Configurable sensitivity and dampening factor

---

### Phase 3: Opportunity Engine (Proactive Recommendations)

**New models: `ddmrp.opportunity` and `ddmrp.opportunity.type`**

A recommendation engine that periodically scans all buffers and generates prioritized, actionable opportunities with estimated financial impact.

**Files:**
- `models/ddmrp_opportunity.py` - Opportunity records with type, severity, financial impact
- `models/ddmrp_opportunity_type.py` - Configurable opportunity detectors
- `models/stock_buffer.py` - Hook into cron for opportunity generation
- `views/ddmrp_opportunity_views.xml` - Dashboard with kanban/list views
- `data/ir_cron.xml` - Opportunity scan cron
- `data/opportunity_type_data.xml` - Default opportunity types

**Opportunity types (built-in detectors):**

| ID | Type | Detection Logic | Priority |
|---|---|---|---|
| 1 | **Stockout Risk** | NFP < TOR and no incoming within DLT | Critical |
| 2 | **Excess Inventory** | OH > TOG for > N days, or OH > 2x TOG | High |
| 3 | **Reorder Now** | NFP < TOY and no open procurement | High |
| 4 | **Demand Spike Detected** | Current period demand > 2x ADU | Medium |
| 5 | **Lead Time Drift** | Actual receipt lead times drifting > 20% from configured DLT | Medium |
| 6 | **Slow-Moving Alert** | No demand in last N days for items classified as A/B | Medium |
| 7 | **Buffer Sizing Alert** | Zones appear over/under-sized based on recent demand vs. history | Low |
| 8 | **Supplier Risk** | Supplier consistently late (>30% of POs beyond expected date) | High |
| 9 | **ADU Drift** | Significant change in ADU trend (>25% shift over 30 days) | Medium |

**Key fields on `ddmrp.opportunity`:**
- `buffer_id` (M2O -> stock.buffer)
- `opportunity_type_id` (M2O -> ddmrp.opportunity.type)
- `severity` (Selection: critical/high/medium/low)
- `state` (Selection: new/acknowledged/acted/dismissed)
- `estimated_financial_impact` (Float) - Estimated $ impact
- `recommendation` (Text) - Plain-text suggested action
- `detected_date` (Datetime)
- `expiry_date` (Datetime) - Auto-dismiss if not acted upon

**Feedback loop:**
- Users can dismiss/acknowledge/act on opportunities
- Track which types are most acted upon to refine future prioritization
- `ddmrp.opportunity.feedback` model stores user votes (useful/not useful)

---

### Phase 4: Anomaly Detection & Risk Monitoring

**Extends the Opportunity Engine with statistical anomaly detection.**

**Files:**
- `models/anomaly_detector.py` - Statistical anomaly detection engine
- `models/stock_buffer.py` - Additional computed risk fields

**Detection methods (pure Python, no heavy deps):**
- **Z-Score based** - Flag demand values > 2.5 standard deviations from mean
- **IQR based** - Interquartile range for robust outlier detection
- **CUSUM** - Cumulative sum control charts for detecting persistent shifts
- **Lead time monitoring** - Track actual vs. expected receipt dates from PO confirmations

**New fields on `stock.buffer`:**
- `demand_anomaly_score` (Float) - Current anomaly score (0-1)
- `lead_time_reliability` (Float) - % of orders received on time
- `supplier_risk_score` (Float) - Composite supplier reliability metric
- `buffer_health_score` (Float) - Overall buffer health (0-100)
- `days_of_supply` (Float) - OH / ADU

**Risk Dashboard:**
- Heat map view of all buffers by risk score
- Drill-down to individual buffer with risk timeline
- Aggregated supplier reliability scorecard

---

### Phase 5: DAF/LTAF Auto-Suggestion

**Extends `ddmrp_adjustment` with auto-computed adjustment factors.**

**Files:**
- `models/ddmrp_adjustment.py` - Override to add auto-suggestion
- `models/stock_buffer.py` - Auto DAF/LTAF computation

**Logic:**
- Analyze demand patterns for upcoming periods
- If detected seasonality, auto-suggest DAF values based on seasonal indices
- If supplier lead times are drifting, auto-suggest LTAF corrections
- Suggestions are created as draft adjustments for human review (not auto-applied)

---

## Technical Architecture

```
ddmrp_ai/
    __init__.py
    __manifest__.py
    models/
        __init__.py
        stock_buffer.py          # Extends buffer with AI fields
        sku_classification.py    # ABC/XYZ classification engine
        ai_forecast_engine.py    # Forecasting models
        ddmrp_opportunity.py     # Opportunity records
        ddmrp_opportunity_type.py # Opportunity type definitions
        anomaly_detector.py      # Statistical anomaly detection
        product_adu_calculation_method.py  # AI forecast ADU method
    views/
        stock_buffer_views.xml   # Extended buffer form with AI fields
        sku_classification_views.xml
        ddmrp_opportunity_views.xml
        dashboard_views.xml      # AI insights dashboard
        menu.xml
    data/
        ir_cron.xml              # Scheduled jobs
        opportunity_type_data.xml
        sku_classification_data.xml
    security/
        ir.model.access.csv
    static/
        description/
            index.html
            icon.png
    tests/
        __init__.py
        test_sku_classification.py
        test_ai_forecast.py
        test_opportunity_engine.py
        test_anomaly_detection.py
```

## Dependencies

- **Required:** `ddmrp`, `ddmrp_history` (for historical data)
- **Optional:** `ddmrp_adjustment` (for auto DAF/LTAF), `ddmrp_warning` (to enrich warnings)
- **Python:** `numpy` (for statistical computations), optionally `statsmodels` (for Holt-Winters)
- **No external API calls** - All computation runs locally within Odoo

## Implementation Priority

1. **Phase 1 (SKU Classification)** - Standalone, high value, low complexity
2. **Phase 3 (Opportunity Engine)** - Most visible feature, builds on existing buffer data
3. **Phase 4 (Anomaly Detection)** - Feeds into Opportunity Engine
4. **Phase 2 (AI Forecasting)** - Highest complexity, requires sufficient history
5. **Phase 5 (Auto DAF/LTAF)** - Builds on Phases 2+4

## Estimated Scope

- Phase 1: ~500 lines of Python, ~200 lines of XML
- Phase 2: ~800 lines of Python, ~100 lines of XML
- Phase 3: ~600 lines of Python, ~400 lines of XML
- Phase 4: ~400 lines of Python, ~200 lines of XML
- Phase 5: ~300 lines of Python, ~100 lines of XML
