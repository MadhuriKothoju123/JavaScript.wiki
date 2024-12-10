# Hoisting
* function and variable declarations to the top of their respective scope before executing the code
## Section 1: Code Before Execution
``` java script
console.log(greet());      // ?
console.log(myVar);        // ?
console.log(myLet);        // ?

function greet() {
    return "Hello!";
}

var myVar = "I am var";
let myLet = "I am let";

```
## Section 2: After Hoisting (How JavaScript "Sees" the Code)

``` java script
// Hoisted function declaration
function greet() {
    return "Hello!";
}

// Hoisted `var` declaration (initialized to undefined)
var myVar;

// `let` declaration is hoisted but in Temporal Dead Zone (TDZ)
let myLet;

// Now, the code executes as if it's written in this order:

console.log(greet());      // Output: Hello!
console.log(myVar);        // Output: undefined (var is hoisted but uninitialized)
console.log(myLet);        // Error: Cannot access 'myLet' before initialization

myVar = "I am var";
myLet = "I am let";

```

# var, Let and cost
![image](https://github.com/user-attachments/assets/baa7d34b-8c88-40f7-a0d1-d452619c1c91)

* variables declared with **var** are functional scoped and global scoped.
* Variables declared with var are hoisted to the top of their scope, meaning they’re moved to the top during runtime, though they remain undefined until assigned. this leads to unexpected bugs
* variables declared with **Let and const** are functional and block and global scoped.
* Variables declared with const cannot be reassigned after their initial assignment. However, if the variable holds a reference to an object or array, the contents of that object or array can still be modified.

``` java script 
console.log(a); // undefined (due to hoisting of `var`)
console.log(b); // ReferenceError: Cannot access 'b' before initialization
var globalVar = "I am a global var";
var a = 10;
let b = 20;
console.log(window.globalVar); // Output: I am a global var (in browser)
```
* The Temporal Dead Zone (TDZ) is a behavior in JavaScript where variables declared with let and const are technically "hoisted"
 but cannot be accessed until the line in the code where they are initialized. 
If you try to access them before they’re declared, it throws a ReferenceError.

* Lexical Scope: Defines how variable access is structured in your code. Variables are accessible where they are written.
* Closure: Allows functions to retain access to variables in their lexical scope, even after the outer function has finished execution.

# Arrow functions
*  more concise syntax for writing functions in JavaScript.
*  Arrow functions do not have their own this context, arguments, or prototype.
* Simpler Syntax: Less code, easier to read.
* Lexical this: Inherits this from the enclosing scope, reducing confusion and errors.
* No arguments: Encourages rest parameters, which are more explicit and less error-prone.
* Better Suitability for Functional Programming: Concise and predictable, ideal for callbacks and higher-order functions.
# Default parameter
``` java script
function greet(name = "Guest") {
  console.log(`Hello, ${name}!`);
}
greet(); // Hello, Guest!
```
# Destructuring
``` java script
const person = { name: "John", age: 30 };
const { name, age } = person;
console.log(name); // John
```
# Template Literals
``` java script
const name = "Alice";
console.log(`Hello, ${name}!`);
```

# Error Handling
* Manage runtime errors using try-catch.
``` java script
try {
  let result = 10 / 0;
  if (result === Infinity) throw "Cannot divide by zero!";
} catch (error) {
  console.log("Error:", error);
} finally {
  console.log("Execution complete!");
}
```



