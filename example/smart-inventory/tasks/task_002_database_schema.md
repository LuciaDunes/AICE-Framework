# Task 002 - Database Schema

## Goal
Design database tables for products, sales, and inventory

## Requirements

### Products
- id
- name
- sku
- price
- stock_quantity

### Sales
- id
- product_id
- quantity
- sale_date

## Constraints
- Stock must not go negative
- Sales must reduce stock

## Edge Cases
- Sale with insufficient stock
- Product deleted while in sale history