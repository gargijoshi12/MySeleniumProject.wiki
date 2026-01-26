## Static
The static keyword is used in C# to indicate that a member belongs to the type itself rather than to a specific object. This means that only one copy of the member exists, regardless of how many objects are created from the type
## Static Classes
A Static class and a Sealed class cannot be inherited.
In C#, a static class is a class that cannot be instantiated and contains only static members (fields, properties, methods, and events). It is primarily used for grouping related utility or helper functions that do not rely on object-specific data or state, such as the built-in System.Math class. 
Static classes cannot have public instance constructors. They can, however, have a private, parameterless static constructor to initialize static data, which is called automatically once by the Common Language Runtime (CLR) before the class is first accessed.

<img width="670" height="577" alt="image" src="https://github.com/user-attachments/assets/f61786b9-8653-4d3a-a143-4d7d35cc9c09" />


## Type conversions (implicit/explicit) in C#
Implicit Conversions
Implicit conversions are performed automatically by the C# compiler when there is no risk of losing data or throwing exceptions. This generally occurs when converting from a smaller data type to a larger one. 
int numInt = 100;
double numDouble = numInt; // Implicit conversion from int to double

Explicit Conversions (Casting)
Explicit conversions, or casting, require the programmer to manually specify the target type using a cast operator (). This is necessary when converting a larger data type to a smaller one, or between types that the compiler cannot guarantee compatibility for, as data loss or runtime exceptions might occur. 
double numDouble = 1.23;
int numInt = (int)numDouble; 
Common Examples:
Converting larger numeric types to smaller ones (e.g., double to int, which truncates decimals).
Converting a base class instance to a derived class (downcasting).
Unboxing an object type back to a value type (like int). 

is and as Operators: For reference type conversions, the is operator checks if a conversion is possible at runtime, and the as operator attempts a conversion, returning null instead of throwing an InvalidCastException on failure. 

## Enums
Enums (enumerations) in C# are a special value type used to define a set of named integer constants, which improves code readability and type safety by providing meaningful names for values that do not need to change. 
Declaration and Basics
Enums are declared using the enum keyword and can be defined within a namespace, class, or struct. 
```
public enum Season
{
    Spring, // implicitly assigned 0
    Summer, // implicitly assigned 1
    Autumn, // implicitly assigned 2
    Winter  // implicitly assigned 3
}
```
Custom Values: You can assign explicit integer values to members. Unassigned members will increment from the previous member's value. 
```
public enum StatusCode
{
    OK = 200,
    NotFound = 404,
    InternalServerError = 500
}
```
C# does not natively support enums with string values;
```
using System.ComponentModel;
using System.Reflection;

public enum TicketStatus
{
    [Description("In Progress")]
    InProgress,
    [Description("On Hold")]
    OnHold,
    Closed
}

// An extension method to get the description
public static class EnumExtensions
{
    public static string GetDescription(this Enum value)
    {
        FieldInfo fi = value.GetType().GetField(value.ToString());
        DescriptionAttribute[] attributes = (DescriptionAttribute[])fi.GetCustomAttributes(typeof(DescriptionAttribute), false);
        return attributes.Length > 0 ? attributes[0].Description : value.ToString();
    }
}

// Usage:
TicketStatus status = TicketStatus.InProgress;
string description = status.GetDescription(); // Output: "In Progress"

```
## Lambdas
Lambda expressions in C# provide a concise and convenient syntax for creating anonymous methods or functions inline, without needing a formal method declaration

All lambda expressions use the lambda operator =>, which can be read as "goes to" or "becomes". The operator separates the lambda into two parts: 
Left side: Specifies the input parameters (if any).
Right side: Contains the expression or statement block that defines the method body. 
The basic syntax is (input-parameters) => lambda-body. 
Anonymous Functions: Lambdas are essentially functions without a name.
Syntax: (input-parameters) => { statements }
name => { string greeting = $"Hello {name}!"; Console.WriteLine(greeting); } 
LINQ: They are one of the core building blocks of LINQ, allowing developers to easily filter, project, and order data in collections (e.g., list.Where(x => x > 5)).
Type Inference: The compiler can often infer the type of the input parameters and the return type based on the context, reducing the amount of explicit type declarations needed.

## Collections
In C#, collections are specialized classes used to efficiently manage groups of related objects, providing dynamic memory allocation and built-in methods for data manipulation like adding, removing, searching, and sorting. Unlike arrays, collections can grow and shrink in size dynamically at runtime. 
C# collections are primarily categorized into three namespaces: 
1. System.Collections.Generic (Recommended)
Generic collections are strongly typed, meaning they are designed to work with a specific data type defined when the collection is created (e.g., List<int>). This enforces type safety at compile time and offers better performance by avoiding the need for "boxing" and "unboxing" (converting between value types and the Object type). 
Common Generic Collections:
List<T>: A dynamic array of elements that can be accessed by index. Ideal for ordered lists where elements are frequently added or removed.
Dictionary<TKey, TValue>: Stores data as key-value pairs, providing very fast lookups based on the unique key.
Queue<T>: Follows a First-In, First-Out (FIFO) approach, useful for managing sequential tasks or job processing.
Stack<T>: Follows a Last-In, First-Out (LIFO) approach, suitable for scenarios like tracking history or reverse processing.
HashSet<T>: An unordered collection that stores unique elements, automatically preventing duplicates and providing efficient set operations like union and intersection.
SortedList<TKey, TValue>: A collection of key-value pairs that are automatically sorted by their keys. 
2. System.Collections
These are non-generic, older collections that store elements as objects. They are not type-safe, as they can hold elements of multiple data types, which can lead to runtime errors and performance overhead due to boxing/unboxing. They are generally replaced by their generic counterparts in modern C# development. 
Common Non-Generic Collections:
ArrayList: A dynamically-sized array that can store elements of any type.
Hashtable: Stores key-value pairs using the hash code of the key, similar to Dictionary<TKey, TValue> but non-generic.
Queue: Non-generic FIFO collection.
Stack: Non-generic LIFO collection. 
3. System.Collections.Concurrent
These collections provide thread-safe operations, which are essential for multi-threaded applications where multiple threads might access the same collection simultaneously. 
Common Concurrent Collections:
ConcurrentDictionary<TKey, TValue>
ConcurrentQueue<T>
ConcurrentStack<T>
Choosing the Right Collection
The choice of collection depends on your specific needs:
For a dynamic, ordered list of a specific type, use List<T>.
For fast lookups by a unique key, use Dictionary<TKey, TValue>.
To ensure uniqueness of elements, use HashSet<T>.
For thread-safe operations in multi-threaded scenarios, use the System.Collections.Concurrent classes.

## Arrays
In C#, an array is a data structure that stores a fixed-size, sequential collection of elements of the same data type. Arrays are reference types derived from the abstract base class System.Array and use zero-based indexing to access elements. 
int[] numbers; int[] numbers = new int[5];
string[] cities = { "Mumbai", "London", "New York" };

Multidimensional Arrays: Also known as rectangular arrays, these store data in a grid (rows and columns). A comma , is used inside the square brackets to denote dimensions.
```
int[,] multiDimensionalArray = new int[2, 3]; // A 2x3 matrix
// Initialize
int[,] numbers2D = { { 1, 2, 3 }, { 4, 5, 6 } };
// Access element at row 0, column 2
Console.WriteLine(numbers2D[0, 2]); // Output: 3

```
Jagged Arrays: An array of arrays, where each inner array can have a different size and dimension.
```
int[][] jaggedArray = new int[2][]; // Declare the outer array
jaggedArray[0] = new int[] { 1, 3, 5, 7, 9 }; // Initialize the first inner array
jaggedArray[1] = new int[] { 0, 2, 4, 6 }; // Initialize the second inner array
// Access the second element of the first inner array
Console.WriteLine(jaggedArray[0][1]); // Output: 3
```
Array Properties and Methods
The System.Array base class provides useful functionality for working with arrays. 
Length property: Returns the total number of elements in all dimensions of the array.
Rank property: Returns the number of dimensions of the array.
Array.Sort(): Sorts the elements of a one-dimensional array in ascending order.
Array.Reverse(): Reverses the order of the elements in a one-dimensional array.
Array.IndexOf() or Array.Exists(): Searches for a specific value. 
For more methods (like Min(), Max(), Sum(), Average()), you can use the System.Linq namespace. 

## IEnumerable<T>/IEnumerator<T>

## LINQ (sorting/filtering)
## Exception Handling
## Try/Catch/Finally blocks
## System.Exception properties (message, stacktrace)
## .NET Basic CLI commands (dotnet new/build/test commands)
## Serialization/Deserialization (JSON) (basic)
## Creating and using Libraries
## .NET Standard
## Creating .NET Library
## Referencing Project
## Referencing Nuget Packages
## Exception handling
## Conditional Handling
## Extension Methods
## Structures (Structure vs Class)
## Boxing/Unboxing
## Upcasting/Downcasting
## Generics
## Generic classes
## Generic methods
## Constraints
## Method parameters (ref, in, out)
## Operators
## Conditional-Expression Operator (?:)
## Is/as operators
## Typeof operator
## Nameof operator
## Null-Coalescing operator (??)
## Null-Conditional operator (?)
## LINQ (Grouping, Aggregation)
## Configuration management
## ConfigurationBuilder
## *.runsettings
## App.config (less preferred)
## Working with files
## Managing File system
## Using readers and writers
## Assemblies
## IDisposable
## Reflection
## Custom Attributes
## Tuples
## Record
## Delegates
## Declaring delegates
## Using delegates
## Passing delegates to methods
## Action<T> and Func<T>
## Multicast Delegates
## Anonymous methods
## Events
## Event Publisher
## Event Listener
## Read only collections
## Files and Streams
## Working with streams
## Creating and using Libraries
## .NET (Core/Framework)
## Nuget Sources
## Async/Await
## Data access in C#
## ORM (practical experience)
## NoSQL (basic practical experience)
## Network traffic capturing
## Titanium web proxy.
## Localization
## Cultures and Regions
## Number/Data formatting
















# C# Singleton Design Pattern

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
