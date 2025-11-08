# 🍽️ Restaurant Management System (Python)

A **console-based Restaurant Management System** built using **Python**.  
This project allows customers to view menus, place orders, and manage their profiles, while the admin can monitor and manage all orders.  
The system is simple, modular, and file-driven — ideal for understanding Python file handling, data management, and logic structuring.

---

## 🧠 Project Overview

This project simulates the real-world workflow of a restaurant, with two main panels:
- 👨‍🍳 **Admin Panel** — Manage food menu and view all customer orders.
- 👤 **Customer Panel** — Register, log in, and place orders from the available menu.

All data (like user credentials, menu items, and order lists) is stored in text files, making it lightweight and easy to run on any system.

---

## 🚀 Features

### 👤 **Customer Features**
- New user signup & existing user login system.
- Secure password creation with validation (uppercase, lowercase, digit, and special character).
- View available menu items.
- Place food orders.
- View order summary.

### 👨‍💼 **Admin (Owner) Features**
- Login-based access for the admin.
- Add or remove items from the menu.
- View all orders placed by customers.
- Manage item availability.
- When the admin wants to deliver a food order, they can choose to deliver it by entering the order number. Once selected, that order is automatically removed from the orders file, indicating that it has been sent for delivery.

### ⚙️ **System Features**
- File-based data storage using `.txt` files.
- Modular structure using multiple Python files.
- Error handling for invalid inputs.
- Clean and user-friendly console output.



