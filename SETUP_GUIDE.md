# ERP Application Setup Guide

## Prerequisites

- Java 17+
- Node.js 18+
- Angular CLI 17+
- MySQL 8.0+
- Maven 3.8+
- Docker & Docker Compose

## Quick Start with Docker Compose

### 1. Clone the Repository
```bash
git clone <your-repo-url>
cd erp-application
```

### 2. Run with Docker Compose
```bash
docker-compose up -d
```

This will:
- Create MySQL database with schema
- Build and run Spring Boot backend on port 8080
- Build and run Angular frontend on port 80

Access the application:
- Frontend: http://localhost
- Backend API: http://localhost:8080/api

### 3. Login Credentials
```
Email: admin@erp.com
Password: admin123
```

## Local Development Setup

### Backend Setup

1. Navigate to backend directory:
```bash
cd backend
```

2. Create MySQL database:
```sql
CREATE DATABASE erp_db;
```

3. Update `src/main/resources/application.yml` with your database credentials:
```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/erp_db
    username: your_username
    password: your_password
```

4. Build and run:
```bash
mvn clean install
mvn spring-boot:run
```

Backend will be available at: `http://localhost:8080/api`

### Frontend Setup

1. Navigate to frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Start development server:
```bash
ng serve
```

Frontend will be available at: `http://localhost:4200`

## API Documentation

### Authentication Endpoints

#### Login
```
POST /api/auth/login
Content-Type: application/json

{
  "email": "admin@erp.com",
  "password": "admin123"
}
```

Response:
```json
{
  "token": "eyJhbGciOiJIUzUxMiJ9...",
  "type": "Bearer",
  "id": 1,
  "email": "admin@erp.com",
  "firstName": "Admin",
  "lastName": "User",
  "role": "ADMIN"
}
```

### Finance Module Endpoints

#### Get All Accounts
```
GET /api/finance/accounts
Authorization: Bearer <token>
```

#### Create Account
```
POST /api/finance/accounts
Authorization: Bearer <token>
Content-Type: application/json

{
  "accountCode": "AC001",
  "accountName": "Cash Account",
  "accountType": "ASSET",
  "balance": 10000.00,
  "description": "Main cash account"
}
```

### HR Module Endpoints

#### Get All Employees
```
GET /api/hr/employees
Authorization: Bearer <token>
```

#### Create Employee
```
POST /api/hr/employees
Authorization: Bearer <token>
Content-Type: application/json

{
  "employeeId": "EMP001",
  "firstName": "John",
  "lastName": "Doe",
  "email": "john@company.com",
  "phoneNumber": "1234567890",
  "dateOfBirth": "1990-01-01",
  "joiningDate": "2023-01-01",
  "status": "ACTIVE",
  "salary": 50000.00,
  "department": "IT",
  "designation": "Developer"
}
```

### Inventory Module Endpoints

#### Get All Products
```
GET /api/inventory/products
Authorization: Bearer <token>
```

#### Create Product
```
POST /api/inventory/products
Authorization: Bearer <token>
Content-Type: application/json

{
  "productCode": "PROD001",
  "productName": "Laptop",
  "description": "Dell Laptop",
  "unitPrice": 1000.00,
  "quantity": 50,
  "category": "Electronics",
  "sku": "DL-LAPTOP-001"
}
```

## Project Structure

```
erp-application/
├── backend/                 # Spring Boot Backend
│   ├── src/
│   ├── pom.xml
│   └── Dockerfile
├── frontend/                # Angular Frontend
│   ├── src/
│   ├── package.json
│   └── Dockerfile
├── database/
│   └── schema.sql
├── docker-compose.yml
└── README.md
```

## Database Seed Data

Default users are created automatically when the database is initialized:

| Email | Password | Role |
|-------|----------|------|
| admin@erp.com | admin123 | ADMIN |
| user@erp.com | admin123 | EMPLOYEE |

## Key Features Implemented

### Backend
- ✅ Spring Boot 3.x with Spring Data JPA
- ✅ JWT Authentication & Security
- ✅ RESTful API endpoints for all modules
- ✅ MySQL database with Flyway migrations
- ✅ Service layer architecture
- ✅ Exception handling

### Frontend
- ✅ Angular 17 with standalone components
- ✅ Bootstrap 5 for UI styling
- ✅ Login/Authentication
- ✅ JWT Token interceptor
- ✅ Route guards
- ✅ Responsive design

### Modules
- ✅ Finance (Accounts, Reports)
- ✅ HR (Employees, Payroll)
- ✅ Inventory (Products, Stock)
- ✅ Procurement (Purchase Orders)
- ✅ Sales (Sales Orders)

## Development Guidelines

### Adding New Features

1. **Backend**
   - Create entity in appropriate package
   - Create repository extending JpaRepository
   - Create service with business logic
   - Create controller with REST endpoints
   - Add tests in test package

2. **Frontend**
   - Create component in modules folder
   - Create service for API communication
   - Add routing in module routes
   - Create templates and styles

### Code Standards

- Use Lombok annotations to reduce boilerplate
- Follow REST naming conventions
- Add proper error handling
- Write meaningful commit messages
- Keep functions small and focused

## Troubleshooting

### Port Already in Use
```bash
# Kill process on port 8080
lsof -ti:8080 | xargs kill -9

# Kill process on port 4200
lsof -ti:4200 | xargs kill -9
```

### MySQL Connection Error
```bash
# Verify MySQL is running
docker ps | grep mysql

# Check MySQL logs
docker logs erp-mysql
```

### Angular Build Errors
```bash
# Clear node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

## Deployment

### Using Docker Compose
```bash
docker-compose up -d
```

### Manual Deployment
1. Build backend: `mvn clean package`
2. Build frontend: `ng build --prod`
3. Deploy JAR and dist folder to production server

## Contributing

1. Create a feature branch: `git checkout -b feature/your-feature`
2. Commit changes: `git commit -am 'Add feature'`
3. Push to branch: `git push origin feature/your-feature`
4. Create Pull Request

## License

This project is licensed under the MIT License.

## Support

For issues and questions, please create an issue in the repository.
