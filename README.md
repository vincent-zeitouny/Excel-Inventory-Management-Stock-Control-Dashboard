# 📦 Excel Inventory Management & Stock Control System

A professional **Microsoft Excel Inventory Management System** designed to help businesses track products, stock movements, suppliers, purchase orders, inventory value, and low-stock items from one centralized workbook.

This project demonstrates how Excel can be used to automate inventory processes, improve stock visibility, and provide management with useful KPIs and reports.

---

## 📌 Project Overview

Managing inventory manually can make it difficult to know how much stock is available, which products need to be reordered, and how much the inventory is worth.

This system automatically monitors inventory using **Stock In** and **Stock Out** transactions.

It helps identify:

* ✅ Products with healthy stock levels
* 🟡 Products that need to be reordered
* 🔴 Out-of-stock products
* 📥 Stock received
* 📤 Stock issued or sold
* 🛒 Purchase orders
* 🏢 Suppliers
* 💰 Inventory value

---

## 📊 Dashboard

The **Inventory Dashboard** provides a quick management overview of the current inventory situation.

Key indicators include:

* **Total Inventory Value**
* **Active SKUs**
* **Items to Reorder**
* **Out-of-Stock Items**
* **Stock Status Overview**
* **Inventory Value by Product**
* **Reorder Attention List**

The objective is to allow a manager to quickly understand the inventory position without reviewing every individual transaction.

---

## 📂 Workbook Structure

### 1. 📊 Dashboard

Provides a visual overview of inventory performance and important stock KPIs.

It highlights products requiring management attention and displays charts for easier analysis.

### 2. 📦 Inventory

The main inventory database containing information such as:

`SKU | Product | Category | Supplier | Location | Cost | Opening Stock | Stock In | Stock Out | Current Stock | Reorder Level | Inventory Value | Status`

Stock levels are calculated automatically using transaction data.

### 3. 🔄 Transactions

Records all inventory movements.

Supported transaction types include:

* Stock In
* Stock Out
* Positive Adjustments
* Negative Adjustments

These transactions automatically affect the product's current stock level.

### 4. 🏢 Suppliers

Stores supplier information including:

* Supplier ID
* Supplier Name
* Contact Person
* Email
* Phone
* Location
* Payment Terms
* Supplier Status

This creates a centralized supplier database connected to inventory operations.

### 5. 🛒 Purchase Orders

Tracks purchase orders sent to suppliers.

Information includes:

`PO Number | Order Date | Supplier | Product | Quantity | Unit Cost | PO Value | Expected Date | Status | Quantity Received | Balance`

This helps monitor products that have been ordered but not yet fully received.

### 6. ⚙️ Lists

Contains standardized values used throughout the workbook for categories, transaction types, locations, units, supplier statuses, and purchase-order statuses.

These lists support **data validation and standardized data entry**.

---

## 🤖 Automated Stock Calculation

The system calculates:

**Current Stock = Opening Stock + Stock In − Stock Out**

For example:

`Opening Stock: 50`

`Stock In: +30`

`Stock Out: -20`

**Current Stock = 60 units**

This reduces the need to manually update inventory quantities.

---

## 🚨 Automatic Stock Alerts

Each product receives an automatic inventory status.

### 🟢 OK

The current stock is above the defined reorder level.

### 🟡 REORDER

The current stock has reached or fallen below the reorder level.

This indicates that a new purchase order may be required.

### 🔴 OUT OF STOCK

The current stock has reached zero or below.

These products require immediate attention.

Conditional formatting makes these statuses easy to identify.

---

## 💰 Inventory Valuation

The system automatically calculates the value of each product using:

**Inventory Value = Current Stock × Unit Cost**

The dashboard then combines these values to calculate the company's:

### Total Inventory Value

This provides management with a financial view of the inventory currently being held.

---

## 🛠️ Excel Skills Demonstrated

This project demonstrates practical use of:

* Excel formulas
* `IF`
* `SUMIFS`
* Automated calculations
* Business logic
* Data validation
* Conditional formatting
* Excel Tables
* Inventory valuation
* Stock-control calculations
* Supplier management
* Purchase-order tracking
* KPI reporting
* Charts and visualization
* Dashboard design
* Structured data management

---

## 💼 Business Value

This system can help a business:

* Monitor inventory levels
* Reduce manual stock calculations
* Identify low-stock products
* Prevent stockouts
* Track inventory movements
* Manage suppliers
* Monitor purchase orders
* Calculate inventory value
* Improve purchasing decisions
* Provide management with clear inventory KPIs

---

## 🎯 Project Purpose

I developed this project as part of my **Excel, Business Analysis, and Data Analytics portfolio**.

The objective was to demonstrate how Excel can be used to solve a real business problem by transforming inventory transactions into an organized and automated stock-control system.

The project combines **data management, automation, business logic, financial calculations, exception monitoring, and dashboard reporting** in a single Excel workbook.

---

## 🚀 Future Improvements

Future versions could include:

* Power Query integration
* Barcode support
* Automatic supplier selection
* Sales integration
* Inventory turnover analysis
* ABC inventory analysis
* Days of Inventory calculations
* Multiple warehouse support
* Automatic reorder recommendations
* Monthly inventory history
* Demand forecasting
* Power BI integration

---

## 👤 Author

**Vincent Zeitouny**

Business Analysis | MIS | Excel | Data Analytics | Finance | FinTech
