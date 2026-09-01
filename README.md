# Eugene McDermott Library Management System

A comprehensive Java Swing desktop application for managing library operations including borrower registration, book checkout/checkin, fine management, and book search functionality.

## 📑 Table of Contents
- [Project Overview](#project-overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Database Schema](#database-schema)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running the Application](#running-the-application)
- [Building from the Command Line](#building-from-the-command-line)
- [Testing](#testing)
- [Usage Guide](#usage-guide)
- [Business Rules](#business-rules)
- [Troubleshooting](#troubleshooting)
- [Project Structure](#project-structure)

## 📖 Project Overview

The Eugene McDermott Library Management System is a full-featured desktop application built with Java Swing that provides a complete solution for managing library operations. The system handles borrower registration, book inventory management, checkout/checkin processes, fine calculation and payment, and comprehensive book search capabilities.

The application comes pre-loaded with:
- **500+ book records** including classics, contemporary fiction, non-fiction, and academic titles
- **473 borrower records** with realistic Dallas/Richardson area contact information
- **Sample transaction history** demonstrating complete workflow

## ✨ Features

### 1. Borrower Registration
- Register new library patrons with complete information
- Validate SSN, name, address, and phone number
- Auto-generate unique card numbers starting from 1010
- Immediate confirmation of successful registration

### 2. Borrower Details & Book Management
- **View Borrowed Books**: See all currently checked out books for a borrower
- **Checkout Books**: Borrow up to 3 books simultaneously with automatic due date calculation (14 days)
- **Checkin Books**: Return borrowed books with automatic fine calculation
- **Loan History**: Complete transaction history showing all past loans (dates out, due dates, return dates)
- **Fine Calculation**: Automatic calculation at $0.25 per day for overdue books

### 3. Fine Management
- View all outstanding fines for a borrower
- Display fine amounts and payment status
- Process fine payments with database updates
- Track paid vs. unpaid fines

### 4. Book Search & Availability
- **Multi-criteria search**: Search by ISBN, book title, or author name
- **Availability status**: Real-time display of book availability (YES/NO)
- **Direct checkout**: Checkout books directly from search results
- **Comprehensive catalog**: Access to 500+ books across all genres

## 🛠️ Technology Stack

| Component | Technology | Version |
|-----------|-----------|---------|
| Programming Language | Java | JDK 1.8 (Java SE 8) |
| GUI Framework | Java Swing with JavaFX Components | - |
| IDE | NetBeans IDE | 8.2 |
| Database | MySQL | 5.x+ |
| Database Connector | MySQL Connector/J | 5.1.41 |
| Additional Libraries | JavaMail API *(jar present, currently unused by the source)* | 1.5.6 |
| Build System | Apache Ant (NetBeans) | - |

## 🗄️ Database Schema

The system uses a MySQL database named `library` with the following structure:

### Tables

#### 1. **book**
Stores the library's book catalog.

| Column | Type | Constraints | Description |
|--------|------|------------|-------------|
| ISBN | varchar(15) | PRIMARY KEY | Unique book identifier |
| TITLE | varchar(250) | NOT NULL | Book title |
| AVAILABILITY | enum('YES','NO') | DEFAULT 'YES' | Current availability status |

**Sample Data**: 500+ books including "To Kill A Mockingbird", "The Great Gatsby", "Brave New World", etc.

#### 2. **borrower**
Stores library patron information.

| Column | Type | Constraints | Description |
|--------|------|------------|-------------|
| card_no | int(11) | PRIMARY KEY, AUTO_INCREMENT | Unique borrower ID (starts at 1010) |
| ssn | varchar(15) | NOT NULL | Social Security Number |
| first_name | varchar(15) | NOT NULL | Borrower's first name |
| last_name | varchar(15) | NOT NULL | Borrower's last name |
| address | varchar(50) | NOT NULL | Physical address |
| phone | char(15) | NOT NULL | Contact phone number |

**Sample Data**: 473 borrowers with Dallas/Richardson area addresses and phone numbers (214, 469, 972 area codes)

#### 3. **book_authors**
Links books to their authors (supports multiple authors per book).

| Column | Type | Constraints | Description |
|--------|------|------------|-------------|
| ISBN | varchar(15) | PRIMARY KEY, FOREIGN KEY | References book(ISBN) |
| Author_name | char(60) | - | Author's name |
| Author_id | varchar(5) | PRIMARY KEY | Author identifier |

**Relationship**: CASCADE DELETE with book table

#### 4. **book_loans**
Tracks all book checkout transactions.

| Column | Type | Constraints | Description |
|--------|------|------------|-------------|
| Loan_id | int(11) | PRIMARY KEY, AUTO_INCREMENT | Unique loan identifier |
| isbn | varchar(15) | FOREIGN KEY, NOT NULL | References book(ISBN) |
| Card_no | int(11) | FOREIGN KEY, NOT NULL | References borrower(card_no) |
| Date_out | datetime | DEFAULT NULL | Checkout date and time |
| Due_date | datetime | DEFAULT NULL | Expected return date (14 days from checkout) |
| Date_in | datetime | DEFAULT NULL | Actual return date (NULL if not returned) |

**Relationships**: 
- CASCADE DELETE with book(ISBN)
- CASCADE DELETE with borrower(card_no)

#### 5. **fines**
Manages fine calculations and payment tracking.

| Column | Type | Constraints | Description |
|--------|------|------------|-------------|
| Loan_id | int(11) | PRIMARY KEY, FOREIGN KEY | References book_loans(Loan_id) |
| fine_amount | double(4,2) | NOT NULL | Fine amount in dollars |
| paid | enum('YES','NO') | DEFAULT 'NO' | Payment status |

**Relationship**: NO ACTION with book_loans(Loan_id)

### Database Triggers

The system includes automated triggers for maintaining data integrity:

1. **before_book_loans_update**: Pre-processes loan updates
2. **after_book_loans_update_forbooks**: Updates book availability after loan changes
3. **aftercheckin**: Handles post-checkin operations

### Entity Relationship Diagram (ERD)

```
┌─────────────┐         ┌─────────────────┐         ┌──────────────┐
│   borrower  │         │   book_loans    │         │     book     │
├─────────────┤         ├─────────────────┤         ├──────────────┤
│ card_no (PK)│◄───────┤ Card_no (FK)   │────────►│  ISBN (PK)   │
│ ssn         │         │ Loan_id (PK)    │         │  TITLE       │
│ first_name  │         │ isbn (FK)       │         │  AVAILABILITY│
│ last_name   │         │ Date_out        │         └──────────────┘
│ address     │         │ Due_date        │                │
│ phone       │         │ Date_in         │                │
└─────────────┘         └─────────────────┘                │
                                │                           │
                                │                           ▼
                         ┌──────▼───────┐         ┌────────────────┐
                         │    fines     │         │ book_authors   │
                         ├──────────────┤         ├────────────────┤
                         │ Loan_id (FK) │         │ ISBN (FK)      │
                         │ fine_amount  │         │ Author_name    │
                         │ paid         │         │ Author_id (PK) │
                         └──────────────┘         └────────────────┘
```

## 📋 Prerequisites

Before installing the Library Management System, ensure you have the following:

1. **Java Development Kit (JDK)**
   - Officially targeted at: 1.8 (Java SE 8) — `javac.source`/`javac.target` are set to `1.8` in `nbproject/project.properties`
   - Also verified to compile cleanly with a current JDK (tested against **OpenJDK 21**) via plain `javac`, so JDK 8 is not a hard requirement for building the source
   - Download: [Eclipse Temurin](https://adoptium.net/) (any 8+ distribution works) or [Oracle JDK](https://www.oracle.com/java/technologies/downloads/)
   - Verify installation: `java -version` and `javac -version`

2. **MySQL Database Server**
   - Version: 5.x or higher (tested with 5.7)
   - Download: [MySQL Community Server](https://dev.mysql.com/downloads/mysql/)
   - Verify installation: `mysql --version`

3. **NetBeans IDE** (Recommended, optional)
   - Version: 8.2 or higher
   - Download: [Apache NetBeans](https://netbeans.apache.org/download/index.html)
   - Not required — the project also builds from the command line with **Apache Ant** (see [Building from the Command Line](#building-from-the-command-line)), or with plain `javac`/`java` as shown there. Any Java IDE (Eclipse, IntelliJ IDEA) can open the sources too.

4. **Apache Ant** (only if building from the command line without NetBeans)
   - Version: 1.9+ — [Download](https://ant.apache.org/bindownload.cgi)
   - Verify installation: `ant -version`
   - Not needed if you build with NetBeans (bundles its own Ant) or with the plain `javac` commands in this README.

5. **MySQL Connector/J** (Included)
   - Version: 5.1.41 (included in project folder: `LibraryManagementSystem/mysql-connector-java-5.1.41/`, as the compiled driver jar only)
   - No separate download required to build and run today. This driver version is old and carries known CVEs; upgrading it to a current, dependency-managed version is tracked as follow-up work rather than done in this pass.

## 🚀 Installation

### Step 1: Clone or Download the Project

```bash
# Clone the repository
git clone <repository-url>

# Or download and extract the ZIP file to your preferred location
# Example: C:\Projects\ or ~/Projects/
```

### Step 2: Set Up MySQL Database

1. **Start MySQL Server**
   ```bash
   # On Windows (Command Prompt as Administrator)
   net start MySQL80

   # On macOS/Linux
   sudo service mysql start
   # or
   sudo systemctl start mysql
   ```

2. **Log in to MySQL**
   ```bash
   mysql -u root -p
   ```
   Enter your MySQL root password when prompted.

3. **Create the Library Database**
   ```sql
   CREATE DATABASE library;
   USE library;
   ```

4. **Execute SQL Scripts in Order**

   Navigate to the `SQL Scripts` folder and execute the following scripts in order:

   ```sql
   -- From MySQL prompt:
   source /path/to/library-management-system/SQL Scripts/book.sql;
   source /path/to/library-management-system/SQL Scripts/borrower.sql;
   source /path/to/library-management-system/SQL Scripts/book_authors.sql;
   source /path/to/library-management-system/SQL Scripts/book_loans.sql;
   source /path/to/library-management-system/SQL Scripts/fines.sql;
   source /path/to/library-management-system/SQL Scripts/before_book_loans_update.sql;
   source /path/to/library-management-system/SQL Scripts/after_book_loans_update_forbooks.sql;
   source /path/to/library-management-system/SQL Scripts/aftercheckin.sql;
   ```

   **Alternative**: Execute scripts individually using MySQL Workbench or any MySQL client.

5. **Verify Database Setup**
   ```sql
   SHOW TABLES;
   SELECT COUNT(*) FROM book;      -- Should return 500+
   SELECT COUNT(*) FROM borrower;  -- Should return 473
   ```

### Step 3: Verify MySQL Connector

Ensure the MySQL JDBC driver is accessible:
- Location: `mysql-connector-java-5.1.41/mysql-connector-java-5.1.41-bin.jar`
- The project is pre-configured to use this driver

## ⚙️ Configuration

### Database Connection Configuration

The application is pre-configured to connect to MySQL with the following default settings:

```java
Database Host: localhost
Database Name: library
Username: root
Password: mysql
Port: 3306
```

**⚠️ Important**: If your MySQL setup uses different credentials, you must update the connection settings in `MainJFrame.java`:

1. Open `LibraryManagementSystem/src/librarymanagementsystem/MainJFrame.java`

2. Locate the database connection methods and update the password:

   ```java
   // Search for this pattern and update the password
   con = DriverManager.getConnection("jdbc:mysql://localhost/library", "root", "YOUR_PASSWORD_HERE");
   ```

3. Save the file after making changes.

### Additional Configuration Options

- **JavaMail Configuration**: If using email features, configure SMTP settings
- **Port Configuration**: If MySQL runs on a non-default port, update the connection string

## ▶️ Running the Application

### Using NetBeans IDE (Recommended)

1. **Open the Project**
   - Launch NetBeans IDE 8.2
   - Go to `File` → `Open Project`
   - Navigate to `library-management-system/LibraryManagementSystem`
   - Click `Open Project`

2. **Resolve Dependencies** (if prompted)
   - Right-click on the project in the Projects panel
   - Select `Resolve Missing Dependencies`
   - NetBeans will automatically configure the classpath

3. **Build the Project**
   - Right-click on the project
   - Select `Clean and Build` (or press Shift+F11)
   - Wait for the build to complete successfully

4. **Run the Application**
   - Right-click on the project
   - Select `Run` (or press F6)
   - The application window will launch

## 🏗️ Building from the Command Line

The project builds the same way whether or not you use NetBeans. All commands below are run from `LibraryManagementSystem/` (the folder containing `build.xml`), i.e. `cd library-management-system/LibraryManagementSystem` first.

### Option A: Apache Ant (matches what NetBeans runs internally)

This project uses the standard NetBeans-generated Ant build (`nbproject/build-impl.xml`), so all standard NetBeans targets are available:

| Command | What it does |
|---|---|
| `ant clean` | Deletes `build/` and `dist/` |
| `ant compile` | Compiles sources to `build/classes/` |
| `ant jar` | Compiles and packages `dist/LibraryManagementSystem.jar` |
| `ant run` | Builds (if needed) and launches the application |
| `ant test` | Compiles and runs the JUnit tests under `test/` — see [Testing](#testing) |
| `ant javadoc` | Generates API docs into `dist/javadoc/` |
| `ant` (no args) | Runs the `default` target: `test` + `jar` + `javadoc` |

```bash
ant clean jar
java -jar dist/LibraryManagementSystem.jar
```

> **Note:** the project's native-packaging targets (`jfx-build`, `jfxsa-run`, etc., defined in `nbproject/jfx-impl.xml`) are NetBeans/JavaFX-deployment machinery left over from the project template and are not needed to build or run this Swing application — use the plain targets above.

### Option B: Plain `javac` / `java` (no Ant or NetBeans required)

Only the JDBC driver is required on the classpath — the application's single source file (`MainJFrame.java`) uses `java.sql.*` and `javax.swing.*` only. (`activation.jar` and the two `javax.mail*.jar` files in the project folder are unused by the current source — a leftover from an email feature that no longer has any corresponding `.java` file in the repository — so they can be omitted here.)

```bash
mkdir -p build/classes
javac -d build/classes \
  -cp "mysql-connector-java-5.1.41/mysql-connector-java-5.1.41-bin.jar" \
  src/librarymanagementsystem/MainJFrame.java

java -cp "build/classes:mysql-connector-java-5.1.41/mysql-connector-java-5.1.41-bin.jar" \
  librarymanagementsystem.MainJFrame
```

*(On Windows, replace the `:` classpath separators above with `;`.)*

This has been verified to compile cleanly with both JDK 8 (the project's declared target) and a current JDK (tested against OpenJDK 21) — running it still requires a MySQL server with the schema loaded (see [Installation](#installation)) and a graphical display, since this is a Swing desktop app.

## 🧪 Testing

**Current state: there is no automated test suite.** `LibraryManagementSystem/test/` exists only as an empty NetBeans placeholder (a single `readme` file, no test classes), and `ant test` will run successfully but exercise nothing. This is a known gap, not a build issue — see the project's tracked improvement backlog.

### Adding tests

The Ant build already wires up JUnit through the standard NetBeans `test`/`compile-test`/`test-report` targets, so adding coverage doesn't require any build changes:

1. Add JUnit to the project's library classpath (NetBeans: right-click the project → **Properties → Libraries → Test Libraries → Add Library → JUnit**; or by hand, add a JUnit jar and point `javac.test.classpath` at it in `nbproject/project.properties`).
2. Add test classes under `LibraryManagementSystem/test/`, mirroring the `librarymanagementsystem` package used in `src/`.
3. Run them with `ant test` (or `ant test-report` for an HTML report under `build/test/results/`).

Given the application talks directly to MySQL via inline SQL in `MainJFrame.java` rather than through a separable data-access layer, the highest-value first tests are likely to be **schema/trigger tests run against a real (or Testcontainers-provisioned) MySQL instance** — e.g. asserting the `after_book_loans_update_forbooks` trigger flips `book.availability` to `NO`, or that the 3-book borrowing cap in `before_book_loans_update` is enforced — rather than pure unit tests, since there's currently no logic that runs independently of the database.

### Manual verification checklist

Until automated tests exist, this is the practical way to confirm a change hasn't broken anything. After building and starting the app against a freshly-loaded database (see [Installation](#installation)):

- [ ] **Register a new borrower** — confirm a card number starting from 1010 is assigned and the record appears in `SELECT * FROM borrower`.
- [ ] **Search for a book** by ISBN, by title, and by author — confirm each returns matching rows and the correct availability status.
- [ ] **Check out a book** for that borrower — confirm `book.availability` flips to `NO` and a row appears in `book_loans` with a due date 14 days out.
- [ ] **Attempt a 4th concurrent checkout** for the same borrower — confirm it is rejected (see [Business Rules](#business-rules)).
- [ ] **Check in a book past its due date** — confirm `book.availability` flips back to `YES` and a fine row appears in `fines` at $0.25/day overdue.
- [ ] **Pay an outstanding fine** — confirm the `fines.paid` flag updates and the borrower's outstanding-fines view reflects it.

## 📘 Usage Guide

### Tab 1: Registration

**Purpose**: Register new library patrons

1. Enter borrower details:
   - First Name (required)
   - Last Name (required)
   - SSN (required, format: XXX-XX-XXXX)
   - Address (required)
   - Phone Number (required)

2. Click the **Register** button

3. A unique card number will be automatically generated (starting from 1010)

4. Confirmation message will appear upon successful registration

**Example**:
```
First Name: John
Last Name: Doe
SSN: 123-45-6789
Address: 123 Main Street, Dallas, TX 75201
Phone: (214) 555-1234
```

### Tab 2: Borrower Details

**Purpose**: Manage book checkouts, checkins, and view loan history

#### View Borrowed Books
1. Enter the borrower's **Card Number**
2. Click **Show Details**
3. View currently checked out books in the upper table

#### Checkout a Book
1. Select a book from the "My Books" table
2. Click **Checkout** button
3. System validates:
   - Book availability
   - 3-book limit per borrower
4. Due date is automatically set to 14 days from checkout
5. Book availability changes to 'NO'

#### Checkin a Book
1. Select a checked-out book from "My Books" table
2. Click **Checkin** button
3. System automatically:
   - Calculates fine if overdue ($0.25/day)
   - Updates book availability to 'YES'
   - Records return date

#### View Loan History
1. Enter Card Number
2. Click **Show History** button
3. View complete transaction history in the lower table:
   - Loan ID
   - Book ISBN
   - Date Out
   - Due Date
   - Date In (return date)

#### Calculate Fines
1. Select a loan from the history
2. Click **Calculate Fine** button
3. System calculates: `(days overdue) × $0.25`

### Tab 3: Pay Fine

**Purpose**: View and pay outstanding fines

1. Enter borrower's **Card Number**
2. Click **Show Fines** button
3. View table showing:
   - Loan ID
   - Fine Amount
   - Payment Status (YES/NO)
4. Select a fine entry
5. Click **Pay Fine** button
6. System updates payment status to 'YES'

**Fine Calculation Example**:
```
Due Date: March 1, 2024
Return Date: March 10, 2024
Days Overdue: 9 days
Fine: 9 × $0.25 = $2.25
```

### Tab 4: Search

**Purpose**: Find books by various criteria and checkout directly

#### Search for Books
1. Select search criteria:
   - **ISBN**: Exact ISBN match
   - **Book Title**: Partial or full title match
   - **Author Name**: Search by author name

2. Enter search term in the text field

3. Click **Search** button

4. Results display:
   - ISBN
   - Title
   - Author Name
   - Availability (YES/NO)

#### Checkout from Search Results
1. Perform a search
2. Select an available book (Availability = 'YES')
3. Enter your **Card Number**
4. Click **Checkout** button
5. System validates and processes checkout

**Search Examples**:
```
ISBN Search: 9780060194994 → "To Kill A Mockingbird"
Title Search: "Great" → Multiple results including "The Great Gatsby"
Author Search: "Hemingway" → All books by Ernest Hemingway
```

## 📏 Business Rules

### Checkout Rules
- **Maximum Books**: Each borrower can check out up to **3 books** simultaneously
- **Loan Period**: All checkouts have a **14-day** due date
- **Availability**: Only books with `AVAILABILITY = 'YES'` can be checked out
- **Automatic Updates**: Book availability automatically changes to 'NO' upon checkout

### Fine Calculation
- **Daily Rate**: **$0.25 per day** for overdue books
- **Calculation**: Fine = (Return Date - Due Date) × $0.25
- **When Applied**: Fines are calculated automatically during checkin process
- **Payment Status**: Defaults to 'NO' (unpaid) until payment is processed

### Data Validation
- **SSN**: Must be unique and properly formatted
- **Card Number**: Auto-generated, starts at 1010, unique
- **Phone Number**: Must be valid format
- **Address**: Required field, maximum 50 characters
- **Names**: First and last names required, maximum 15 characters each

### Transaction Rules
- **Checkout**: Requires valid card number and available book
- **Checkin**: Updates return date, calculates fines, changes book availability
- **Fine Payment**: Updates payment status without modifying fine amount
- **Concurrent Loans**: System tracks all loans via unique Loan_ID

## 🔧 Troubleshooting

### Common Issues and Solutions

#### Issue 1: "Database Connection Failed"

**Symptoms**: Application fails to launch or displays connection error

**Solutions**:
1. Verify MySQL server is running:
   ```bash
   # Windows
   net start MySQL80
   
   # macOS/Linux
   sudo service mysql status
   ```

2. Check MySQL credentials in `MainJFrame.java`
   - Default username: `root`
   - Default password: `mysql`

3. Verify database exists:
   ```sql
   SHOW DATABASES;
   USE library;
   ```

4. Check MySQL port (default: 3306):
   ```bash
   netstat -an | grep 3306
   ```

#### Issue 2: "ClassNotFoundException: com.mysql.jdbc.Driver"

**Symptoms**: JDBC driver not found error

**Solutions**:
1. Verify MySQL Connector JAR is in project:
   - Location: `mysql-connector-java-5.1.41/mysql-connector-java-5.1.41-bin.jar`

2. In NetBeans:
   - Right-click project → Properties → Libraries
   - Verify MySQL Connector is listed
   - If missing, click "Add JAR/Folder" and add the connector

3. Clean and rebuild project:
   ```
   Clean and Build → Run
   ```

#### Issue 3: "Table 'library.book' doesn't exist"

**Symptoms**: Database tables not found

**Solutions**:
1. Re-execute SQL scripts in correct order (see Installation Step 2)
2. Verify script execution:
   ```sql
   USE library;
   SHOW TABLES;
   ```
3. Check for SQL errors in script output

#### Issue 4: "Cannot checkout book - 3 book limit reached"

**Symptoms**: Unable to checkout additional books

**Solutions**:
1. This is expected behavior - maximum 3 books per borrower
2. Check current loans:
   ```sql
   SELECT * FROM book_loans WHERE Card_no = <card_number> AND Date_in IS NULL;
   ```
3. Checkin existing books before checking out new ones

#### Issue 5: Fine calculation shows $0.00 for overdue book

**Symptoms**: No fine calculated for late return

**Solutions**:
1. Verify return date is after due date
2. Click "Calculate Fine" button after checkin
3. Check fines table:
   ```sql
   SELECT * FROM fines WHERE Loan_id = <loan_id>;
   ```

#### Issue 6: NetBeans Build Errors

**Symptoms**: Build fails with compilation errors

**Solutions**:
1. Verify Java version:
   ```bash
   java -version  # Should be 1.8 or higher
   ```

2. Update project Java platform:
   - Right-click project → Properties → Libraries
   - Set Java Platform to JDK 1.8

3. Clean project cache:
   - Clean and Build (Shift+F11)
   - Delete `build/` and `dist/` folders
   - Rebuild

#### Issue 7: `package com.sun.org.apache.xalan.internal.lib is not visible` on JDK 9+

**Symptoms**: Compiling with a JDK newer than 8 fails with this exact error pointing at an import near the top of `MainJFrame.java`.

**Cause**: an unused static import of an internal JDK class that the Java Platform Module System stopped exporting in JDK 9. It was never actually called anywhere in the file.

**Solution**: already fixed in the current source (the dead import was removed) — pull the latest `main`/branch. If you still hit this on an older checkout, delete the `import static com.sun.org.apache.xalan.internal.lib.ExsltDatetime.date;` line; nothing else in the file references it.

### Database Connection Troubleshooting

**Test MySQL Connection**:
```bash
mysql -u root -p -h localhost library
```

**Verify User Permissions**:
```sql
SHOW GRANTS FOR 'root'@'localhost';
GRANT ALL PRIVILEGES ON library.* TO 'root'@'localhost';
FLUSH PRIVILEGES;
```

### Getting Help

If issues persist:
1. Check NetBeans output window for detailed error messages
2. Review MySQL error log: `mysql-error.log`
3. Verify all SQL scripts executed successfully
4. Ensure Java and MySQL versions meet minimum requirements

## 📁 Project Structure

```
library-management-system/
│
├── README.md                          # This file
│
├── LibraryManagementSystem/          # Main application directory
│   ├── build/                        # Compiled classes (generated)
│   ├── dist/                         # Distributable JAR file (generated)
│   ├── nbproject/                    # NetBeans project configuration
│   │   ├── build-impl.xml
│   │   ├── project.properties        # Build configuration
│   │   └── project.xml
│   ├── src/                          # Source code
│   │   └── librarymanagementsystem/
│   │       ├── MainJFrame.java       # Main application window (1175 lines)
│   │       ├── MainJFrame.form       # NetBeans GUI form
│   │       └── LibraryManagementSystem.java  # Application entry point
│   ├── build.xml                     # Ant build script
│   ├── manifest.mf                   # JAR manifest file
│   ├── activation.jar                # JavaMail activation
│   ├── javax.mail-api-1.5.6.jar     # JavaMail API
│   └── javax.mail.jar                # JavaMail implementation
│
├── mysql-connector-java-5.1.41/      # MySQL JDBC driver
│   ├── mysql-connector-java-5.1.41-bin.jar  # Required driver JAR
│   ├── build.xml
│   ├── CHANGES
│   ├── COPYING
│   ├── README
│   └── docs/                         # Driver documentation
│
└── SQL Scripts/                       # Database setup scripts
    ├── book.sql                      # Book catalog (500+ records)
    ├── borrower.sql                  # Borrower information (473 records)
    ├── book_authors.sql              # Book-author relationships
    ├── book_loans.sql                # Loan transactions (sample data)
    ├── fines.sql                     # Fine records
    ├── before_book_loans_update.sql  # Trigger: Pre-loan update
    ├── after_book_loans_update_forbooks.sql  # Trigger: Update book availability
    ├── aftercheckin.sql              # Trigger: Post-checkin operations
    └── README.txt
```

### Key Files Description

- **MainJFrame.java**: Core application logic containing all GUI components and database operations
- **project.properties**: Build configuration including classpath, libraries, and Java version settings
- **book.sql**: Complete book catalog with ISBN, titles, and availability status
- **borrower.sql**: Library patron database with contact information
- **book_loans.sql**: Checkout/checkin transaction history with dates and relationships
- **MySQL Connector JAR**: JDBC driver enabling Java-MySQL communication

### Generated Directories

The following directories are created during build process:
- `build/`: Compiled `.class` files
- `dist/`: Deployable JAR file (`LibraryManagementSystem.jar`)
- `nbproject/private/`: User-specific NetBeans settings (gitignored)

---

## 📄 License

This project is provided as-is for educational purposes.

## 👨‍💻 Developer

Developed by: Mohanakrishna

## 📞 Support

For issues, questions, or contributions, please refer to the project repository or contact the development team.

---

**Last Updated**: 2024
**Application Version**: 1.0
**NetBeans IDE**: 8.2
**Java Version**: 1.8 (JDK 8)
**MySQL Version**: 5.x+
