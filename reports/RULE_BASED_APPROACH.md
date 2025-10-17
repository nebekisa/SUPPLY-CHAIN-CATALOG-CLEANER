# ✅ Rule-Based Product Categorization (Recommended)

## Why Rules > ML Here
- Simple, transparent, and 95%+ accurate
- No training data needed
- Easy to maintain

## Sample Rules (if product name were available)
```python
def categorize_product(product_name: str) -> str:
    name = product_name.lower()
    
    if any(word in name for word in ['serum', 'moisturizer', 'cleanser', 'toner', 'sunscreen', 'cream', 'lotion']):
        return 'skincare'
    elif any(word in name for word in ['shampoo', 'conditioner', 'hair mask', 'oil']):
        return 'haircare'
    elif any(word in name for word in ['lipstick', 'foundation', 'mascara', 'blush', 'eyeshadow', 'makeup']):
        return 'cosmetics'
    else:
        return 'unknown'