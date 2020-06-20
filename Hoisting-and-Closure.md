## Hoisting: Up we go

The most simple way I can describe Hoisting is with the sentence "Bringing things up". It's behavior within javascript that brings values depending the [scope](https://github.com/Mynorloops/dating-feature/wiki/Context-And-Scope) of the object "back to the top of the document". So for example, if I were to console.log something that appears on a line of code that shows op later in the document, the process of hoisting makes the document read the available value as if it's on the top of the document, therefor allowing it to execute the console.log regardless of their position.

What you write:
`console.log(MyName)`
`const MyName = Mynoir Lupin;`

What hoisting make the document see:
`const MyName = Mynoir Lupin;`
`console.log(MyName)`

## Closure: Code Catharsis

A closure is a feature that gives a (inner) function within a (outer) function access to the enclosed local scope of said (outer) function.
It's created the moment the inner function is created and and serves to give access to values within itself, within the local scope of the parent function and the globally available values.


### Source
* Ram, P. (2019, 29 augustus). A simple guide to help you understand closures in JavaScript. Geraadpleegd op 20 juni 2020, van https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4
* Hoisting. (2019, 23 maart). Geraadpleegd op 20 juni 2020, van https://developer.mozilla.org/nl/docs/Glossary/Hoisting