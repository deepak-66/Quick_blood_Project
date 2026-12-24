# Quick Blood

Smart Blood Donation and Donor Management System

Quick Blood is a centralized MySQL-based blood donation and donor management system designed to manage donors, recipients, hospitals, blood banks, blood inventory, donations, and blood requests. It helps healthcare organizations maintain accurate records, monitor stock availability, and process emergency and routine blood requests efficiently.

## Project Objectives

- Register and manage blood donors and their donation history
- Maintain recipient records and track blood request statuses
- Support hospitals in raising, tracking, and receiving blood requests
- Enable blood banks to manage stock levels, accept donations, and fulfill requests
- Maintain data integrity and consistency across relational records

#ER Digram
<img src="https://github.com/deepak-66/Quick_blood_Project/blob/main/quick_blood_er_diagram.png?raw=true" alt="">

## System Modules

### Donor Management
Stores donor profiles, blood groups, contact details, city information, and donation history.

### Recipient Management
Supports registering blood requirements, submitting requests, tracking approval statuses, and coordinating with hospitals.

### Hospital Management
Handles raising blood requests, monitoring approvals, receiving supplied units, and retaining request records.

### Blood Bank Management
Manages storage inventory, incoming donations, request fulfillment, and stock monitoring.

### Blood Inventory Management
Tracks available blood groups, unit counts, and blood bank storage allocations.

## User Roles

- Donor: Donate blood, view donation history, and maintain personal records.
- Hospital: Request blood units, track request status, and receive fulfilled supplies.
- Blood Bank: Manage stock, accept donations, process requests, and supply hospitals.
- Administrator: Oversee donors, recipients, hospitals, blood banks, inventory, donations, and requests.

## Database Design

Built with MySQL and organized around interconnected relational tables:

| Table Name | Purpose |
| --- | --- |
| `blood_groups` | Stores blood group definitions |
| `donors` | Stores donor information |
| `recipients` | Stores recipient information |
| `hospitals` | Stores hospital details |
| `blood_banks` | Stores blood bank details |
| `donations` | Stores donation records |
| `blood_inventory` | Stores blood stock levels |
| `requests` | Stores blood requests |
| `donation_log` | Stores donation audit logs |

## Database Features

### Keys and Constraints
Uses primary keys, foreign keys, validation rules, and transaction safety to maintain referential integrity across donors, recipients, hospitals, blood banks, donations, requests, and inventory.

### Indexes
Improves query performance on frequently accessed fields such as donor blood group, request status, hospital records, and blood bank entries.

### Views
- `view_donor_details`: Donor name, blood group, city, and last donation date
- `view_blood_stock`: Blood bank name, blood group, and available units
- `view_donation_history`: Donation records with donor and blood bank context
- `view_pending_requests`: Active pending blood requests
- `view_total_donations`: Aggregated donations per donor
- `view_request_fulfilment`: Request fulfillment status and details

### Stored Procedures
- `sp_get_donor_history()`
- `sp_available_blood()`
- `sp_pending_requests()`
- `sp_donors_by_city()`
- `sp_bloodbank_stock()`
- `sp_approve_request()`

### Triggers
| Trigger Name | Purpose |
| --- | --- |
| `trg_log_donation` | Logs new donation entries automatically |
| `trg_add_stock_on_donation` | Increments inventory when a donation is recorded |
| `trg_reduce_stock_on_complete` | Decrements inventory when a request is completed |
| `trg_prevent_negative_units` | Blocks inventory counts from dropping below zero |

## Query Bank

- Level 1 (Simple): Listing donors, blood banks, and pending requests
- Level 2 (Intermediate): Donation details, blood availability reports, and donor counts by city
- Level 3 (Complex): Top donor analysis, blood stock analysis, and request fulfillment reports

## Entity Relationship Model

```text
blood_groups -> donors -> donations -> blood_banks -> blood_inventory
recipients -> requests -> hospitals -> blood_banks
```

The full ER diagram is stored in the repository as `Quick_Blood_ER_Diagram.png`.

## Technologies Used

- MySQL
- MySQL Workbench

## Project Structure

```text
Quick-Blood/
├── quick_blood_db_.txt
├── Quick_Blood_ER_Diagram.png
└── README.md
```

- `quick_blood_db_.txt`: Database creation script, table definitions, sample data, indexes, views, stored procedures, triggers, and query bank
- `Quick_Blood_ER_Diagram.png`: Entity relationship diagram

## Roadmap

1. Database Layer (Completed): Schema, ER diagram, sample data, indexes, views, procedures, and triggers
2. Python Backend: MySQL connectivity, service layer, and business logic
3. Flask REST API: Authentication and endpoints for donors, recipients, blood banks, hospitals, and requests
4. Frontend: React dashboard for donor, inventory, and request management
5. Full-Stack Integration: Connecting React, Flask, Python services, and MySQL

## Security and Integrity

The database enforces foreign keys, constraints, validation, and trigger-based stock guards. Planned application layers will add authentication, authorization, password hashing, and secured API access.

## Project Status

Current stage: MySQL database development completed. Planned next phase is a Python, Flask, and React full-stack application.

## Author

Ratnala Deepak
