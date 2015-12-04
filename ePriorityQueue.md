## ePriorityQueue
The `ePriorityQueue` class represents everyday Priority Queue class and comes bundled with the general Queue methods.

create an empty ePriorityQueue object
```javascript
var queue = new ePriorityQueue();
```
create an empty ePriorityQueue object with a custom sorting function
```javascript
var queue = new ePriorityQueue(function (a, b) {

    if (a.age < b.age) {
      return -1;
    }
    if (a.age > b.age) {
      return 1;
    }

    return 0;
  });
```
add elements to ePriorityQueue
```javascript

// primitive types
queue.put(5); // element is added to the end of the queue
queue.put(1); // element is added to the end of the queue

// or objects
queue.put({name: 'John', age: 34});
queue.put({name: "Jane", age: 22});
queue.put({name: "Jake", age: 24});

// returns new queue size when successful, -1 when error occurs
```
reading elements from ePriorityQueue
```javascript
// Retrieve the head of an ePriorityQueue without removing it
queue.peek();

// Remove element at head of queue and return it
queue.remove();

// returns -1 when error occurs
```
clearing ePriorityQueue
```javascript
// clears the queue
queue.clear();
```

toArray
```javascript
/* toArray()
 * return queue items as an Array
 */
 queue.toArray();
```