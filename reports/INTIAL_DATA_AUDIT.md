# 🔍 Initial Data Audit: Beauty Supply Chain Catalog

## 📊 Dataset Overview
- **Source**: Public domain supply chain dataset (CC0)
- **Rows**: 100
- **Columns**: 24
- **Completeness**: 100% — no missing values in any column
- **Product Types**: Skincare (40%), Haircare (34%), Cosmetics (26%)

## ⚠️ Key Observations

### 1. Ambiguous "Lead Time" Columns
The dataset contains **three lead-time-related columns**:
- `Lead times` (col 8)
- `Lead time` (col 15)
- `Manufacturing lead time` (col 17)

Given the context:
- `Manufacturing lead time` is clearly defined.
- `Lead times` likely represents **supplier lead time** (time from PO to delivery).
- `Lead time` is ambiguous — possibly **total order lead time**.

✅ **Action**: Rename columns for clarity in cleaning phase.

### 2. No Duplicates or Missing Data
- All 100 SKUs are unique.
- Zero null values across all 24 columns.
- Numeric ranges are plausible (e.g., `Price`: 1.7–99.2, `Stock levels`: 0–100).

### 3. Demographics Include "Unknown"
- `Customer demographics` contains: `Female`, `Male`, `Non-binary`, `Unknown`.
- "Unknown" is a valid business category (e.g., anonymous buyers) — **should be retained**.

## 💡 Business Insight
This dataset is **unusually clean**, suggesting strong internal data governance. The primary value-add is **semantic clarity** (renaming columns) and **preparation for analytics** (e.g., supplier performance dashboards, defect rate monitoring).

## ➡️ Next Steps (Phase 2)
- Rename ambiguous columns (especially lead time fields)
- Validate and document column definitions
- Export cleaned dataset with clear schema
