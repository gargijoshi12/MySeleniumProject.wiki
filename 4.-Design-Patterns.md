## Page Object Pattern (POM)
What it is
A pattern where each page (or significant UI component) in your application is represented by a class. That class contains:

locators for UI elements

methods that perform actions on the page

Why it’s useful
Centralizes element locators and actions in one place
Reduces code duplication
Makes test code cleaner & easier to maintain
When UI changes, you update in one place only rather than in every test that touches that page.

Pros / Cons

✔ Maintainable
✔ Reusable
❌ Too many methods if page is large (solution: split by components)

## Browser Factory Pattern
A creation (creational) design pattern that centralizes object creation (e.g., WebDriver instances or page objects).
Why in automation frameworks
Instead of writing new ChromeDriver() or new FirefoxDriver() everywhere, you use a factory method to decide which object to create. This makes it easy to switch browsers or change creation logic without editing test code.
Real-world automation use
Often used for:

Creating different browser drivers (Chrome, Firefox, Edge)

## Singleton Pattern
Ensures only one instance of an object exists during test execution.
✅ Singleton Design Pattern

What it is
A pattern that ensures only one instance of a class exists.

Why in test automation
You often want:

a single WebDriver instance used across the framework

a single configuration object

one centralized logger

Instead of creating multiple conflicting instances, the framework holds exactly one.

Classic example in test automation:

WebDriver

Logging system
This ensures that no matter how many tests run, the framework uses the same single instance.

`


public sealed class Singleton
{
  
    private static readonly Lazy<Singleton> _instance = new Lazy<Singleton>(() => new Singleton());
 
    private Singleton()
    {
    }

    // Public property to access the single instance
    public static Singleton Instance
    {
        get
        {
            return _instance.Value;
        }
    }

    // Example method
    public void DoWork(string message)
    {
        Console.WriteLine($"Singleton says: {message}");
    }
}
`

## ✅ Fluent Page Object (Fluent Interface)
What it is
An extension of the Page Object Model where page methods return the page object itself or a related object, so you can chain actions together.

Example style:

loginPage
   .EnterUsername("user")
   .EnterPassword("pass")
   .ClickLogin();


Why it’s useful

* Makes test code more expressive and readable
* Actions flow like natural language
* So rather than calling methods separately, you chain them.


🧠 How These Fit Together in an Automation Framework

According to descriptions of automation framework patterns:
* You start with POM to abstract UI pages into classes.
* You use a Factory to create instances like drivers or environment-specific objects.
* You use Singleton where you want exactly one instance (e.g., WebDriver, config manager).
* You use Fluent interface within your page objects to enable cleaner test method chaining.