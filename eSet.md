## eSet
The `eSet` class represents everyday set class (no duplicating values allowed) and comes bundled with the general Set methods.

create an empty eSet object
```javascript

// for node
var eStruct = require('e-structures');
var set = new eStruct.eSet();

// for browser, after pointing to the dist/eStructures.min.js file, all data structures are available globally
var set = new eSet();

/**
  * alternative constructor that takes either an array or other eSet object
  * duplicated values are ignored
 */
var set = new eSet([1, 3, 3, 5]); // set contains [1, 3, 5]
var anotherSet = new eSet(set); // set contains [1, 3, 5]
```

add elements to eSet
```javascript
/* add();
 * returns true if successful, false if error occurs
 */
set.add(5); // returns true
set.add('eStructures'); // returns true
set.add({name: 'library', valid: true}); // returns true
set.add({name: 'library', valid: true}); // returns false since set already contains value
```

add collection or other set to eSet
```javascript
/* addAll();
 * returns true if successful, false if error occurs
 */

// add array to set
set.add(1); // returns true
set.add({name: 'library', valid: true}); // returns true
set.addAll([1, 4, {name: 'library', valid: true}, {}]); // set now contains [1, {name: 'library', valid: true}, 4, {}]

// add another set object to set 
set.add(1); // returns true
set.add({name: 'library', valid: true}); // returns true
var anotherSet = new eSet([1, 2, 3, 4);
set.addAll(anotherSet); // set now contains [1, {name: 'library', valid: true}, 2, 3, 4]
```

get size of eSet
```javascript
/* size();
 * returns size of set, 0 if empty
 */
set.add(5);
set.add('eStructures');
set.add({name: 'library', valid: true});
set.size(); // returns 3
```

check if element exists in eSet
```javascript
/* exists();
 * returns true or false
 */
set.add(5);
set.add('eStructures');
set.add({name: 'library', valid: true});
set.exists({name: 'library', valid: true}); // returns true
set.exists({name: 'set', valid: true}); // returns false
```

remove last element in set and return it
```javascript
/* pop();
 * removes and returns last element in set, undefined if error occurs
 */
set.add(5);
set.add('eStructures');
set.add({name: 'library', valid: true});
set.pop(); // returns {name: 'library', valid: true}
```

remove first element in set and return it
```javascript
/* shift();
 * removes and returns first element in set, undefined if error occurs
 */
set.add(5);
set.add('eStructures');
set.add({name: 'library', valid: true});
set.shift(); // returns 5
```

get array version of set 
```javascript
/* toArray();
 * returns array version of eSet values
 */
set.toArray();
```

gets union of sets || collection
```javascript
/* union(set || collection);
 * returns new eSet as union of calling set and parameter collection || eSet, -1 if error occurs
 * recurring values are ignored
 * argument can also be an array
 */
var set = new eSet([5, 'eStructures', 14]);
var anotherSet = new eSet([5, 'name', 50, 100]);
var newSet = set.union(anotherSet);
newSet.toArray(); // returns [5, 'eStructures', 14, 'name', 50, 100]
```

gets intersection of sets || collection
```javascript
/* intersection(set || collection);
 * returns new eSet as intersection of calling set and parameter collection || eSet, -1 if error occurs
 * argument can also be an array
 */
var set = new eSet([5, 'eStructures', 14]);
var anotherSet = new eSet([5, 'name', 50, 100]);
var newSet = set.intersection(anotherSet);
newSet.toArray(); // returns [5]
```

gets difference of sets || collection
```javascript
/* difference(set || collection);
 * returns new eSet as difference of calling set and parameter collection || eSet, -1 if error occurs
 * argument can also be an array
 */
var set = new eSet([5, 'eStructures', 14]);
var anotherSet = new eSet([5, 'name', 50, 100]);
var newSet = set.difference(anotherSet);
newSet.toArray(); // returns ['eStructures', 14]
```

remove element from specified set index
```javascript
/* removeFromIndex(index);
 * remove and returns element at specified index, undefined if error occurs
 */
var set = new eSet([5, 'eStructures', 14]);
set.removeFromIndex(1); // returns 'eStructures'
```

get element from specified set index
```javascript
/* get(index);
 * returns element at specified index, undefined if error occurs (set remains intact)
 */
var set = new eSet([5, 'eStructures', 14]);
set.get(1); // returns 'eStructures'
```

remove element from set
```javascript
/* remove(element);
 * remove element from set, false if element does not exist in set
 */
var set = new eSet([5, 'eStructures', 14]);
set.remove('eStructures'); // returns 'eStructures'
```

toggle element state in set
```javascript
/* toggle(element);
 * remove element from set if it exists, adds it if not, return false if error occurs
 */
var set = new eSet([5, 'eStructures', 14]);
set.toggle('eStructures'); // removes 'eStructures' from set
set.toggle({name: 'library'}) // adds {name: 'library'} to set
```


iterate over set elements
```javascript
/* forEach(callBack);
 * iterates and takes a callBack with the following params - currentElement, index and set.toArray()
 */
var set = new eSet([5, 'eStructures', 14]);
set.forEach(function (element, index, collection) {
  // your code here...
});
```

reset set to initial state
```javascript
/* clear();
 */
var set = new eSet([5, 'eStructures', 14]);
set.clear();
set.size(); // now returns 0
```

### If set is to be used as a mathematical set, the following methods are available

check if set is a mathematical set
```javascript
/* isMaths();
 * returns true or false if set contains only numbers
 */
var set = new eSet([5, 'eStructures', 14]);
set.isMaths(); // returns false
```

get maximum value in set
```javascript
/* max();
 * returns highest value, undefined if error occurs
 */
var set = new eSet([5, 10, 3, 45, 22]);
set.max(); // returns 45
```

get minimum value in set
```javascript
/* min();
 * returns lowest value, undefined if error occurs
 */
var set = new eSet([5, 10, 3, 45, 22]);
set.min(); // returns 3
```

get mean value in set
```javascript
/* mean();
 * returns mean of set, undefined if error occurs
 */
var set = new eSet([2, 8, 5]);
set.mean(); // returns 5
```

get variance of set
```javascript
/* variance(decimalPlace); // optional decimal digits to format return value, defaults to 2 when absent or invalid
 * returns variance of set, undefined if error occurs
 */
var set = new eSet([17, 15, 23, 7, 9, 13]);
set.variance(2); // returns 33.2
```

get standard deviation of set
```javascript
/* standardDeviation(decimalPlace); // optional decimal digits to format return value, defaults to 2 when absent or invalid
 * returns standard deviation of set, undefined if error occurs
 */
var set = new eSet([17, 15, 23, 7, 9, 13]);
set.standardDeviation(2); // returns 5.76
```