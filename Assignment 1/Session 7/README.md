# Session 7 – Overriding and Polymorphism

## Aim
To demonstrate method overriding, method overloading, runtime polymorphism, and the use of `equals()`, `hashCode()`, `@Override`, and `final` in Java.

## Concepts Covered

1. **Method Overriding:** Subclasses provide their own implementation of `calculatePriority()`.
2. **Method Overloading:** `calculatePriority(int age)` is an overloaded method.
3. **Runtime Polymorphism:** A `Patient` reference can refer to an `EmergencyPatient` object. The overridden method is selected at runtime.
4. **@Override:** Helps the compiler check whether a method correctly overrides a parent method.
5. **final:** The `getId()` method cannot be overridden by subclasses.
6. **equals():** Compares patients using their ID.
7. **hashCode():** Generates a hash code based on the patient ID.

## Source File

`Task7/PolymorphismDemo.java`

## Compile and Run

```bash
javac -d out *.java
java -cp out PolymorphismDemo
```

## Sample Output

```text
P0001 priority 4
P0002 priority 3
P0003 priority 1
Overload, age 67: 2
equals: true
same hash: true
```

## Result

Successfully demonstrated method overriding, method overloading, runtime polymorphism, and object comparison using `equals()` and `hashCode()` in Java.
