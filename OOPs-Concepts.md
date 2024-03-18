Object Oriented Programming is a programming model where programs are arranged around objects and data rather then logic and functions.

There are 4 main concepts in OOPs

1. Encapsulation
Hiding data implementation and restricting access to the state of an object is called Encapsulation.
For ex, Class can hide it's data members from other classes using private access modifiers.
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

4. Polymorphism
one name many forms. Method overloading and method overriding is a example oof polymorphism