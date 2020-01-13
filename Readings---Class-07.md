# Express

> Express.js is a framework and node module for the simplification of web and mobile applications using Node. 

## Express Routing

### Event Driven System
``` app.get('/example', (req, res) => {}); ```

- Similar syntax to vanilla JS or JQuery
- When there is an *event* on the /example route : Invoke the provided Callback Function

### Request Object

- Often shortened to **req** in callback parameters.
- Defined by client
- Query Strings: ```example.com/?here=1&there=2 ``` => ```req.query.here = 1 and req.query.there = 2```
- Parameters: Exist for defined routes. If a route looked like /ex/:test req.params.test would parse and return whatever value existed after ex/. For example if the initiating URL was app.com/ex/1 req.params.test would be a value of 1. 

### Response Object

- Often shortened to **res** in callback parameters.
- Defined by server
- Has methods like send or status that tell Express how to format application data to match HTTP standards. 

## Express Middleware

### What does it do? 

- Middleware are functions between/in the middle of the beginning and end of the Web Request and Response cycle. 
- Each middleware function accepts request, response, and next as parameters
  - request represents the request object
  - response represents the response object
  - next invokes the next middleware function and enables passing variables between middleware.
- Two types of middleware
  - Application Middleware
    - Runs on every request that touches application
  - Route Middleware
    - Route specific middleware
    - Possibly many, but not every route

## Modularization of Code 

### Do it until it feels right
- Annoyance Driven Development
  - Where is the thing I need? Should be a quick question to answer.
- Single Responsibility Principle

## Server Testing

- Separate Production Server from Test Server 
- Mock whenever possible
- The functionality of your application should be as independent as possible. 
  - Therefore, testing your application shouldn't require outside dependencies. 
