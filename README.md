![Screenshot-002](https://github.com/user-attachments/assets/d6e3ddaa-4560-4c73-8a4d-04cd40fbf37a)
# Paged Adventures — Bookstore POS & Inventory Management System

A Windows desktop Point-of-Sale (POS), access-control, and relational database management application built in **C#** and **Microsoft SQL Server** for a bookstore workflow (developed during TSTC coursework in `ITSE-2330` and `ITSE-2332`).

## Overview
Paged Adventures is designed to replace manual order and inventory tracking with a structured desktop interface supporting role-based views (user login, customer/order workflows, and manager/inventory operations) backed by a relational SQL database.

### Key Capabilities & Planned Modules
* **Authentication & Access Control:** User login workflow and role-separated views (customer/order handling and manager/operations oversight) to protect account and transaction data.
* **Order & Transaction Workflows:** Order creation, retrieval, and modification, automated order/purchase total calculation, and receipt/report output via HTML views.
* **Relational Book Inventory:** Tracks catalog and stock attributes including title/author, pricing, binding format (Hardcover, Paperback, Digital), category (Manga, Comics, Light Novels, Graphic Novels, Books), and intended age group.
* **Manager & Operations Actions:** Supports querying order records, validating purchase orders, closing out print/order requests, and adding/updating inventory entries.

## Tech Stack & Environment
* **Language:** C#
* **IDE:** Visual Studio 2022 Community Edition
* **Database:** Microsoft SQL Server (T-SQL)
* **Target Platform:** Windows 10 / Windows 11 Desktop
* **Reporting / Help:** HTML pages and reports
* **Version Control:** Git / GitHub

## Project Status & Notes
* Built as an academic software and database systems project; database connection strings/server configurations should be pointed to a local or lab SQL Server instance before running.
* **Roadmap / Improvements:** Parameterize all SQL queries where applicable, add automated unit/integration tests, and separate configuration secrets/connection settings from source files.

## Author & Contact
* **Roland Richardson**
* **Email:** rolandrichardson2009@gmail.com
* **GitHub:** https://github.com/RolandRichardson2009
* **LinkedIn:** https://www.linkedin.com/in/roland-richardson/

## License
Licensed under the **GNU General Public License v3.0 (GPL-3.0)**. See the `LICENSE` file for full terms.
