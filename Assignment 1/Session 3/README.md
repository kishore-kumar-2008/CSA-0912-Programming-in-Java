# Task 5 & 6 – Static Members and Inheritance

## Aim
To demonstrate static members, instance members, object life cycle, inheritance hierarchy, abstract classes and method overriding in Java.

## Task 5 – Static Members and Object Life Cycle

### Concepts Covered

**1. Static Variables**
- Belong to the class.
- Shared by all objects.
- Example: `registeredCount`.

**2. Instance Variables**
- Belong to individual objects.
- Each object has its own copy.
- Example: `ownToken`.

**3. Static Methods**
- Can be called using the class name.
- Example: `getRegisteredCount()`.

**4. Object Life Cycle**
- Objects are created using `new`.
- References keep objects reachable.
- Objects without live references become eligible for garbage collection.
- Garbage collection reclaims memory when the JVM decides.

### Source File
`Task5/StaticDemo.java`

### Compile and Run

```bash
javac -d out *.java
java -cp out StaticDemo
```

### Sample Output

```text
North static=1 instance=1
South static=2 instance=1
North static=3 instance=2
Kumar, Anita
Registered: 2
```

## Task 6 – Inheritance Hierarchy

### Class Hierarchy

```text
             Patient
            (Abstract)
                |
      ----------------------
      |          |         |
  WalkInPatient AppointmentPatient EmergencyPatient
```

### Concepts Covered

1. **Inheritance:** Child classes extend the Patient class.
2. **Abstract Class:** Patient cannot be directly instantiated.
3. **super():** Calls the parent constructor.
4. **Method Overriding:** Child classes implement their own `category()` method.
5. **Constructor Execution:** Parent constructor executes before child constructor.

### Source File
`Task6/InheritanceDemo.java`

### Compile and Run

```bash
javac -d out *.java
java -cp out InheritanceDemo
```

### Sample Output

```text
Patient constructor
WalkInPatient constructor
Patient constructor
AppointmentPatient constructor
Patient constructor
EmergencyPatient constructor
Kumar: Walk-in
Anita: Appointment 09:00
Ravi: Emergency
```

## Result
Successfully demonstrated static and instance members, object life cycle, inheritance, abstract classes and method overriding in Java.
