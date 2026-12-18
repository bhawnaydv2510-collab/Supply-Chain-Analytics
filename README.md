# Supply Chain & Inventory Analytics | Power BI

## Project Overview
An interactive report for monitoring stock levels, warehouse activity, supplier performance, and delivery operations.

## Business Problem
A retail or manufacturing business needs to identify inventory risks, monitor supplier service, and understand delivery performance.

## Objectives
- Monitor available stock and inventory value.
- Identify items below reorder thresholds.
- Compare warehouse stock levels.
- Review supplier delivery performance.
- Analyze order fulfillment and delivery lead times.

## Suggested Data Tables
Products, InventorySnapshots, Warehouses, Suppliers, PurchaseOrders, Deliveries, and Date. Document snapshot dates and table grain.

## Tools
Power BI Desktop, Power Query, DAX, data modeling, drill-through, conditional formatting.

## Report Pages
1. Inventory Overview
2. Warehouse & Product Analysis
3. Supplier Performance
4. Delivery & Fulfillment

## Suggested KPIs
- Inventory Units
- Inventory Value
- Products Below Reorder Level
- Out-of-Stock SKUs
- On-Time Delivery Rate
- Average Lead Time
- Inventory Turnover (only when cost of goods sold and average inventory are available)

## Analysis Workflow
1. Clean product, supplier, and warehouse identifiers.
2. Validate stock quantities and snapshot dates.
3. Model inventory, purchase orders, and delivery facts.
4. Define DAX measures and business rules.
5. Build exception views for low stock and late deliveries.
6. Reconcile dashboard metrics with source data.

## Key Findings
Add verified findings:
- Warehouse with highest inventory value: [result]
- Number of SKUs below reorder level: [result]
- Supplier with strongest on-time delivery: [result]
- Average delivery lead time: [result]

## Repository Structure
```text
Supply-Chain-Analytics-PowerBI/
├── README.md
├── data/
├── report/
│   └── Supply_Chain_Analytics.pbix
└── screenshots/
```

## How to Use
Open the PBIX in Power BI Desktop, update source paths if necessary, and refresh the report.

## Conclusion
This project demonstrates operational analytics for inventory and supply chain decision support.

## Author
[Your Name] | [LinkedIn] | [Portfolio]
