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
```
### endsWith(searchString, length)
* endsWith(searchString, length): Checks if a string ends with a specified substring.
```java script
console.log("Hello World".endsWith("World")); // true
```
### startsWith(searchString, position):
* startsWith(searchString, position): Checks if a string starts with a specified substring.
``` java script
console.log("Hello World".startsWith("Hello")); // true

```
### indexOf(searchString, position)
* indexOf(searchString, position): Returns the index of the first occurrence of a substring.
``` java script
console.log("Hello World".indexOf("o")); // 4
```
###lastIndexOf(searchString, position)

``` java script
* lastIndexOf(searchString, position): Returns the index of the last occurrence of a substring.
console.log("Hello World".lastIndexOf("o")); // 7

```









