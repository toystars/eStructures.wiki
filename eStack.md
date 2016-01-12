## eStack
The `eStack` class represents everyday stack class and comes bundled with the general stack methods.

create an empty eStack object
```javascript
// for node
var eStruct = require('e-structures');
var stack = new eStruct.eStack();

// for browser, after pointing to the dist/eStructures.min.js file, all data structures are available globally
var stack = new eStack();
```
add elements to eStack
```javascript
stack.put(5); // element is added to the top of the stack
stack.put(1); // element is added to the top of the stack

// returns new stack size when successful, -1 when error occurs
```
reading elements from eStack
```javascript
// Retrieve the head of an eStack without removing it
stack.peek();

// Remove element at head of stack and return it
stack.remove();

// returns -1 when error occurs
```
clearing eStack
```javascript
// clears the stack
stack.clear();
```
checking eStack empty status
```javascript
// check if eStack is empty
stack.isEmpty();

// returns true if empty, false if otherwise
```

toArray
```javascript
/* toArray()
 * return stack items as an Array
 */
 stack.toArray();
```