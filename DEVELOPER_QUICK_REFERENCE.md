# 🐘 Elephant Alert System - Developer Quick Reference

## 🚀 Quick Start (5 minutes)

### 1. Start Services
```bash
# Terminal 1 - Java Backend
cd elephant-alert-backend
mvn spring-boot:run
# Wait for: Started ElephantAlertBackendApplication

# Terminal 2 - MySQL (if not running)
sudo systemctl start mysql  # Linux
# or use XAMPP/MySQL Workbench GUI

# Terminal 3 - Open Frontend
# Open: C:\path\to\frontend\dashboard.html or http://localhost:8000/dashboard.html
```

### 2. Test Login
```
Email: admin@elephantalert.com
Password: admin123
```

### 3. Verify Everything Works
- ✅ Dashboard loads
- ✅ Login succeeds
- ✅ Can record detections
- ✅ Detections appear in list

---

## 🔌 API Quick Reference

### Base URL
```
Java: http://localhost:8080/api
PHP:  http://localhost/elephant_alert/api.php
```

### Login
```bash
curl -X POST http://localhost:8080/api/users/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@elephantalert.com","password":"admin123"}'
```

### Record Detection
```bash
TOKEN="YOUR_TOKEN_FROM_LOGIN"

curl -X POST http://localhost:8080/api/detections \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "zoneId":"zone1",
    "cameraId":"cam_zone1_01",
    "confidence":0.95,
    "detectedAt":"'$(date -u +%Y-%m-%dT%H:%M:%S)'"
  }'
```

### Get Detections
```bash
curl "http://localhost:8080/api/detections?zone=zone1&hours=24"
```

### Get Statistics
```bash
curl "http://localhost:8080/api/stats/detection?zone=zone1&date=$(date +%Y-%m-%d)"
```

---

## 📁 File Structure Quick Guide

### Backend Source Files
```
elephant-alert-backend/src/main/java/com/elephantalert/backend/
├── entity/
│   ├── User.java                    ← User model with auth
│   ├── DetectionEvent.java          ← Detection records
│   └── AlertCounter.java            ← Daily alerts
├── repository/
│   ├── UserRepository.java          ← User data access
│   ├── DetectionEventRepository.java
│   └── AlertCounterRepository.java
├── service/
│   ├── UserService.java             ← User business logic
│   ├── DetectionService.java
│   └── NotificationService.java
├── controller/
│   ├── UserController.java          ← User REST API
│   ├── DetectionController.java
│   ├── AlertController.java
│   └── HealthController.java
├── dto/
│   ├── LoginRequest.java
│   ├── LoginResponse.java
│   └── UserDetailsResponse.java
└── exception/
    └── GlobalExceptionHandler.java
```

### Configuration
```
elephant-alert-backend/
├── pom.xml                          ← Maven dependencies
├── src/main/resources/
│   └── application.properties       ← Database config
└── database-schema.sql              ← MySQL setup
```

### Frontend & PHP
```
/frontend/
└── dashboard.html                   ← Web UI

/php/
├── Database.php                     ← DB connection
├── User.php                         ← User class
├── DetectionEvent.php               ← Detection class
├── api.php                          ← REST API handler
└── README.md                        ← PHP docs
```

---

## 🗄️ Database Quick Reference

### Sample Queries

**Get all active users:**
```sql
SELECT * FROM users WHERE status = 'ACTIVE';
```

**Get today's detections:**
```sql
SELECT * FROM detection_events WHERE DATE(detected_at) = CURDATE();
```

**Get detections by zone:**
```sql
SELECT * FROM detection_events 
WHERE zone_id = 'zone1' 
ORDER BY detected_at DESC 
LIMIT 100;
```

**Get detection statistics for today:**
```sql
SELECT 
  zone_id,
  COUNT(*) as total,
  AVG(confidence) as avg_confidence,
  SUM(CASE WHEN alert_triggered THEN 1 ELSE 0 END) as alerts
FROM detection_events
WHERE DATE(detected_at) = CURDATE()
GROUP BY zone_id;
```

**Get alert counters:**
```sql
SELECT * FROM alert_counters 
WHERE date = CURDATE() 
ORDER BY count DESC;
```

---

## 🔑 User Roles

| Role | Capabilities |
|------|--------------|
| **ADMIN** | Full access, user management, system config |
| **OPERATOR** | Record detections, view stats, manage own profile |
| **VIEWER** | View-only access to statistics and reports |

---

## 🔐 Password Hashing

### Create a new user with hashed password (SQL)
```sql
-- Use this command to generate hash in terminal:
-- echo -n "password123" | sha256sum
-- Then copy the hash value

INSERT INTO users (
  email, password, first_name, last_name, 
  user_type, status, assigned_zones
) VALUES (
  'newuser@example.com',
  'HASH_VALUE_HERE',  -- Replace with actual hash
  'John',
  'Doe',
  'VIEWER',
  'ACTIVE',
  '[]'
);
```

### Generate hash from command line
```bash
# Linux/Mac
echo -n "password123" | sha256sum

# Windows PowerShell
@("password123" | ConvertTo-SecureString -AsPlainText).GetNetworkCredential().Password | 
  ForEach-Object { [System.Security.Cryptography.HashAlgorithm]::Create('sha256').ComputeHash([System.Text.Encoding]::UTF8.GetBytes($_)) } |
  ForEach-Object { $_.ToString('x2') -join '' }

# Or use online tool: https://www.sha256online.com
```

---

## 🐛 Common Issues & Solutions

### Issue: `Cannot connect to MySQL`
**Solution:**
```bash
# Check MySQL running
sudo systemctl status mysql  # Linux
# On Windows: Check XAMPP, MySQL Workbench

# Test connection
mysql -u root -p -h localhost
# If fails, install/restart MySQL
```

### Issue: `Port 8080 already in use`
**Solution:**
```bash
# Change port in application.properties
server.port=8081

# Or kill process on port 8080
# Linux:
lsof -i :8080
kill -9 <PID>

# Windows PowerShell:
netstat -ano | findstr :8080
taskkill /PID <PID> /F
```

### Issue: `CORS error in frontend`
**Solution:**
Edit UserController.java:
```java
@CrossOrigin(origins = "http://localhost:3000")
```

Or edit api.php:
```php
header('Access-Control-Allow-Origin: http://localhost:3000');
```

### Issue: `PHP API not responding`
**Solution:**
```bash
# Check PHP is working
php -v

# Check extension
php -m | grep pdo_mysql

# Restart Apache
sudo systemctl restart apache2  # Ubuntu
sudo systemctl restart httpd    # CentOS
```

---

## 🧪 Testing Commands

### Test Java Backend
```bash
# Health check
curl http://localhost:8080/api/health

# Get all users (admin only)
curl -H "Authorization: Bearer $TOKEN" \
  http://localhost:8080/api/users/all
```

### Test PHP API
```bash
# Health check
curl http://localhost/elephant_alert/api.php/health

# Login
curl -X POST http://localhost/elephant_alert/api.php/users/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@elephantalert.com","password":"admin123"}'
```

### Test Database
```bash
# Connect to MySQL
mysql -u root -p

# Select database
use elephant_alert;

# Check tables
show tables;

# View users
SELECT email, user_type, status FROM users;

# View recent detections
SELECT zone_id, camera_id, confidence, detected_at 
FROM detection_events 
ORDER BY detected_at DESC 
LIMIT 5;
```

---

## 📝 Code Examples

### Java - Create New User
```java
@Autowired
private UserService userService;

public void createOperator() {
    User user = new User(
        "operator@example.com",
        "password123",  // Will be hashed
        "John",
        "Operator"
    );
    user.setUserType("OPERATOR");
    user.setAssignedZones("[\"zone1\", \"zone2\"]");
    
    User saved = userService.createUser(user);
    System.out.println("Created user: " + saved.getId());
}
```

### Java - Record Detection
```java
@Autowired
private DetectionEventRepository detectionRepo;

public void recordDetection() {
    DetectionEvent event = new DetectionEvent();
    event.setZoneId("zone1");
    event.setCameraId("cam_zone1_01");
    event.setConfidence(0.92);
    event.setDetectedAt(LocalDateTime.now());
    event.setAlertTriggered(true);
    
    detectionRepo.save(event);
}
```

### PHP - User Login
```php
require_once 'User.php';

$user = new User();
$result = $user->login('admin@elephantalert.com', 'admin123');

if ($result['status'] === 'success') {
    echo json_encode($result);
    // Token: $result['token']
}
```

### PHP - Record Detection
```php
require_once 'DetectionEvent.php';

$detection = new DetectionEvent();
$result = $detection->recordDetection([
    'zoneId' => 'zone1',
    'cameraId' => 'cam_zone1_01',
    'confidence' => 0.95,
    'alertTriggered' => true
]);

echo json_encode($result);
```

### JavaScript - API Call
```javascript
async function getDetections() {
    const response = await fetch(
        'http://localhost:8080/api/detections?zone=zone1&hours=24',
        {
            headers: {
                'Authorization': `Bearer ${localStorage.getItem('token')}`
            }
        }
    );
    
    const data = await response.json();
    console.log(data.data);  // Array of detections
}
```

---

## 🚀 Development Workflow

### 1. Make Code Changes
```bash
# Edit files in IDE
# Example: elephant-alert-backend/src/main/java/.../UserService.java
```

### 2. Rebuild
```bash
cd elephant-alert-backend
mvn clean compile

# Or rebuild and run
mvn clean spring-boot:run
```

### 3. Test Changes
```bash
# Use cURL or Postman
curl http://localhost:8080/api/health

# Or use browser console
fetch('http://localhost:8080/api/health').then(r => r.json()).then(console.log)
```

### 4. Check Database
```bash
mysql -u root -p elephant_alert
SELECT * FROM your_table;
```

---

## 📊 Monitoring & Debugging

### Check Application Logs
```bash
# Java logs appear in console
# Check for errors in format: "[ERROR] ..."

# PHP errors (if enabled)
tail -f /var/log/apache2/error.log  # Apache
tail -f /var/log/php-fpm.log        # PHP-FPM
```

### Enable Debug Logging
```properties
# application.properties
logging.level.root=DEBUG
logging.level.com.elephantalert=DEBUG
spring.jpa.show-sql=true
```

### Monitor Database
```sql
-- Check active connections
SHOW PROCESSLIST;

-- Check table sizes
SELECT table_name, ROUND(((data_length + index_length) / 1024 / 1024), 2) 
AS size_in_mb FROM information_schema.tables 
WHERE table_schema = 'elephant_alert';

-- Check indexes
SHOW INDEX FROM users;
```

---

## 🔄 Common Development Tasks

### Add New Detection Field
1. Update `DetectionEvent.java` entity
2. Update database schema (add column)
3. Update `DetectionResponse` DTO
4. Update `DetectionController` endpoint
5. Update PHP `DetectionEvent.php`
6. Test with cURL

### Add New User Permission
1. Update `user_type` enum in `User.java`
2. Create new role in database
3. Update `UserController` authorization
4. Update PHP User class
5. Test authentication flow

### Create New API Endpoint
1. Add method to Service class
2. Add method to Controller
3. Add DTOs for request/response
4. Test with cURL
5. Document in README
6. Implement in PHP if needed

---

## 📚 Additional Resources

| Resource | Link | Purpose |
|----------|------|---------|
| Spring Boot Docs | https://spring.io/projects/spring-boot | Backend framework |
| MySQL Docs | https://dev.mysql.com/doc | Database |
| REST API Best Practices | https://restfulapi.net | API design |
| PHP PDO | https://www.php.net/manual/en/book.pdo.php | Database layer |
| JavaScript Fetch | https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API | Frontend API |

---

## ⚡ Performance Tips

1. **Use Indexes** - Already configured in schema
2. **Pagination** - Use LIMIT/OFFSET for large result sets
3. **Connection Pooling** - HikariCP handles this (Java)
4. **Query Optimization** - Use EXPLAIN to analyze
5. **Caching** - Consider Redis for frequently accessed data
6. **Async Loading** - Use async/await in JavaScript

---

## 🔒 Security Reminders

- ✅ Never commit database passwords
- ✅ Always validate user input
- ✅ Use HTTPS in production
- ✅ Rotate API tokens regularly
- ✅ Use prepared statements
- ✅ Log security events
- ✅ Regular security audits

---

## 📞 Quick Help

**Backend not starting?** → Check MySQL, check port, check Java version  
**API returning 404?** → Check endpoint URL, check backend running  
**Frontend not connecting?** → Check CORS, check API endpoint config  
**Database error?** → Check credentials, check MySQL running, check schema  
**Authentication failing?** → Check user exists, check password hash  

---

## 🎯 Next Steps

1. ✅ Review this quick reference
2. ✅ Start all services (Backend, MySQL, Frontend)
3. ✅ Login with test account
4. ✅ Record a detection event
5. ✅ View statistics
6. ✅ Create new user
7. ✅ Read detailed documentation for customization

---

**Happy Coding! 🐘**

Last Updated: 2026-04-28
