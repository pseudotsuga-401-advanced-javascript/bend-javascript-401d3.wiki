# API Server

## Express Router Parameters
In Express, parameters for routes follow the common format of:
```app.get('/foo/:bar', (req, res) => { //Do some stuff })```
where the colon and the word preceeding it establish access methods for parameters on that route.

Express allows for placing middleware only on routes with matching paramets using the Router object in a manner like this:
```router.param('<parameter name>', <middleware function>);```

## Sub Documents in Mongoose

Mongoose is a schema driven ORM (Object Relational Map). By default all noSQL databases have very little initial structure. Mongoose allows us to design and implement a structure for our MongoDB databases.

Subdocuments are an extension of this concept in that they allow nested data models -- a closer reflection of the real world. 

Subdocuments must be populated by hand. 

## Joining Data/Documents in Mongo 

Oftentimes multiple data models should be linked and joined in some way in real time. Imagine a library model, with submodels for books. When you add or remove a book that should reflect a change in the library so other patrons know what's available, and the book itself would likely have many properties that need to be updated.

noSQL databases don't inherently join, and joining them is considered an anti-pattern. 

- ```populate()``` is a method we can use in Mongoose to connect two collections.
  - Method 1: physically joined using references
  - Method 2: Virtual Population
      - Create a virtual field in a document which points to a field in another document.
      - In pre('find') you do a collection on the fly which can be more efficient than storing the relation. 

- Pre/Post Hooks(middleware)
  - Hooks enable logic injection at certain stages of the data's movement. 
  - EX: validation, normalization



