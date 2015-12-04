## eQueue
The `eQueue` class represents everyday Queue class and comes bundled with the general Queue methods.

create an empty eQueue object
```javascript
var queue = new eQueue();
```
add elements to eQueue
```javascript
queue.put(5); // element is added to the end of the queue
queue.put(1); // element is added to the end of the queue

// returns new list size when successful, -1 when error occurs
```
reading elements from eQueue
```javascript
// Retrieve the head of an eQueue without removing it
queue.peek();

// Remove element at head of queue and return it
queue.remove();

// returns -1 when error occurs
```
joining eLists
```javascript
// define another eList object
var secondList = new eList();
secondList.add('Second List');
secondList.add([2, 7, 'Array', [3, 5, 7]]);

/* addAll(index, newList);
 * new list is added in the specified index
 * other elements pushed further based on number of elements in the incoming list
 */
 list.addAll(2, secondList);
 
 /* addAll(newList);
 * new list is added to the end of calling list
 */
 list.addAll(secondList);
 
 // returns new list size when successful, -1 when error occurs
```
retrieving items from eList
```javascript
/* get(index);
 * returns element at specified index, -1 if error occurs
 */
 list.get(1); // returns 'eStructures'
```
modifying element in specified index
```javascript
/* set(index, newItem);
 * returns element at specified index, -1 if error occurs
 */
 list.set(1, [1, 3]); // list.get(1) now returns [1, 3]
```
deleting item in specified index
```javascript
/* remove(index);
 * deletes item in index, subsequent items in list shift back to fill the empty space
 */
 list.remove(1); // list.get(1) now returns {name: 'library', valid: true}
```
toArray
```javascript
/* toArray()
 * return list items as an Array
 */
 list.toArray();
```