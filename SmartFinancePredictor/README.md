# Smart Finance Predictor

> AI-powered Personal Finance Management System built with Java 21, Spring Boot 3, MySQL, Bootstrap 5, and Chart.js.

---

## 🚀 Features

- **JWT Authentication** — Secure register, login, logout
- **Dashboard** — Financial health score, monthly summary cards, live charts
- **Income Management** — Add, edit, delete, search & filter by category/date
- **Expense Management** — Full CRUD with category breakdown
- **Budget Tracking** — Set monthly limits; real-time overspend / warning alerts via notifications
- **AI Predictions** — 3-Month Simple Moving Average forecasting for next month's cash flow
- **PDF Reports** — Download monthly financial reports as PDF (iText)
- **Notifications** — In-app budget alert system with unread badge

---

## 🏗 Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Java 21, Spring Boot 3, Spring Security, JWT |
| ORM | Spring Data JPA + Hibernate |
| Database | MySQL 8 |
| Frontend | HTML5, Bootstrap 5, Chart.js, Font Awesome |
| Build | Maven |
| Testing | JUnit 5, Spring MockMvc |

---

## 📦 Project Structure

```
SmartFinancePredictor/
├── src/
│   ├── main/
│   │   ├── java/com/smartfinance/
│   │   │   ├── config/          # Security & CORS config
│   │   │   ├── controller/      # REST controllers
│   │   │   ├── dto/             # Request & Response DTOs
│   │   │   ├── entity/          # JPA entities
│   │   │   ├── exception/       # Custom exceptions & global handler
│   │   │   ├── mapper/          # MapStruct entity mappers
│   │   │   ├── repository/      # Spring Data JPA repositories
│   │   │   ├── security/        # JWT utilities & filters
│   │   │   └── service/         # Business logic (interface + impl)
│   │   └── resources/
│   │       ├── static/          # Frontend HTML, CSS, JS
│   │       └── application.properties
│   └── test/                    # Integration tests
├── sql/
│   ├── schema.sql
│   └── seed_data.sql
├── TESTING.md
├── DEPLOYMENT.md
└── pom.xml
```

---

## ⚙️ Quick Start

### 1. Clone and configure
```bash
git clone <repo-url>
cd SmartFinancePredictor
```

Edit `src/main/resources/application.properties`:
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/smart_finance_db
spring.datasource.username=your_mysql_user
spring.datasource.password=your_mysql_password
app.jwt.secret=your_64_char_secret_key_here
```

### 2. Create MySQL database
```sql
CREATE DATABASE smart_finance_db;
```

### 3. Build and run
```bash
mvn clean spring-boot:run
```

### 4. Open in browser
```
http://localhost:8080
```

---

## 🧪 Running Tests
```bash
mvn test
```

---

## 🐳 Docker
See [DEPLOYMENT.md](DEPLOYMENT.md) for full Docker Compose instructions.

---

## 📄 API Overview

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Authenticate & get JWT |
| GET | `/api/dashboard` | Full dashboard data |
| POST | `/api/income` | Add income |
| GET | `/api/income` | List income (paginated) |
| PUT | `/api/income/{id}` | Update income |
| DELETE | `/api/income/{id}` | Delete income |
| POST | `/api/expense` | Add expense |
| GET | `/api/expense` | List expenses (paginated) |
| POST | `/api/budget` | Create budget |
| GET | `/api/budget/current` | Current month budgets |
| POST | `/api/prediction/generate` | Generate AI forecast |
| GET | `/api/prediction/history` | Prediction history |
| GET | `/api/reports/monthly` | Download PDF report |
| GET | `/api/notifications` | All notifications |
| PUT | `/api/notifications/read-all` | Mark all as read |

---

## 👨‍💻 Author

Built as a complete production-ready Full Stack Java application.
