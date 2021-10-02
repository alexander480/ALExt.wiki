# Extensions on Dictionary

## Initializers

### `init(grouping:by:)`

SwifterSwift:​ Creates a Dictionary from a given sequence grouped by a given key path.

``` swift
init<S: Sequence>(grouping sequence: S, by keyPath: KeyPath<S.Element, Key>) where Value == [S.Element] 
```

#### Parameters

  - sequence: Sequence being grouped
  - keypath: The key path to group by.

## Methods

### `has(key:)`

SwifterSwift:​ Check if key exists in dictionary.

``` swift
func has(key: Key) -> Bool 
```

``` 
   let dict: [String: Any] = ["testKey": "testValue", "testArrayKey": [1, 2, 3, 4, 5]]
   dict.has(key: "testKey") -> true
   dict.has(key: "anotherKey") -> false
```

#### Parameters

  - key: key to search for

#### Returns

true if key exists in dictionary.

### `removeAll(keys:)`

SwifterSwift:​ Remove all keys contained in the keys parameter from the dictionary.

``` swift
mutating func removeAll<S: Sequence>(keys: S) where S.Element == Key 
```

``` 
   var dict : [String: String] = ["key1" : "value1", "key2" : "value2", "key3" : "value3"]
   dict.removeAll(keys: ["key1", "key2"])
   dict.keys.contains("key3") -> true
   dict.keys.contains("key1") -> false
   dict.keys.contains("key2") -> false
```

#### Parameters

  - keys: keys to be removed

### `removeValueForRandomKey()`

SwifterSwift:​ Remove a value for a random key from the dictionary.

``` swift
@discardableResult
    mutating func removeValueForRandomKey() -> Value? 
```

### `mapKeysAndValues(_:)`

SwifterSwift:​ Returns a dictionary containing the results of mapping the given closure over the sequence’s elements.

``` swift
func mapKeysAndValues<K, V>(_ transform: ((key: Key, value: Value)) throws -> (K, V)) rethrows -> [K: V] 
```

#### Parameters

  - transform: A mapping closure. `transform` accepts an element of this sequence as its parameter and returns a transformed value of the same or of a different type.

#### Returns

A dictionary containing the transformed elements of this sequence.

### `compactMapKeysAndValues(_:)`

SwifterSwift:​ Returns a dictionary containing the non-`nil` results of calling the given transformation with each element of this sequence.

``` swift
func compactMapKeysAndValues<K, V>(_ transform: ((key: Key, value: Value)) throws -> (K, V)?) rethrows -> [K: V] 
```

> 

#### Parameters

  - transform: A closure that accepts an element of this sequence as its argument and returns an optional value.

#### Returns

A dictionary of the non-`nil` results of calling `transform` with each element of the sequence.

### `keys(forValue:)`

SwifterSwift:​ Returns an array of all keys that have the given value in dictionary.

``` swift
func keys(forValue value: Value) -> [Key] 
```

``` 
   let dict = ["key1": "value1", "key2": "value1", "key3": "value2"]
   dict.keys(forValue: "value1") -> ["key1", "key2"]
   dict.keys(forValue: "value2") -> ["key3"]
   dict.keys(forValue: "value3") -> []
```

#### Parameters

  - value: Value for which keys are to be fetched.

#### Returns

An array containing keys that have the given value.

### `lowercaseAllKeys()`

SwifterSwift:​ Lowercase all keys in dictionary.

``` swift
mutating func lowercaseAllKeys() 
```

``` 
   var dict = ["tEstKeY": "value"]
   dict.lowercaseAllKeys()
   print(dict) // prints "["testkey": "value"]"
```

### `+`

SwifterSwift:​ Merge the keys/values of two dictionaries.

``` swift
static func + (lhs: [Key: Value], rhs: [Key: Value]) -> [Key: Value] 
```

``` 
   let dict: [String: String] = ["key1": "value1"]
   let dict2: [String: String] = ["key2": "value2"]
   let result = dict + dict2
   result["key1"] -> "value1"
   result["key2"] -> "value2"
```

#### Parameters

  - lhs: dictionary
  - rhs: dictionary

#### Returns

An dictionary with keys and values from both.

### `+=`

SwifterSwift:​ Append the keys and values from the second dictionary into the first one.

``` swift
static func += (lhs: inout [Key: Value], rhs: [Key: Value]) 
```

``` 
   var dict: [String: String] = ["key1": "value1"]
   let dict2: [String: String] = ["key2": "value2"]
   dict += dict2
   dict["key1"] -> "value1"
   dict["key2"] -> "value2"
```

#### Parameters

  - lhs: dictionary
  - rhs: dictionary

### `-`

SwifterSwift:​ Remove keys contained in the sequence from the dictionary

``` swift
static func - <S: Sequence>(lhs: [Key: Value], keys: S) -> [Key: Value] where S.Element == Key 
```

``` 
   let dict: [String: String] = ["key1": "value1", "key2": "value2", "key3": "value3"]
   let result = dict-["key1", "key2"]
   result.keys.contains("key3") -> true
   result.keys.contains("key1") -> false
   result.keys.contains("key2") -> false
```

#### Parameters

  - lhs: dictionary
  - rhs: array with the keys to be removed.

#### Returns

a new dictionary with keys removed.

### `-=`

SwifterSwift:​ Remove keys contained in the sequence from the dictionary

``` swift
static func -= <S: Sequence>(lhs: inout [Key: Value], keys: S) where S.Element == Key 
```

``` 
   var dict: [String: String] = ["key1": "value1", "key2": "value2", "key3": "value3"]
   dict-=["key1", "key2"]
   dict.keys.contains("key3") -> true
   dict.keys.contains("key1") -> false
   dict.keys.contains("key2") -> false
```

#### Parameters

  - lhs: dictionary
  - rhs: array with the keys to be removed.
