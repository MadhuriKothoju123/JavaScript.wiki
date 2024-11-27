# DOM Nodes
* The entire document is a document node
* Every HTML element is an element node
* The text inside HTML elements are text nodes
* Every HTML attribute is an attribute node (deprecated)
* All comments are comment nodes
![image](https://github.com/user-attachments/assets/110b9283-34c1-49dd-90de-8186f062dad1)

* With the HTML DOM, all nodes in the node tree can be accessed by JavaScript.

* New nodes can be created, and all nodes can be modified or deleted.
# getElementById And getElementsBtTagName
 https://github.com/user-attachments/assets/479346d6-9bd7-4625-986f-4667dec56a03

*  Returns a reference to the element with the specified id. 
*  Returns a collection of elements with the specified tag name.
``` java script 
<!DOCTYPE html>
<html lang="en">
<head>
    <title>getElementsByTagName Example</title>
</head>
<body>
   <h1 id="heading">Hello, World!</h1>
     <h1 id="heading">Hell0!</h1>
   
    <button id="changeTextButton">Change Text</button>
    <h1>Title 1</h1>
    <h1>Title 2</h1>
    <p>Paragraph</p>
    <script>
     const heading = document.getElementById('heading');
    const button = document.getElementById('changeTextButton');
    console.log(heading, "heading" );

// Add a click event listener to the button
button.addEventListener('click', () => {
    // Change the text content of the heading
    heading.textContent = 'Text has been changed!';
});
    
        // Get all <h1> elements
        const headings = document.getElementsByTagName('h1');
        console.log(headings, "headings")

        // Iterate through the collection
        for (let heading of headings) {
            heading.style.color = 'blue'; // Change color to blue
        }
    </script>
</body>
</html>

```
![image](https://github.com/user-attachments/assets/3292f376-2449-432a-9d1b-75077169fa5f)
# getElementsByClassName
* Returns a collection of elements with the given class name.
``` java script
<!DOCTYPE html>
<html lang="en">
<head>
    <title>getElementsByClassName Example</title>
</head>
<body>
    <div class="box">Box 1</div>
    <div class="box">Box 2</div>
    <div>Other</div>
    <script>
        // Get all elements with the class 'box'
        const boxes = document.getElementsByClassName('box');
        console.log(boxes, "boxes")

        // Change the background color of each box
        for (let box of boxes) {
            box.style.backgroundColor = 'lightgreen';
        }
    </script>
</body>

</html>
```
![image](https://github.com/user-attachments/assets/a55de728-c226-41a3-bf81-e4dc5258d750)
# Difference between getElementsByTagName and querySelectorAll
``` java script
<!DOCTYPE html>
<html>
<head>
  <title>Live Collection Example</title>
</head>
<body>
  <div>First div</div>
  <div>Second div</div>
  <button id="addDiv">Add a new div</button>
  <script>
    // Select all <div> elements
    const divs = document.getElementsByTagName('div');
    console.log(divs.length); // Outputs: 2

    // Add a new <div> dynamically to the DOM
    document.getElementById('addDiv').addEventListener('click', () => {
      const newDiv = document.createElement('div');
      newDiv.textContent = 'New div';
      document.body.appendChild(newDiv);

      // The live collection is automatically updated
      console.log(divs.length); // Outputs: Updated count of <div> elements
    });
  </script>
</body>
</html>
```
``` java script
<!DOCTYPE html>
<html>
<head>
  <title>Static Collection Example</title>
</head>
<body>
  <div class="item">First item</div>
  <div class="item">Second item</div>
  <button id="addItem">Add new item</button>
  <script>
    // Select all elements with the class "item"
    const items = document.querySelectorAll('.item');
    console.log(items.length); // Outputs: 2

    // Add a new <div> dynamically to the DOM
    document.getElementById('addItem').addEventListener('click', () => {
      const newItem = document.createElement('div');
      newItem.className = 'item';
      newItem.textContent = 'New item';
      document.body.appendChild(newItem);

      // The static NodeList is NOT updated automatically
      console.log(items.length); // Still outputs: 2
    });
  </script>
</body>
</html>
```
![image](https://github.com/user-attachments/assets/711e7675-ecc9-48e6-a6f0-04b5bccc2fcf)
![image](https://github.com/user-attachments/assets/f81d2642-a6e1-4a5f-8f1e-e07d7fcdd18e)


# querySelector and querySelectorAll
* querySelector: Selects the first element that matches a CSS selector.
* querySelectorAll: Selects all elements that match a CSS selector as a NodeList.
``` java script
<!DOCTYPE html>
<html lang="en">
<head>
    <title>querySelector and querySelectorAll Example</title>
</head>
<body>
    <div class="item">Item 1</div>
    <div class="item">Item 2</div>
    <div class="special-item">Special Item</div>
    <script>
        // Select the first element with the class 'item'
        const firstItem = document.querySelector('.item');
        console.log(firstItem, "firstItem") 
        firstItem.style.fontWeight = 'bold'; // Make it bold

        // Select all elements with the class 'item'
        const allItems = document.querySelectorAll('.item');
        console.log(allItems, "allItems")
        allItems.forEach(item => {
            item.style.color = 'red'; // Change text color to red
        });
    </script>
</body>
</html>
```
![image](https://github.com/user-attachments/assets/2a415860-d156-4cce-a30b-f2c058f8d543)

# Create Element and Append child
* createElement: Creates a new element.
* appendChild: Adds the new element as a child to a parent element.
``` java script
<!DOCTYPE html>
<html lang="en">
<head>
    <title>createElement and appendChild Example</title>
</head>
<body>
    <div id="container"></div>
    <script>
        // Create a new paragraph element
        const paragraph = document.createElement('p');
        paragraph.textContent = 'This is a new paragraph!';

        // Append the paragraph to the container
        const container = document.getElementById('container');
        container.appendChild(paragraph);
    </script>
</body>
</html>

```

![image](https://github.com/user-attachments/assets/8d01fe1a-bb2d-4656-8153-fba0a7765d9a)
# removeChild
* removes child node from its parent node 
``` java script
<!DOCTYPE html>
<html lang="en">
<head>
    <title>removeChild Example</title>
</head>
<body>
    <ul id="list">
        <li>Item 1</li>
        <li id="removeMe">Item 2</li>
        <li>Item 3</li>
    </ul>
    <script>
        // Select the list and the item to be removed
        const list = document.getElementById('list');
        const itemToRemove = document.getElementById('removeMe');

        // Remove the item
        list.removeChild(itemToRemove);
    </script>
</body>
</html>

```
![image](https://github.com/user-attachments/assets/78d9bc93-b433-4e4d-957b-08e45dbfff36)

# InsertBefore
* The insertBefore method is used to insert a node (an existing node) before a reference node as a child of a specified parent node. It is a method of the parent node in the Document Object Model (DOM). The syntax is as follows:
``` 
 parentNode.insertBefore(newNode, referenceNode);

```
* 'parentNode': The node to which you want to append the new node.
* 'newNode': The node to be inserted.
* 'referenceNode': The node before which the new node will be inserted.
``` java script
<!DOCTYPE html>
<html lang="en">
<head>
    <title>insertBefore Example</title>
</head>
<body>
    <ul id="list">
        <li>Item 1</li>
        <li>Item 2</li>
    </ul>
    <script>
        // Create a new list item
        const newItem = document.createElement('li');
        newItem.textContent = 'New Item';

        // Insert the new item before 'Item 2'
        const list = document.getElementById('list');
        const secondItem = list.children[1];
        list.insertBefore(newItem, secondItem);
    </script>
</body>
</html>
```

![image](https://github.com/user-attachments/assets/470673fc-0c77-413b-bcb4-5d28b367dddd)

# DOM properties
``` java script
 <!DOCTYPE html>
<html lang="en">
<head>
    <title>DOM Properties and Methods Example</title>
    <style>
        .highlight {
            background-color: yellow;
        }
    </style>
</head>
<body>
    <h1 id="title">Welcome to the DOM Manipulation Example</h1>
    <p class="description">This is the first paragraph.</p>
    <p class="description">This is the second paragraph.</p>
    <p class="description">This is the third paragraph.</p>
    <div id="container">
        <div class="item">Item 1</div>
        <div class="item">Item 2</div>
        <div class="item">Item 3</div>
    </div>
    <button id="changeTitle">Change Title</button>
    <button id="highlightItems">Highlight Items</button>
    <button id="addNewItem">Add New Item</button>
    <button id="removeFirstItem">Remove First Item</button>
    <button id="insertBeforeSecond">Insert Item Before Second</button>

    <script>
        // 1. Get and update the title using `getElementById`
        const title = document.getElementById('title');
        console.log(title.textContent); // Output: Welcome to the DOM Manipulation Example

        // Change title text on button click
        document.getElementById('changeTitle').addEventListener('click', () => {
            title.textContent = 'Title Changed!';
        });

        // 2. Access elements by tag name using `getElementsByTagName`
        const paragraphs = document.getElementsByTagName('p');
        console.log(paragraphs.length); // Output: 3

        // Loop through paragraphs and log their text content
        for (let paragraph of paragraphs) {
            console.log(paragraph.textContent);
        }

        // 3. Access elements by class name using `getElementsByClassName`
        const descriptions = document.getElementsByClassName('description');
        for (let description of descriptions) {
            console.log(description.textContent);
        }

        // 4. Use `querySelector` and `querySelectorAll`
        const firstItem = document.querySelector('.item'); // Gets the first item
        console.log(firstItem.textContent); // Output: Item 1

        const allItems = document.querySelectorAll('.item'); // Gets all items
        allItems.forEach(item => {
            console.log(item.textContent);
        });

        // Highlight all items on button click
        document.getElementById('highlightItems').addEventListener('click', () => {
            allItems.forEach(item => item.classList.add('highlight'));
        });

        // 5. Create a new element and append it to the container using `createElement` and `appendChild`
        const container = document.getElementById('container');
        document.getElementById('addNewItem').addEventListener('click', () => {
            const newItem = document.createElement('div');
            newItem.textContent = `Item ${allItems.length + 1}`;
            newItem.className = 'item';
            container.appendChild(newItem); // Append new item
        });

        // 6. Remove a child element using `removeChild`
        document.getElementById('removeFirstItem').addEventListener('click', () => {
            if (container.firstElementChild) {
                container.removeChild(container.firstElementChild);
            } else {
                alert('No items left to remove.');
            }
        });

        // 7. Insert a new element before another element using `insertBefore`
        document.getElementById('insertBeforeSecond').addEventListener('click', () => {
            const newItem = document.createElement('div');
            newItem.textContent = 'Inserted Item';
            newItem.className = 'item';

            const secondItem = container.children[1]; // Second item in the container
            if (secondItem) {
                container.insertBefore(newItem, secondItem);
            } else {
                alert('Second item not found.');
            }
        });

        // 8. Modify inline styles using `style` property
        title.style.color = 'blue';
        title.style.fontSize = '2em';

        // 9. Manipulate classes using `className` and `classList`
        title.className = 'title-class'; // Set class directly
        console.log(title.className); // Output: title-class

        title.classList.add('highlight'); // Add a new class
        console.log(title.className); // Output: title-class highlight
    </script>
</body>
</html>
```
![image](https://github.com/user-attachments/assets/539665f9-e0f1-4db2-89a0-687d4085ade0)

HTML Tags: * innerText treats content as plain text and does not parse or render HTML tags. * innerHTML parses and renders HTML tags, allowing for the inclusion of HTML elements.
## Key Differences:
Performance: * In general, innerText is faster than innerHTML because it doesn't involve parsing and rendering HTML.











