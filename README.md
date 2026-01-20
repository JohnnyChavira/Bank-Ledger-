# Bank Ledger

## Overview
Bank Ledger is a Java console application that allows users to manage their financial transactions. Users can record deposits and payments, view transaction history, and track account balances with persistent storage.

## Problem
Manual tracking of transactions can be error-prone and time-consuming. Bank Ledger provides an automated solution to record, categorize, and review financial transactions efficiently.

## Solution
- Add deposits and payments with date, time, description, and vendor.
- View ledger with options: all transactions, deposits only, or payments only.
- Persistent storage in a CSV file, automatically created if missing.
- Reverse chronological transaction display.

## Technologies Used
- Java
- Maven
- File I/O (`FileReader`, `FileWriter`, `BufferedReader`)
- Java Collections (`List`, `ArrayList`)
- Java Date/Time API (`LocalDate`, `LocalTime`, `DateTimeFormatter`)

## Features
- Add, update, and categorize transactions
- View all transactions, deposits, or payments
- Automated CSV file management
- Input validation and error handling

## What I Learned
- Object-oriented programming in Java
- Handling file I/O and data persistence
- Working with collections and sorting
- Implementing a console-based interactive system
- Building a practical financial management application
