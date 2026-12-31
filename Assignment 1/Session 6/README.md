# Programming in Java – Assignment 1
## Hospital Management System

### Project Overview

This assignment demonstrates the fundamental and advanced concepts of Java programming through a Hospital Management System. It covers object-oriented programming, data representation, control statements, inheritance, polymorphism, abstraction, encapsulation and package management.

The tasks gradually develop from basic problem analysis to an integrated Hospital Management Solution.

---

## Objectives

- Understand Java programming fundamentals and OOP concepts.
- Implement classes, objects and constructors.
- Apply inheritance, polymorphism and abstraction.
- Demonstrate encapsulation and data validation.
- Understand static members and object life cycle.
- Develop appointment scheduling and patient queue management.
- Implement billing and reporting functionalities.

---

## Task Descriptions

### Task 1 – Problem Analysis and Object Identification

Analysed the Hospital Management System and identified its main entities, classes, attributes, operations, inputs and outputs.

**Key Concepts:**
- Problem analysis
- Class identification
- Object relationships
- Business rules
- System requirements

### Task 2 – Data Types and Representation

Demonstrated Java data types, arrays, input validation and numerical representation.

**Key Concepts:**
- Primitive and reference data types
- One-dimensional and jagged arrays
- Type conversion
- BigDecimal
- Integer overflow

**Source File:** `Task2/DataDemo.java`

### Task 3 – Decision and Iteration Logic

Implemented algorithms to find available appointment slots and select patients according to priority.

**Key Concepts:**
- Conditional statements
- for loops
- break and continue
- return statements
- Array traversal

**Source File:** `Task3/LogicDemo.java`

### Task 4 – Classes, Objects and Constructors

Created classes and objects to represent patients, doctors, appointments and bills.

**Key Concepts:**
- Classes and objects
- Constructors
- Constructor overloading
- this() and super()
- Inheritance
- Data validation

**Source File:** `Task4/ClassDemo.java`

### Task 5 – Static Members and Object Life Cycle

Demonstrated the difference between static and instance members and explained object creation and garbage collection eligibility.

**Key Concepts:**
- Static variables and methods
- Instance variables
- Object references
- Object life cycle
- Garbage collection

**Source File:** `Task5/StaticDemo.java`

### Task 6 – Inheritance Hierarchy

Created a patient inheritance hierarchy using an abstract parent class and specialised patient subclasses.

**Key Concepts:**
- Inheritance
- Abstract classes
- Method overriding
- Constructor execution
- super()

**Source File:** `Task6/InheritanceDemo.java`

### Task 7 – Overriding and Polymorphism

Demonstrated method overriding, overloading and runtime polymorphism through patient priority calculations.

**Key Concepts:**
- Method overriding
- Method overloading
- Runtime polymorphism
- @Override annotation
- final methods
- equals() and hashCode()

**Source File:** `Task7/PolymorphismDemo.java`

### Task 8 – Abstraction and Interfaces

Implemented abstraction using an abstract Patient class and Payable and Notifiable interfaces.

**Key Concepts:**
- Abstraction
- Abstract classes
- Interfaces
- Multiple interface implementation
- Default methods

**Source File:** `Task8/AbstractionDemo.java`

### Task 9 – Encapsulation, Packages and Validation

Organised the application into packages and protected object data through access modifiers and validation.

**Key Concepts:**
- Encapsulation
- private, protected and public
- final methods
- Java packages
- Exception handling
- Input validation

**Package Structure:**
- `hms.model`
- `hms.service`
- `hms.app`

### Task 10 – Integrated Hospital Management Solution

Developed an integrated system combining patient registration, appointment scheduling, priority-based queues, billing and reporting.

**Key Features:**
- Patient registration with unique IDs
- Appointment booking and cancellation
- Appointment conflict detection
- Emergency and child patient priority
- Standard and tele-consultation fees
- Senior citizen fee subsidies
- Billing and payment management
- Daily report generation

**Important Classes:**
- `AppointmentScheduler`
- `QueueManager`
- `PriorityPolicy`
- `StandardPriority`
- `ChildPriority`
- `BillingService`
- `ReportService`
- `HospitalApp`
- `HospitalTests`

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Java | Programming language |
| JDK | Compilation and execution |
| Java OOP | Application design |
| BigDecimal | Accurate monetary calculations |
| Java Packages | Code organisation |
| Command Line | Compilation and execution |
| GitHub | Version control and project hosting |

---

## Project Structure

```text
Assignment 1/
│
├── Task 1/
├── Task 2/
│   └── DataDemo.java
│
├── Task 3/
│   └── LogicDemo.java
│
├── Task 4/
│   └── ClassDemo.java
│
├── Task 5/
│   └── StaticDemo.java
│
├── Task 6/
│   └── InheritanceDemo.java
│
├── Task 7/
│   └── PolymorphismDemo.java
│
├── Task 8/
│   └── AbstractionDemo.java
│
├── Task 9/
│   └── hms/
│       ├── model/
│       ├── service/
│       └── app/
│
└── Task 10/
    └── hms/
        ├── model/
        ├── service/
        └── app/
```

---

## Testing and Validation

The application includes test cases for important hospital operations.

| Test Scenario | Expected Result |
|---|---|
| Emergency patient priority | Served first |
| Duplicate patient ID | Rejected |
| Appointment conflict | Rejected |
| Cancelled appointment slot | Available again |
| Invalid patient age | Rejected |
| Double payment | Rejected |
| Tele-consultation fee | Correctly calculated |
| Child patient priority | Higher priority applied |
| Empty queue | Returns null |
| Senior citizen subsidy | Correct discount applied |
| Age 120 | Accepted |

**Task 10 Testing:** All 12 test cases passed.

---

## Sample Execution

The integrated system demonstrates patient registration, queue management and billing.

```text
Token 1: Kumar
Token 2: Anita
Token 3: Meena
Token 4: Ravi

Served Ravi, bill 350.00
Served Meena, bill 350.00
Served Anita, bill 350.00
Served Kumar, bill 350.00

Billed visits: 4, emergencies: 1,
collected: 1050.00, pending: 350.00
```

---

## Learning Outcomes

Through these assignments, the following skills were developed:

1. Understanding Java programming fundamentals.
2. Applying object-oriented programming principles.
3. Designing reusable classes and methods.
4. Implementing inheritance and polymorphism.
5. Using interfaces and abstraction.
6. Protecting data through encapsulation and validation.
7. Organising applications using packages.
8. Developing and testing a practical Java application.

---

## Conclusion

Successfully completed the Java programming assignments from Task 1 to Task 10, covering fundamental programming concepts and advanced object-oriented techniques.

The final task integrates these concepts into a Hospital Management System that demonstrates patient registration, appointment scheduling, priority-based queue management, billing and reporting.

**Course:** Programming in Java  
**Course Code:** CSA 0912

**Repository:** [CSA-0912 – Programming in Java](https://github.com/kishore-kumar-2008/CSA-0912-Programming-in-Java)
