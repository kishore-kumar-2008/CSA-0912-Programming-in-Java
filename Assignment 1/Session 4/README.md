# Task 7 & 8 – Polymorphism, Abstraction and Interfaces

## Aim
To demonstrate method overriding, method overloading, runtime polymorphism, abstraction and interfaces in Java.

## Task 7 – Overriding and Polymorphism

### Concepts Covered

1. **Method Overriding:** A subclass provides its own implementation of a parent method.
2. **Method Overloading:** Methods have the same name but different parameters.
3. **Runtime Polymorphism:** The overridden method is selected based on the actual object at runtime.
4. **@Override:** Checks correct method overriding.
5. **final:** Prevents a method from being overridden.
6. **equals():** Compares objects based on their IDs.
7. **hashCode():** Generates a hash code based on the patient ID.

### Source File
`Task7/PolymorphismDemo.java`

### Compile and Run

```bash
javac -d out *.java
java -cp out PolymorphismDemo
```

### Sample Output

```text
P0001 priority 4
P0002 priority 3
P0003 priority 1
Overload, age 67: 2
equals: true
same hash: true
```

## Task 8 – Abstraction and Interfaces

### Concepts Covered

**1. Abstraction:** Hides implementation details and shows essential functionality.

**2. Abstract Class:** Patient is an abstract class.

**3. Interface:** Payable defines payment-related functionality.

**4. Interface:** Notifiable defines notification-related functionality.

**5. Multiple Interfaces:** AppointmentPatient extends Patient and implements Payable and Notifiable.

**6. Default Method:** `notifyMessage()` provides a common notification format.

### Source File
`Task8/AbstractionDemo.java`

### Compile and Run

```bash
javac -d out *.java
java -cp out AbstractionDemo
```

### Sample Output

```text
Appointment patient owes 350.00
To Anita: Your slot is 09:00
```

## Result
Successfully demonstrated method overriding, method overloading, runtime polymorphism, abstraction, abstract classes and interfaces in Java.
