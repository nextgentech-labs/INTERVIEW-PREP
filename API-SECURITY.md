# Table of Contents

1. What is API Testing?
2. Why API Testing is Important
3. REST vs SOAP APIs
4. Manual API Testing
5. API Automation Testing
6. API Testing Best Practices
7. Popular API Testing Tools
8. API Contract Testing
9. Common HTTP Methods
10. API Status Codes
11. API Mocking
12. API Versioning
13. API Load Testing
14. API Testing vs GUI Testing
15. Authentication in API Testing
16. Regression Testing
17. Common API Testing Challenges
18. API Security Testing
19. Common API Testing Techniques
20. Writing Effective API Test Cases
21. API Performance Testing
22. Unit Testing vs API Testing
23. Real-World API Testing Examples
24. Sample Postman Test Scripts
25. Common Interview Questions
26. Best Practices for Job Interviews
27. Conclusion

## What is an API?

API stands for Application Programming Interface. It provides a computer-friendly method for interacting between client and server. API acts as a bridge that enables different applications, services, or platforms to interact with each other, share information, and perform specific tasks. using web, Mobile App, Cloud Computing and more.


## What are the types of API?

1. Private APIs: Private APIs are internal to an enterprise and are only used for connecting systems and data within the business.

2. Public APIs: They are open to the public and may be used by anyone. There may not be some authorization and cast associated with these types of APIs.

3. Partner APIs: These are only accessible by authorized external developers to aid business-to-business partnerships.

4. Composite APIs: These combine two or more different APIs to address complex system requirements or behaviors.

## What are the different types of API ? 
**based on** : architectural styles or protocols used to build APIs.

- ## RESTful API

Rest stands for **Representational State Transfer**. Restful API is commonly used in web development to build scalable and efficient web services. Restful APIs provided a standardized and scalable approach building web services that can be consumed by various client access by different platforms. This is stateless and HTTP request methods used for interaction are GET,PUT,POST,DELETE. 

- ## GraphQL API

GraphQL is an API query language and runtime designed for flexible and efficient data retrieval from the server. It allows clients to specify exactly the data they need, which helps prevent over-fetching or under-fetching of data. Unlike RESTful APIs, which often require multiple endpoints to access different resources, GraphQL APIs typically have a single endpoint to handle all queries and mutations (data modifications).

A key feature of GraphQL is its schema, which is defined in a specific syntax and describes the types of data available and the relationships between them. The schema defines the structure of the API, including queries, mutations, and subscriptions. However, GraphQL does not use SQL. Instead, it uses its own language for defining the schema and querying the API.
- ## SOAP API

SOAP stands for Simple Object Access Protocol. SOAP API is commonly used in enterprise applications to build secure and reliable web services. Unlike RESTful APIs, SOAP APIs provide a more formalized and structured approach to communication between systems, especially when higher levels of security and transactional reliability are needed.

SOAP APIs rely on XML to encode their messages and use a WSDL (Web Services Description Language) to define the operations available, the format of messages, and the data types used. SOAP APIs can work over a variety of protocols like HTTP, SMTP, or TCP, not just HTTP. SOAP messages consist of an envelope that includes headers, body, and fault elements for error handling.

SOAP can be stateful or stateless, depending on the specific use case. It provides built-in features for security (via WS-Security) and transaction handling, making it suitable for complex, mission-critical applications.
## What is API Pentesting?


API penetration testing, or API pentesting, is a cybersecurity assessment that evaluates the security of an application programming interface (API). It involves simulating real-world cyber attacks to identify vulnerabilities, improper configurations, and design flaws. The goal is to strengthen the API's security and protect sensitive information from unauthorized access and data breaches since the logic for the API is a little bit different from backend due to the fact that it acts as middle man for handling data two-and-fro that's why it requires a dedicated pentest.

**To perform an API pentest effectively, organizations use a standard awareness document for developers and web application security i.e OWASP TOP 10 API.**
 
 # OWASP TOP 10 :

## Broken Object-Level Authorization 

Broken object-level authorization is a critical API security vulnerability that allows attackers to gain unauthorized access to sensitive data by bypassing authorization checks. Attackers do this by manipulating object ID values, parameters, and
authorization frameworks.
1. Verify that implement authorization checks with user policies and
hierarchy
2. Verify that API implementation does not rely on IDs sent from the client,
instead API should check IDs stored objects in the session.
3. Verify that server configuration is hardened as per the
recommendation of the application server and framework in use.
4. Verify that , API implementation checks authorization each time there
is a client request to access the database.
5. Verify that API is not using random guessable IDs ( UUIDs)

## Broken Authentication

Broken authentication and session management can enable attackers to impersonate valid users and compromise data privacy and infrastructure.
1. Verify all possible ways to authenticate all APIs
2. Verify that password reset APIs and one-time links also allow users to authenticate and should be strictly protected.
3. Verify API implements standards authentication, token generation, password storage, and Multi-factor authentication.
4. Verify that API uses stricter rate-limiting for authentication,
and implement lockout policies and weak password checks.
# API Testing & API Security Interview Preparation Guide (2026)

A complete guide to API Testing concepts, interview preparation, best practices, security testing, and real-world examples.

---



---

# 1. What is API Testing?

API Testing is a software testing practice that validates APIs (Application Programming Interfaces) directly without using the UI.

It verifies:

- Functionality
- Reliability
- Performance
- Security
- Response correctness
- Data integrity

API testing ensures that backend services work correctly under different conditions.

---

# 2. Why API Testing is Important

API testing is critical because modern applications rely heavily on APIs.

## Benefits

- Detects bugs early
- Faster than UI testing
- Improves software quality
- Supports automation
- Validates business logic
- Ensures secure communication
- Helps with microservices testing

## Real Example

A payment API should:

- Accept valid payments
- Reject invalid cards
- Return proper status codes
- Prevent duplicate transactions

---

# 3. REST vs SOAP APIs

| Feature | REST | SOAP |
|---|---|---|
| Architecture | Architectural style | Protocol |
| Data Format | JSON, XML | XML only |
| Performance | Faster | Slower |
| Security | Moderate | High |
| Flexibility | High | Rigid |
| Common Usage | Web & Mobile APIs | Enterprise systems |

---

# 4. Manual API Testing

Manual API testing involves sending requests using tools like:

- Postman
- Insomnia
- Curl

## Things to Validate

### Status Codes

```http
200 OK
201 Created
400 Bad Request
401 Unauthorized
500 Internal Server Error
Headers
Content-Type: application/json
Authorization: Bearer token
Response Body
{
  "id": 101,
  "name": "John"
}
5. API Automation Testing

Automation helps execute API tests repeatedly and efficiently.

Benefits
Faster execution
Regression testing
CI/CD integration
Better coverage
Reusable scripts
Common Frameworks
Postman + Newman
Rest Assured
PyTest
Karate
SuperTest
6. API Testing Best Practices
Recommended Practices
Use proper API documentation
Validate schema contracts
Test positive & negative scenarios
Automate regression tests
Add performance testing
Include security testing
Use test data management
Maintain reusable test scripts
7. Popular API Testing Tools
Tool	Usage
Postman	Manual & automation testing
SoapUI	SOAP & REST testing
JMeter	Load & performance testing
Rest Assured	Java API automation
PyTest	Python automation
Karate	BDD API testing
8. API Contract Testing

Contract testing verifies communication between services.

Common Contract Formats
OpenAPI
Swagger
JSON Schema
Example
{
  "type": "object",
  "required": ["id", "email"]
}
Benefits
Prevents breaking changes
Supports microservices
Ensures compatibility
9. Common HTTP Methods
Method	Purpose
GET	Retrieve data
POST	Create resource
PUT	Update resource
PATCH	Partial update
DELETE	Remove resource
Example
GET /users/1
POST /users
PUT /users/1
DELETE /users/1
10. API Status Codes
Code	Meaning
200	Success
201	Resource Created
204	No Content
400	Bad Request
401	Unauthorized
403	Forbidden
404	Not Found
500	Internal Server Error
Interview Tip

Always validate:

Status code
Response body
Response headers
Response time
11. API Mocking

API mocking simulates APIs when real services are unavailable.

Use Cases
Frontend testing
Third-party dependency simulation
Early development testing
Example
{
  "status": "success",
  "message": "Mock response"
}
12. API Versioning

Versioning helps maintain backward compatibility.

Common Formats
/api/v1/users
/api/v2/users
Why Important?
Supports old clients
Allows safe upgrades
Prevents breaking integrations
13. API Load Testing

Load testing measures performance under traffic.

Metrics
Response time
Throughput
Error rate
Concurrent users
Tools
JMeter
Gatling
k6
14. API Testing vs GUI Testing
API Testing	GUI Testing
Backend validation	Frontend validation
Faster	Slower
Stable	UI changes break tests
Better for automation	Visual testing
15. Authentication in API Testing
Common Authentication Methods
API Key
x-api-key: abc123
Basic Authentication
Authorization: Basic base64(username:password)
Bearer Token / OAuth2
Authorization: Bearer token
16. Regression Testing

Regression testing ensures new changes don't break existing functionality.

Best Practice

Run automated regression suites in CI/CD pipelines.

17. Common API Testing Challenges
Common Problems
Data dependency
Token expiration
Environment instability
Rate limiting
Asynchronous APIs
Large payload handling
Solution
Use mocks/stubs
Use dynamic test data
Add retry mechanisms
18. API Security Testing

API security testing ensures APIs are protected from attacks.

What to Test
Authentication

Verify only authorized users access resources.

Authorization

Ensure users only access allowed data.

Input Validation

Prevent:

SQL Injection
XSS
Command Injection
Encryption

Sensitive data should use HTTPS/TLS.

Rate Limiting

Prevent abuse using request throttling.

OWASP API Security Risks
Top Risks
Broken Object Level Authorization
Broken Authentication
Excessive Data Exposure
Lack of Rate Limiting
Security Misconfiguration
Injection Attacks
Example Security Test Cases
Scenario	Expected Result
Invalid token	401 Unauthorized
SQL injection payload	Request rejected
Access another user's data	403 Forbidden
Missing authentication	Access denied
19. Common API Testing Techniques
Positive Testing

Valid requests should succeed.

Negative Testing

Invalid requests should fail gracefully.

Boundary Testing

Test edge values.

Example:

{
  "age": -1
}
Performance Testing

Validate API under heavy traffic.

20. Writing Effective API Test Cases

Good API test cases should cover:

Functional validation
Security
Error handling
Edge cases
Response validation
Performance checks
Example Test Case
Scenario

Create a user successfully.

Request
POST /users
Payload
{
  "name": "Alice",
  "email": "alice@test.com"
}
Expected Result
Status code = 201
User ID generated
Response time < 2 seconds
21. API Performance Testing

Performance testing identifies bottlenecks.

Key Metrics
Latency
Throughput
CPU usage
Memory usage
Example

1000 concurrent requests should not crash the API.

22. Unit Testing vs API Testing
Unit Testing	API Testing
Tests individual methods	Tests system integration
Developer focused	QA focused
Fastest	Moderate speed
White-box testing	Black-box testing
23. Real-World API Testing Examples
Example 1 — Login API
Request
POST /login
Payload
{
  "username": "admin",
  "password": "admin123"
}
Expected Response
{
  "token": "jwt-token"
}
Example 2 — Get User API
Request
GET /users/101
Expected Status
200 OK
Example 3 — Negative Testing
Invalid Request
GET /users/999999
Expected Response
404 Not Found
24. Sample Postman Test Scripts
Validate Status Code
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});
Validate Response Time
pm.test("Response time is less than 500ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(500);
});
Validate JSON Response
pm.test("Response contains token", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.token).to.exist;
});
25. Common Interview Questions
Beginner Level
What is API testing?
Difference between REST and SOAP?
What are HTTP methods?
What are status codes?
Intermediate Level
Explain OAuth2.
What is contract testing?
How do you automate APIs?
What is mocking?
Advanced Level
Explain JWT authentication.
How would you test microservices?
How do you perform API security testing?
Explain rate limiting testing.
How would you test asynchronous APIs?
26. Best Practices for Job Interviews
Before Interview
Practice Postman
Learn HTTP deeply
Understand JSON/XML
Practice automation frameworks
Learn status codes
Important Topics
REST APIs
OAuth2/JWT
CI/CD integration
Microservices
API security
Load testing
Strong Resume Keywords
API Automation
Postman
Rest Assured
JMeter
OAuth2
CI/CD
Regression Testing
Contract Testing
Security Testing
27. Conclusion

API testing is one of the most important skills in modern software testing and backend quality assurance.

Mastering:

Functional testing
Automation
Security testing
Performance testing
Contract testing

will help you become job-ready for QA Automation Engineer, SDET, and API Test Engineer roles.

Consistent practice with real APIs, automation frameworks, and security testing tools will significantly improve your interview performance and real-world testing skills.

Bonus Learning Resources
Practice APIs
https://reqres.in
https://jsonplaceholder.typicode.com
https://dummyjson.com
Recommended Tools
Postman
JMeter
SoapUI
Rest Assured
PyTest
Karate DSL
Quick Revision Notes
GET = Retrieve
POST = Create
PUT = Update
DELETE = Remove
200 = Success
401 = Unauthorized
404 = Not Found
500 = Server Error


