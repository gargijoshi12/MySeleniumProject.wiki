
Api :
All reponse code
Header - how do you set rule only xml/json body is being passed - look for accept and content-type
Schema level validation
Code snippet for GET/POST/PUT
Diff b/w PUT and post,patch
Pojo classes
How to validate response having array of json objects
Authentications - Basic,OAuth
How to pass the Oauth token to all other methods

1xx - Informational response 100 Continue, 101 Switching Protocols, 102 Processing, 103 Early Hints
2xx - Successful responses 200-OK, 201 -Created, 202 -accepted, 204 - nocontent, 205 -reset content
3xx - Redirection responses 300- multiple choices, 301 - moved permenently, 302 Found (or Moved Temporarily), 304 Not Modified:
4xx - Client Error 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found
5xx - Server Error

Basic Authentication:

Basic authentication is a simple authentication scheme built into the HTTP protocol.
It involves sending the username and password credentials encoded in Base64 format with each HTTP request.
While easy to implement, it has security limitations as the credentials are sent in plaintext, making them susceptible to interception.
Basic authentication is typically used over HTTPS connections to mitigate security risks.
OAuth (Open Authorization):

OAuth is an authorization framework that allows third-party services to access a user's resources without exposing their credentials.
It enables users to grant access to their resources (e.g., data, profile) to another application (referred to as a client) without sharing their credentials.
OAuth operates through the exchange of access tokens, which are short-lived credentials that grant specific permissions to the client application.
OAuth provides better security and user privacy compared to Basic Authentication, as it does not expose the user's credentials to the client application.
It is widely used in modern web applications, especially in scenarios involving APIs, single sign-on (SSO), and delegated authorization.
In summary, Basic Authentication is a straightforward mechanism for authenticating users using their credentials, while OAuth is a more secure and flexible framework for delegating access to user resources without exposing their credentials. Depending on the requirements and security considerations of the application, one or both of these authentication mechanisms may be employed.



The GET Method
GET is used to request data from a specified resource.

The POST Method
POST is used to send data to a server to create/update a resource.

The PUT Method
PUT is used to send data to a server to create/update a resource.

The DELETE Method
The DELETE method deletes the specified resource.

The PATCH Method
The PATCH method is used to apply partial modifications to a resource.

POST creates a resource. PUT replaces a resource. PATCH updates a resource.
<img width="898" height="355" alt="image" src="https://github.com/user-attachments/assets/0069b58f-c0b1-4f35-b399-298a5b7184e2" />



```
 var client = new RestClient("https://jsonplaceholder.typicode.com");

        // Create a RestRequest instance for the endpoint you want to send the request to
        var request = new RestRequest("posts", Method.POST);

        // Add request headers if needed
        request.AddHeader("Authorization", "Bearer YOUR_ACCESS_TOKEN");
        request.AddHeader("User-Agent", "MyApp/1.0");
        request.AddHeader("Accept", "application/json");

        // Set the request body (payload)
        request.AddJsonBody(new { title = "foo", body = "bar", userId = 1 });

        // Execute the request and handle the response
        IRestResponse response = client.Execute(request);
        if (response.IsSuccessful)
        {
            Console.WriteLine("Request successful!");
            Console.WriteLine("Response Body:");
            Console.WriteLine(response.Content);
        }
        else
        {
            Console.WriteLine($"Failed to retrieve data. Status code: {response.StatusCode}");
        }
```
```
 // Create a RestClient instance
        var client = new RestClient("https://jsonplaceholder.typicode.com");

        // Create a RestRequest instance for the endpoint you want to send the request to
        var request = new RestRequest("posts/{postId}", Method.GET);

        // Add URL segment parameter (if needed)
        request.AddUrlSegment("postId", "1");

        // Add request headers if needed
        request.AddHeader("Authorization", "Bearer YOUR_ACCESS_TOKEN");
        request.AddHeader("User-Agent", "MyApp/1.0");
        request.AddHeader("Accept", "application/json");

        // Execute the request and handle the response
        IRestResponse response = client.Execute(request);
        if (response.IsSuccessful)
        {
            Console.WriteLine("Request successful!");
            Console.WriteLine("Response Body:");
            Console.WriteLine(response.Content);
        }
        else
        {
            Console.WriteLine($"Failed to retrieve data. Status code: {response.StatusCode}");
        }
```

Post post = JsonConvert.DeserializeObject<Post>(response.Content);
public class Post
    {
        public int UserId { get; set; }
        public int Id { get; set; }
}

```
 string baseUrl = "https://api.example.com";
        string token = "YOUR_OAUTH_TOKEN";

        // Create a RestClient instance
        var client = new RestClient(baseUrl);

        // Add OAuth token to the default request headers
        client.AddDefaultHeader("Authorization", $"Bearer {token}");

        // Example GET request
        var getRequest = new RestRequest("posts/1", Method.GET);
        var getResponse = client.Execute(getRequest);
        Console.WriteLine($"GET Response: {getResponse.Content}");

        // Example POST request
        var postRequest = new RestRequest("posts", Method.POST);
        postRequest.AddJsonBody(new { title = "foo", body = "bar", userId = 1 });
        var postResponse = client.Execute(postRequest);
        Console.WriteLine($"POST Response: {postResponse.Content}");
```
create request and response classes

var request = new RestRequest($"/{bookId}", Method.PUT);

## Experience of working with at least two API's (REST, RESTful, SOAP, GraphQl) by using tools from related ones
REST API stands for Representational State Transfer API. It is a type of API (Application Programming Interface) that allows communication between different systems over the internet. REST APIs work by sending requests and receiving responses, typically in JSON format, between the client and server.

<img width="800" height="247" alt="image" src="https://github.com/user-attachments/assets/eef04edc-9b81-4c33-94a2-48e6ef139d1b" />


##Can handle most used authentication methods(Basic, bearer token, api_key) 
Basic Authentication: The client sends a username and password (encoded in Base64) in the Authorization header.
Header format: Authorization: Basic <base64_encoded_username:password>

Bearer Token: The client sends a security token in the Authorization header. The name "bearer" means that anyone in possession ("the bearer") of the token can access the protected resource.
Header format: Authorization: Bearer <token>
Example: This method is commonly used with [OAuth 2.0](https://oauth.net/2/) and JSON Web Tokens (JWT). Access tokens often have a limited lifespan and can be revoked.

API Key: The API key is a unique, generated value assigned to a user or application. While it can be sent in a query string (not recommended for security), the better practice is to include it in the Authorization header or a custom header.
Header format (standard practice): Authorization: Apikey <api_key>
Header format (custom): X-API-Key: <api_key> (This depends on the API's specific documentation)
Example: API keys are typically long-lived and used to identify the application making a request, not an individual user. They are often used for rate limiting and traffic monitoring. 

OAuth is an open, token-based [authorization](https://www.descope.com/learn/post/authorization) framework that allows users to grant access to their private resources on one application to another application without giving away their identity details. For example, a Twitter user can authorize Medium to access their profile, read their Tweets, or post to their feed without having to give Medium their Twitter credentials.
Yes, using your Google account to create or log in to a Canva account is a classic example of OAuth (specifically OAuth 2.0) combined with OpenID Connect (OIDC). 
In 2026, this remains the primary method for "Social Login" or "Single Sign-On" (SSO) because it allows you to delegate your identity to a trusted provider. 
How it Works (The OAuth Flow)
When you click "Continue with Google" on [Canva](https://www.canva.com/), the following secure process occurs behind the scenes:
Redirection: Canva redirects you to Google’s secure authorization server.
Consent: Google asks if you want to share specific information (called "scopes") with Canva—typically your name, email address, and profile picture.
The "Key" (Token): Once you click "Allow," Google sends a temporary authorization code back to Canva.
Exchange: Canva’s servers exchange that code for an access token and an ID token.
Access: Canva uses the access token to fetch your profile details from Google’s servers to create your account
## Work with cookies: add, remove 
A cookie is a small text file, also known as an HTTP or browser cookie, created by a web server and stored on a user's device by their web browser 
Types:
[Session Cookies]: Temporary, deleted after the browser is closed.
[Persistent Cookies]: Remain on the device for a set period or until manually deleted.
[First-Party Cookies]: Set by the website the user is visiting.
[Third-Party Cookies]: Set by domains other than the one the user is currently visiting, often used for tracking and targeted advertising.
```
using OpenQA.Selenium;
using OpenQA.Selenium.Chrome;
// ... other usings

// Initialize the WebDriver (example with Chrome)
IWebDriver driver = new ChromeDriver();

try
{
    driver.Navigate().GoToUrl("https://www.example.com");

    // Create a new cookie object (you can also set other attributes like domain, path, expiry)
    Cookie newCookie = new Cookie("cookieName", "cookieValue");

    // Add the cookie to the current browser context
    driver.Manage().Cookies.AddCookie(newCookie);
    
    Console.WriteLine("Cookie 'cookieName' added.");
}
finally
{
    // Clean up
    // driver.Quit();
}

```
1. Bypassing Login to Save Time
Instead of filling out a login form for every test, you can perform the login once, capture the session cookie, and inject it into subsequent tests to skip directly to the dashboard. 
2. Testing Regional Content (Currency/Language)
Websites often use cookies to remember user preferences like currency or language. You can automate the verification of these settings without interacting with preference menus.

## Ability to serialize/deserialize requests and responses from/to business object models

## Theoretical knowledge about mocking (mock, fake, dummy, spy, stub)
Mocking in C# API test automation involves replacing real dependencies (like database access or external API calls) with controlled, simulated objects to isolate the component being tested. The primary types of test doubles used are: 
Dummy: A placeholder object passed around but never actually used or interacted with. It's often used to fill parameter lists.
Fake: A simple implementation with limited functionality that "behaves" like the real dependency but without the complexity (e.g., an in-memory database).
Stub: An object that provides canned answers to calls made during the test. It's used for state-based verification by checking the returned values.
Spy: Similar to a stub, it also records information about how it was called (e.g., how many times a specific method was invoked, with what parameters). It's used for behavior-based verification.
Mock: A "smart" spy/stub pre-programmed with expectations about how it will be used. It can verify these expectations automatically during verification steps (e.g., ensuring a specific method was called exactly once). 

yet to unnderstand from video

## Ability to upload/download files
RestSharp simplifies file uploads by abstracting the multipart/form-data process, which is the standard way to upload files in an API request. 

```
var client = new RestClient("https://api.example.com/upload");
var request = new RestRequest(Method.POST);

// Add the file to the request
request.AddFile("fileParameterName", "/path/to/your/local/file.txt"); 

// Execute the request
IRestResponse response = client.Execute(request);

// Assert the response status code
// Assert.That(response.StatusCode, Is.EqualTo(HttpStatusCode.OK));

```
Downloading files with RestSharp typically involves retrieving the response as a byte array (RawBytes) and then saving it to a local location. 

```
var client = new RestClient("https://api.example.com/download/file.pdf");
var request = new RestRequest(Method.GET);

// Execute the request
IRestResponse response = client.Execute(request);

if (response.IsSuccessful)
{
    // Get the file bytes from the response
    byte[] fileBytes = response.RawBytes;

    // Define the local path to save the file
    string downloadPath = Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.Desktop), "downloaded_file.pdf");

    // Save the bytes to a file
    File.WriteAllBytes(downloadPath, fileBytes);
}

```
## Able to create policies (by using Polly package is ok): retry policy, circuit brakers, setting timeouts
Yes, you can use the [Polly library for .NET](https://github.com/App-vNext/Polly) in C# to implement retry, circuit breaker, and
1. Retry Policy
A retry policy automatically retries an operation a specified number of times if it fails due to a transient issue
```
using Polly;
using Polly.Extensions.Http;
using System.Net.Http;
using System.Threading.Tasks;

// Define a retry policy that handles transient HTTP errors (e.g., 5xx status codes)
// and retries the operation 3 times with exponential backoff.
var retryPolicy = HttpPolicyExtensions
    .HandleTransientHttpError() // Handles network issues and 5xx status codes
    .OrResult(msg => msg.StatusCode == System.Net.HttpStatusCode.NotFound) // Optionally handle specific status codes
    .WaitAndRetryAsync(3, retryAttempt => TimeSpan.FromSeconds(Math.Pow(2, retryAttempt))); // Exponential backoff

// Example usage in an API test method:
await retryPolicy.ExecuteAsync(async () =>
{
    var client = new HttpClient();
    // Your API call logic here
    HttpResponseMessage response = await client.GetAsync("https://api.example.com/data");
    response.EnsureSuccessStatusCode(); // Throws if not success status code, which Polly will catch
});

```
2. Circuit Breaker Policy
A circuit breaker policy monitors failures and, if a certain threshold is reached, "breaks the circuit" to prevent further requests for a set period. This stops an unreliable API from overwhelming your application (or test suite) with continuous failed attempts. 
```
using Polly;
using System.Net.Http;
using System.Threading.Tasks;

// Define a circuit breaker policy: break after 3 consecutive failures for 30 seconds.
var circuitBreakerPolicy = Policy
    .Handle<HttpRequestException>() // Handles network exceptions
    .Or<Exception>() // Handles other relevant exceptions
    .CircuitBreakerAsync(
        
        // Number of consecutive failures to break the circuit
        handledEventsAllowedBeforeBreaking: 3, 
        
        // Duration the circuit stays broken
        durationOfBreak: TimeSpan.FromSeconds(30), 
        
        // Optional: Action to take when the circuit breaks
        onBreak: (exception, breakDelay) => {
            Console.WriteLine($"Circuit breaking for {breakDelay.TotalSeconds} seconds due to {exception.Message}");
        },
        
        // Optional: Action to take when the circuit resets
        onReset: () => {
            Console.WriteLine("Circuit reset.");
        }
    );

// Example usage in an API test method:
await circuitBreakerPolicy.ExecuteAsync(async () =>
{
    var client = new HttpClient();
    // Your API call logic here
    await client.GetAsync("https://api.example.com/unreliable-endpoint");
});
```
3. Timeout Policy
A timeout policy limits the duration of an operation and throws a TimeoutRejectedException if the operation exceeds the specified time. This prevents tests from hanging indefinitely due to slow responses. 
```
using Polly;
using Polly.Timeout;
using System.Net.Http;
using System.Threading.Tasks;

// Define a timeout policy that cancels the operation if it takes longer than 5 seconds.
var timeoutPolicy = Policy
    .TimeoutAsync(TimeSpan.FromSeconds(5), TimeoutStrategy.Pessimistic);

// Example usage in an API test method:
try
{
    await timeoutPolicy.ExecuteAsync(async () =>
    {
        var client = new HttpClient();
        // Your potentially slow API call logic here
        await client.GetAsync("https://api.example.com/slow-endpoint");
    });
}
catch (TimeoutRejectedException ex)
{
    Console.WriteLine($"API call timed out: {ex.Message}");
}
```

## Ability to return fake response, creating stubs by using any mocking tool from related ones


## Understanding what is contract testing, experience with contract testing (pet project would be ok)
1. What is Contract Testing?
Contract testing validates the interaction points between two services without requiring a full integrated environment
contract will happen between consumenr and service provider

