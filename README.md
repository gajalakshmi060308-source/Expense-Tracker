# Finora – Personal Finance Tracker 💰

**Track • Plan • Grow**

## 1. Project Overview

Finora is a Java-based desktop application designed to simplify personal financial management by providing a centralized platform to track income, manage expenses, monitor budgets, and organize financial records.

The application enables users to maintain their financial transactions, categorize spending, monitor savings goals, and review their financial activities through an interactive graphical user interface.

Built using Java Swing for the frontend and MySQL for database management, Finora uses JDBC (Java Database Connectivity) to establish communication between the application and the database.

The platform aims to make personal finance management more organized, accessible, and efficient while helping users develop better financial habits.

## 2. Problem Statement

Managing personal finances can become challenging when income, expenses, budgets, and savings records are maintained separately or tracked manually.

Individuals often find it difficult to monitor their spending habits, maintain transaction histories, control unnecessary expenses, and understand their overall financial position.

As a result, users may face difficulties in:

- Maintaining a centralized record of income and expenses.
- Monitoring monthly spending and budget limits.
- Organizing financial transactions into categories.
- Tracking savings goals and financial targets.
- Reviewing previous financial transactions.
- Understanding income and expense patterns.
- Maintaining personal financial information securely.

**The objective is to develop a desktop-based personal finance management application that centralizes financial records, simplifies transaction management, and helps users monitor their financial activities effectively.**

## 3. Proposed Solution

Finora provides an integrated desktop application that allows users to manage their personal finances through a simple and user-friendly graphical interface.

The application provides dedicated functionalities for recording income, managing expenses, organizing transactions, setting budget limits, monitoring savings goals, and reviewing financial history.

Users can access their financial information through a centralized dashboard and manage their transactions without relying on separate spreadsheets or manual records.

The application uses Java Swing to provide an interactive desktop experience, while MySQL maintains financial information in a structured relational database. JDBC facilitates communication between the application and the database.

### Key Highlights

- Centralized personal finance management.
- User registration and login.
- Income and expense tracking.
- Transaction categorization.
- Monthly budget management.
- Savings goal monitoring.
- Transaction history management.
- Financial reports and spending analysis.
- Profile and account management.
- Database-backed financial record management.

## 4. Functional Requirements

| S.No. | Functional Requirement           | Description                                                                                                                    |
| ----- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| 1     | User Registration                | Allows new users to create personal accounts by providing the required registration information.                               |
| 2     | User Login                       | Provides authentication functionality to allow registered users to access their accounts.                                      |
| 3     | Profile Management               | Enables users to view and maintain their personal information and account details.                                             |
| 4     | Income Management                | Allows users to add, edit, delete, and view their income records.                                                              |
| 5     | Expense Management               | Enables users to record, update, delete, and view their expenses.                                                              |
| 6     | Transaction Categorization       | Organizes income and expenses into categories for easier financial tracking.                                                   |
| 7     | Budget Management                | Allows users to define monthly budget limits and monitor their spending against those limits.                                  |
| 8     | Savings Goal Management          | Enables users to define financial targets and monitor their savings progress.                                                  |
| 9     | Transaction History              | Maintains a record of previous income and expense transactions for future reference.                                           |
| 10    | Financial Dashboard              | Provides a centralized view of important financial information, including income, expenses, and available financial summaries. |
| 11    | Reports and Analysis             | Helps users understand their spending patterns and financial activities through summarized information.                        |
| 12    | Financial Record Management      | Provides database-backed storage and retrieval of users' financial information.                                                |
| 13    | User Authentication and Security | Restricts access to personal financial information through account authentication and secure password handling.                |

## 5. Technology Stack

The technologies used in developing Finora are categorized below.

### Frontend Technologies

| Technology | Purpose                                                                                                                                               |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Java Swing | Used to develop the desktop graphical user interface, including registration forms, login screens, dashboards, and transaction management interfaces. |
| Java AWT   | Supports graphical components, layouts, event handling, and other user interface functionalities.                                                     |

### Backend Technologies

| Technology | Purpose                                                                                                                           |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Java       | Implements application logic, object-oriented programming concepts, transaction management, validation, and financial operations. |
| JDBC       | Establishes communication between the Java application and the MySQL database and executes SQL queries.                           |

### Database Technologies

| Technology      | Purpose                                                                                                                          |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| MySQL           | Relational database used to store user information, income, expenses, budgets, categories, savings goals, and financial records. |
| MySQL Workbench | Used to design, manage, execute SQL queries, and interact with the MySQL database.                                               |

### Development Tools

| Tool               | Purpose                                                                                              |
| ------------------ | ---------------------------------------------------------------------------------------------------- |
| JDK                | Provides the Java development and execution environment required to compile and run the application. |
| Visual Studio Code | Used as the development environment for writing, editing, and executing Java code.                   |
| MySQL Connector/J  | Provides the JDBC driver required for connecting the Java application to MySQL.                      |

### Version Control Tools

| Tool   | Purpose                                                                            |
| ------ | ---------------------------------------------------------------------------------- |
| Git    | Used for source-code version control and tracking project changes.                 |
| GitHub | Used to host the project repository and support collaboration and code management. |

## 6. System Architecture

Finora follows a **three-layer desktop application architecture** consisting of:

1. **Presentation Layer**
2. **Application Logic Layer**
3. **Database Layer**

JDBC acts as the connectivity mechanism between the application logic and the MySQL database.

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/ed5c8fa8-8ca8-4537-90dd-aaae0e3a43ae" />


### Working of the System

1. Users interact with Finora through the Java Swing graphical interface.
2. Users register or log in to access their personal finance management dashboard.
3. The presentation layer collects user inputs and passes them to the application logic layer.
4. The Java application logic performs input validation, authentication, financial calculations, and transaction processing.
5. JDBC establishes a connection between the Java application and the MySQL database using the MySQL Connector/J driver.
6. SQL queries are executed to insert, retrieve, update, and delete financial records.
7. MySQL stores user details and financial information in structured database tables.
8. Retrieved information is processed by the application and displayed through the Swing interface.
9. Users can review their financial records and monitor their financial activities through the dashboard and available management modules.

## 7. Key Benefits

- **Centralized Financial Management:** Maintains income, expenses, budgets, and savings information in one application.
- **Easy Transaction Tracking:** Simplifies the process of recording and reviewing financial transactions.
- **Better Budget Control:** Helps users monitor spending and manage monthly budget limits.
- **Savings Monitoring:** Allows users to define financial targets and track their progress.
- **Organized Financial Records:** Maintains structured transaction histories using a relational database.
- **Financial Awareness:** Helps users understand their spending patterns and financial activities.
- **User-Friendly Interface:** Provides an interactive desktop experience through Java Swing.
- **Reliable Data Management:** Uses MySQL and JDBC for structured storage and retrieval of financial information.

## 8. Future Enhancements

The following features can be considered for future development:

1. **Advanced Financial Analytics:** Introduce interactive charts and graphs to visualize income, expenses, and spending trends.
2. **Recurring Transactions:** Allow users to schedule recurring income and expense entries.
3. **Smart Budget Recommendations:** Provide suggestions for improving spending habits based on transaction history.
4. **Monthly Financial Reports:** Generate downloadable monthly and yearly financial reports.
5. **Expense Notifications:** Notify users when their spending approaches or exceeds their defined budget limits.
6. **Data Export:** Allow users to export their financial records into Excel, CSV, or PDF formats.
7. **Cloud Backup:** Introduce secure cloud-based backup to protect financial records.
8. **Enhanced Financial Insights:** Provide personalized insights to help users improve savings and manage expenses more effectively.

## 9. Conclusion

Finora aims to make personal financial management simpler, more organized, and efficient.

By integrating income tracking, expense management, budgeting, savings goals, transaction history, and financial analysis into a single desktop application, Finora provides users with a centralized platform to manage their financial activities.

The combination of Java Swing, Java application logic, JDBC, and MySQL provides a structured approach to desktop application development and relational database management.

Ultimately, Finora helps users maintain better financial records, monitor their spending habits, and work towards their financial goals.

---

## 10. How to Run the Project

### Prerequisites

Before running Finora, ensure that the following software and tools are installed:

- Java Development Kit (JDK).
- MySQL Server.
- MySQL Workbench.
- MySQL Connector/J JDBC driver.
- Visual Studio Code or another Java-compatible IDE.

### Step 1: Download the Project

Clone the GitHub repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Alternatively, download the project as a ZIP file from GitHub and extract it.

Open the extracted project folder in Visual Studio Code.

### Step 2: Configure MySQL Database

1. Ensure that MySQL Server is installed and running.
2. Open MySQL Workbench and connect to your local MySQL server.
3. Locate the SQL database setup script provided in the project repository.
4. Execute the SQL script to create the required database and tables.

The application uses the following database:

```sql
finora_db
```

The database setup script should be executed before running the application.

### Step 3: Configure Database Credentials

Locate the database connection configuration in the Java project.

Update the MySQL username and password according to your local MySQL configuration.

Example:

```java
String username = "root";
String password = "YOUR_MYSQL_PASSWORD";
```

Replace `YOUR_MYSQL_PASSWORD` with your actual MySQL password.

Ensure that the database connection URL points to the correct database:

```java
jdbc:mysql://localhost:3306/finora_db
```

### Step 4: Configure MySQL Connector/J

Ensure that the MySQL Connector/J JDBC driver is available inside the project's `lib` folder.

Example:

```text
lib/
    mysql-connector-j-26.10.0.jar
```

The JDBC driver is required for establishing communication between Java and MySQL.

### Step 5: Compile the Project

Open the VS Code terminal in the project directory.

Execute the following command:

**For Windows:**

```bash
javac -cp ".;lib\mysql-connector-j-26.10.0.jar" *.java
```

This command compiles the Java source files using the MySQL Connector/J library.

### Step 6: Run the Application

Execute the following command:

```bash
java -cp ".;lib\mysql-connector-j-26.10.0.jar" FinoraHero
```

The Finora desktop application will launch.

Users can access the available features through the graphical interface.

### Troubleshooting

| Issue                  | Possible Solution                                                                                                      |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Access denied for user | Verify the MySQL username and password in the database connection configuration.                                       |
| Unknown database       | Execute the SQL setup script provided in the repository.                                                               |
| JDBC driver not found  | Ensure that the MySQL Connector/J JAR file is present inside the `lib` folder and correctly included in the classpath. |
| Connection failed      | Verify that MySQL Server is running and the JDBC connection URL is correct.                                            |
| Class not found        | Ensure that the Java files have been compiled successfully and the main class name is correct.                         |
| Port connection error  | Verify that MySQL is running on the configured port, usually 3306.                                                     |

---

