# 🎵 Song Retrieval System

A SQL-based Song Retrieval System that allows users to efficiently store, manage, and retrieve song information from a relational database. The project demonstrates the use of SQL queries, joins, indexing, views, stored procedures, and database design to perform fast and accurate song searches.

---

## 📖 Overview

The Song Retrieval System is designed to manage a music database where users can search and retrieve songs based on different criteria such as song title, artist, album, genre, or release year. The project focuses entirely on SQL and relational database concepts.

---

## ✨ Features

- Search songs by title
- Search songs by artist
- Search songs by album
- Search songs by genre
- Search songs by release year
- Display song details
- Manage song records
- Fast data retrieval using SQL queries

---

## 🛠️ Technology Used

- **SQL**
- Relational Database Management System (MySQL / PostgreSQL / SQL Server)

---

## 📂 Project Structure


Song-Retrieval-System/
│
├── schema.sql
├── tables.sql
├── insert_data.sql
├── queries.sql
├── README.md


---

## 🗄️ Database Schema

The project includes tables such as:

- Songs
- Artists
- Albums
- Genres

Relationships are established using **Primary Keys** and **Foreign Keys** to maintain data integrity.

---

## 🔍 SQL Concepts Used

- SELECT
- WHERE
- ORDER BY
- GROUP BY
- HAVING
- INNER JOIN
- LEFT JOIN
- RIGHT JOIN
- Aggregate Functions
- Subqueries
- Views
- Indexes
- Stored Procedures (if applicable)

---

## 🚀 How to Run

1. Create a database in your SQL server.

2. Import the SQL files:

```sql
SOURCE schema.sql;
SOURCE insert_data.sql;
SOURCE queries.sql;
