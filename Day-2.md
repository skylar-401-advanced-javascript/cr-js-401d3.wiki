* immutable doesn't change the original array (map, etc)
* mutable does change original array (sort, splice, etc)
* pure function, only returns from values gives (function(a,b) => return a+b)
* functional has no side effects, and is single purpose (map, filter, reduce, etc)
* .call - changes the this in a constructor to the this in another constructor
* .assign - assign new objects to the first argument given in the .assign
* class - easier way to construct inheritance (class className2 extends className1 {})
* factory - function that returns an object
* super calls the immediate parent
* call, bind, and apply allow you to specify context for functions without the this
* bind attaches object to a function
* call receive object to use as context pass in argument at end
* apply receive object to use as context pass in array of arguments at end