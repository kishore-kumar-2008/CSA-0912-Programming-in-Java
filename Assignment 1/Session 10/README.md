# Task 10 – Integrated Hospital Management Solution

## Aim
To develop an integrated Hospital Management System using Java concepts such as inheritance, interfaces, encapsulation, packages, appointment scheduling, queue management and billing.

## Package Overview

| Package | Responsibility |
|---|---|
| hms.model | Data and validation rules |
| hms.service | Scheduling, queue, billing and reports |
| hms.app | Demonstration and tests |

## Main Features

1. Patient registration with unique IDs.
2. Appointment booking and cancellation.
3. Detection of appointment conflicts.
4. Priority-based patient queue management.
5. Emergency patient priority.
6. Child priority using ChildPriority.
7. Standard and tele-consultation fee calculation.
8. Subsidised fees for eligible senior citizens.
9. Bill creation and payment management.
10. Daily summary generation.

## Important Concepts
- Inheritance
- Abstract classes
- Interfaces
- Encapsulation
- Method overriding
- Composition
- Packages
- BigDecimal
- Exception handling
- Priority policies
- Fee policies

## Source Files
The project contains classes under:

- `hms/model/`
- `hms/service/`
- `hms/app/`

Important new classes include:
- `Appointment.java`
- `AppointmentScheduler.java`
- `PriorityPolicy.java`
- `StandardPriority.java`
- `ChildPriority.java`
- `QueueManager.java`
- `ReportService.java`
- `TeleConsultationFee.java`
- `SubsidisedFee.java`
- `HospitalApp.java`
- `HospitalTests.java`

## Compile and Run

```bash
javac -d out hms/model/*.java hms/service/*.java hms/app/*.java

java -cp out hms.app.HospitalApp

java -cp out hms.app.HospitalTests
```

## Sample Input

| Token | Patient | Age | Type |
|---|---|---:|---|
| 1 | Kumar | 35 | Walk-in |
| 2 | Anita | 30 | Appointment, 09:00 |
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

- Emergency priority.
- Duplicate patient ID rejection.
- Appointment slot conflicts.
- Cancelled slot reuse.
- Invalid age rejection.
- Double payment rejection.
- Tele-consultation fee calculation.
- Child priority.
- Empty queue handling.
- Senior citizen subsidy.
- Normal patient fee.
- Maximum accepted age.

All 12 test cases passed.

## Design Improvements
1. Replaceable priority rules using PriorityPolicy.
2. Replaceable fee rules using FeePolicy.
3. Separate packages for data, services and application.
4. Private fields and validation to protect object state.

## Limitations
- Data is stored in memory and lost when the program ends.
- No database, user interface or login system.
- Classes are not thread-safe.
- One QueueManager serves one doctor's queue for one day.

## Result
Successfully developed and tested an integrated Hospital Management System using Java OOP concepts, packages, interfaces, appointment scheduling, priority-based queues and billing.
