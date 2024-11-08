
***
# String immutable

## 2 ways of declaring string
``` java script
let name = "John";
let templateLiteralString = `Hello, ${name}!
let stringObject = new String("Hello, World!");
```
## Basic String Methods

### length
* length: Returns the length of the string.
```java script
let str = "Hello";
console.log(str.length);
```
### charAt(index)
* charAt(index): Returns the character at the specified index.
```java script
console.log("Hello".charAt(1)); // "e"
```
### charCodeAt(index)
*  charCodeAt(index): Returns the UTF-16 code (Unicode) of the character at the specified index.

``` java script

console.log("Hello".charCodeAt(1)); // 101
```
### concat(str1, str2, ...)
* concat(str1, str2, ...): Combines multiple strings into one.
``` java script
let greeting = "Hello";
console.log(greeting.concat(" ", "World")); // "Hello World"

```
### includes(searchString, position):
* includes(searchString, position): Checks if a string contains a specified substring.
``` java script
console.log("Hello World".includes("World")); // true
console.log( "Widget".includes("id") ); // true
console.log( "Widget".includes("id", 1) ); // false, from position 3 there is no "id"

```
### endsWith(searchString)
* endsWith(searchString, length): Checks if a string ends with a specified substring.
```java script
console.log("Hello World".endsWith("World")); // true
```
### startsWith(searchString):
* startsWith(searchString, position): Checks if a string starts with a specified substring.
``` java script
console.log("Hello World".startsWith("Hello")); // true

```
### indexOf(searchString, position)
* indexOf(searchString, position): Returns the index of the first occurrence of a substring.
``` java script
console.log("Hello World".indexOf("o")); // 4
```
### lastIndexOf(searchString, position)

``` java script
* lastIndexOf(searchString, position): Returns the index of the last occurrence of a substring.
console.log("Hello World".lastIndexOf("o")); // 7

```

## String Manipulation Methods
### slice(start, end)
*slice(start, end): Extracts a section of a string and returns it as a new string.
``` java script
console.log("Hello World".slice(0, 5)); // "Hello"
```
### substring(start, end)
* substring(start, end): Similar to slice, but does not accept negative indexes.
``` java script
console.log("Hello World".substring(0, 5)); 
```
* If you see in below example we the substring method is returning nothing, and slice is returning entire string again
![image](https://github.com/user-attachments/assets/f6c013d5-4e04-469b-86db-2feb4be39726)

``` java script 










