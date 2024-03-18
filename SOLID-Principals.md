### **Single Responsibility Principle**
-Every Class should have single responsibility

### Open Closed Principle
-Class should be open for extension, closed for modification

### Liskov Substitution Principle
- subtypes must be substitutable for their base type without altering correctness of a program

sprraow/penguin should be used wherever bird is expected

### Interface segregation Principle
Clients should not be forced to depend on the interface that they do not use

### Dependancy inversion Principle : 
High level module should not depend on low level module
 Both should depend on abstactions
Abstractions should not depend upon Details

This principle states that a class should have only one reason to change, meaning it should have only one responsibility.

Example:

```csharp
Copy code
// Bad example
class User {
    public void createUser() {
        // Code to create a user
    }
    
    public void sendEmail() {
        // Code to send email
    }
}

// Good example
class User {
    public void createUser() {
        // Code to create a user
    }
}

class EmailService {
    public void sendEmail() {
        // Code to send email
    }
}
``
Open/Closed Principle (OCP):
This principle states that a class should be open for extension but closed for modification, meaning it should be possible to extend the behavior of a class without modifying its source code.

Example:

```csharp
// Bad example
class Shape {
    public string Type { get; set; }

    public double CalculateArea() {
        if (Type == "Square") {
            // Code to calculate area of a square
        } else if (Type == "Circle") {
            // Code to calculate area of a circle
        }
    }
}

// Good example
abstract class Shape {
    public abstract double CalculateArea();
}

class Square : Shape {
    public override double CalculateArea() {
        // Code to calculate area of a square
    }
}

class Circle : Shape {
    public override double CalculateArea() {
        // Code to calculate area of a circle
    }
}
```
Liskov Substitution Principle (LSP):
This principle states that objects of a superclass should be replaceable with objects of its subclasses without affecting the correctness of the program.

Example:

```csharp

// Bad example
class Rectangle {
    public int Width { get; set; }
    public int Height { get; set; }

    public int CalculateArea() {
        return Width * Height;
    }
}

class Square : Rectangle {
    public override int Width {
        set { base.Width = base.Height = value; }
    }

    public override int Height {
        set { base.Width = base.Height = value; }
    }
}

// Good example
abstract class Shape {
    public abstract int CalculateArea();
}

class Rectangle : Shape {
    public int Width { get; set; }
    public int Height { get; set; }

    public override int CalculateArea() {
        return Width * Height;
    }
}

class Square : Shape {
    public int Side { get; set; }

    public override int CalculateArea() {
        return Side * Side;
    }
}
```
Interface Segregation Principle (ISP):
This principle states that clients should not be forced to depend on methods they do not use.

Example:

```csharp

// Bad example
interface Worker {
    void work();
    void eat();
}

class Programmer : Worker {
    public void work() {
        // Code for programming
    }

    public void eat() {
        // Code for eating
    }
}

// Good example
interface Worker {
    void work();
}

interface Eater {
    void eat();
}

class Programmer : Worker {
    public void work() {
        // Code for programming
    }
}

class LunchBreak : Eater {
    public void eat() {
        // Code for eating during lunch break
    }
}
```
Dependency Inversion Principle (DIP):
This principle states that high-level modules should not depend on low-level modules. Both should depend on abstractions. Additionally, abstractions should not depend on details. Details should depend on abstractions.

Example:

```csharp
Copy code
// Bad example
class Database {
    public void saveData(string data) {
        // Code to save data to database
    }
}

class UserManager {
    private Database db = new Database();

    public void createUser(string userData) {
        db.saveData(userData);
    }
}

// Good example
interface IDataAccess {
    void saveData(string data);
}

class Database : IDataAccess {
    public void saveData(string data) {
        // Code to save data to database
    }
}

class UserManager {
    private IDataAccess dataAccess;

    public UserManager(IDataAccess dataAccess) {
        this.dataAccess = dataAccess;
    }

    public void createUser(string userData) {
        dataAccess.saveData(userData);
    }
}
```