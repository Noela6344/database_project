# 📖 README -- `ecommerceDB`

## 📌 Overview

The **`ecommerceDB`** database is a robust, relational schema designed
for an e-commerce platform. It manages **users, suppliers, products,
inventory, orders, payments, and reviews**, ensuring data consistency
through foreign keys and cascading actions.

This schema supports common e-commerce features such as: - Product
catalog & categories\
- Supplier management\
- Customer information & addresses\
- Order processing & order items\
- Inventory tracking\
- Payment records\
- Customer reviews

------------------------------------------------------------------------

## 🛠️ Setup Instructions

1.  **Create and Select Database**

    ``` sql
    CREATE DATABASE IF NOT EXISTS ecommerceDB
    CHARACTER SET = utf8mb4
    COLLATE = utf8mb4_unicode_ci;
    USE ecommerceDB;
    ```

2.  **Drop Old Tables (Optional)**

    -   The script disables foreign key checks, drops old tables if they
        exist, then re-enables foreign key checks.
    -   This ensures a clean reset before re-creating the schema.

3.  **Run Schema Script**

    -   Execute the SQL script provided (from `CREATE TABLE Users` down
        to `INSERT INTO OrderItems...`).
    -   This will create all tables and insert sample data for testing.

------------------------------------------------------------------------

## 📂 Database Structure

### **1. Users**

Stores customer details and login credentials.\
Key columns: `UserID`, `Email`, `PasswordHash`, `IsActive`, `CreatedAt`.

### **2. Suppliers**

Stores supplier information for sourcing products.\
Key columns: `SupplierID`, `SupplierName`, `Email`, `Address`.

### **3. Categories**

Defines product categories (e.g., Laptops, Phones).\
Key columns: `CategoryID`, `CategoryName`.

### **4. Products**

Main product table.\
Key columns: `ProductID`, `SKU`, `Name`, `Price`, `SupplierID`.

### **5. Inventory**

Tracks stock levels per product.\
Key columns: `InventoryID`, `ProductID`, `Quantity`, `ReorderLevel`.

### **6. ProductCategories**

Many-to-many relationship between products and categories.

### **7. Addresses**

Stores customer addresses for shipping and billing.\
Key columns: `AddressID`, `UserID`, `City`, `Country`, `IsDefault`.

### **8. Orders**

Stores order details and amounts.\
Key columns: `OrderID`, `UserID`, `Status`, `Subtotal`, `Total`.

### **9. OrderItems**

Breakdown of products in each order.\
Key columns: `OrderID`, `ProductID`, `Quantity`, `UnitPrice`.

### **10. Payments**

Tracks payments against orders.\
Key columns: `PaymentID`, `OrderID`, `PaidAmount`, `PaymentMethod`,
`PaymentStatus`.

### **11. Reviews**

Stores customer feedback on products.\
Key columns: `ReviewID`, `ProductID`, `UserID`, `Rating`, `Title`.

------------------------------------------------------------------------

## 🧪 Sample Data Included

-   **Users:** 3 sample users with emails & phone numbers\
-   **Suppliers:** 1 supplier (`Acme Supplies`)\
-   **Categories:** Laptops, Accessories, Phones\
-   **Products:** 3 products with inventory levels\
-   **Orders:** 3 sample orders with associated order items

------------------------------------------------------------------------

## 🏗️ Features & Constraints

✅ **Foreign Key Relationships** -- Maintains referential integrity\
✅ **Cascade Actions** -- Automatically updates or deletes related
records\
✅ **CHECK Constraints** -- Validates prices, quantities, and ratings\
✅ **Indexes** -- Speeds up product name search and inventory lookups

------------------------------------------------------------------------
