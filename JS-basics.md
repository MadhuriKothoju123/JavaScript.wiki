# difference between const let and var:

![image](https://github.com/user-attachments/assets/9b957d64-7ede-4f93-9915-c471ed0146f4)

![image](https://github.com/user-attachments/assets/40dc47fe-1f85-451e-ad9c-5856eeb811f2)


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

```java script
user["likes birds"] = true;
```
