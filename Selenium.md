
![image](https://github.com/gargijoshi12/MySeleniumProject/assets/88306644/699caa98-c345-47fd-a148-ed0af37820f6)



![image](https://github.com/gargijoshi12/MySeleniumProject/assets/88306644/11488af1-eb2e-4c01-a2e4-a167025d1444)

![image](https://github.com/gargijoshi12/MySeleniumProject/assets/88306644/4cf8087c-ea9e-422e-8f43-9a7d9aba00a6)

```C#
 string driverPath = "path/to/chromedriver.exe";

       
        IWebDriver driver = new ChromeDriver(driverPath);

        
        driver.Navigate().GoToUrl("https://example.com");
IWebElement element = driver.FindElement(By.Name("search"));
element.SendKeys("example");

 Actions actions = new Actions(driver);

        // Perform context-click action on the element
        actions.ContextClick(contextMenuTarget).Perform();

var windowHandles = driver.WindowHandles;
driver.SwitchTo().Window(windowhandles[0])

```

**Waits**
1. Implicit Wait - it is used to provide default waiting time between each consecutive test step across the entire test script. 
```C#
driver.Manage().Timeouts().ImplicitWait = Timespan.FromSeconds(10);
```
2. Explicit Wait - is used to halt the execution untill the condition is met or maximum time is lapsed
```C#
WebdriverWait wait = new WebdriverWait(driver,TimeSpan.FromSeconds(10));
wait.Untill(ExpectedConditions.ElementIsVisible(locator));
```
3.FluentWait - is used to tell the webdriver to wait for a condition as well as the frequency with which we want to check the condition before throwing an elementnotvisible exception. like a polling interval

<b>Exceptions</b>
NoSuchElementException
TimeoutException
SessionNotFoundExceptiion
ElementNotVisibleException
NoSuchWindowException

StaleElementReferenceException is a common exception encountered in Selenium WebDriver when interacting with elements on a web page. This exception occurs when a referenced element is no longer attached to the DOM (Document Object Model) or has become stale. Stale means the element has been modified or refreshed in some way, causing the reference to become invalid.

this exception typically occurs in the following scenarios:

Element is No Longer Attached to the DOM:

If an element is removed from the DOM or replaced with a new element with the same attributes, any existing reference to the original element becomes stale.
Page Refresh or Navigation:

If a page is refreshed or navigated away and then back to, elements on the page might become stale as the DOM is reconstructed.
Asynchronous JavaScript Operations:

If an element is updated asynchronously through JavaScript operations after the page has loaded, any references to that element may become stale.

Retry Mechanism:

Implement a retry mechanism to re-try the action if a StaleElementReferenceException occurs. This can be done using loops or using libraries like Polly for retry policies.
```
IWebElement element = null;
for (int i = 0; i < 3; i++)
{
    try
    {
        element = driver.FindElement(By.Id("elementId"));
        element.Click(); // May throw StaleElementReferenceException
        break; // Exit the loop if no exception occurred
    }
    catch (StaleElementReferenceException)
    {
        // Handle the exception and retry
    }
}
```
Wait Strategies:

Use explicit or implicit waits to ensure the element is stable and ready for interaction before performing any action on it.

Absolute XPath:
An absolute XPath specifies the complete path of an element from the root of the HTML document (usually starting with the HTML tag).
```
/html/body/div[1]/div[2]/form/input[3]
```
A relative XPath specifies the path of an element relative to another element or the current context. 
//input[@id='username']

CSS selectors are often faster than XPath selectors due to 
-their native browser support
-Browser Precompilation: Browsers may precompile CSS selectors during parsing or page loading, optimizing them for faster execution.
This precompilation can improve selector matching performance at runtime.
-Reduced Complexity:
CSS selectors typically operate within the context of the CSS stylesheet, which reduces the complexity of selector matching compared to XPath.
XPath expressions can involve traversing the entire XML document, leading to increased computational overhead.