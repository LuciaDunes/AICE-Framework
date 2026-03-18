# Task 004 — Sales Module

## Goal
Record product sales and update inventory stock.

## Functional Requirements
### Record Sale
- product_id
- quantity
- sale_date

### Sales History
- list sales
- filter by product
- filter by date range

## Stock Update Logic
When sale occurs:
stock_quantity = stock_quantity - quantity

## Constraints
- Cannot sell more than available stock
- Must run inside database transaction

## AOU Endpoints
POST /sales
GET /sales
GET /sales/:id

## Edge Cases
1. Sale recorded during stock update
2. Simultaneous sales transactions
3. Product deleted after sale

## Database Tables
sales
- id
- product_id
- quantity
- sale_date