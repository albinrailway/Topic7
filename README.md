# Topic 7 - Practice Exercise: JavaFX + JDBC + PostgreSQL

**CALAMBRO, Alvin Jan L.**
**BSIT 2-2**

---

## Overview

A Student Record Management System built using JavaFX, SceneBuilder, and PostgreSQL. Performs full CRUD operations (Create, Read, Update, Delete) through a GUI connected to a PostgreSQL database via JDBC.

---

## Project Structure

```text
src
└── main
     ├── java
     │    └── com
     │         └── ceems
     │              └── studentmanagementsystem
     │                   ├── Launcher.java
     │                   ├── MainApp.java
     │                   ├── Controller.java
     │                   ├── Student.java
     │                   ├── YearLevel.java
     │                   └── DBConnection.java
     └── resources
          └── com
               └── ceems
                    └── studentmanagementsystem
                         ├── main.fxml
                         └── style.css
```

---

## Database Setup

```sql
CREATE DATABASE studentdb;

CREATE TABLE students (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    course VARCHAR(50),
    year_level VARCHAR(20)
);
```

---

## Input/Output Screenshots

### Add

**Input** — Fill in Name, Course, and Year Level then click Add

![Add Input](images/addinput.png)

**Output** — New record appears in the table

![Add Output](images/addoutput.png)

---

### Update

**Input** — Click a row to populate fields, edit the details, then click Update

![Update Input](images/updateinput.png)

**Output** — Record is updated in the table

![Update Output](images/updateoutput.png)

---

### Delete

**Input** — Click a row to select it, then click Delete

![Delete Input](images/deleteinput.png)

**Output** — Record is removed from the table

![Delete Output](images/deleteouput.png)

---

### Clear

**Input** — Click a row to populate fields, then click Clear

![Clear Input](images/clearinput.png)

**Output** — Fields are reset and selection is cleared

![Clear Output](images/clearoutput.png)