# 📚 Supply Chain Data Dictionary

This document explains every column in the cleaned dataset (`supply_chain_clean.csv`) for business and technical users.

| Column | Type | Description | Example |
|--------|------|-------------|---------|
| `product_type` | string | Category of product | `skincare`, `haircare`, `cosmetics` |
| `sku` | string | Unique Stock Keeping Unit | `SKU0`, `SKU1` |
| `price` | float | Selling price per unit (USD) | `69.81` |
| `availability_pct` | int | Product availability as % (0–100) | `55` = 55% in stock |
| `units_sold` | int | Number of units sold | `802` |
| `revenue` | float | Total revenue generated | `8661.99` |
| `customer_demographics` | string | Buyer gender identity | `Female`, `Unknown` |
| `stock_levels` | int | Current inventory count | `58` |
| `supplier_lead_time_days` | int | Days from PO to supplier delivery | `7` |
| `total_lead_time_days` | int | Total days from order to customer delivery | `29` |
| `manufacturing_lead_time_days` | int | Days to produce the item | `29` |
| `shipping_time_days` | int | Transit time in days | `10` |
| `shipping_carrier` | string | Logistics provider | `DHL`, `FedEx` |
| `shipping_cost` | float | Cost to ship one unit | `187.75` |
| `supplier_name` | string | Name of supplier | `ABC Cosmetics` |
| `supplier_location` | string | Supplier city/country | `Mumbai`, `Delhi` |
| `production_volume` | int | Units produced per batch | `215` |
| `manufacturing_cost` | float | Cost to manufacture one unit | `46.28` |
| `inspection_result` | string | Quality check outcome | `Pass`, `Fail`, `Pending` |
| `defect_rate_pct` | float | % of defective units | `0.226` = 0.226% |
| `transport_mode` | string | Shipping method | `Road`, `Air`, `Rail` |
| `shipping_route` | string | Logistics path | `Route A`, `Route B` |
| `total_cost` | float | Total landed cost per unit | `187.75` |

> 💡 **Note on Lead Times**:  
> - `supplier_lead_time_days` + `manufacturing_lead_time_days` + `shipping_time_days` ≈ `total_lead_time_days`  
> - Small discrepancies may exist due to processing buffers.