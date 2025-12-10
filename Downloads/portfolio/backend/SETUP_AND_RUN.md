# Portfolio Backend - Setup and Running Guide

## Prerequisites

- **Java 21 LTS** (already installed on your system)
- **Maven 3.9.x** (already installed)
- **MySQL 8.0+** or H2 (embedded database for development)

---

## Database Setup

### Option 1: MySQL Setup (Recommended for Production)

#### 1. Install MySQL (if not already installed)

```bash
# Using Homebrew on macOS
brew install mysql@8.0
brew services start mysql@8.0

# Or download from: https://dev.mysql.com/downloads/mysql/
```

#### 2. Create the Database

```bash
# Login to MySQL
mysql -u root -p

# Create database and user
CREATE DATABASE portfolio_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'portfolio_user'@'localhost' IDENTIFIED BY 'your_secure_password';
GRANT ALL PRIVILEGES ON portfolio_db.* TO 'portfolio_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

#### 3. Update Application Configuration

Edit `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/portfolio_db
spring.datasource.username=portfolio_user
spring.datasource.password=your_secure_password
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
```

---

### Option 2: H2 Database Setup (Quick Development)

No setup needed! H2 runs in-memory. Just uncomment these lines in `application.properties`:

```properties
# spring.datasource.url=jdbc:h2:mem:testdb
# spring.datasource.driverClassName=org.h2.Driver
# spring.datasource.username=sa
# spring.datasource.password=
```

H2 Console available at: `http://localhost:8080/api/h2-console`

---

## Running the Application

### Method 1: Using Maven (Recommended)

```bash
# Build the project
mvn clean package

# Run the application
mvn spring-boot:run
```

### Method 2: Run JAR File

```bash
# Build
mvn clean package

# Run
java -jar target/portfolio-backend-1.0.0.jar
```

### Method 3: IDE (IntelliJ IDEA/VS Code)

1. Open the project
2. Right-click on the project root → Run Maven build
3. Find the main class in `src/main/java/com/portfolio/`
4. Click the Run button next to the main class

---

## Accessing the Application

- **Base URL**: `http://localhost:8080/api`
- **H2 Console** (if using H2): `http://localhost:8080/api/h2-console`

### API Endpoints (when available)

- Skills: `GET/POST /api/skills`
- Experience: `GET/POST /api/experience`
- Projects: `GET/POST /api/projects`
- Contact: `GET/POST /api/contact`

---

## Project Structure

```
backend/
├── src/main/
│   ├── java/com/portfolio/
│   │   ├── controller/       # REST API endpoints
│   │   ├── service/          # Business logic
│   │   ├── repository/       # Database access
│   │   ├── entity/           # JPA entities
│   │   ├── dto/              # Data transfer objects
│   │   ├── exception/        # Custom exceptions
│   │   └── config/           # Configuration classes
│   └── resources/
│       └── application.properties  # Configuration
├── pom.xml                   # Maven dependencies
└── target/                   # Build output
```

---

## Troubleshooting

### MySQL Connection Error

```
Error: Unable to connect to localhost:3306
```

**Solution**:

- Ensure MySQL is running: `brew services list`
- Check database URL and credentials in `application.properties`
- Verify database exists: `mysql -u root -p -e "SHOW DATABASES;"`

### Port Already in Use

```
Error: Address already in use: bind
```

**Solution**: Change port in `application.properties`:

```properties
server.port=8081
```

### Build Failures

```bash
# Clean and rebuild
mvn clean compile -U

# Clear cache
rm -rf ~/.m2/repository
mvn clean install
```

---

## Database Schema Auto-Creation

The application will automatically create/update tables based on your entity classes:

- `spring.jpa.hibernate.ddl-auto=update` - Creates/updates tables (safe)
- `spring.jpa.hibernate.ddl-auto=create` - Drops and recreates (dev only)
- `spring.jpa.hibernate.ddl-auto=validate` - Validates existing schema (production)

---

## Testing the API

### Using cURL

```bash
# Get all skills
curl http://localhost:8080/api/skills

# Create a skill
curl -X POST http://localhost:8080/api/skills \
  -H "Content-Type: application/json" \
  -d '{"name":"Java","proficiency":"Expert"}'
```

### Using Postman/Insomnia

1. Import the API endpoints
2. Set base URL to `http://localhost:8080/api`
3. Test each endpoint

---

## Next Steps

1. Configure your database connection
2. Run `mvn clean package` to build
3. Start the application with `mvn spring-boot:run`
4. Access the application at `http://localhost:8080/api`
5. Begin developing your portfolio application!

For more help, check the Spring Boot documentation: https://spring.io/projects/spring-boot
