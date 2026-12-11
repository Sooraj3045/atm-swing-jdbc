# Bank Management System (ATM Swing with JDBC)

Desktop ATM and bank management application built with **Java Swing** and **MySQL** via **JDBC**.
<img width="820" height="522" alt="atm" src="https://github.com/user-attachments/assets/aa29931d-27b6-4d9b-832f-1e30354cbdc1" />
<img width="530" height="299" alt="login" src="https://github.com/user-attachments/assets/d20fa333-6d30-4c16-ab46-7193adaa10c3" />

## Features
- Customer account registration (`Signup.java`, `Signup2.java`, `Signup3.java`)
- Login and main ATM menu (`Login.java`, `main_Class.java`)
- Deposits, withdrawals, and fast cash (`Deposit.java`, `Withdrawl.java`, `FastCash.java`)
- Balance enquiry, mini statement, and PIN change (`BalanceEnquriy.java`, `mini.java`, `Pin.java`)

## Setup & Run
1. Start MySQL and configure database connection details in `src/bank/management/system/Connn.java`.
2. Add the MySQL JDBC connector JAR and JCalendar JAR to your project classpath / Referenced Libraries.
3. Run `Login.java` from your IDE (such as VS Code or IntelliJ IDEA).
