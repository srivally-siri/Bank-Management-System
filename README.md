# 🏦 Bank Management System

A desktop-based **Bank Management System** built using **Java Swing**, **JDBC**, and **MySQL**. This application simulates core ATM operations through an interactive graphical user interface, enabling users to perform secure banking transactions such as deposits, withdrawals, balance enquiries, PIN changes, and viewing mini statements.

---

## 📌 Features

- 🔐 Secure User Login Authentication
- 📝 New Account Registration
- 💰 Deposit Money
- 💸 Withdraw Money
- ⚡ Fast Cash Withdrawal
- 📊 Balance Enquiry
- 📄 Mini Statement
- 🔑 PIN Change
- 🖥️ Interactive Java Swing GUI
- 💾 MySQL Database Integration

---

## 🛠️ Tech Stack

- **Language:** Java
- **GUI:** Java Swing (AWT & Swing)
- **Database:** MySQL
- **Connectivity:** JDBC
- **IDE:** Apache NetBeans

---

## 📂 Project Structure

```
Bank-Management-System/
│── src/
│   ├── Login.java
│   ├── SignUpOne.java
│   ├── SignUpTwo.java
│   ├── SignUpThree.java
│   ├── Transactions.java
│   ├── Deposit.java
│   ├── Withdrawl.java
│   ├── FastCash.java
│   ├── BalanceEnquiry.java
│   ├── MiniStatement.java
│   ├── PinChange.java
│   ├── Conn.java
│
├── icons/
├── README.md
```

---

## 🚀 How to Run

1. Clone this repository.

```bash
git clone https://github.com/your-username/Bank-Management-System.git
```

2. Open the project in **Apache NetBeans**.

3. Create the MySQL database.

4. Import the required database tables.

5. Update your database credentials in `Conn.java`.

```java
c = DriverManager.getConnection(
    "jdbc:mysql://localhost:3306/bankmanagementsystem",
    "root",
    "your_password"
);
```

6. Run `Login.java`.

---

## 🗄️ Database

Database Name:

```
bankmanagementsystem
```

Tables Used:

- login
- signup
- signuptwo
- signupthree
- bank

---

## 📸 Screenshots

Add screenshots of:

- Login Page
- Registration Pages
- Transactions Screen
- Deposit
- Withdrawal
- Fast Cash
- Balance Enquiry
- Mini Statement
- PIN Change

---

## 🎯 Learning Outcomes

This project demonstrates practical implementation of:

- Java Swing GUI Development
- Event Handling
- JDBC Connectivity
- MySQL Database Operations
- SQL Queries
- Object-Oriented Programming (OOP)
- CRUD Operations

---

## 🌟 Future Enhancements

- Password Encryption
- Transaction History Export
- Email/SMS Notifications
- User Profile Management
- Admin Dashboard
- Funds Transfer
- Account Statement PDF
- Improved UI Design

---

## 👩‍💻 Author

**Srivally Velpula**

- GitHub: https://github.com/srivally-siri

---

## 📜 License

This project is intended for educational and learning purposes.
