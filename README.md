# R-Buffer Backend

### Secure, Multi-Currency E-Commerce and Digital Product Management Platform

R-Buffer is a backend application designed to power a secure digital commerce platform. It provides the core services needed to manage customer accounts, identity verification, products, wallets, payment requests, and orders through a structured REST API.

The project focuses on security, controlled account access, reliable financial operations, and a foundation that can grow with future requirements.

---

## About the Project

R-Buffer is built to provide a reliable environment where customers can register, submit identity information for verification, manage their wallets, browse available products, and place orders.

Unlike a basic online store, the platform includes an account approval workflow. New customers do not automatically receive full access after registration. Their accounts must first be reviewed and approved by an administrator.

The backend is responsible for enforcing these rules, validating requests, protecting sensitive information, and ensuring that important operations are performed securely.

## Key Features

### Authentication and Account Management
- User registration and login.
- JWT-based authentication.
- Password hashing using BCrypt.
- Role-based access control for customers and administrators.
- Account status management: `PENDING`, `APPROVED`, `REJECTED`, and `SUSPENDED`.
- Restricted access to customer features until account approval.

### Identity Verification
- Support for passport, national identity card, and bank card documents.
- Dedicated identity-upload authentication tokens.
- Encrypted document storage using AES-256-GCM.
- HMAC-SHA-256 document fingerprinting to help identify duplicate submissions.
- Restricted access to identity documents.
- Administrator review and verification workflow.

### Multi-Currency Wallet System
- Separate wallets for supported currencies.
- Wallet balance and transaction history.
- Currency-specific product payments.
- Wallet reservation and release operations.
- Transaction consumption and refund handling.
- Database-level locking to help protect against concurrent spending.

### Product Management
- Product creation and administration.
- Product pricing using real currency values.
- Product currency selection.
- Product information and image management.
- Controlled access to customer product features.

### Payment Request Management
- Customer payment requests.
- Administrator review and approval.
- Payment request status management.
- Integration with the wallet workflow.

### Order Management
- Customer order creation.
- Order approval and rejection workflow.
- Wallet balance reservation during order processing.
- Reserved balance consumption, release, and refund handling.
- Controlled order operations based on account permissions.

### Administration
- User management and account approval.
- Identity document review.
- Product and category management.
- Payment request management.
- Order management.
- Administrative control over platform operations.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Java 21 | Main programming language |
| Spring Boot | Backend application framework |
| Spring Security | Authentication and authorization |
| Spring Data JPA | Database access and persistence |
| Hibernate | ORM |
| PostgreSQL | Production database |
| Maven | Dependency and build management |
| JWT | Token-based authentication |
| BCrypt | Password hashing |
| AES-256-GCM | Identity document encryption |
| HMAC-SHA-256 | Document fingerprinting |

---

## Architecture Overview

The backend follows a layered application structure to keep responsibilities organized and make the codebase easier to maintain.

```text
Client Application
       |
       | HTTP / REST API
       v
Controller Layer
       |
       v
Service Layer
       |
       v
Repository Layer
       |
       v
PostgreSQL Database
```

**Controller Layer**

Receives HTTP requests, validates incoming data, and returns appropriate API responses.

**Service Layer**

Contains the application's business logic, including account approval, identity verification, wallet operations, payment processing, and order management.

**Repository Layer**

Handles database operations through Spring Data JPA and Hibernate.

**Security Layer**

Protects API endpoints, validates authentication tokens, and enforces access permissions.

---

## Account Access Workflow

R-Buffer uses an account approval process to control access to customer functionality.

```text
       User Registration
              |
              v
       PENDING Account
              |
              v
     Administrator Review
              |
       +------+------+
       |      |      |
       v      v      v
   APPROVED REJECTED SUSPENDED
       |
       v
 Customer Dashboard
       |
       v
 Wallets, Products
 and Orders
```

A newly registered user remains in the `PENDING` state until an administrator reviews the account.

Only approved customers are permitted to access protected customer operations.

---

## Multi-Currency Wallet Workflow

R-Buffer uses separate wallets for different currencies instead of relying on a single platform-credit balance.

Each product has an assigned price and currency. When a customer places an order, the backend checks the corresponding wallet and handles the transaction according to the order workflow.

The wallet service supports:

- **Reserve:** Temporarily reserves the required balance.
- **Consume:** Finalizes a previously reserved amount.
- **Release:** Returns reserved funds when an order is rejected or cancelled.
- **Refund:** Handles eligible refunds.

Database transactions and locking mechanisms help maintain balance consistency when multiple operations occur simultaneously.

---

## Security

Security is an important part of the R-Buffer backend design.

The application includes several security mechanisms:

- BCrypt password hashing.
- JWT signature and token validation.
- Separate access and identity-upload token types.
- Role-based authorization.
- Account-status restrictions.
- AES-256-GCM encryption for stored identity documents.
- HMAC-SHA-256 document fingerprinting.
- Private identity-document storage.
- Server-side business-rule validation.
- Transactional wallet operations and database locking.

These mechanisms provide important security foundations. However, security also depends on correct configuration, secret management, deployment practices, and continuous testing.

The presence of a security mechanism should not be interpreted as proof that the application is immune to every attack.

---

## Getting Started

### Prerequisites

Before running the project, make sure you have installed:

- Java 21 or later.
- Maven.
- PostgreSQL.
- Git.

### 1. Clone the Repository

```bash
git clone https://github.com/Mahdi2026-EN/r-buffer-backend.git
```

### 2. Open the Project

```bash
cd r-buffer-backend
```

### 3. Configure the Environment

Configure the required application settings before starting the backend.

These include:

- Database connection details.
- JWT signing secret.
- Identity document encryption settings.
- Administrator configuration.
- Other environment-specific application properties.

**Important:** Never commit real passwords, database credentials, JWT secrets, encryption keys, or other private configuration values to GitHub.

Use environment variables or a secure configuration mechanism for sensitive production settings.

### 4. Create the Database

Create a PostgreSQL database for the application and configure the database connection in your local environment.

Make sure the database user has only the permissions required by the application.

### 5. Build the Project

```bash
mvn clean install
```

### 6. Run the Application

```bash
mvn spring-boot:run
```

The backend will start using the configured application settings.

---

## Running Tests

The project includes automated tests for important application components and business workflows.

To run the complete test suite:

```bash
mvn test
```

To build the project and run its tests:

```bash
mvn clean verify
```

Tests help verify application behavior and reduce the risk of introducing regressions when the codebase changes.

---

## API Overview

The backend exposes REST API endpoints for the main application features.

| Feature | API Base Path |
|---|---|
| Authentication | `/api/auth` |
| Products | `/api/products` |
| Customer Products | `/api/customer/products` |
| Wallets | `/api/wallets` |
| Identity Documents | `/api/identity-documents` |
| Administrator | `/api/admin` |
| Settings | `/api/settings` |

Access permissions depend on the endpoint, authentication status, user role, and account status.

For protected endpoints, a valid access token must be provided according to the application's authentication configuration.

---

## Project Goals

The main goals of R-Buffer are to:

1. Provide a secure and organized digital commerce backend.
2. Protect customer accounts and sensitive identity information.
3. Implement reliable multi-currency wallet operations.
4. Maintain accurate payment and order records.
5. Enforce administrator and customer permissions.
6. Build a maintainable foundation for future development.

---

## Future Improvements

The project can continue evolving through improvements such as:

- Stronger multi-factor authentication.
- Advanced login protection and suspicious-activity monitoring.
- More comprehensive security testing.
- Improved audit logging.
- Automated dependency and vulnerability scanning.
- Additional reporting and administrative tools.
- Enhanced monitoring, backup, and recovery procedures.

---

## Author

**Mahdi Jalali**

GitHub: [@Mahdi2026-EN](https://github.com/Mahdi2026-EN)

---

## License

Please refer to the repository's license information for usage, modification, and distribution terms.

---

<p align="center">
  <strong>R-Buffer Backend</strong><br>
  Built with a focus on security, reliability, and maintainability.
</p>
