# 🚌 Bus Ticket Booking System (Java + JDBC + MySQL)

A Java console application for booking and managing bus tickets with user login, admin features, and MySQL backend integration.

---

## 🚀 Features
- User Registration & Login
- Book and Cancel Tickets
- Admin Dashboard to Add/View Buses
- JDBC-based MySQL Integration

---

## 🛠 Tech Stack
- Java
- JDBC
- MySQL
- OOPs Concepts

---

## ⚙️ How to Run
1. Clone the repository
2. Set up the MySQL database using `database/database.sql`
3. Open in any Java IDE (like IntelliJ or Eclipse)
4. Run `Main.java`

---

## 🗃️ Database Schema
```sql
-- Sample table
CREATE DATABASE bus_booking;

USE bus_booking;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100) UNIQUE,
    password VARCHAR(100)
);

CREATE TABLE buses (
    bus_id INT AUTO_INCREMENT PRIMARY KEY,
    bus_name VARCHAR(100),
    total_seats INT
);

CREATE TABLE bookings (
    booking_id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    bus_id INT,
    seat_no INT,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (bus_id) REFERENCES buses(bus_id)
);
