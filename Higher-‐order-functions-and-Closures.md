* Higher-Order Functions are about passing functions as arguments or returning functions from other functions, 
focusing on the structure and behavior of code.
* Closures are about accessing variables in the scope where the function was defined, 
focusing on how functions retain access to their lexical environment.

``` java script 
"function greet(name) {
    return `Hello, ${name}!`;
}

function higherOrderFunction(callback, value) {
    return callback(value);
}

console.log(higherOrderFunction(greet, 'John')); // "Hello, John!"

```
``` java script
function counter() {
    let count = 0;
    return function () {
        count += 1;
        return count;
    };
}

const increment = counter();
console.log(increment()); // 1
console.log(increment()); // 2
```