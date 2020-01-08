# Principles of Asynchronicity 

## Javascript Runtime

A runtime environment provides access to machine-code/resources that higher level programming languages typically wouldn't have. There are many different runtime environments for JavaScript, but for our class we focus on the V8 engine which underlies any chromium-based browser and Node.js. 

## Hoisting

Hoisting is the act of lifting or raising something and additionally carries the connotation of mechanical assistance. In the context of JavaScript it refers to the manner in which the compiler **lifts** function and variable declarations to the top of a given scope. This can have uniquely challenging implications on program functionality and should be kept in mind when encountering unexpected errors. Of course, best practice is to stay aware and avoid hoisting issues altogether. 
 
## The Call Stack

The V8 Engine and its derivatives are single-threaded so only one function can be resolved at a given time. As functions are called they are placed onto the top of the call stack. If another function is called before the original function can return it will be **stacked** on top of the first function. This process will continue until a function is able to complete its lifecycle and return. The resolution will cascade down the call stack and function calls will be removed one-by-one from the top down. 

## The Callback Queue

The V8 Engine only has the one call stack though, so any function call that takes an especially long time to resolve will hold up the return of all following function calls until it can return. Network speeds are typically significantly slower than computer processing speeds so this **single-threaded blocking behavior** has serious implications for web development. 

To resolve these issues the V8 engine enables **asynchronous** functions through very clever engineering. In the case of asynchronous functions the originating function call returns a callback which is then placed into the **Callback Queue**; a secondary staging area for functionality.  

## The Event Loop

## Javascript Callback Pattern

## Defining an Error First Callback

## Javascript Promise Pattern (promises)

## File System I/O

## Buffer

## Asynchronous Testing

## Mock Testing