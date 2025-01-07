# difference between const let and var:

![image](https://github.com/user-attachments/assets/9b957d64-7ede-4f93-9915-c471ed0146f4)

![image](https://github.com/user-attachments/assets/40dc47fe-1f85-451e-ad9c-5856eeb811f2)
# Pure Functions and Immutability
* Pure Functions 
* A pure function is a function that Always returns the same output for the same input.

* Immutability refers to the concept where an object’s state cannot be modified after it is created.
 Instead of changing the original object, a new object is created with the updated values.
 This concept is widely used in functional programming to avoid side effects and make functions predictable.

``` java script
function add(a, b) {
    return a + b;
}
console.log(add(2, 3)); // 5

let count = 0;
function increment() {
    count += 1;
    return count;
}
console.log(increment()); // Output depends on external `count`


```


# objects


* objects are in figure brackets {…}
* Ite as list of properties in the form of key and value and each key is string.
* We can imagine an object as a cabinet with signed files. Every piece of data is stored in its file by the key. It’s easy to find a file by its name or add/remove a file.

## way of creating an object
* Two wats of creating an object
```java script
let user = new Object(); // "object constructor" syntax
let user = {};  // "object literal" syntax
```

## [Literals and properties]

```java script
let user = {     // an object
  name: "John",  // by key "name" store value "John"
  age: 30        // by key "age" store value 30
};
```
## way of accessing objects
```java script
// get property values of the object:
alert( user.name ); // John
alert( user.age ); // 30
```
##remove the property from object using  "Delete" Operator
``` java script
delete user.age;
console.log(user);
```
##  multiword property key name must be quoted
``` java script
let user = {
  name: "John",
  age: 30,
  "likes birds": true  // multiword property name must be quoted
};
```
## [Square brackets] used when we use key other than single string word(special characters, numbers, multiword)
* In short, there are no limitations on property names. They can be any strings or symbols (a special type for identifiers, to be covered later).
```java script
user["likes birds"] = true;

console.log(user["likes birds"];
let fruit = prompt("Which fruit to buy?", "apple");

let bag = {
  [fruit]: 5, // the name of the property is taken from the variable fruit
};

alert( bag.apple );
```
##[Property existence test, “in” operator]
* using this we can get to know whether key is there or not in object
```java script
let obj = {
  test: undefined
};

alert( obj.test ); // it's undefined, so - no such property?

alert( "test" in obj ); // true, the property does exist!

```
## [The "for..in" loop]

``` java script
for (key in object) {
  // executes the body for each key among object properties
}

let user = {
  name: "John",
  age: 30,
  isAdmin: true
};

for (let key in user) {
  // keys
  alert( key );  // name, age, isAdmin
  // values for the keys
  alert( user[key] ); // John, 30, true
}

```
## order of the properties in an object when we do for loop
* As they are numbers, they go in ascending sorted order 
```
let codes = {
  "49": "Germany",
  "41": "Switzerland",
  "44": "Great Britain",
  // ..,
  "1": "USA"
};

for (let code in codes) {
  alert(code); // 1, 41, 44, 49
}
```
*So, "49" is an integer property name, because when it’s transformed to an integer number and back, it’s still the same. But "+49" and "1.2" are not:
* …On the other hand, if the keys are non-integer, then they are listed in the creation order, for instance:
```java script
let user = {
  name: "John",
  surname: "Smith"
};
user.age = 25; // add one more

// non-integer properties are listed in the creation order
for (let prop in user) {
  alert( prop ); // name, surname, age
}
```
![image](https://github.com/user-attachments/assets/d4d7956b-7e15-4e52-a902-2bb2e73692c0)

![image](https://github.com/user-attachments/assets/831a42a5-2915-479d-9675-5636292e67b7)

##typeOf
* know the type of the Data variable
