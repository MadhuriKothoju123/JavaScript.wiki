* In local storage we can store in the format of string 
* to store arrays are object we have to Json stringify the object or array
* to retrieve the local storage array or object data we have to do Json. Parse 
``` java script
localStorage.setItem("books", JSON.stringify(booksData)); // Serialize the object
const storedBooks = JSON.parse(localStorage.getItem("books")); // Parse the string back into an object
console.log(storedBooks); // Now it's a usable object

```