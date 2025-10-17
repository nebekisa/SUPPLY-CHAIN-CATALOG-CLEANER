# 🧴 Supply Chain Product Catalog Cleaner

A professional-grade solution to clean, validate, and prepare e-commerce product data from a **real beauty startup's supply chain system**.

## 📦 Dataset
- **File**: `data/raw/supply_chain_data.csv`
- **Source**: Public domain (CC0)
- **Content**: 100 products with 24 attributes including:
  - Product type (skincare, haircare, cosmetics)
  - SKU, price, stock, revenue
  - Lead times, defect rates, shipping costs, supplier info

## 🎯 Business Value
This project solves real pain points for e-commerce and supply chain teams:
- Eliminates ambiguity in product & logistics data
- Prepares data for inventory forecasting
- Enables supplier performance dashboards
- Ensures clean input for ML categorization (if needed)

## 🗂️ Project Structure
- `data/raw/` → Original dataset
- `notebooks/` → Analysis and cleaning workflows
- `reports/` → Client-friendly summaries
- `models/` → (Future) ML categorization model

## ▶️ Next: Data cleaning & standardization
## 🧹 Phase 2: Data Cleaning Highlights
- Renamed ambiguous columns (e.g., clarified lead time fields)
- Standardized to `snake_case` naming convention
- Added data dictionary for business users
- Exported clean, analytics-ready CSV
## 🧠 Phase 3: Category Prediction — Honest Assessment
- Tested ML model using supply chain features → **28% accuracy (not viable)**
- **Key insight**: Product category cannot be inferred from logistics data alone
- **Recommended solution**: Use product name + rule-based categorization (95%+ accurate)
- Includes fallback model and implementation guide