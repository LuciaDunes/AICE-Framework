# System Architecture

## Architecture Style
Monolithic API with modular structure

## Modules
1. Product Module
    - Create product
    - Update product
    - List products

2. Inventory Module
    - Stock Updates
    - Stock Adjustments

3. Sales Module
    - Record Sales
    - Deduct Stock

4. Alert Module
    - Monitor Stock Levels
    - Send Alerts

## Data Flow
User => Frontend => API => Database