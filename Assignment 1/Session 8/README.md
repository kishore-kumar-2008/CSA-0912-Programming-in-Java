# Task 8 – Abstraction and Interfaces

## Aim
To demonstrate abstraction, abstract classes and interfaces in Java.

## Concepts Used

1. **Abstraction:** Hides implementation details and exposes essential operations.
2. **Abstract Class:** Patient is an abstract class because only specific patient categories should be created.
3. **Interface:** Payable defines the payment-related ability.
4. **Interface:** Notifiable defines the notification-related ability.
5. **Multiple Interfaces:** AppointmentPatient extends Patient and implements both Payable and Notifiable.
6. **Default Method:** `notifyMessage()` provides a common notification message format.

## Source File
`Task8/AbstractionDemo.java`

## Compile and Run

```bash
javac -d out *.java
java -cp out AbstractionDemo
```

## Sample Output

```text
Appointment patient owes 350.00
To Anita: Your slot is 09:00
```

## Result
Successfully demonstrated abstraction, abstract classes, interfaces and default methods in Java.
