# Express Routing and Connected API

## Routing within Express.js

An express route refers to the combination of an HTTP Method and a path for that method to act upon. 

````
EX: 
app.get('/', someHandler);
````

In this case we've established a route at the root level of our express application that will invoke someHandler in response to a HTTP GET request. 

The structure of an Express route is similar to a standard JavaScript Event Listener in that the route listens for requests to the URI specified as a path, in our case '/', identifies the HTTP Method accessing that route, and then invokes the associated callback function. 

The callback function can be described as **middleware** because it handles the transformation of data in the **middle** of the Web Request Response Cycle. 

## Route Parameters

Route parameters are values scraped from specified segments of a URL/I and that are specified in the routes one develops. They are accessible via ```req.params```


## Response Methods

| Method         | Description                                                                          |
| -------------- |:------------------------------------------------------------------------------------:|
|res.download()  | Downloads File                                                                       |
|res.end()       | End the response                                                                     |
|res.json()	     |Send a JSON response.                                                                 |
|res.jsonp()	   |Send a JSON response with JSONP support.                                              |
|res.redirect()  |	Redirect a request.                                                                 |
|res.render()	   | Render a view template.                                                              |
|res.send()	     | Send a response of various types.                                                    |
|res.sendFile()  | Send a file as an octet stream.                                                      |
|res.sendStatus()| Set the response status code and send its string representation as the response body.|


## Express Router

Use ```express.Router()``` to create an instance of the Express Router Object with contains methods for a complete routing/middleware system. This technique allows for further modularization of Express Applications.  

## Additional Information
```
app.use(<some expression>)
```
Allows for the global use of application middleware. 

Characters ?,+,*,$, and () must be escaped within path strings. 