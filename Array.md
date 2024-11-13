#  Mutating Methods (Modify the Array)
 ``` java script 
let numbers = [1, 2, 3, 4, 5];
console.log("Original array:", numbers);

// push(): Adds one or more elements to the end of the array
numbers.push(6);
console.log("After push(6):", numbers); // [1, 2, 3, 4, 5, 6]

// pop(): Removes the last element
numbers.pop();
console.log("After pop():", numbers); // [1, 2, 3, 4, 5]

// shift(): Removes the first element
numbers.shift();
console.log("After shift():", numbers); // [2, 3, 4, 5]

// unshift(): Adds one or more elements to the beginning
numbers.unshift(1);
console.log("After unshift(1):", numbers); // [1, 2, 3, 4, 5]
//array.splice(start, deleteCount, item1, item2, ..., itemN);

// splice(): Adds/removes elements at a specific index
numbers.splice(2, 1, 99); // Removes 1 element at index 2, adds 99
console.log("After splice(2, 1, 99):", numbers); // [1, 2, 99, 4, 5]

// sort(): Sorts the array (modifies original array)
  numbers.sort((a, b) => b - a); // Sorts in descending order
console.log("After sort(descending):", numbers); // [99, 5, 4, 2, 1]

// reverse(): Reverses the order of elements
numbers.reverse();
console.log("After reverse():", numbers); // [1, 2, 4, 5, 99]


```

#  Non-Mutating Methods (Return New Array or Values)

``` java script
// map(): Applies a function to each element and returns a new array
let doubled = numbers.map(x => x * 2);
console.log("After map(x => x * 2):", doubled); // [2, 4, 8, 10, 198]

// filter(): Returns a new array with elements that pass the condition
let evens = numbers.filter(x => x % 2 === 0);
console.log("After filter(x => x % 2 === 0):", evens); // [2, 4]

// slice(): Extracts a portion of the array into a new array
let sliced = numbers.slice(1, 3); // from index 1 to index 3 (not inclusive)
console.log("After slice(1, 3):", sliced); // [2, 4]

// concat(): Merges two arrays into a new array
let moreNumbers = [7, 8, 9];
let combined = numbers.concat(moreNumbers);
console.log("After concat([7, 8, 9]):", combined); // [1, 2, 4, 5, 99, 7, 8, 9]

// flat(): Flattens a nested array by a specified depth
let nestedArray = [1, [2, [3, 4]], 5];
let flattened = nestedArray.flat(2); // Flattens up to 2 levels deep
console.log("After flat(2):", flattened); // [1, 2, 3, 4, 5]

// join(): Joins all elements into a string
let joined = numbers.join('-');
console.log("After join('-'):", joined); // "1-2-4-5-99"
```
# Iterative methods:
``` java script
let numbers = [1, 2, 3, 4, 5];
// forEach(): Executes a function for each element
console.log("Using forEach:");
numbers.forEach(x => console.log(x * 2)); // Logs 2, 4, 8, 10, 198

// some(): Checks if at least one element meets the condition
let hasLargeNumber = numbers.some(x => x > 50);
console.log("After some(x => x > 50):", hasLargeNumber); // true

// every(): Checks if all elements meet the condition
let allPositive = numbers.every(x => x > 0);
console.log("After every(x => x > 0):", allPositive); // true

```
# Searching Methods

``` java script

// find(): Returns the first element that matches the condition
let found = numbers.find(x => x > 3);
console.log("After find(x => x > 3):", found); // 4

// findIndex(): Returns the index of the first element that matches the condition
let foundIndex = numbers.findIndex(x => x > 3);
console.log("After findIndex(x => x > 3):", foundIndex); // 2

// indexOf(): Returns the index of a specified element, or -1 if not found
let index = numbers.indexOf(4);
console.log("After indexOf(4):", index); // 2

// includes(): Checks if the array includes a specific element
let hasTwo = numbers.includes(2);
console.log("After includes(2):", hasTwo); // true

```

# Reduction methods
``` java script
// reduce(): Reduces the array to a single value
let sum = numbers.reduce((acc, x) => acc + x, 0);
console.log("After reduce((acc, x) => acc + x, 0):", sum); // 111

// reduceRight(): Reduces the array to a single value, starting from the last element
let product = numbers.reduceRight((acc, x) => acc * x, 1);
console.log("After reduceRight((acc, x) => acc * x, 1):", product); // 3960

const scores = [90, 85, 100, 92];
const average = scores.reduce((acc, curr, index, array) => {
  console.log(acc, index, array);
  acc += curr;
  if (index === array.length - 1) {
    return acc / array.length;
  }
  return acc;
}, 0);
console.log(average);

```


