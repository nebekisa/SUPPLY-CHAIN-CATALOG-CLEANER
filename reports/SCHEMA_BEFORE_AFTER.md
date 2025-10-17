# 🔄 Schema: Before vs After Cleaning

## Before (Raw)
- `Product type`
- `Lead times`
- `Lead time`
- `Number of products sold`
- `Revenue generated`
- `Stock levels`
- `Defect rates`
- ... (inconsistent casing, ambiguous names)

## After (Cleaned)
- `product_type` ✅
- `supplier_lead_time_days` ✅ (clarified)
- `total_lead_time_days` ✅ (clarified)
- `units_sold` ✅ (concise)
- `revenue` ✅ (standard term)
- `stock_levels` ✅
- `defect_rate_pct` ✅ (unit specified)
- All columns in `snake_case` ✅

## Why This Matters
- Eliminates confusion between similar metrics
- Enables self-service analytics (business users understand columns)
- Prepares data for dashboards, ML, and reporting