## eMap
The `eMap` class represents everyday Map class and comes bundled with the general Map methods.

create an empty eMap object
```javascript
// for node
var eStruct = require('e-structures');
var map = new eStruct.eMap();

// for browser, after pointing to the dist/eStructures.min.js file, all data structures are available globally
var map = new eMap();
```

add elements to eMap
```javascript
map.put('age', 15); // saves 15 with the 'age' key

// returns new map size when successful, -1 when error occurs
```

looping through eMap
```javascript
// loop through map using iterator object
var iterator = map.getIterator();
iterator.iterate(function(key, value) {
    // your code here...
});

// to be in control of the iteration, eMap iterator object comes with useful properties that can be used to handle iteration
var iterator = map.getIterator();
while (iterator.hasNext()) {
    // access the next element in list like below:
    var item = iterator.next());
    // next() returns an array with index 0 as key and 1 as value
};
// don't forget to reset the iterator (this is done automatically when using the iterate method)
iterator.reset();
```

retrieving items from eMap
```javascript
/* get(key);
 * returns element with associated key, -1 if error occurs
 */
 map.get('age'); // returns 15
```

modifying element in specified key
```javascript
/* set(key, newItem);
 * returns new element at key, -1 if error occurs
 */
 map.set('age', 29); // returns 29
```

deleting item in specified key
```javascript
/* remove(key);
 * deletes item in index, subsequent items in list shift back to fill the empty space
 */
 map.remove(key); // returns new size of map
```

getting size of eMap
```javascript
/* size();
 * returns size of map
 */
map.size();
```

reset eMap to default state
```javascript
/* clear();
 * resets map to default state
 */
map.clear();
```

check if key is in use in eMap
```javascript
/* containsKey(key);
 * resets true if key is associated to a value in map, false if otherwise
 */
map.containsKey(key);
```

get all keys in eMap as an array of strings
```javascript
/* getKeySet();
 * returns an array of string containing all keys used in map
 */
map.getKeySet();
```

check if eMap is empty
```javascript
/* isEmpty();
 * returns true if map is empty, false if otherwise
 */
map.isEmpty();
```


get an eList version of eMap values (keys are lost)
```javascript
/* values();
 * returns eList version of eMap values
 */
map.values();
```