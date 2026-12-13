# EMS — Employee Management System

A lightweight, menu-driven **Employee Management System written in C**. EMS provides a simple console interface for registering users, logging in, and managing employee records through basic CRUD operations.

> Built as a C programming project to practise structured programming, functions, arrays, structures, and file handling.

## Project at a Glance

| | |
|---|---|
| Project name | Employee Management System (EMS) |
| Language | C |
| Application type | Console / CLI |
| Employee capacity | Up to 100 records in the current in-memory array |
| Account storage | `users.txt` |
| External dependencies | None |

## What It Does

EMS separates the application into an account-access flow and two role-based menus.

- **HR / Manager:** access the administrative menu to create, edit, remove, find, and list employee records.
- **Employee:** access a read-oriented menu to view the employee list.
- **Guest:** can register, log in, or exit from the main menu.

The interface is intentionally simple: users select numbered options and enter the requested information in the terminal.

## Features

### Account access
- Register with a username or phone number, password, and role.
- Log in using a registered username and password.
- Save account entries to a local text file (`users.txt`).

### Employee records
- **Create:** add an employee with an ID, name, department, job role, and salary.
- **Read:** display all employee records and the total number of employees.
- **Update:** edit an employee's details by entering their ID.
- **Delete:** remove an employee record by ID.
- **Search:** find an employee by ID.

### Role-based menus
- HR and Manager menu: employee management operations.
- Employee menu: view the employee list and log out.

## Application Flow

```text
                 +----------------------+
                 |      Start EMS       |
                 +----------+-----------+
                            |
                 +----------v-----------+
                 |      Main Menu       |
                 | Register / Login /   |
                 |        Exit          |
                 +----------+-----------+
                            |
                       Login
                            |
                 +----------v-----------+
                 |   Credential Check   |
                 +----------+-----------+
                            |
              +-------------+-------------+
              |                           |
       HR / Manager                    Employee
              |                           |
    +---------v----------+      +---------v----------+
    |    Admin Panel     |      |   Employee Panel   |
    | Add                |      | View Employees     |
    | Update             |      | Logout             |
    | Delete             |      +--------------------+
    | Display            |
    | Search             |
    | Logout             |
    +--------------------+
```

## Tech Stack

- **C** — application logic and data structures
- **Standard C library**
  - `stdio.h` — console input/output and file operations
  - `string.h` — string comparison and newline handling
  - `stdlib.h` — general utility library inclusion
- **GCC** — suggested compiler

No database, framework, or third-party package is required.

## Project Structure

```text
employee-management-system-c/
├── EMS.c          # Main application source code
├── users.txt      # Created/appended when users register
└── README.md
```

`users.txt` is runtime data. It is not required to compile the program; the application creates/opens it when a user registers.

## Getting Started

### Prerequisites

Install a C compiler such as GCC.

Check that GCC is available:

```bash
gcc --version
```

### 1. Clone the repository

```bash
git clone https://github.com/hasibul404/Employee-Management-System.git
cd Employee-Management-System
```

Replace `<your-username>` with your GitHub username.

### 2. Compile

```bash
gcc -std=c11 -Wall -Wextra EMS.c -o ems
```

On Windows, you can create an executable with:

```bash
gcc -std=c11 -Wall -Wextra EMS.c -o ems.exe
```

### 3. Run

**Linux / macOS**

```bash
./ems
```

**Windows**

```bash
ems.exe
```

## Using the Application

### Main menu

```text
===== Employee Management System =====
1. Register
2. Login
3. Exit
Enter choice:
```

### Register an account

1. Select `1`.
2. Enter a username or phone number.
3. Enter a password.
4. Enter a role, such as `HR`, `Manager`, or `Employee`.
5. After successful registration, proceed to login.

### Log in

1. Select `2` from the main menu.
2. Enter the username and password.
3. Enter the role selection.
4. The application opens the Admin Panel for `HR` or `Manager`; other role input opens the Employee Panel.

### Admin Panel

```text
===== Admin Panel =====
1. Add Employee
2. Update Employee
3. Delete Employee
4. Display Employees
5. Search Employee
6. Logout
```

For update, delete, and search operations, provide the employee's ID when prompted.

### Employee Panel

```text
===== Employee Panel =====
1. View Employees
2. Logout
```

The Employee Panel currently provides access to the employee list.

## Employee Record Format

The program represents each employee using a C structure:

```c
struct Employee {
    int id;
    char name[50];
    char department[30];
    char jobRole[30];
    float salary;
};
```

The employee records are held in a fixed-size array:

```c
#define MAX 100

struct Employee employees[MAX];
int empcount = 0;
```

This means the current implementation can hold up to 100 employee records during a single program run.

## Data and Persistence

EMS currently handles account data and employee data differently:

| Data | Where it is stored | What happens after closing the program? |
|---|---|---|
| User accounts | `users.txt` | Remain in the text file |
| Employee records | In-memory `employees` array | Are lost |

**Important:** Employee records are not yet written to a file or database. Start-up initializes the employee count to zero, so employee records must be entered again after restarting the application.

## Source Code Modules

The implementation is organized into functions for separate responsibilities:

| Function | Responsibility |
|---|---|
| `design()` | Prints the application title and ASCII banner |
| `RegisterUser()` | Collects registration details and appends an account to `users.txt` |
| `loginUser()` | Checks submitted username and password, then opens a role menu |
| `adminMenu()` | Displays administrative operations |
| `employeeMenu()` | Displays employee-facing options |
| `addEmployee()` | Adds an employee record to the array |
| `updateEmployee()` | Updates a record selected by employee ID |
| `deleteEmployee()` | Deletes a record selected by employee ID |
| `searchEmployee()` | Searches for an employee by ID |
| `displayEmployees()` | Prints all employee records |

## Known Limitations

This is a basic project implementation, not a production HR system. The current source code has the following limitations:

- Employee records exist only in memory and disappear when the application exits.
- The array has a limit of 100 records, but the add function does not check whether it is full.
- The program does not prevent duplicate employee IDs.
- Passwords are stored as plain text in `users.txt`; password hashing is not implemented.
- Login checks the username and password, but does not verify that the role entered at login matches the role saved during registration. The entered role determines which menu is displayed.
- The Employee menu can display the full employee list, including salary information.
- Account fields are read as whitespace-separated values during login, so values containing spaces are not supported reliably.
- Input validation is limited; invalid non-numeric menu or numeric-field input may cause unexpected behavior.

Avoid using real passwords or sensitive employee information with this version.

## Ideas for Future Development

- Persist employee records using file handling or a database such as SQLite.
- Hash passwords and validate account roles against registered roles.
- Add duplicate-ID checks and employee-capacity validation.
- Improve input validation and error handling.
- Add separate permissions for viewing sensitive employee information.
- Add attendance, leave, and payroll modules.
- Add sorting, filtering, and report generation.
- Introduce automated tests and a more polished interface.

## Contributing

Suggestions and improvements are welcome.

1. Fork the repository.
2. Create a feature branch:
   ```bash
   git checkout -b feature/your-feature
   ```
3. Commit your changes:
   ```bash
   git commit -m "Add your feature"
   ```
4. Push the branch and open a Pull Request.

No license has been specified for this project yet. Add a `LICENSE` file before presenting the repository as open source or allowing reuse under specific terms.
