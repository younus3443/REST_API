# REST API

REST API stands for Representational State Transfer API. It is a type of API (Application Programming Interface) that allows communication between different systems over the internet. REST APIs work by sending requests and receiving responses, typically in JSON format, between the client and server.

## How REST APIs work
REST APIs communicate through HTTP requests to perform standard database functions like creating, reading, updating and deleting records (also known as CRUD) within a resource.

For example, a REST API would use a GET request to retrieve a record. A POST request creates a new record. A PUT request updates a record, and a DELETE request deletes one. All HTTP methods can be used in API calls. A well-designed REST API is similar to a website running in a web browser with built-in HTTP functionality.

## Common HTTP Methods Used in REST API

### GET Method

The HTTP GET method is used to read (or retrieve) a representation of a resource. In the safe path, GET returns a representation in XML or JSON and an HTTP response code of 200 (OK). In an error case, it most often returns a 404 (NOT FOUND) or 400 (BAD REQUEST).

    GET /users/123 

### POST Method

The POST method is commonly used to create new resources. It is often used to create subordinate resources related to a parent resource. Upon successful creation, the server returns HTTP status 201 (Created) along with a Location header pointing to the newly created resource.

    POST /users
    { 
    "name": "Anjali", 
    "email": "gfg@example.com"
    }
### PUT Method

PUT is an HTTP method used to update or create a resource on the server. When using PUT, the entire resource is sent in the request body, and it replaces the current resource at the specified URL. If the resource doesn’t exist, it can create a new one.

    PUT /users/123
    { 
    "name": "Anjali", 
    "email": "gfg@example.com"
    }

### DELETE Method

 It is used to delete a resource identified by a URI. On successful deletion, return HTTP status 200 (OK) along with a response body

    DELETE /users/123

#### Features of REST APIs

- **Stateless:** Each request from a client to a server must contain all the information the server needs to fulfill the request. No session state is stored on the server.
- **Client-Server Architecture:** RESTful APIs are based on a client-server model, where the client and server operate independently, allowing scalability.
- **Cacheable:** Responses from the server can be explicitly marked as cacheable or non-cacheable to improve performance.
- **Uniform Interface:** REST APIs follow a set of conventions and constraints, such as consistent URL paths, standardized HTTP methods, and status codes, to ensure smooth communication.
- **Layered System:** REST APIs can be deployed on multiple layers, which helps with scalability and security.

#### Real world Example of Rest APIs : 

- Social Media: Integrating third-party platforms like Facebook, Twitter, and Instagram for features like login, sharing, and posting.
- E-Commerce: Managing products, processing payments, handling orders, and customer management.
- Geolocation Services: GPS tracking, real-time location updates, and location-based services like finding nearby places.

- Weather Forecasting: Fetching weather data from external sources to provide real-time weather updates and forecasts.

## Resources:

- https://www.geeksforgeeks.org/node-js/rest-api-introduction
- https://www.ibm.com/think/topics/rest-apis
- https://restfulapi.net


