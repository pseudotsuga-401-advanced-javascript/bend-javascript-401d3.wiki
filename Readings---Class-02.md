#Classes, Inheritance, Functional Programming

## Classes and Inheritance

JavaScript Objects use prototype-based inheritance which is similar in some ways to class-based inheritance found in some other languages. 

> Using the **class** and **extends** keywords will still use prototype-based inheritance under the hood, but they exist as syntactic sugar for greater legibility of code. 

Prototype-based inheritance enables objects and their descendants to use a shared pool of properties and methods, but still allows for the descendants themselves to have unique features. 

## Functional Programming

Functional Programming is a way of modelling software architecture as an interconnected network of functions. This style of programming differentiates between _pure_ and _impure_ functions where pure functions can be defined as follows:
> A pure function will always return the same output for any given input, and is additionally state-independent. 

In JavaScript functions are first-class citizens and this is the key to functional programming. Some functions are higher-order functions meaning they operate on other functions and this allows greater complexity of an application. Input/Output sequences can stack and more interesting interactions can occur and be easily represented with from a Functional Programming perspective. 

## Errors

Good error messages contain the following:
1. a timestamp so that a timeline of the error can be made
2. a message about the problem that occurred
3. a message about the cause of the problem
4. a consistent format (so that it can be parsed and searched)
5. a severity level (low, med high) or (0 - 10)

Depending on the context it occurs in, sometimes an error will crash an application but sometimes an error is allowable or the cost of the application/server crashing greatly outweighs the value lost in one unhandled error. In these cases the **try** and **catch** syntax allow both error handling and logging. 
