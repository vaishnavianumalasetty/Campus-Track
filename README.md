# 🐾 CampusTrack | Smart Campus Recovery System

A full-stack web application that helps university students recover lost items. It has separate student and admin portals connecting people who lost items with those who found them.

## 👥 Team and My Contribution
Built as a group project. [Original repository](https://github.com/Gayathri-337/LostFound)

**My contribution:**
- Built the login pages.
- Worked on the database for the application.
- Developed the dashboard page.

## 📸 Screenshots
### Student Dashboard
![Student dashboard](screenshots/student-dashboard.png)
### Login
![Login page](screenshots/login.png)
### Search and Claim
![Search and claim page](screenshots/search-claim.png)
### Admin Dashboard
![Admin dashboard](screenshots/admin-dashboard.png)

## 🚀 Features
### 🎓 Student Portal
- **Item reporting:** list found items by category and campus zone.
- **Search and claim:** search found items and submit ownership claims.
- **Messaging:** chat with finders to arrange returns.
- **Dashboard:** track the status of active claims.

### 🛡️ Admin Portal
- **Analytics:** weekly activity and recovery rates using Chart.js.
- **Claim management:** approve or reject claims based on evidence.
- **Inventory control:** create, view, update and delete item records.

## 🛠️ Tech Stack
- **Frontend:** HTML5, CSS3, JavaScript (ES6+), Chart.js
- **Backend:** Java 17, Spring Boot 3, Spring Security (BCrypt)
- **Database:** MySQL
- **API:** REST with JSON

## 📂 Project Structure
```text
src/main/java/com/campus/connect/
├── config/       # Security and CORS
├── controller/   # REST endpoints
├── dto/          # Data transfer objects
├── model/        # JPA entities
├── repository/   # Database access
└── service/      # Business logic
```

## ⚙️ Setup
**Prerequisites:** Java 17, MySQL, IntelliJ IDEA or Eclipse

1. Create the database:
   ```sql
   CREATE DATABASE campustrack_db;
   ```
2. Update `src/main/resources/application.properties`:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/campustrack_db
   spring.datasource.username=YOUR_USERNAME
   spring.datasource.password=YOUR_PASSWORD
   ```
3. Clone the repository:
   ```bash
   git clone https://github.com/vaishnavianumalasetty/CampusTrack.git
   ```
4. Open it in your IDE and run `CampusTrackApplication.java`.
5. Visit `http://localhost:8080/login.html`.

---
© 2026 CampusTrack | Empowering Campus Connections ✅
