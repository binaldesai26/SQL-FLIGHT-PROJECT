# ✈️ SQL Flight Project

A beginner-to-intermediate SQL project built on a relational airline database.  
It covers schema design, data ingestion, and 8 business-focused analytical queries using **Microsoft SQL Server (T-SQL)**.

---

## 📌 Project Overview

| Item | Detail |
|---|---|
| **Database** | Microsoft SQL Server (T-SQL) |
| **Skill Level** | Beginner → Intermediate |
| **Core Concepts** | DDL, DML, JOINs, CTEs, Window Functions, CASE |
| **Tables** | 5 (Airports, Airlines, Flights, Passengers, Tickets) |
| **Queries** | 8 business questions |

---

## 🗃️ Database Schema

```
Airports ──< Flights >── Airports
                │
            Airlines
                │
            Tickets ──< Passengers
```

| Table | Key Columns |
|---|---|
| `Airports` | AirportID, Name, Location, Country |
| `Airlines` | AirlineID, Name, Country |
| `Flights` | FlightID, Origin, Destination, DepartureTime, ArrivalTime, AirlineID |
| `Passengers` | PassengerID, Name, DOB, FrequentFlyerStatus |
| `Tickets` | TicketID, PassengerID, FlightID, Price |

**5 airports** · **5 airlines** · **16 flights** · **25 passengers** · **54 tickets**

---

## 📊 Business Questions Solved

### Q1 — Busiest Airport by Departures
Find the airport with the most flights taking off.  
`Concept:` Aggregate COUNT + INNER JOIN + TOP 1

### Q2 — Total Tickets Sold per Airline
How many tickets has each airline sold across all its flights?  
`Concept:` Three-table JOIN + GROUP BY

### Q3 — IndiGo Flights with Airport Names
List all flights operated by IndiGo, showing origin and destination airport names.  
`Concept:` Self-JOIN on Airports table (aliased twice)

### Q4 — Top Airline per Airport (Departures)
For every airport, which airline departs from it the most?  
`Concept:` CTE + RANK() window function partitioned by airport

### Q5 — Flight Duration & Category
Show each flight's travel time in hours and label it SHORT / MEDIUM / LONG.  
`Concept:` DATEDIFF + CASE expression

### Q6 — Passenger Flight History
First flight date, last flight date, and total flights per passenger.  
`Concept:` MIN / MAX on DATETIME + FORMAT() for display

### Q7 — Highest-Priced Ticket per Route
For each Origin → Destination route, find the most expensive ticket ever sold.  
`Concept:` CTE + DENSE_RANK() partitioned by route

### Q8 — Top Spender per Frequent Flyer Group
Who spent the most total money within each loyalty tier (Gold, Silver, Platinum, None)?  
`Concept:` SUM aggregate inside CTE + RANK() partitioned by status

---

## 🔑 Key SQL Concepts Used

| Concept | Used In |
|---|---|
| INNER JOIN | Q1, Q2, Q3, Q4, Q5, Q6, Q7, Q8 |
| Self-JOIN (same table, two aliases) | Q3, Q5, Q7 |
| GROUP BY + aggregate functions | Q1, Q2, Q4, Q6, Q8 |
| Common Table Expressions (CTE) | Q4, Q7, Q8 |
| RANK() / DENSE_RANK() | Q4, Q7, Q8 |
| DATEDIFF | Q5 |
| CASE expression | Q5 |
| MIN / MAX + FORMAT | Q6 |
| SUM inside CTE | Q8 |

---

## ⚠️ Common Mistakes Corrected

| Question | Bug | Fix |
|---|---|---|
| Q3 | `WHERE Name = 'INDIGO'` — case mismatch | Changed to `'IndiGo'` to match stored data |
| Q4 | Redundant `DISTINCT` inside a `GROUP BY` CTE | Removed; `GROUP BY` already deduplicates |
| Q5 | `GROUP BY` with no aggregation silently drops rows | Removed `GROUP BY`; added `FlightID` to SELECT |
| Q6 | `MIN(FORMAT(...))` takes string-sort min, not date-sort min | Moved `FORMAT` outside: `FORMAT(MIN(...), ...)` |
| Q7 | Partitioned by Airline + Route instead of Route only | Partition by route columns only for a true per-route result |
| Q8 | Ranked on single ticket `Price` instead of total spend | Used `SUM(Price)` per passenger before ranking |

---

## 🚀 How to Run

1. Open **SQL Server Management Studio (SSMS)** or **Azure Data Studio**.
2. Create a new database:
   ```sql
   CREATE DATABASE FlightDB;
   USE FlightDB;
   ```
3. Open `flight_project.sql` and run the entire script top to bottom.  
   The script is divided into three sections:
   - **Section 1** — Schema creation
   - **Section 2** — Seed data
   - **Section 3** — All 8 analytical queries

---

## 📁 Repository Structure

```
sql-flight-project/
│
└── flight_project.sql   ← Schema + data + all 8 queries (fully commented)
└── README.md            ← This file
```

---

## 👤 Author

**[Your Name]**  
Aspiring Data Analyst | SQL · Excel · Power BI  
[LinkedIn](https://linkedin.com/in/your-profile) · [GitHub](https://github.com/your-username)

---

## 📝 License

This project is open source and available under the [MIT License](LICENSE).
