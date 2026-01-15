# Vehicle Rental System Database

A simple database system for managing vehicle rentals with users, vehicles, and bookings.

---

## Project Overview

This project demonstrates database design and SQL query skills for a Vehicle Rental System. It includes:

- Database schema design
- Entity Relationship Diagram (ERD)
- SQL queries using JOIN, EXISTS, WHERE, GROUP BY, and HAVING

---

## Database Tables

### 1. Users

Stores user information (customers and admins).

| Column  | Description          |
| ------- | -------------------- |
| user_id | Primary Key          |
| name    | User's full name     |
| email   | Unique email address |
| phone   | Phone number         |
| role    | Admin or Customer    |

### 2. Vehicles

Stores vehicle information available for rent.

| Column              | Description                      |
| ------------------- | -------------------------------- |
| vehicle_id          | Primary Key                      |
| name                | Vehicle name                     |
| type                | car / bike / truck               |
| model               | Model year                       |
| registration_number | Unique registration              |
| rental_price        | Price per day                    |
| status              | available / rented / maintenance |

### 3. Bookings

Stores rental booking records.

| Column     | Description                                 |
| ---------- | ------------------------------------------- |
| booking_id | Primary Key                                 |
| user_id    | Foreign Key → Users                         |
| vehicle_id | Foreign Key → Vehicles                      |
| start_date | Rental start date                           |
| end_date   | Rental end date                             |
| status     | pending / confirmed / completed / cancelled |
| total_cost | Total rental cost                           |

---

## ERD Relationships

Users (1) ────────< (M) Bookings (M) >──────── (1) Vehicles

- **One User** can have **Many Bookings**
- **One Vehicle** can have **Many Bookings**
- **Each Booking** connects exactly **One User** to **One Vehicle**

---

## SQL Queries Explanation

### Query 1: JOIN

**Purpose:** Get booking details with customer and vehicle names.

**Concept:** INNER JOIN connects three tables to show combined information.

**Use Case:** Display all bookings with readable names instead of IDs.

---

### Query 2: EXISTS

**Purpose:** Find vehicles that have never been booked.

**Concept:** NOT EXISTS checks if a vehicle has no matching booking records.

**Use Case:** Identify vehicles that may need marketing or promotion.

---

### Query 3: WHERE

**Purpose:** Find available vehicles of a specific type (cars).

**Concept:** WHERE filters data based on conditions.

**Use Case:** Show customers which cars they can rent right now.

---

### Query 4: GROUP BY and HAVING

**Purpose:** Find vehicles with more than 2 bookings.

**Concept:** GROUP BY groups data, COUNT counts bookings, HAVING filters groups.

**Use Case:** Identify most popular vehicles for business analysis.

---

## Files Included

| File          | Description                    |
| ------------- | ------------------------------ |
| `README.md`   | Project documentation          |
| `queries.sql` | All SQL queries with solutions |
| `ERD Link`    | Entity Relationship Diagram    |

---

## How to Run

1. Open MySQL Workbench or any SQL client
2. Copy contents of `queries.sql`
3. Execute the script
4. View results for each query

---

## Sample Data Summary

| Table    | Records |
| -------- | ------- |
| Users    | 3       |
| Vehicles | 4       |
| Bookings | 4       |

---

## Query Results Summary

| Query   | Description               | Output Rows |
| ------- | ------------------------- | ----------- |
| Query 1 | Booking info with names   | 4           |
| Query 2 | Vehicles never booked     | 2           |
| Query 3 | Available cars            | 1           |
| Query 4 | Vehicles with >2 bookings | 1           |

---

## Technologies Used

- MySQL
- SQL (Structured Query Language)

---

## Author

Al Mahmud Badhon

---
