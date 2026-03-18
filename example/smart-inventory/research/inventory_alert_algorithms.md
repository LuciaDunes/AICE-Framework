# Research — Inventory Alert Algorithms

## Purpose
Explore methods to detect and trigger inventory alerts.

## Approach 1 — Threshold Comparison
### Algorithm
```
if stock_quantity <= reorder_threshold:
    trigger alert
```
Pros
- simple
- efficient

Cons
- static threshold
- not predictive

## Approach 2 — Demand Forecasting
### Algorithm
Use past sales data to estimate future demand.
Example,
```
daily_sales_average = total_sales_last_30_days / 30;
predicted_days_remaining = stock_quantity / daily_sales_average;
if predicted_days_remaining < reorder_window:
    trigger alert
```
Pros
- smarter alerts
- prevents stockouts earlier

Cons
- requires historical data
- more complex

## Approach 3 — Event-Based Alerts
Trigger alerts after stock change events.

### Event Sources

- sales
- stock adjustment
- restocking

Pros
- real-time alerts

Cons
- needs careful duplicate prevention