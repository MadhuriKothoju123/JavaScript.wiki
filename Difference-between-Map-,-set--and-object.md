# Key Types
* Map: Keys can be any data type, including objects.
* Object: Keys are limited to strings and symbols; non-string keys get converted to strings
``` java script 
const map = new Map();
const objKey = { key: "value" };
map.set(objKey, "Hello");  // Uses an object as a key in Map
console.log(map.get(objKey));  // Output: "Hello"

const obj = {};
obj[objKey] = "Hello";  // Object key gets converted to "[object Object]"
console.log(obj[objKey]);  // Output: "Hello" but key becomes "[object Object]"
```
# Key Equality

``` java script
* Map: Uses strict equality (===) for key comparison.
* Object: Uses loose equality (==) which converts non-string keys to strings

``` java script
const map = new Map();
map.set(1, "number key");
map.set("1", "string key");
console.log(map.get(1));    // Output: "number key"
console.log(map.get("1"));  // Output: "string key" (different key)

const obj = {};
obj[1] = "number key";     // 1 gets converted to "1"
obj["1"] = "string key";   // Same key "1"
console.log(obj[1]);       // Output: "string key" (same key)
```

#  Iteration
* Map: Has built-in iteration support with for...of and forEach for both keys and values.
* Object: Requires additional functions (e.g., Object.keys(), Object.values(), or for...in) to iterate over keys and values.

``` java script
const map = new Map([["a", 1], ["b", 2]]);
map.forEach((value, key) => console.log(key, value));  // Output: a 1, b 2

const obj = { a: 1, b: 2 };
for (const key in obj) {
  if (obj.hasOwnProperty(key)) {
    console.log(key, obj[key]);  // Output: a 1, b 2
  }
}

```
# Size
``` java script

const map = new Map([["a", 1], ["b", 2]]);
console.log(map.size);  // Output: 2

const obj = { a: 1, b: 2 };
console.log(Object.keys(obj).length);  // Output: 2

```
# Map methods
``` java script
const set = new Set();

// Adding values
set.add(1);
set.add(2);
set.add(3);
set.add(2); // Duplicate, so it will be ignored

console.log(set.has(2)); // Output: true
console.log(set.size);   // Output: 3

// Iterating over a Set
for (const value of set) {
  console.log(value);
  // Output:
  // 1
  // 2
  // 3
}

// Removing a value
set.delete(3);
console.log(set.size); // Output: 2

// Converting Set to Array
const arrayFromSet = [...set];
console.log(arrayFromSet); // Output: [1, 2]

// Clearing the set
set.clear();
console.log(set.size); // Output: 0
```
# Key order
``` java script

const map = new Map();
map.set("x", 1);
map.set(2, "two");
map.set("y", 3);
console.log([...map.keys()]);  // Output: ["x", 2, "y"]

const obj = {};
obj.x = 1;
obj[2] = "two";
obj.y = 3;
console.log(Object.keys(obj));  // Output: ["2", "x", "y"]

```
``` java script

const map = new Map();
map.set({ id: 1 }, "User1");
console.log(map.get({ id: 1 }));  // Would not work if Object was used instead

const user = { name: "Alice", age: 25 };  // Typical object use case

const map = new Map();
const objKey = { id: 1 };
map.set(objKey, "User1");
console.log(map.get(objKey));  //this will work

const user = { name: "Alice", age: 25 };  // Typical object use case
```

# set
* A Set is a collection of unique values, meaning it automatically removes duplicates. The values in a Set can be of any data type, and the order of elements is based on insertion order.
``` java script 
const set = new Set();

// Adding values
set.add(1);
set.add(2);
set.add(3);
set.add(2); // Duplicate, so it will be ignored

console.log(set.has(2)); // Output: true
console.log(set.size);   // Output: 3

// Iterating over a Set
for (const value of set) {
  console.log(value);
  // Output:
  // 1
  // 2
  // 3
}

// Removing a value
set.delete(3);
console.log(set.size); // Output: 2

// Converting Set to Array
const arrayFromSet = [...set];
console.log(arrayFromSet); // Output: [1, 2]

// Clearing the set
set.clear();
console.log(set.size); // Output: 0
```
![image](https://github.com/user-attachments/assets/d9769b40-c2f9-46cd-b770-077d58cd005a)



