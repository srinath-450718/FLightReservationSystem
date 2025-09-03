# ✈️ Flight Reservation System

A simple **Java-based Flight Reservation System** that allows admins to manage flights and passengers to book tickets.  
This is a console-based project that uses **file handling** to store and manage data.

---

## 📌 Features

### 🔑 Admin
- Login with admin credentials
- Add new flights
- View available flights
- View all bookings

### 🧍 Passenger
- Register as a new passenger
- Login to your account
- View available flights
- Book flights
- View your bookings

---

## 🛠️ Tech Stack
- **Language:** Java (Core Java, OOP)
- **Data Storage:** Text files (`flights.txt`, `bookings.txt`, `passengers.txt`)
- **Concepts Used:**  
  - Object-Oriented Programming (OOP)
  - File Handling (Read/Write)
  - Encapsulation, Inheritance, and Polymorphism

---

## 📂 Project Structure

📦 FlightReservationSystem
┣ 📜 Admin.java # Admin class extending User
┣ 📜 FileUtil.java # File utility class for reading and writing data
┣ 📜 Flight.java # Flight entity with seat booking logic
┣ 📜 Main.java # Entry point for the application
┣ 📜 Passenger.java # Passenger class extending User
┣ 📜 Reservation.java # Reservation class with booking ID logic
┣ 📜 User.java # Base class for Admin and Passenger
┣ 📜 flights.txt # Stores all flight details
┣ 📜 bookings.txt # Stores all booking details
┗ 📜 passengers.txt # Stores all passenger details
