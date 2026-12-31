# Task 1 & 2 – Problem Analysis and Data Types

## Aim
To analyse a Hospital Management System, identify its main classes and operations, and demonstrate Java data types, arrays, validation and numerical representation.

## Task 1 – Problem Analysis

### Main Classes

| Class | Responsibility |
|---|---|
| Patient | Stores patient information |
| Doctor | Stores doctor details and fees |
| Appointment | Connects patient and doctor |
| Bill | Stores billing information |
| RegistrationService | Registers patients |
| QueueManager | Manages patient queues |
| BillingService | Creates bills |
| ReportService | Generates reports |

### Inputs
- Patient ID, name and age.
- Doctor ID, name and fee.
- Appointment date and time.
- Payment details.

### Outputs
- Patient token number.
- Appointment details.
- Billing information.
- Daily summary.

### Business Rules
1. Every patient must have a unique ID.
2. Emergency patients receive the highest priority.
3. Duplicate appointments are not allowed.
4. Invalid ages and negative fees are rejected.
5. Payment status must be maintained.

## Task 2 – Data Types and Representation

### Java Data Types Used

| Data | Java Type |
|---|---|
| Patient ID | String |
| Age | int |
| Date | LocalDate |
| Time | LocalTime |
| Token | int |
| Fee | BigDecimal |
| Payment status | boolean |

### Concepts Covered
1. Primitive and reference data types.
2. One-dimensional and jagged arrays.
3. Input validation.
4. Type conversion using `Integer.parseInt()`.
5. Date conversion using `LocalDate.parse()`.
6. Decimal precision using `BigDecimal`.
7. Integer overflow.

### Source File
`Task2/DataDemo.java`

### Compile and Run

```bash
javac -d out *.java
java -cp out DataDemo
```

### Sample Output

```text
Dr. Arun slots=3 waiting=2
Dr. Bala slots=2 waiting=1
date=2027-01-11, age=35
double: 0.30000000000000004
BigDecimal: 0.30
overflow: -2147483648
```

## Result
Successfully analysed the Hospital Management System and demonstrated Java data types, arrays, input validation and numerical representation.
