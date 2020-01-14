# HTTP and REST

## HTTP

> HTTP: HyperText Transfer Protocol - A **protocol** for the **transfer** of **HyperText** Documents

HTTP is:
- Stateless
- Built on the application layer (OSI Model)
- Following the client-server computing model
- Used for the transfer of just about anything

## HTTP Requests 
- Formatted in Text
- Transferred using Transmission Control Protocol (TCP)
- First line of an HTTP Request includes:
  - METHOD
  - URL
  - HTTP Version
- The line following is the first HTTP request header
- Subsequent headers are separated by a newline character
- Each header is a key - value pair separated by a colon. 
  - In the case of multiple key-value pairs within one header each pair is separated by a semi-colon.
- The header section of the request ends with a full empty line
- The optional body section begins after this empty line.

> Terms for describing HTTP Requests:
> - Safe: Used for data retrieval only and shouldn't affect server state
> - Idempotent: Requests to the same endpoint should return the same response
> - Cacheable: Requests that respond with information that can be cached by the client.


## HTTP Response
- HTTP Responses (similarly to HTTP Requests) are formatted in text and transferred using TCP
- The first line of an HTTP Response contains:
  - HTTP Version
  - Status Code - Universally standardized status indicator codes. [More Information](https://www.restapitutorial.com/httpstatuscodes.html)
  - Status Message - Application defined message sent along with a status code.
- Following these lines the response is formatted identically to the request, with headers and an optional body.

## REST
> REpresentational State Transfer: A general architecture style for the reference, manipulation, and transfer of data. Generally uses HTTP as the transfer protocol, but not necessarily.

- REST methods enable CRUD functionality over HTTP by way of REST Endpoints (URLs following a specific format). 
- The combination of a REST Method and an URI (Uniform Resource Identifier) should affect server state.
- Generally RESTful endpoints return data in a JSON format
- Helpful JSON properties include: 
  - count - # of results
  - rpp - results per page
  - page - URI for current page of results
  - next - URI for next page of results
  - previous - URI for former page of results
  - results - The data itself.

## Swagger.io

- A useful tool for automating the process of documenting RESTful applications and services. 

