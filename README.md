# Two-Factor Authentication Web App (LAMP Stack)

This project demonstrates the setup and deployment of a basic **LAMP stack** web application secured with **Two-Factor Authentication (2FA)**. It is the second part of a three-part practical series focused on securing web applications using multi-factor authentication techniques.

---

## 🔐 Objective

The goal of this lab is to set up a secure web application with database-backed user authentication and 2FA protection using a LAMP environment hosted on a Linux virtual machine.

---

## 🧰 Technologies Used

- **Linux** (Ubuntu)
- **Apache2** (Web Server)
- **MySQL** (Database)
- **PHP** (Server-side scripting)
- **Google Authenticator / TOTP** (2FA Implementation)
- **LAMP Stack**
- **VirtualBox or any hypervisor**

---

## 📋 Lab Tasks

### ✅ Part 1: Setting Up the Database

- Boot into your Linux VM
- Transfer lab files from host machine
- Unzip project files if needed
- Launch MySQL and create the user database and table
- Populate with sample user credentials (optional)
- Confirm DB connection with PHP scripts

### ✅ Part 2: Registration Process Setup

- Configure the registration page to collect username/password and generate a 2FA key
- Display the TOTP QR code using Google Authenticator-compatible libraries
- Store the secret key securely in the database
- Test registration flow and 2FA integration

### ✅ Part 3: Log Discovery & Analysis

- Review application logs related to login attempts, registration, and QR key generation
- Inspect Apache and MySQL logs for error tracing
- Document evidence of correct 2FA integration

---

## 🗂️ Project Structure

