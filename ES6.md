# Let and cost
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