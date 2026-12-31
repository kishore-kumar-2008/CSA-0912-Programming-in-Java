# Task 3 & 4 – Control Statements, Classes and Objects

## Aim
To demonstrate Java decision-making and iteration statements, along with classes, objects, constructors and inheritance.

## Task 3 – Decision and Iteration Logic

### Concepts Covered
- for loop
- if statement
- break
- continue
- return
- Array traversal

### Algorithms

**1. Find the Next Available Slot**
- Check each appointment slot.
- Skip booked slots using `continue`.
- Return the first available slot index.
- Return -1 if all slots are booked.

**2. Select the Next Patient**
- Check the waiting queue.
- Find the patient with the highest priority.
- Use break when the highest priority is found.
- Return -1 if the queue is empty.

### Source File
`Task3/LogicDemo.java`

### Compile and Run

```bash
javac -d out *.java
java -cp out LogicDemo
```

### Sample Output

```text
Free slot: 1
All booked: -1
Next patient index: 2
Empty queue: -1
```

## Task 4 – Classes, Objects and Constructors

### Concepts Covered

1. **Class:** Blueprint for creating objects.
2. **Object:** Instance of a class.
3. **Constructor:** Initializes an object.
4. **Inheritance:** Patient and Doctor extend Person.
5. **super():** Calls the parent constructor.
6. **this():** Calls another constructor in the same class.
7. **Constructor Overloading:** Different constructors with different parameters.
8. **Validation:** Rejects invalid values.
9. **final:** Prevents reassignment of final fields.

### Class Relationships
- Patient extends Person.
- Doctor extends Person.
- Appointment contains Patient and Doctor references.
- Bill refers to an Appointment.

### Source File
`Task4/ClassDemo.java`

### Compile and Run

```bash
javac -d out *.java
java -cp out ClassDemo
```

### Sample Output

```text
P0001 Kumar (35) with Dr. Arun at 09:00
Bill: 300.00 paid=true
Rejected: Invalid patient
```

## Result
Successfully demonstrated decision-making, iteration, classes, objects, constructors, inheritance and validation in Java.
