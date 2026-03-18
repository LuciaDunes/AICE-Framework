# Task 005 — Inventory Alerts

## Goal
Notify users when product stock falls below reorder threshold.

## Functional Requirements
### Low Stock Detection
- Trigger when stock_quantity <= reorder_threshold

### Low Stock Detection
- Trigger when stock_quantity <= reorder_threshold

### Alert Frequency
- Trigger once per threshold crossing
- Avoid duplicate alerts

### Data Required
products.reorder_threshold
products.stock_quantity

### Possible Implementation
1. Scheduled job
2. Event-based trigger after sale

### Edge Cases
1. Product restocked above threshold
2. Multiple sales triggering repeated alerts
3. Threshold changed manually

### Example Logic
```
if stock_quantity <= reorder_threshold:
    create_alert(product_id)
```

### Database Table
alerts
- id
- product_id
- alert_type
- created_at