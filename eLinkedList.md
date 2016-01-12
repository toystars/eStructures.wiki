## eLinkedList
The `eLinkedList` class represents everyday LinkedList class and comes bundled with the general LinkedList methods.

create an empty eLinkedList object
```javascript
// for node
var eStruct = require('e-structures');
var linkedList = new eStruct.eLinkedList();

// for browser, after pointing to the dist/eStructures.min.js file, all data structures are available globally
var linkedList = new eLinkedList();
```

add elements to eLinkedList
```javascript
eLinkedList.add(500); // adds 500 to the linkedList

// returns new linkedList size when successful, -1 when error occurs
```

inserts data to eLinkedList first node
```javascript
eLinkedList.insertAsFirst(data); // shifts all nodes downward, and place data at the tip of linkedList

// returns new linkedList size when successful, -1 when error occurs
```

looping through eLinkedList
```javascript
// loop through linkedList using iterate method
eLinkedList.iterate(function(data, position) {
    // your code here...
});
```

retrieving data from eLinkedList using position
```javascript
/* nodeAtPosition(position);
 * returns node at specified position, undefined if error occurs
 */
 eLinkedList.nodeAtPosition(position); // returns node, retrieve data with node.data
```

modifying element in specified position
```javascript
/* set(position, data);
 * returns true if successful, false if error occurs
 */
 eLinkedList.set(2, 'LinkedList'); // sets node.data to 'LinkedList' at 2nd position
```

deleting item in specified position
```javascript
/* remove(position);
 * deletes item in position, subsequent items in linkedList adjust to change
 */
 eLinkedList.remove(position); // returns true if successful, false if error occurs
```

deleting first node of linkedList
```javascript
/* removeFirst();
 * removes first node of linkedList, return true if successful, false if error occurs
 */
 eLinkedList.removeFirst(); // returns true if successful, false if error occurs
```

getting size of linkedList
```javascript
/* size();
 * returns size of linkedList
 */
eLinkedList.size();
```

reset linkedList to default state
```javascript
/* clear();
 * resets linkedList to default state
 */
eLinkedList.clear();
```

get first node of linkedList
```javascript
/* getFirst();
 * returns the first node of linked list { data: data, next: next node }
 * this can be used as iterator with a while (node.next !== null)
 */
eLinkedList.getFirst();
```

get last node of linkedList
```javascript
/* getLast();
 * returns the last node of linked list
 */
eLinkedList.getLast();
```

check if linkedList is empty
```javascript
/* isEmpty();
 * returns true if linkedList is empty, false if otherwise
 */
eLinkedList.isEmpty();
```


get array version of linkedList (all links are lost)
```javascript
/* toArray();
 * returns array version of eLinkedList values
 */
eLinkedList.toArray();
```