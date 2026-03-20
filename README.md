# StockExchangeWebApp

StockExchangeWebApp is a Java-based stock exchange simulator built as an Object-Oriented Programming project. It provides a simplified environment to understand how stock exchanges work, including order handling, account management, portfolio updates, and backend-frontend interaction through HTTP APIs.

The project was developed to help learners understand the basics of trading systems, order matching, validation, and system design in a simpler and more practical way.

## Problem Statement

Real stock exchanges are complex systems, making them difficult to study directly. This project aims to provide a mini stock exchange simulator that demonstrates the core ideas of trading, account handling, and exchange operations in an educational and structured way. :contentReference[oaicite:2]{index=2}

## Objectives

- Design and implement a Java-based stock exchange simulation using OOP principles
- Demonstrate concepts like encapsulation, abstraction, composition, and interfaces
- Implement exception handling for invalid trades, insufficient funds, and price-related issues
- Build a backend system that processes buy, sell, and portfolio requests
- Connect backend and frontend through HTTP APIs
- Use the project as a learning tool for both Java programming and basic finance concepts :contentReference[oaicite:3]{index=3}

## Features

- Buy stocks
- Sell stocks
- View portfolio
- Maintain account cash balance
- Track holdings
- Store trade history
- Simple backend HTTP server
- Frontend dashboard with graphs and trading panel
- Clean UI for interaction with the simulator :contentReference[oaicite:4]{index=4} :contentReference[oaicite:5]{index=5}

## Tech Stack

- Java
- HTML
- CSS
- JavaScript
- HTTP Server
- OOP Concepts
- Exception Handling
- File Handling

## OOP Concepts Used

### Classes
- Account
- Trade
- StockExchange
- WebServer
- BuyHandler
- SellHandler
- PortfolioHandler
- Util :contentReference[oaicite:6]{index=6}

### Encapsulation
Important fields like cash balance, holdings, and trade history are kept private and accessed using methods. :contentReference[oaicite:7]{index=7}

### Abstraction
The `StockExchange` class abstracts the main business logic such as:
- buying stocks
- selling stocks
- price lookup
- portfolio formatting :contentReference[oaicite:8]{index=8}

### Composition
- An `Account` contains multiple `Trade` objects
- The `StockExchange` contains multiple accounts :contentReference[oaicite:9]{index=9}

### Polymorphism
HTTP handler classes implement `HttpHandler`, showing practical use of interface-based design. :contentReference[oaicite:10]{index=10}

## Core Modules

### 1. Trade Class
Represents a single buy or sell transaction.

**Attributes**
- stockSymbol
- quantity
- price
- type
- timestamp

**Key Method**
- `toString()` for formatting trade details :contentReference[oaicite:11]{index=11}

### 2. Account Class
Stores user account details, available cash, holdings, and trade history.

**Attributes**
- id
- name
- cashBalance
- holdings
- tradeHistory

**Key Methods**
- `buy(symbol, qty, price)`
- `sell(symbol, qty, price)`
- `portfolio()` :contentReference[oaicite:12]{index=12}

### 3. StockExchange Class
Acts as the central business logic layer for prices, accounts, and trade execution.

**Key Methods**
- `getAccount(id)`
- `getPrice(symbol)`
- `buy(id, symbol, qty)`
- `sell(id, symbol, qty)`
- `portfolio(id)` :contentReference[oaicite:13]{index=13}

### 4. WebServer Class
Creates and runs the backend HTTP server on port 8080 and registers routes for buy, sell, and portfolio operations. :contentReference[oaicite:14]{index=14}

### 5. Handler Classes
- `BuyHandler`
- `SellHandler`
- `PortfolioHandler`

These handlers receive requests, process query parameters, call stock exchange methods, and return responses to the frontend. :contentReference[oaicite:15]{index=15}

## Workflow

1. The frontend sends a request like `/buy`, `/sell`, or `/portfolio`
2. The `WebServer` receives the request
3. The corresponding handler processes query parameters
4. The handler calls methods of `StockExchange`
5. `StockExchange` validates the request and performs business logic
6. `Account` updates cash balance, holdings, and trade history
7. A response is returned to the frontend and displayed to the user :contentReference[oaicite:16]{index=16}

## Expected Outcome

This project demonstrates:
- Java OOP principles in practice
- backend and frontend integration
- a working stock exchange simulator
- an educational model for understanding trading systems :contentReference[oaicite:17]{index=17}

## Future Improvements

- Persistent storage using JSON, text files, MySQL, or SQLite
- User authentication system
- Real market API integration
- Real-time WebSocket updates
- Better UI components
- More trading features like limit orders, stop-loss, P&L, and risk analysis
- Mobile responsive design :contentReference[oaicite:18]{index=18}

## Conclusion

This project successfully demonstrates the use of Object-Oriented Programming in building a stock exchange simulator with a Java backend and a modern frontend dashboard. It serves as a strong academic project and also provides scope for future improvements toward a more advanced trading platform. :contentReference[oaicite:19]{index=19}

## Author

Developed as part of BTech Semester-3 OOPS (Java) Project work at JIIT Noida. :contentReference[oaicite:20]{index=20}
