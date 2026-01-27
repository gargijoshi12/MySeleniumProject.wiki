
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


## Elements finding and interaction
driver.FindElement(By.Id("elementId"));

## Ability to identify element locators (xpath, css)
driver.FindElement(By.XPath("//div[@class='example']"));
driver.FindElement(By.CssSelector(".example"));

## Waiting for elements (explicit and implicit waits usage)
new WebDriverWait(driver, TimeSpan.FromSeconds(10)).Until(SeleniumExtras.WaitHelpers.ExpectedConditions.ElementIsVisible(By.Id("elementId")));
driver.Manage().Timeouts().ImplicitWait = TimeSpan.FromSeconds(5);

## Experience of creation simple UI tests
Assert.IsTrue(driver.Title.Contains("Home Page"));

## Taking screenshots
((ITakesScreenshot)driver).GetScreenshot().SaveAsFile("screenshot.png", ScreenshotImageFormat.Png);

## " Advanced interaction with controls (drag-n-drop, double click, context menu etc)
new Actions(driver).DragAndDrop(driver.FindElement(By.Id("source")), driver.FindElement(By.Id("target"))).Perform();

## Interaction with browser using JavaScript
((IJavaScriptExecutor)driver).ExecuteScript("document.getElementById('elementId').click();");

## Dealing with Dynamic Content on a Page
new WebDriverWait(driver, TimeSpan.FromSeconds(10)).Until(d => d.FindElement(By.Id("dynamicElement")).Displayed);
-implement wait
-use contains() in xpath 
-CSS Selectors ^= (starts with) or *= (contains): Often faster and a good alternative to XPath.
Locating by relative position or text like ::following-sibling
Dynamic content can cause StaleElementReferenceException if the Document Object Model (DOM) changes after you have located an element. 
Re-locate the element: The simplest approach is to re-fetch the element immediately before interacting with it again.
Implement a retry mechanism: You can use a loop or helper method that attempts to interact with the element and re-locates it in case of a stale exception. 
## Dealing with Popup Dialogs

driver.SwitchTo().Alert().Accept();
```
IAlert alert = driver.SwitchTo().Alert();

// Read text
string text = alert.Text;

// Accept (OK)
alert.Accept();

// OR Dismiss (Cancel)
alert.Dismiss();
```

## Run browsers with different settings (WebDriver capabilities as an example)
IWebDriver driver = new ChromeDriver(new ChromeOptions() { AcceptInsecureCertificates = true });

## Support of a cross-browser solution
IWebDriver driver = new FirefoxDriver();

## Working with browser tabs, frames and windows
driver.SwitchTo().Window(driver.WindowHandles.Last());
driver.SwitchTo().Frame("frameName");

## Run tests in parallel
// NUnit example: [Parallelizable(ParallelScope.All)] above test class or method
ParallelScope options:

Self – the test itself runs in parallel with others

Children – child tests (methods) run in parallel

Fixtures – different test classes (fixtures) run in parallel

All – combines scopes
In AssemblyInfo.cs:

using NUnit.Framework;

[assembly: Parallelizable(ParallelScope.Fixtures)]
[assembly: LevelOfParallelism(4)]

## Upload and download files
driver.FindElement(By.Id("upload")).SendKeys("C:\\file.txt");
if input is not visible
Workaround 1: Use JavaScript to make input visible
Workaround 2 (Last Resort): OS-Level Tools

Use AutoIT (Windows) or Robot class (Java)

For Download
configure charome options
```
var options = new ChromeOptions();

options.AddUserProfilePreference("download.default_directory", @"C:\Downloads");
options.AddUserProfilePreference("download.prompt_for_download", false);
options.AddUserProfilePreference("safebrowsing.enabled", true);

IWebDriver driver = new ChromeDriver(options);
```
click on download 
verify file exists at path
```
string downloadPath = @"C:\Downloads";
string expectedFile = Path.Combine(downloadPath, "report.pdf");

WebDriverWait wait = new WebDriverWait(driver, TimeSpan.FromSeconds(15));
wait.Until(d => File.Exists(expectedFile));

Assert.IsTrue(File.Exists(expectedFile));
```

## Build workarounds on limitations
# Selenium C# Test Automation: Limitations & Workarounds

| Limitation | Problem | Core-Level Workaround | Implementation Tip / Code |
|------------|---------|---------------------|---------------------------|
| Dynamic / AJAX Elements | Elements load asynchronously → `NoSuchElementException`, `StaleElementReferenceException` | Centralized explicit/fluent waits, retry for stale elements, wait for AJAX loader | `WaitHelpers.WaitForElementToBeVisible(driver, locator)`<br>`RetryFindElement(locator)` |
| Browser/OS Differences | Tests fail in certain browsers due to DOM/JS differences | Use DriverFactory, browser capabilities, cross-browser testing via BrowserStack/SauceLabs | `driver = new ChromeDriver();`<br>`driver = new FirefoxDriver();` |
| Element Not Clickable / Overlay | `ElementClickInterceptedException` | JS click fallback in BasePage | `((IJavaScriptExecutor)driver).ExecuteScript("arguments[0].click();", element);` |
| Unstable / Flaky Tests | Random test failures due to timing, network, async JS | Retry logic in framework or NUnit `[Retry(n)]` | `[Retry(2)] public void Test_Method() {...}` |
| Page Load / AJAX Timing | Selenium executes before page/JS fully loads | Centralized PageLoadWait & wait for AJAX loaders | `driver.ExecuteScript("return document.readyState") == "complete"` |
| Parallel Execution Conflicts | Shared browser instances or static variables → conflicts | Thread-safe WebDriver using `ThreadLocal<IWebDriver>` | `private static ThreadLocal<IWebDriver> driver = new ThreadLocal<IWebDriver>();` |
| CI/CD Environment Differences | Tests pass locally but fail on Jenkins / GitHub Actions | Parameterize configs, use headless browsers, capture screenshots on failure | `driver = new ChromeDriver(new ChromeOptions().AddArgument("--headless"));` |
| Slow / Unstable Networks | Test failures due to latency or partial content load | Increase timeouts, use retry for network calls, robust waits | `WebDriverWait(driver, TimeSpan.FromSeconds(15))` |
| Popups / Alerts / Modals | Alerts block Selenium execution | Centralize Alert Handling Methods in core | `driver.SwitchTo().Alert().Accept();` |
| Fluent / Dynamic Selectors | Changing IDs or dynamic locators | Use robust locators (XPath, CSS) & central locator management | `By.XPath("//button[contains(text(),'Submit')]")` |
| Screenshots / Debugging | Difficult to debug failures in CI | Capture screenshots in core tearDown | `ITakesScreenshot ss = driver as ITakesScreenshot; ss.SaveAsFile("path.png");` |
| File Upload / Download Limitations | Selenium cannot access native OS dialogs | Use SendKeys for file input or external tools (Robot/AutoIT/Winium) | `driver.FindElement(By.Id("fileUpload")).SendKeys("C:\\file.pdf");` |
| Frames / iFrames | Cannot interact with elements inside iframe without switch | Centralized SwitchToFrame(locator) utility | `driver.SwitchTo().Frame(driver.FindElement(locator));` |
| Mobile / Touch Actions | Desktop Selenium cannot simulate mobile gestures | Use Appium / BrowserStack mobile devices, core-level gesture wrappers | `TouchAction action = new TouchAction(driver); action.Tap(element).Perform();` |


## Build synchronization in effective way (waitings implemented at core level)
Core-level wait strategies in Selenium C#

There are 3 main types of waits:

A. Implicit Wait

Set once per driver session

Selenium will wait for elements to appear up to the specified timeout

driver.Manage().Timeouts().ImplicitWait = TimeSpan.FromSeconds(10);
Explicit Wait (WebDriverWait)

Wait for a specific condition for a specific element

Core-level approach: wrap it in a helper method or utility class

```
using OpenQA.Selenium.Support.UI;

public static class WaitHelpers
{
    public static IWebElement WaitForElementToBeVisible(IWebDriver driver, By locator, int timeoutInSeconds = 10)
    {
        WebDriverWait wait = new WebDriverWait(driver, TimeSpan.FromSeconds(timeoutInSeconds));
        return wait.Until(SeleniumExtras.WaitHelpers.ExpectedConditions.ElementIsVisible(locator));
    }

    public static IWebElement WaitForElementToBeClickable(IWebDriver driver, By locator, int timeoutInSeconds = 10)
    {
        WebDriverWait wait = new WebDriverWait(driver, TimeSpan.FromSeconds(timeoutInSeconds));
        return wait.Until(SeleniumExtras.WaitHelpers.ExpectedConditions.ElementToBeClickable(locator));
    }
}
```
```
public class BasePage
{
    protected IWebDriver driver;

    public BasePage(IWebDriver driver)
    {
        this.driver = driver;
    }

    protected IWebElement WaitAndFindElement(By locator)
    {
        return WaitHelpers.WaitForElementToBeVisible(driver, locator);
    }

    protected void ClickElement(By locator)
    {
        WaitHelpers.WaitForElementToBeClickable(driver, locator).Click();
    }

    protected void EnterText(By locator, string text)
    {
        var element = WaitHelpers.WaitForElementToBeVisible(driver, locator);
        element.Clear();
        element.SendKeys(text);
    }
}
```
Best practices

Avoid mixing implicit + explicit waits: can cause unexpected delays.

Use core-level waits: tests stay clean and maintainable.

FluentWait for unstable elements: better than fixed sleeps.

Integrate with Page Object Model (POM): keep waits inside page actions.

Global timeout constants: define once (e.g., DefaultTimeout = 10s) to keep framework consistent.

## Remote services usage (like BrowserStack or SauceLabs)
BrowserStack and SauceLabs are cloud-based platforms that let you test websites and applications on real browsers, operating systems, and devices remotely, without needing to maintain your own physical lab.

BrowserStack: Focuses on providing real devices and browsers for manual and automated testing.

SauceLabs: Offers similar features but with more emphasis on automated testing frameworks and CI/CD integrations.

Key benefit: You don’t need dozens of devices or multiple OS environments locally.
## Using http authentication
driver.Navigate().GoToUrl("http://username:password@yourwebsite.com");

## Work with cookies
driver.Manage().Cookies.AddCookie(new Cookie("key", "value"));


## Work with shadow elements
<custom-element id="myComponent">
  #shadow-root (open)
    <button id="shadowBtn">Click Me</button>
</custom-element>
The <button> is inside the shadow DOM.
```
// Locate the shadow host
var shadowHost = driver.FindElement(By.CssSelector("#myComponent"));

// Access the shadow root using JavaScript
var shadowRoot = (IJavaScriptExecutor)driver
                 .ExecuteScript("return arguments[0].shadowRoot", shadowHost);

// Find the button inside the shadow root
var shadowButton = (IWebElement)((IJavaScriptExecutor)driver)
                 .ExecuteScript("return arguments[0].querySelector('#shadowBtn')", shadowRoot);

// Click the button
shadowButton.Click();

```


You cannot access it directly via driver.FindElement(By.Id("shadowBtn")).
var shadowHost = driver.FindElement(By.CssSelector("#shadowHost"));
var shadowRoot = (IJavaScriptExecutor)driver).ExecuteScript("return arguments[0].shadowRoot", shadowHost);

## Support of a multi-platform/multi-devices solution
// Example using Appium for mobile: new AndroidDriver<AndroidElement>(new Uri("http://localhost:4723/wd/hub"), desiredCapabilities);

