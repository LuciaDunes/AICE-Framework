# Task 003 - Product Module

## Goal
Allow users to create, update, view, and delete products.

## Functional Requirements
### Create Product
- name
- sku
- price
- stock_quantity
- reorder_threshold

### Update Product
- modify price
- modify stock
- update reorder threshold

### View Products
- list all products
- search by name or SKU

### Delete Product
- soft delete preferred
- prevent deletion if sales exist

## API Endpoints
1. POST /products
2. GET /products
3. GET /products/:id
4. PUT /products/:id
5. DELETE /products/:id

## Edge Cases
1. Duplicate SKU
2. Product deleted but referenced in sales
3. Negative stock update

## Validation Rules
- SKU must be unique
- Price must be positive
- Stock cannot be negative

## Database Tables
products
- id
- name
- sku
- price
- stock_quantity
- reorder_threshold
- created_at
- updated_at