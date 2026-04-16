# Capital Gain/Loss Calculator

A Java application that simulates stock trading transactions using **FIFO (First-In-First-Out)** queues to calculate capital gain or loss.

**Author:** DN MBOYI  
**Student Number:** 222019179  
**Assignment:** Capital Gain/Loss Calculation  
**Course:** CSC03B3 (Data Structures / Java Programming)

---

## Project Description

This program processes a series of **BUY** and **SELL** transactions for shares and computes the total **capital gain (or loss)** using the FIFO method.

### How It Works:
- **BUY** transactions are added to a `buyQueue`
- **SELL** transactions are added to a `sellQueue`
- When calculating gain/loss:
  - Each sell transaction is matched against the oldest (first) buy transactions
  - Gain/Loss per share = Sell Price - Buy Price
  - Partial shares are handled correctly (remaining buy quantity is updated)

---

## Features

- **LinkedQueue<T>** implementation (adapted from Singly Linked List)
- **FIFO** processing of transactions
- Real-time transaction input via console
- Capital gain/loss calculation with proper partial share handling
- Custom `Transaction` class
- Robust queue operations: `enqueue`, `dequeue`, `first`, `size`, `isEmpty`
- Deep clone support in queues

---

## Files Included

- `Main.java` – Main program with menu and transaction processing logic
- `LinkedQueue.java` – Generic Linked Queue implementation
- `SList.java` – Singly Linked List (backing structure for the queue)
- `Transaction.java` – Transaction class (quantity + unit price)
- `IQueue.java` – Queue interface

---

## Technologies Used

- **Java Generics**
- **Singly Linked List** (`SList`)
- **Queue ADT** (`LinkedQueue`)
- **FIFO Principle** for stock matching
- **Object-Oriented Design**
- Console-based user interaction

---

## How to Run

### Compile and Run:
```bash
javac *.java
java Main
