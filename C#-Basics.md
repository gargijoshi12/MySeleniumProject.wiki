The static keyword is used in C# to indicate that a member belongs to the type itself rather than to a specific object. This means that only one copy of the member exists, regardless of how many objects are created from the type

 A Static class and a Sealed class cannot be inherited.

C# Singleton Design Pattern

The Singleton design pattern ensures a class has only one instance and provide a global point of access to it.
```C#
public sealed class Singleton1 {
    private Singleton1() {}
    private static Singleton1 instance = null;
    public static Singleton1 Instance {
        get {
            if (instance == null) {
                instance = new Singleton1();
            }
            return instance;
        }
    }
}
```
[assembly: Parallelizable(ParallelScope.Fixtures)]

string is immutable
![image](https://github.com/gargijoshi12/MySeleniumProject/assets/88306644/c0dde4b4-e35c-4828-a844-a963167a1ad1)
