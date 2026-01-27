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
IEnumerable in C#
In C#, IEnumerable is an interface representing a collection of objects that can be iterated over.
```
IEnumerable<int> numbers = new List<int> { 1, 2, 3, 4 };

      foreach (int number in numbers) {
         Console.WriteLine(number);
      }
```
In C#, IEnumerator is an interface that actually performs the iteration over a collection and responsible for managing the current position within the collection during iteration.
```
 IEnumerable collection = new ArrayList { 1, "Hello", 3.5, 'T', "Aman" };

      IEnumerator enumerator = collection.GetEnumerator();

      // MoveNext() moves to the next element
      while (enumerator.MoveNext()) {
         Console.WriteLine(enumerator.Current);
      }
```
usually foreach is preffered , but for custom Ienumerable classes we can implement getenummerator method
## LINQ (sorting/filtering)
LINQ (Language Integrated Query) in C# provides a powerful, consistent way to filter and sort data from various sources like arrays, collections, and databases. It offers methods in two primary syntaxes: Method Syntax (using extension methods and lambda expressions) and Query Syntax (resembling SQL). 

Method Syntax Example
```
List<int> numbers = new List<int> { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };

// Filter for even numbers
var evenNumbers = numbers.Where(n => n % 2 == 0);

// evenNumbers will contain: { 2, 4, 6, 8, 10 }
```
```
List<string> fruits = new List<string> { "apple", "banana", "cherry", "date", "elderberry", "fig" };

// Sort by length (primary) then alphabetically (secondary)
var sortedFruits = fruits.OrderBy(f => f.Length)
                         .ThenBy(f => f);

// sortedFruits will contain: { "fig", "date", "apple", "banana", "cherry", "elderberry" }
```
Query Syntax Example
```
// Filter for even numbers
var evenNumbersQuery = from n in numbers
                       where n % 2 == 0
                       select n;

```
```
// Sort by length ascending, then alphabetically descending
var sortedFruitsQuery = from f in fruits
                        orderby f.Length ascending, f descending
                        select f;
```

## Exception Handling
```
try
{
    // Code that might throw an exception, e.g., division by zero
    int num1 = 10;
    int num2 = 0;
    int result = num1 / num2;
    Console.WriteLine($"Result: {result}");
}
catch (DivideByZeroException e)
{
    // Handle the specific exception
    Console.WriteLine($"Error: {e.Message}"); // Output the specific error message
}
catch (Exception e)
{
    // A general catch block for any other exceptions (should be last)
    Console.WriteLine($"An unexpected error occurred: {e.Message}");
}
finally
{
    // Code that always runs, regardless of an exception
    Console.WriteLine("Execution of try-catch block finished.");
}

```
## System.Exception properties (message, stacktrace)

## .NET Basic CLI commands (dotnet new/build/test commands)
dotnet new: Creates a new project, configuration file, or solution based on a specified template.
Examples:
dotnet new console - Creates a new C# console application project in the current directory.
dotnet restore: Restores the dependencies and tools of a project from NuGet packages. This command is often run implicitly by other commands like dotnet build and dotnet test, so you usually do not need to run it explicitly.
dotnet build: Builds a project and all of its dependencies into a set of binaries (IL files with a .dll extension).
Example: dotnet build MyProject.csproj
dotnet run: Compiles (if needed) and runs the application from the source code immediately. This command is used in the context of projects, not built assemblies.
Example: dotnet run
To pass arguments to your application, use a double-hyphen (--) to separate them from dotnet run arguments: dotnet run -- arg1 arg2.
dotnet test: Executes unit tests in a specified test project. It implicitly builds the project before running the tests.
Example: dotnet test
dotnet publish: Packs the application and its dependencies into a folder for deployment to a hosting system.
Example: dotnet publish
dotnet clean: Cleans the output of a project, removing the contents of the obj and bin folders.
dotnet help: Displays help on a specified command. 
## Serialization/Deserialization (JSON) (basic)
JSON (JavaScript Object Notation)
Serialization
In Serialization, it converts a custom .Net object to a JSON string. 
Deserialization
In Deserialization, it does the opposite of Serialization, which converts JSON string to a custom .Net object. 
```
var settings = new JsonSerializerSettings
{
    NullValueHandling = NullValueHandling.Ignore,
    Formatting = Formatting.Indented // Makes the JSON string human-readable
};

string jsonStringFormatted = JsonConvert.SerializeObject(obj, settings);

```
## Creating and using Libraries
Creating and using libraries in C# involves two main parts: creating a Class Library project and then referencing that library in other applications to use its functionality. 
create set of classes, build solution, .dll generates in bin/debug or bun/run folder. reference in the other project by adding reference.

## .NET Standard
NET Standard is a formal specification of the APIs that are common across all these . NET implementations.
. NET Standard allows libraries to build against the agreed on set of common APIs, ensuring they can be used in any . NET application—mobile, desktop, IoT, web, or anywhere you write .

## Conditional Handling
if else, switch case:
## Extension Methods
In C#, an extension method is a special kind of static method that allows you to add new methods to an existing type (class, struct or interface) without modifying its source code or creating a derived type. Extension methods are defined in a static class and are marked with the this keyword in their first parameter.
```
public static class StringExtensions
{
    // Extension method for string
    public static int WordCount(this string str)
    {
        return str.Split(new char[] { ' ', '.', '?' }, StringSplitOptions.RemoveEmptyEntries).Length;
    }
}
```

## Structures (Structure vs Class)
<img width="895" height="765" alt="image" src="https://github.com/user-attachments/assets/7e7136bf-0c9c-446f-b357-7d9e283f8f9e" />

## Boxing/Unboxing
In C#, boxing is the implicit process of converting a value type (like int, char, struct) to a reference type (object or an interface), while unboxing is the explicit process of converting the reference type back to its original value type. 
```
int valueTypeInt = 123;
object referenceTypeObject = valueTypeInt; // Boxing occurs implicitly
int valueTypeInt = (int)referenceTypeObject; // Unboxing occurs explicitly with a cast

```


## Upcasting/Downcasting
In C#, upcasting is the implicit conversion from a derived class to a base class, while downcasting is the explicit conversion from a base class back to a derived class
Dog dog = new Dog();
Animal animal = dog; // Implicit upcast
```
Animal anotherAnimal = new Animal(); 
// Dog anotherDog = (Dog)anotherAnimal; // InvalidCastException at runtime because anotherAnimal is not a Dog object

// Downcasting safely with 'as' and 'is' operators
if (animal is Dog)
{
    Dog safeDog = animal as Dog;
    safeDog.Bark();
}
```
## Generics
## Generic classes
## Generic methods
Generic Classes
Generic classes are widely used in the .NET Framework for collections like List<T> and Dictionary<TKey, TValue>
```
using System.Collections.Generic;

// Declaring a generic class
public class Box<T>
{
    private T data;

    public Box(T data)
    {
        this.data = data;
    }

    public T GetData()
    {
        return data;
    }
}

// Creating instances with specific types
Box<int> integerBox = new Box<int>(123); // T becomes int
Box<string> stringBox = new Box<string>("Hello World"); // T becomes string

Console.WriteLine(integerBox.GetData());
Console.WriteLine(stringBox.GetData());

```
## Constraints
```
// The type argument T must be a reference type and implement the IComparable<T> interface
public class GenericClass<T> where T : class, IComparable<T>, new()
{
    // ...
}

## Method parameters (ref, in, out)
```
using System;

class RefExample
{
    static void Swap(ref int x, ref int y)
    {
        int temp = x;
        x = y;
        y = temp;
    }

    static void Main()
    {
        int a = 10;
        int b = 20;
        Console.WriteLine($"Before swap: a = {a}, b = {b}");
        Swap(ref a, ref b); // Must use 'ref' here
        Console.WriteLine($"After swap: a = {a}, b = {b}"); // Output: a = 20, b = 10
    }
}
```
```
using System;

class OutExample
{
    static void CalculateAreaAndPerimeter(int width, int height, out int area, out int perimeter)
    {
        area = width * height; // Must assign 'area' and 'perimeter' before returning
        perimeter = 2 * (width + height);
    }

    static void Main()
    {
        // Variables do not need initialization before the call
        CalculateAreaAndPerimeter(10, 20, out int area, out int perimeter); // Inline declaration (C# 7.0+)
        Console.WriteLine($"Area: {area}, Perimeter: {perimeter}"); // Output: Area: 200, Perimeter: 60
    }
}

```
```
using System;

class InExample
{
    // The 'in' keyword ensures the method cannot modify the passed variable
    static void DisplayValue(in int value)
    {
        Console.WriteLine($"The value is: {value}");
        // value = 10; // Error: Cannot assign to the 'in' parameter 'value'
    }

    static void Main()
    {
        int number = 5; // Must be initialized
        DisplayValue(in number); // Using 'in' at call site is optional, but good practice
    }
}

```
## Operators

Types of Operators in C#
Here are the primary categories of operators in C#:
Arithmetic Operators: Used to perform common mathematical operations on numeric values.
+ (Addition)
- (Subtraction)
* (Multiplication)
/ (Division)
% (Modulus - returns the division remainder)
++ (Increment - increases value by 1)
-- (Decrement - decreases value by 1)
Relational/Comparison Operators: Used to compare two operands and return a bool (true or false) result.
== (Equal to)
!= (Not equal to)
> (Greater than)
< (Less than)
>= (Greater than or equal to)
<= (Less than or equal to)
Logical Operators: Used to combine conditional statements and test for true or false values.
&& (Logical AND - returns true if both statements are true)
|| (Logical OR - returns true if one statement is true)
! (Logical NOT - reverses the result)
Assignment Operators: Used to assign values to variables, often combining an arithmetic operation with assignment.
= (Simple assignment)
+= (Add and assign: x += y is same as x = x + y)
-= (Subtract and assign)
*= (Multiply and assign)
/= (Divide and assign)
%= (Modulus and assign)
Bitwise Operators: Perform operations on individual bits of integer values, often used in low-level programming for performance optimization.
& (Bitwise AND)
| (Bitwise OR)
^ (Bitwise XOR)
~ (Bitwise complement/NOT)
<< (Left shift)
>> (Right shift)
Miscellaneous Operators:
?: (Ternary/Conditional Operator) - a shorthand for if-else statements.
?? (Null-Coalescing Operator) - provides a default value if the operand on the left is null.
=> (Lambda operator) - used to create anonymous functions, especially in LINQ. 
 left-to-right

## LINQ (Grouping, Aggregation)
count(), sum(), min(),max(),average()
```
public class Product
{
    public string Category { get; set; }
    public string Name { get; set; }
    public decimal Price { get; set; }
}

List<Product> products = new List<Product>
{
    new Product { Category = "Electronics", Name = "Laptop", Price = 1200M },
    new Product { Category = "Clothing", Name = "T-Shirt", Price = 25M },
    new Product { Category = "Electronics", Name = "Monitor", Price = 300M },
    new Product { Category = "Clothing", Name = "Jeans", Price = 50M }
};

var categorySummaries = products.GroupBy(p => p.Category)
                                .Select(g => new
                                {
                                    Category = g.Key,
                                    Count = g.Count(),
                                    TotalValue = g.Sum(p => p.Price)
                                });

// Iterate through the results
foreach (var summary in categorySummaries)
{
    Console.WriteLine($"Category: {summary.Category}, Items: {summary.Count}, Total Value: {summary.TotalValue:C}");
}

```


## *.runsettings
The *.runsettings file is an XML-based configuration file used in C# and .NET projects to customize how unit tests are run in Visual Studio, from the command line (using dotnet test or vstest.console.exe), or in a build workflow

## Working with files
 System.IO
File: Provides static methods for performing quick, individual operations like Copy(), Delete(), Exists(), ReadAllText(), and WriteAllText().
FileInfo: Provides instance methods for file operations, offering better performance when performing multiple operations on the same file due to being stateful.
StreamReader / StreamWriter: Used for reading and writing character-based data (text) to files efficiently, often line by line.
Directory / DirectoryInfo: Used for managing directories (folders), such as creating, moving, and deleting them.
Path: Provides methods for processing directory and file path strings in a platform-neutral manner. 
```
string path = @"C:\Test\example.txt";
bool exists = File.Exists(path);

Console.WriteLine($"File exists: {exists}");

```

Wrap file operations in try-catch blocks to handle exceptions such as FileNotFoundException, UnauthorizedAccessException, or IOException
## Managing File system ## Using readers and writers
 When working with streams (like StreamReader or FileStream), use a using statement to ensure the stream is properly closed and resources are released, even if an error occurs. 
```
using (StreamReader reader = new StreamReader("file.txt"))
{
    string content = reader.ReadToEnd();
    Console.WriteLine(content);
}
// 'reader.Dispose()' is called automatically when exiting this block.
```

## Assemblies
An assembly is a physical file on disk, either an executable file (.exe) or a dynamic link library (.dll).
## IDisposable
The IDisposable interface in C# provides a standard mechanism for releasing unmanaged resources like file handles, network connections, and database connections, in a deterministic (predictable) manner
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
## .NET (Core/Framework)
## Nuget Sources
A NuGet source is a repository or location from which the NuGet package manager can download, install, and restore packages (reusable code libraries and tools) for a .NET project
## Async/Await
[Synchronous (Sync)]
Definition: Tasks execute sequentially, blocking the next task until the current one completes.
[Asynchronous (Async)]
Definition: Tasks run independently; the next task can start before the previous one finishes.
Timing: Sync is real-time/sequential; Async is delayed/concurrent. 

In C#, async and await are keywords used to write asynchronous code, which allows your program to handle time-consuming tasks (like downloading a file or calling a database) without "freezing" or blocking the main execution thread.

async: Marks a method as asynchronous. It tells the compiler that the method can contain the await keyword.
await: Pauses the execution of the method until the task is complete. Crucially, it does not block the thread; instead, it yields control back to the caller while the task runs in the background.
Task / Task<T>: Represents the ongoing work. Use Task if the method doesn't return a value, and Task<T> (e.g., Task<string>) if it does. 
In a standard (synchronous) app, Thread.Sleep blocks everything. In an async app, Task.Delay lets other things happe
```
public async Task<string> DownloadDataAsync()
{
    using var client = new HttpClient();
    
    // The program "awaits" here, but the UI/thread remains responsive.
    string result = await client.GetStringAsync("https://example.com");
    
    return result;
}
```
3. Why Use It?
Responsiveness: In desktop or mobile apps, it prevents the UI from freezing during long operations.
Scalability: In web servers (like ASP.NET), it frees up threads to handle other incoming requests while waiting for I/O operations (like database calls) to finish
## Data access in C#
## ORM (practical experience)
## NoSQL (basic practical experience)
## Network traffic capturing
Selenium network interception is essential for testing scenarios that cannot be easily simulated through standard UI automation. It allows you to monitor, modify, or block the communication between the browser and the server. 
Mocking API Responses: You can simulate "edge case" data (e.g., extremely large data sets or completely empty responses) to test how the UI handles them without needing a real back-end state.
Negative Scenario Testing: Interception allows you to force the server to return error codes like 404 Not Found or 500 Internal Server Error to verify the application's error-handling mechanisms.
Performance and Speed Optimization:
Blocking Heavy Resources: You can speed up test execution by blocking non-essential assets such as large images, ads, or heavy CSS files.
Network Emulation: You can simulate slow network conditions (e.g., 2G, 3G, or offline mode) to validate application performance for users with limited bandwidth.

likke how we disabled cookie requests in API in our project, stimulated slow netork connection
## Titanium web proxy.
## Localization
## Cultures and Regions
Localization (L10n): The process of adapting software to a specific locale, which includes translating text, adjusting UI elements, and formatting data (dates, currency, numbers) according to local standards and cultural norms.
Globalization (I18n): The design and development of an application to support multiple cultures and locales, providing the framework for easy localization.
Resource Files (.resx): XML-based files used in .NET to store key-value pairs of localized strings and other resources. Different files (e.g., Strings.resx, Strings.fr.resx, Strings.de-AT.resx) correspond to different languages and regional cultures.
CultureInfo Class: A fundamental class in C# (System.Globalization.CultureInfo) that provides information about a specific culture, including language, subculture, country/region, calendar, and currency formats. 
## Number/Data formatting
```
DateTime now = DateTime.Now;

// US format (e.g., 01/26/2026 10:40 PM)
Console.WriteLine(now.ToString("MM/dd/yyyy hh:mm tt"));

// Sortable format (ISO 8601, e.g., 2026-01-26T22:40:00)
Console.WriteLine(now.ToString("yyyy-MM-ddTHH:mm:ss"));

// Full date format (e.g., Monday, 26 January 2026)
Console.WriteLine(now.ToString("dddd, dd MMMM yyyy"));

// Using string interpolation
string formattedDate = $"{now:yyyy-MM-dd HH:mm}";
```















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
