# Library Management System — IntelliJ IDEA Setup Guide

Follow these steps to open, configure, and run the project in **IntelliJ IDEA**.

---

## 1. Prerequisites (install before opening project)

| Software | Version | Download |
|----------|---------|----------|
| Java JDK | **17** | [Adoptium / Oracle JDK](https://adoptium.net/) |
| IntelliJ IDEA | Community or Ultimate | [jetbrains.com/idea](https://www.jetbrains.com/idea/) |
| MySQL Server | 8.x | [dev.mysql.com](https://dev.mysql.com/downloads/mysql/) |
| Maven | Optional (IDEA has bundled Maven) | [maven.apache.org](https://maven.apache.org/) |

Verify Java in terminal:

```bash
java -version
```

You should see version **17**.

---

## 2. Start MySQL

1. Open **MySQL Workbench** or **Services** (Windows) and start MySQL.
2. Note your **username** (usually `root`) and **password**.

Optional — create database manually:

```sql
CREATE DATABASE library_db;
```

The app can also create it automatically (`createDatabaseIfNotExist=true` in `application.properties`).

---

## 3. Configure database password

1. In IntelliJ, open:
   ```
   src/main/resources/application.properties
   ```
2. Change this line to your MySQL password:

   ```properties
   spring.datasource.password=YOUR_MYSQL_PASSWORD
   ```

3. Save the file (`Ctrl + S`).

---

## 4. Open project in IntelliJ IDEA

1. Open **IntelliJ IDEA**.
2. Click **File → Open**.
3. Select the folder:
   ```
   library-management-system
   ```
   (the folder that contains `pom.xml`).
4. Click **OK**.
5. When asked **Trust Project**, click **Trust**.
6. Wait for **Maven import** to finish (progress bar at bottom).

---

## 5. Enable Lombok in IntelliJ

Lombok removes boilerplate code (getters/setters). Without this step, the project may not compile.

1. **File → Settings** (Windows) or **IntelliJ IDEA → Settings** (Mac).
2. Go to **Plugins**.
3. Search **Lombok**.
4. Install **Lombok** plugin if not installed → **Apply** → restart IDEA if prompted.
5. Go to **Build, Execution, Deployment → Compiler → Annotation Processors**.
6. Check **Enable annotation processing**.
7. Click **Apply** → **OK**.

---

## 6. Set Java 17 for the project

1. **File → Project Structure** (`Ctrl + Alt + Shift + S`).
2. Under **Project**:
   - **SDK**: select **17** (add JDK if missing: **Add SDK → Download JDK**).
   - **Language level**: **17**.
3. Click **OK**.

---

## 7. Run the Spring Boot application

### Method A — Main class (recommended)

1. Open:
   ```
   src/main/java/com/library/management/LibraryManagementSystemApplication.java
   ```
2. Click the **green play** icon next to `public class LibraryManagementSystemApplication`.
3. Choose **Run 'LibraryManagementSystemApplication'**.

### Method B — Maven

1. Open **Maven** tool window (right side).
2. Expand **library-management-system → Lifecycle**.
3. Double-click **spring-boot:run**.

### Success signs

- Console shows: `Started LibraryManagementSystemApplication`
- No red errors about database connection
- App runs on: **http://localhost:8080**

---

## 8. Test APIs (Postman or browser)

- Use **Postman** — see `POSTMAN_SAMPLES.md` in this folder.
- Or use IntelliJ **HTTP Client** (optional).

Example in browser (after creating data):

```
GET http://localhost:8080/api/authors
```

---

## 9. Common problems and fixes

### Error: `Access denied for user 'root'@'localhost'`

- Wrong password in `application.properties`.
- Fix `spring.datasource.password`.

### Error: `Communications link failure` / Cannot connect to MySQL

- MySQL service is not running — start it from Services or Workbench.

### Error: `Unknown database 'library_db'`

- Create database with SQL above, or keep `createDatabaseIfNotExist=true` in the URL.

### Lombok errors (cannot find symbol: getter/setter)

- Install Lombok plugin and enable annotation processing (Step 5).

### Port 8080 already in use

- Change in `application.properties`:
  ```properties
  server.port=8081
  ```

### Maven dependencies not downloading

- **View → Tool Windows → Maven** → click **Reload** (refresh icon).
- Check internet connection.

---

## 10. Project package structure (for viva)

```
com.library.management
├── controller      → REST APIs
├── service         → business interfaces
├── service.impl    → business logic
├── repository      → database access (JPA)
├── entity          → database tables
├── dto             → request/response objects
├── exception       → custom errors + global handler
└── config          → application settings (fine per day)
```

---

## 11. Stop the application

- Click the **red Stop** button in the Run tool window, or press `Ctrl + F2`.

---

You are ready for development, testing, and viva demonstration.
