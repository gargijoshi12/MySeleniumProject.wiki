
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
## Work with cookies: add, remove  
## Ability to serialize/deserialize requests and responses from/to business object models
## Theoretical knowledge about mocking (mock, fake, dummy, spy, stub)

## Ability to upload/download files
## Able to create policies (by using Polly package is ok): retry policy, circuit brakers, setting timeouts
## Ability to return fake response, creating stubs by using any mocking tool from related ones
## Understanding what is contract testing, experience with contract testing (pet project would be ok)


