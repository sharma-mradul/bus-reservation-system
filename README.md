# Bus Ticket Booking System

This project is a simple console-based bus ticket booking application written in Python. 
The system uses a MySQL database to store information about users, buses and ticket 
bookings. The main idea behind this project was to understand how Python can work with 
a database and how a basic ticket booking system functions internally.

---

## 1. Introduction

The system allows two types of users: a normal user and an administrator. A normal user 
can register, log in, search for buses, check seat availability, book tickets, add money 
to their wallet and cancel bookings. The admin can add new buses, update their details, 
remove buses and view all users and tickets. The project is fully text-based but follows 
a structured flow to make the operations easy to use.

---

## 2. Features

### User Features
- Create account
- Login
- Search buses by route
- View complete bus list
- View seat map
- Book tickets
- Wallet system (add balance and payment)
- View booked tickets
- Cancel tickets (refund added back)
- Ticket saved as text/PDF

### Admin Features
- Add bus
- Update route or ticket price
- Delete bus
- View all buses
- View all users
- View all tickets

---
## 3. Project Structure

main.py             → Main file that runs the system and shows menus login_register.py   → Handles login, registration, wallet and password functions features.py         → All bus and ticket-related operations db_config.py        → Database connection and table creation saved_tickets/      → Folder where all ticket files are saved

Each file handles a different part of the project to keep the code organised.

---

## 4. Technical Details

### How the system works:
1. When the program starts, it connects to MySQL.
2. If the database or tables do not exist, they are created automatically.
3. A default admin account is created the first time the project is run.
4. Users can register or log in from the main menu.
5. After login, the system displays either the user dashboard or the admin dashboard.
6. All operations are saved in the MySQL database using SQL queries.
7. Ticket files are stored in the “saved_tickets” folder.

### Database tables used:
- *users*: stores usernames, passwords, wallet amount and role  
- *buses*: stores bus routes, seat count, available seats and price  
- *tickets*: stores ticket details such as seat number, ticket number, bus id and user id  

---

## 5. Installation and Setup

### Step 1: Install Required Python Libraries
Open VS Code terminal and run:

pip install pymysql pip install cryptography pip install reportlab

### Step 2: Install MySQL Server
Install MySQL and note your root password.

### Step 3: Configure Database in Code
Open db_config.py and update:

DB_USER = "root" DB_PASS = "your_mysql_password"

### Step 4: Run the Program
Inside the project folder, run:

python main.py

The system will create the necessary tables automatically.

---

## 6. How to Use

1. Register a new account or log in.  
2. Users can search buses, book tickets and manage their wallet.  
3. Admins can add, update and delete buses.  
4. Ticket files are saved inside the “saved_tickets” folder.  

---

## 7. Purpose of the Project

The main aim of this project was to understand:
- Python and MySQL connectivity
- How to store and retrieve data
- How authentication systems work
- How to divide code into modules
- How a small real-world booking system functions

---

## 8. Future Enhancements

The system can be extended by adding:
- A graphical interface
- Online payment methods
- Bus tracking
- Email or SMS ticket confirmation
- Discount system

---

## 9. Conclusion

The Bus Ticket Booking System is a simple but complete Python-MySQL project. 
It includes registration, login, booking, cancellation and admin management. 
Even though it is console-based, it covers important backend concepts clearly 
and can be expanded further if required.
