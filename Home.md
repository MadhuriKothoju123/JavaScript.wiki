# Data Types

here are 8 basic data types in JavaScript.

Seven primitive data types:

* numbers of any kind: integer or floating-point, integers are limited by ±(253-1).

* bigint for integer numbers of arbitrary length. The "n" at the end means it's a BigInt.

* A string may have zero or more characters, there’s no separate single-character type.

* boolean for true/false.

* null for unknown values – a standalone type that has a single value null.

* undefined for unassigned values – a standalone type that has a single value undefined.

* symbol for unique identifiers.

* And one non-primitive data type:

* object for more complex data structures.

* The typeof operator allows us to see which type is stored in a variable.

* Usually used as typeof x, but typeof(x) is also possible.
Returns a string with the name of the type, like "string".
For null returns "object" – this is an error in the language, it’s not actually an object.


        // no error
        let message = "hello";
        message = 123456;

alert( "not a number" / 2 ); // NaN, such division is erroneous

### BigInt

     // the "n" at the end means it's a BigInt
        const bigInt = 1234567890123456789012345678901234567890n;


### string
        let name = "John";

        // embed a variable
        alert(`Hello, ${name}!`); // Hello, John!

        // embed an expression
        alert(`the result is ${1 + 2}`); // the result is 3 

        alert( "the result is ${1 + 2}" ); // the result is ${1 + 2} (double quotes do nothing)

### undefined
 let age;

        alert(age); // shows "undefined"


# Type Conversions
  type conversion is the process of converting data of one type to another.
Implicit Conversion - automatic type conversion
Explicit Conversion - manual type conversion


https://www.programiz.com/javascript/type-conversion

![image](https://github.com/MadhuriKothoju123/JavaScript/assets/155967784/296eaad4-65e4-4db0-b7bf-737a3708fdc9)

# Operators:

Addition +,
Subtraction -,
Multiplication *,
Division /,
Remainder %,
Exponentiation **

https://javascript.info/operators

# Break and continue:
![image](https://github.com/user-attachments/assets/ce0358db-625e-4139-a1d8-8c2969b450b3)

* Use switch: When handling multiple discrete, predictable values.
* Use if-else: When dealing with ranges, comparisons, or dynamic conditions.


