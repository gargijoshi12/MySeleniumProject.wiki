Object Oriented Programming is a programming model where programs are arranged around objects and data rather then logic and functions.
1. Classes and Objects
Class: A template that defines the properties (data/attributes via fields or properties) and methods (behaviors/actions) that all objects of a certain type will share.
Object: An instance of a class, created using the new keyword. Each object has its own unique state (values in its fields) but shares the methods defined by its class. 
There are 4 main concepts in OOPs

1. Encapsulation
Hiding data implementation and restricting access to the state of an object is called Encapsulation.
For ex, Class can hide it's data members from other classes using private access modifiers.

Encapsulation involves bundling data (fields) and the methods that operate on that data into a single unit (a class) and controlling access to them. This is typically achieved using access modifiers (like public, private, protected) and properties to hide internal state and prevent misuse. 
Benefit: Hides internal implementation details, making code easier to maintain and modify. 

```C#
public class Employee
{
private string name;

public string Name
{get {return name;}
set {name = value;}
}

}
```
2. Abstraction
Hiding internal implementation details and showing what is necessary. abstract classes and interfaces used to create methods without implementation.
 In C#, this can be achieved using abstract classes or interfaces. 
An abstract class cannot be instantiated and is designed to be inherited by derived classes, which must provide implementation for abstract members.
An interface defines a contract of methods, properties, events, or indexers that implementing classes must follow. 
```C#
public abstract class Employee
{
public abstract int Salary();
}
public class PartTimeEmployee : Employee
{
public override int Salary()
{
}
}
```
3. Inheritance
when a class derives from another class is called inheritance. the child class will inherit all public and protected properties and methods from parent class.
Inheritance allows a new class (derived or child class) to inherit properties and methods from an existing class (base or parent class)

4. Polymorphism
one name many forms. Method overloading and method overriding is a example oof polymorphism