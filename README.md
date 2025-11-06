# 🌿 Spring + Hibernate Project (Unit 3 - Experiment 9)

### 📘 Overview
This project demonstrates **Java Application Development using Spring Framework and Hibernate ORM**.  
It includes three main modules:
1. **Dependency Injection in Spring using Java-based Configuration**
2. **Hibernate CRUD Operations**
3. **Transaction Management using Spring + Hibernate**

---

## 🧩 Technologies Used
- **Java 17 / 21**
- **Spring Framework 6**
- **Hibernate ORM 6**
- **MySQL Database**
- **Eclipse IDE 2025-09**
- **Maven Build Tool**

---

## ⚙️ Project Structure
SpringHibernateProject/
├── src/main/java/com/example/springdi/
│ ├── AppConfig.java
│ ├── Course.java
│ ├── Student.java
│ └── MainDI.java
│
├── src/main/java/com/example/hibernatecrud/
│ ├── StudentEntity.java
│ ├── HibernateUtil.java
│ └── CRUDOperations.java
│
├── src/main/java/com/example/transaction/
│ ├── Account.java
│ ├── AccountDAO.java
│ ├── AccountService.java
│ ├── TransactionMain.java
│ └── AppConfig.java
│
├── hibernate.cfg.xml
├── pom.xml
├── .project
├── .classpath
└── .settings/


---

## 💡 Features Implemented
✅ **Spring Dependency Injection (DI)** using Java-based configuration  
✅ **Hibernate CRUD** – Create, Read, Update, Delete operations on Student table  
✅ **Spring + Hibernate Transaction Management**  
✅ Demonstrates `@Configuration`, `@Bean`, `@Entity`, `@Transactional` annotations  
✅ Database connectivity with MySQL  

---

## 🗄️ Database Information
- **Database Name:** `studentdb2`
- **Tables Created:**
  - `students`
  - `accounts`
- **Hibernate Settings:** `hibernate.hbm2ddl.auto=update`

---

## 🧠 Learning Outcome
- Understand Spring’s **Inversion of Control (IoC)** and **Dependency Injection** concepts  
- Learn how to use **Hibernate ORM** for data persistence  
- Manage transactions using **Spring’s @Transactional** annotation  
- Integrate **Spring** and **Hibernate** for real-world Java Enterprise applications  

---

## 🧰 How to Run the Project
1. Open in **Eclipse IDE**
2. Configure MySQL Database (`studentdb2`)
3. Update username/password in `hibernate.cfg.xml`
4. Run:
   - `MainDI.java` → (For Spring DI Demo)
   - `CRUDOperations.java` → (For Hibernate CRUD)
   - `TransactionMain.java` → (For Transaction Management)

---

## 🖼️ Project Screenshots

### ▶️ Eclipse Project Structure
![Project Structure](https://raw.githubusercontent.com/MadhviSalaria/SpringHibernateProject-Exp-9-Unit-3-/main/screenshots/project-structure.png)

### ▶️ Successful Build
![Build Success](https://raw.githubusercontent.com/MadhviSalaria/SpringHibernateProject-Exp-9-Unit-3-/main/screenshots/build-success.png)

### ▶️ Database Tables in MySQL
![Database Tables](https://raw.githubusercontent.com/MadhviSalaria/SpringHibernateProject-Exp-9-Unit-3-/main/screenshots/database-tables.png)


---

## 🧑‍💻 Author
**Madhvi Salaria**  
📧 Email: *[anub6217@gmail.com]*  
💻 GitHub: [MadhviSalaria](https://github.com/MadhviSalaria)

---

## 🏁 Status
✅ Successfully Implemented and Tested  
📅 Created: *November 2025*  
🧾 Version: *1.0.0*
