# Task 9 & 10 – Encapsulation and Integrated Hospital Management System

## Aim
To demonstrate encapsulation, packages, access modifiers, validation and develop an integrated Hospital Management System using Java OOP concepts.

# Task 9 – Encapsulation, Packages and Validation

## Concepts Covered

### 1. Encapsulation
- All data fields are declared `private`.
- Data is accessed through public methods.
- Validation is performed before updating object values.

### 2. Access Modifiers

| Member | Modifier | Purpose |
|---|---|---|
| All fields | private | Protects object data |
| Patient constructor | protected | Allows subclasses to call it |
| getId() | public final | Readable but not overridable |
| setAge(), setFee(), markPaid() | public | Controlled updates |
| Service methods | public | Accessible from other packages |

### 3. Packages
- `hms.model` – Contains model classes.
- `hms.service` – Contains service classes.
- `hms.app` – Contains application and demonstration classes.

### 4. Validation
The program rejects:
- Invalid patient age.
- Blank patient ID or name.
- Negative doctor fees.
- Duplicate patient registration.
- Double payment.

## Task 9 Source Files

- `hms/model/Patient.java`
- `hms/model/WalkInPatient.java`
- `hms/model/AppointmentPatient.java`
- `hms/model/EmergencyPatient.java`
- `hms/model/Doctor.java`
- `hms/model/Bill.java`
- `hms/service/FeePolicy.java`
- `hms/service/StandardFee.java`
- `hms/service/BillingService.java`
- `hms/service/RegistrationService.java`
- `hms/app/ValidationDemo.java`

## Compile and Run – Task 9

```bash
javac -d out hms/model/*.java hms/service/*.java hms/app/*.java
java -cp out hms.app.ValidationDemo
```

## Sample Output – Task 9

```text
Invalid age: rejected (Invalid age: 150)
Blank ID: rejected (Blank ID or name)
Negative fee: rejected (Invalid fee)
Duplicate ID: rejected (Duplicate ID: P0001)
Age unchanged: 35
```

---

# Task 10 – Integrated Hospital Management Solution

## Aim
To develop an integrated Hospital Management System that manages patient registration, appointments, queues, billing and daily reports.

## Package Overview

| Package | Responsibility |
|---|---|
| hms.model | Data and validation rules |
| hms.service | Scheduling, queue, billing and reports |
| hms.app | Application demonstration and tests |

## Main Features

1. Patient registration with unique IDs.
2. Appointment booking and cancellation.
3. Detection of appointment conflicts.
4. Priority-based patient queue management.
5. Emergency patient priority.
6. Child priority using ChildPriority.
7. Standard consultation fee calculation.
8. Tele-consultation fee calculation.
9. Subsidised fees for eligible senior citizens.
10. Bill creation and payment management.
11. Daily report generation.

## Important Java Concepts

- Classes and Objects
- Inheritance
- Abstract Classes
- Interfaces
- Encapsulation
- Method Overriding
- Composition
- Packages
- Exception Handling
- BigDecimal
- Priority Policies
- Fee Policies

## Task 10 Source Files

### Model Package
- `Appointment.java`
- `Patient.java`
- `WalkInPatient.java`
- `AppointmentPatient.java`
- `EmergencyPatient.java`
- `Doctor.java`
- `Bill.java`

### Service Package
- `AppointmentScheduler.java`
- `PriorityPolicy.java`
- `StandardPriority.java`
- `ChildPriority.java`
- `QueueManager.java`
- `ReportService.java`
- `TeleConsultationFee.java`
- `SubsidisedFee.java`
- `FeePolicy.java`
- `StandardFee.java`
- `BillingService.java`
- `RegistrationService.java`

### Application Package
- `HospitalApp.java`
- `HospitalTests.java`

## Compile and Run – Task 10

```bash
javac -d out hms/model/*.java hms/service/*.java hms/app/*.java
```

Run the main application:

```bash
java -cp out hms.app.HospitalApp
```

Run the test program:

```bash
java -cp out hms.app.HospitalTests
```

## Sample Input

| Token | Patient | Age | Type |
|---|---|---:|---|
| 1 | Kumar | 35 | Walk-in |
| 2 | Anita | 30 | Appointment |
| 3 | Meena | 67 | Walk-in |
| 4 | Ravi | 42 | Emergency |

## Sample Output

```text
Token 1: Kumar
Token 2: Anita
Token 3: Meena
Token 4: Ravi
Served Ravi, bill 350.00
Served Meena, bill 350.00
Served Anita, bill 350.00
Served Kumar, bill 350.00
Billed visits: 4, emergencies: 1, collected: 1050.00, pending: 350.00
```

## Test Cases

The assignment includes 12 test cases covering:

1. Emergency patient priority.
2. Duplicate patient ID rejection.
3. Appointment slot conflicts.
4. Cancelled appointment slot reuse.
5. Invalid age rejection.
6. Double payment rejection.
7. Tele-consultation fee calculation.
8. Child priority.
9. Empty queue handling.
10. Senior citizen subsidy.
11. Normal patient fee.
12. Maximum accepted age.

**Test Result:** All 12 test cases passed.

## Design Improvements

- Replaceable priority rules using PriorityPolicy.
- Replaceable fee rules using FeePolicy.
- Separate packages for model, service and application.
- Private fields and validation to protect object data.
- Reusable service classes.

## Limitations

- Data is stored in memory and is lost when the program ends.
- No database or login system is included.
- No graphical user interface.
- Classes are not thread-safe.

## Final Result

Successfully developed and tested an Integrated Hospital Management System using Java OOP concepts, encapsulation, inheritance, interfaces, packages, appointment scheduling, priority-based queues, billing and reporting.
