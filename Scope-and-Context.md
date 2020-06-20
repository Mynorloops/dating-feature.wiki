# What are Scope and Context?

## Scope: Inside or outside.
When coding you have two types of scopes, a global and a local scope. The global scope refers to variables that are accessible at any time in your code.The local scope is everything accessible withing the field of its own function.

_Example:_
`let name = "Mynoir Lupin" //This is my name which is now available all over the document.
console.log(name)//This shows my name
function changeNames() {//This function WONT change my name outside of its own local scope.
let name = "David Bowie"// This name is not available outside of this scope
}
console.log(name)//This will show Mynoir Lupin, since it's the let value of name is globally available to the rest of the document.`

As you can see on the example above, the `changeNames` function does not change the name outside of it's own local scope.

## Context: `This` is _this_
To explain it in a simple way, `this` is a value that depends on where you invoke it. If you open your window and `console.log(this)`, you will by default get everything that's in the object of the window. If you do it within a function, the context of `this` becomes that function's and it logs that function back. You can use this to call back the status of the object to understand its context.

_Example:_
`const context = {
insideOfContext(){
return.this;
}
}`

## Now in one sentence:
Scope is the values that are available within the code window, inside or outside of functions and context is where your code is being invoked and what affects it withing its own field.

* Engel, D. (2019, 11 juni). Scope vs. Context in JavaScript - Better Programming. Geraadpleegd op 20 juni 2020, van https://medium.com/better-programming/scope-vs-context-in-javascript-b31818f58558
* Gupta, D. (2019, 6 januari). Understanding Javascript ‘this’ keyword (Context). Geraadpleegd op 20 juni 2020, van https://towardsdatascience.com/javascript-context-this-keyword-9a78a19d5786