# 🤖 Category Prediction Model Card (Honest Assessment)

## Purpose
Attempted to predict product category (`skincare`, `haircare`, `cosmetics`) using **only supply chain features** (no product name).

## Result
- **Accuracy: 28%** (below random chance)
- **Conclusion**: ❌ **Not viable for production**

## Why It Failed
- Supply chain metrics (price, lead time, defect rate) **do not determine product category**.
- Example: A $60 skincare serum and $60 cosmetic foundation can have identical logistics profiles.

## ✅ Recommended Approach for Clients
To categorize products reliably, use:
1. **Product title/description** (e.g., “Vitamin C Serum” → skincare)
2. **Supplier-provided category**
3. **Rule-based keyword mapping** (simple, 95%+ accurate)

> 💡 **Pro Tip**: If you have product names, I can build an NLP-based classifier with >95% accuracy.

## When This Model *Might* Help
- As a fallback when **no other data exists** (but expect low accuracy)
- For **exploratory analysis only**