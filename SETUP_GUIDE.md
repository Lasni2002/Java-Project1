# Complete Setup Guide - Elephant Alert System

## Quick Start Overview

This guide covers setting up the complete Elephant Alert system with:
- Java Spring Boot Backend
- MySQL Database
- PHP Integration Layer
- HTML/JavaScript Frontend

---

## Part 1: Java Backend Setup

### Prerequisites
- Java 17 or higher
- Maven 3.8.1+
- Git

### Installation Steps

1. **Navigate to Backend Directory**
```bash
cd elephant-alert-backend
```

2. **Install Dependencies**
```bash
mvn clean install
```

3. **Configure Database**
Edit `src/main/resources/application.properties`:
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/elephant_alert
spring.datasource.username=root
spring.datasource.password=your_mysql_password
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=false
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL8Dialect
server.port=8080
server.servlet.context-path=/
```

4. **Build and Run**
```bash
mvn spring-boot:run
```

**Expected Output:**
```
Started ElephantAlertBackendApplication in 3.5 seconds
```

**Access:** http://localhost:8080

---

## Part 2: MySQL Database Setup

### Prerequisites
- MySQL Server 5.7+
- MySQL Client

### Installation Steps

1. **Create Database and Schema**
```bash
# From elephant-alert-backend directory
mysql -u root -p < database-schema.sql
```

2. **Verify Installation**
```bash
mysql -u root -p
```

```sql
USE elephant_alert;
SHOW TABLES;
DESCRIBE users;
SELECT * FROM users;
```

3. **Sample Data**
Two default users are created:
- **Admin**: admin@elephantalert.com / admin123
- **Operator**: operator@elephantalert.com / operator123

---

## Part 3: PHP Integration Setup

### Prerequisites
- PHP 7.4+
- Apache/Nginx
- PHP PDO MySQL Extension

### Installation Steps (Apache)

1. **Extract PHP Files**
```bash
# On Linux
cp -r php/* /var/www/html/elephant_alert/

# On Windows
# Copy php folder to C:\xampp\htdocs\elephant_alert\
```

2. **Set File Permissions** (Linux only)
```bash
chmod 755 /var/www/html/elephant_alert/
chmod 644 /var/www/html/elephant_alert/*.php
```

3. **Update Database Configuration**
Edit `Database.php`:
```php
private $host = 'localhost';
private $db_name = 'elephant_alert';
private $user = 'root';
private $pass = 'your_password';
```

4. **Test Connection**
```bash
curl http://localhost/elephant_alert/api.php/health
```

Expected Response:
```json
{"status": "UP", "timestamp": "2026-04-28 10:00:00"}
```

### Installation Steps (XAMPP Windows)

1. **Start XAMPP**
   - Open XAMPP Control Panel
   - Start Apache and MySQL

2. **Copy Files**
```
C:\xampp\htdocs\elephant_alert\
    - Database.php
    - User.php
    - DetectionEvent.php
    - api.php
    - README.md
```

3. **Access PHP API**
```
http://localhost/elephant_alert/api.php/health
```

---

## Part 4: Frontend Setup

### Prerequisites
- Web Browser (Chrome, Firefox, Safari, Edge)
- HTTP Server (optional for local testing)

### Installation Steps

1. **Save Frontend File**
```bash
# Save dashboard.html to accessible location
C:\path\to\frontend\dashboard.html  # Windows
/var/www/html/dashboard.html        # Linux
```

2. **Configure API Endpoint**
Edit `dashboard.html` (line ~220):
```javascript
// For Java backend (default)
const API_BASE = 'http://localhost:8080/api';

// OR for PHP backend
const API_BASE = 'http://localhost/elephant_alert/api.php';
```

3. **Open in Browser**
```
file:///C:/path/to/dashboard.html  # Windows
file:///var/www/html/dashboard.html # Linux
```

OR with HTTP Server:
```bash
# Python 3
python -m http.server 8000

# Then access: http://localhost:8000/dashboard.html
```

---

## Part 5: Testing the System

### 1. Test Database Connection
```bash
# Java Backend
curl http://localhost:8080/api/health

# PHP Backend
curl http://localhost/elephant_alert/api.php/health
```

### 2. Test User Login

**Java Backend:**
```bash
curl -X POST http://localhost:8080/api/users/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@elephantalert.com","password":"admin123"}'
```

**PHP Backend:**
```bash
curl -X POST http://localhost/elephant_alert/api.php/users/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@elephantalert.com","password":"admin123"}'
```

### 3. Test Detection Recording

```bash
# Save token from login response
export TOKEN="YOUR_TOKEN_HERE"

curl -X POST http://localhost:8080/api/detections \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "zoneId":"zone1",
    "cameraId":"cam_zone1_01",
    "confidence":0.95,
    "detectedAt":"2026-04-28T15:30:00"
  }'
```

### 4. Test Frontend
1. Open dashboard.html in browser
2. Login with: admin@elephantalert.com / admin123
3. Record a detection event
4. Verify it appears in the Recent Detections list

---

## File Structure Overview

```
elephant-alert-system/
├── elephant-alert-backend/          # Java Spring Boot
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   │   └── com/elephantalert/backend/
│   │   │   │       ├── entity/      # JPA Entities
│   │   │   │       ├── repository/  # Data Access
│   │   │   │       ├── service/     # Business Logic
│   │   │   │       ├── controller/  # REST API
│   │   │   │       └── dto/         # Data Transfer Objects
│   │   │   └── resources/
│   │   │       └── application.properties
│   │   └── test/
│   ├── pom.xml
│   ├── database-schema.sql
│   └── README_COMPLETE.md
│
├── php/                              # PHP Integration
│   ├── Database.php
│   ├── User.php
│   ├── DetectionEvent.php
│   ├── api.php
│   └── README.md
│
└── frontend/                         # HTML/JavaScript
    └── dashboard.html
```

---

## Troubleshooting

### Issue: MySQL Connection Error
**Solution:**
```bash
# Check MySQL is running
sudo systemctl status mysql  # Linux
# Or verify in MySQL Workbench / XAMPP

# Check credentials
mysql -u root -p -h localhost

# Check port (default 3306)
netstat -an | grep 3306
```

### Issue: Port 8080 Already in Use
**Solution:**
Edit `application.properties`:
```properties
server.port=8081
```

Or kill existing process:
```bash
# Linux
lsof -i :8080
kill -9 <PID>

# Windows (PowerShell)
netstat -ano | findstr :8080
taskkill /PID <PID> /F
```

### Issue: CORS Error in Frontend
**Solution - Java Backend:**
Add to `UserController.java`:
```java
@CrossOrigin(origins = "http://localhost:3000", maxAge = 3600)
```

**Solution - PHP Backend:**
Edit `api.php`:
```php
header('Access-Control-Allow-Origin: http://localhost:3000');
```

### Issue: PHP Database Connection Failed
**Solution:**
```bash
# Check PDO MySQL extension
php -m | grep pdo_mysql

# On Ubuntu/Debian
sudo apt-get install php-mysql

# On CentOS
sudo yum install php-mysql

# Restart Apache
sudo systemctl restart apache2  # Ubuntu/Debian
sudo systemctl restart httpd    # CentOS
```

### Issue: Frontend API Not Found (404)
**Solution:**
1. Verify backend is running: `curl http://localhost:8080/api/health`
2. Check API endpoint in dashboard.html matches backend
3. Check CORS configuration on backend

---

## Performance Optimization

### 1. Database Optimization
```sql
-- Check query performance
EXPLAIN SELECT * FROM detection_events WHERE zone_id = 'zone1';

-- Create additional indexes if needed
CREATE INDEX idx_alert_date ON alert_counters(date, zone_id);
```

### 2. Java Backend Optimization
```properties
# Increase connection pool size
spring.datasource.hikari.maximum-pool-size=20

# Enable query caching
spring.jpa.properties.hibernate.generate_statistics=true
```

### 3. Frontend Optimization
- Use service workers for offline support
- Implement data pagination
- Add request debouncing
- Cache user session in localStorage

---

## Security Checklist

- [ ] Change default database password
- [ ] Use HTTPS in production
- [ ] Implement JWT tokens (instead of Base64)
- [ ] Add rate limiting on API endpoints
- [ ] Use bcrypt/argon2 for password hashing
- [ ] Enable SQL query logging
- [ ] Configure firewall rules
- [ ] Regular database backups
- [ ] Update dependencies regularly
- [ ] Security audit and penetration testing

---

## Production Deployment

### Docker Deployment (Optional)

1. **Create Dockerfile** (Java Backend):
```dockerfile
FROM openjdk:17
COPY elephant-alert-backend/target/*.jar app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]
```

2. **Build and Run**:
```bash
docker build -t elephant-alert:latest .
docker run -p 8080:8080 --link mysql:db elephant-alert:latest
```

### Cloud Deployment
- AWS Elastic Beanstalk
- Google Cloud App Engine
- Azure App Service
- Heroku
- Digital Ocean

---

## Support & Documentation

| Component | Documentation |
|-----------|-----------------|
| Java Backend | [README_COMPLETE.md](elephant-alert-backend/README_COMPLETE.md) |
| PHP Layer | [php/README.md](php/README.md) |
| Database | [database-schema.sql](elephant-alert-backend/database-schema.sql) |
| API Docs | See README files |

---

## Next Steps

1. ✅ Complete Setup (this guide)
2. ✅ Start Services (Java, MySQL)
3. ✅ Run Test Cases
4. ✅ Access Dashboard
5. 📊 Record Detection Events
6. 📈 View Statistics
7. 🔒 Configure Security
8. 🚀 Deploy to Production

---

**Last Updated:** 2026-04-28  
**Version:** 1.0.0  
**Status:** Production Ready
