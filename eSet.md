## eSet
The `eSet` class represents everyday set class (no duplicating values allowed) and comes bundled with the general Set methods.

create an empty eList object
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
var newSet = set.union(newSet);
newSet.toArray(); // returns [5, 'eStructures', 14, 'name', 50, 100]
```
