# Task 9 – Encapsulation, Packages and Validation

## Aim
To demonstrate encapsulation, packages, access modifiers and input validation in a Hospital Management System.

## Concepts Used

### 1. Encapsulation
- All fields are declared `private`.
- Data is accessed through methods.
- Controlled updates are performed using validation.

### 2. Access Modifiers

| Member | Modifier | Purpose |
|---|---|---|
| All fields | private | Protects object data |
| Patient constructor | protected | Allows subclasses to call it |
| getId() | public final | Readable but not overridable |
| setAge(), setFee(), markPaid() | public | Controlled updates |
| Service methods | public | Accessible from application package |

### 3. Packages
- `hms.model` – Model classes.
- `hms.service` – Service classes.
- `hms.app` – Application and demonstration.

### 4. Validation
The program rejects:
- Invalid patient age.
- Blank patient ID or name.
- Negative doctor fees.
- Duplicate patient registration.
- Double payment.

## Source Files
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

## Compile and Run

```bash
javac -d out hms/model/*.java hms/service/*.java hms/app/*.java
java -cp out hms.app.ValidationDemo
```

## Sample Output

```text
Invalid age: rejected (Invalid age: 150)
Blank ID: rejected (Blank ID or name)
Negative fee: rejected (Invalid fee)
Duplicate ID: rejected (Duplicate ID: P0001)
Age unchanged: 35
```

## Result
Successfully demonstrated encapsulation, packages, access modifiers and validation to protect object data in Java.
