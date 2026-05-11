# Healthcare Supply Database

## Overview
This project demonstrates the design and implementation of a normalized healthcare supply inventory and distribution database using Microsoft SQL Server.

Originally developed during graduate coursework in Healthcare Informatics at the University of Central Florida and later refined for professional portfolio presentation.

The database models healthcare operational workflows involving vendor purchasing, inventory management, departmental supply requests, internal distribution tracking, storage management, and chargeback pricing.

---

## Technologies Used
- Microsoft SQL Server 2019
- SQL Server Management Studio (SSMS)
- SQL
- Relational Database Design
- ERD Modeling

---

## Skills Demonstrated
- Database normalization
- Primary and foreign key implementation
- Relational schema design
- Many-to-many relationship decomposition
- SQL schema scripting
- Healthcare workflow modeling

---

## Database Features
- Vendor and purchase order management
- Inventory and storage location tracking
- Supply request workflows
- Internal distribution tracking
- Delivery and receiving management
- Unit-of-issue standardization
- Chargeback pricing support

---

## Entity Relationship Diagrams
Due to the size and complexity of the schema, multiple ERD screenshots are included to provide both system-level architecture views and detailed workflow views.

### System Overview
- ERD_SystemOverview.png - High-level overview of the complete healthcare supply database schema.
- ERD_SystemOverview_Top.png - Top section of the database schema focusing on departmental operations and request workflows.
- ERD_SystemOverview_Bottom.png - Bottom section of the schema focusing on inventory management and vendor workflows.
- ERD_SystemArchitecture_Detail.png - Detailed entity relationship structure and normalized schema connections.

### Workflow Detail Views
- ERD_VendorDeliveryWorkflow.png - Vendor ordering, delivery tracking, and receiving workflow relationships.
- ERD_InventoryManagementWorkflow.png - Inventory storage, unit-of-issue, and chargeback pricing relationships.
- ERD_DepartmentOperationsWorkflow.png - Departmental request and internal supply distribution workflow relationships.

---

## Files Included
- `database_schema.sql` — complete SQL schema export
- `/docs/ERD` — ERD screenshots and workflow diagrams

---

## Purpose
The purpose of this project was to design a relational database capable of supporting healthcare supply chain operations, inventory control, vendor management, and departmental distribution workflows within a healthcare environment.

## Professional Relevance
This project demonstrates practical experience in healthcare database design, healthcare operations modeling, and SQL-based relational data management concepts relevant to healthcare IT and healthcare informatics environments.
