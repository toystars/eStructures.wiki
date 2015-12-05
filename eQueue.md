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

// returns new queue size when successful, -1 when error occurs
```
reading elements from eQueue
```javascript
// Retrieve the head of an eQueue without removing it
queue.peek();

// Remove element at head of queue and return it
queue.remove();

// returns -1 when error occurs
```
clearing eQueue
```javascript
// clears the queue
queue.clear();
```
iterating through eQueue
```javascript
// loop through queue using iterator object
var iterator = queue.getIterator();
iterator.iterate(function(element) {
    // your code here...
});
```
toArray
```javascript
/* toArray()
 * return queue items as an Array
 */
 queue.toArray();
```