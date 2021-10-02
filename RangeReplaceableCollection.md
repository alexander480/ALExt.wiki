# Extensions on RangeReplaceableCollection

## Initializers

### `init(expression:count:)`

SwifterSwift:​ Creates a new collection of a given size where for each position of the collection the value will be the result of a call of the given expression.

``` swift
init(expression: @autoclosure () throws -> Element, count: Int) rethrows 
```

``` 
let values = Array(expression: "Value", count: 3)
print(values)
// Prints "["Value", "Value", "Value"]"
```

#### Parameters

  - expression: The expression to execute for each position of the collection.
  - count: The count of the collection.

## Methods

### `rotated(by:)`

SwifterSwift:​ Returns a new rotated collection by the given places.

``` swift
func rotated(by places: Int) -> Self 
```

``` 
[1, 2, 3, 4].rotated(by: 1) -> [4,1,2,3]
[1, 2, 3, 4].rotated(by: 3) -> [2,3,4,1]
[1, 2, 3, 4].rotated(by: -1) -> [2,3,4,1]
```

#### Parameters

  - places: Number of places that the array be rotated. If the value is positive the end becomes the start, if it negative it's that start becom the end.

#### Returns

The new rotated collection.

### `rotate(by:)`

SwifterSwift:​ Rotate the collection by the given places.

``` swift
@discardableResult
    mutating func rotate(by places: Int) -> Self 
```

``` 
[1, 2, 3, 4].rotate(by: 1) -> [4,1,2,3]
[1, 2, 3, 4].rotate(by: 3) -> [2,3,4,1]
[1, 2, 3, 4].rotated(by: -1) -> [2,3,4,1]
```

#### Parameters

  - places: The number of places that the array should be rotated. If the value is positive the end becomes the start, if it negative it's that start become the end.

#### Returns

self after rotating.

### `removeFirst(where:)`

SwifterSwift:​ Removes the first element of the collection which satisfies the given predicate.

``` swift
@discardableResult
    mutating func removeFirst(where predicate: (Element) throws -> Bool) rethrows -> Element? 
```

``` 
   [1, 2, 2, 3, 4, 2, 5].removeFirst { $0 % 2 == 0 } -> [1, 2, 3, 4, 2, 5]
   ["h", "e", "l", "l", "o"].removeFirst { $0 == "e" } -> ["h", "l", "l", "o"]
```

#### Parameters

  - predicate: A closure that takes an element as its argument and returns a Boolean value that indicates whether the passed element represents a match.

#### Returns

The first element for which predicate returns true, after removing it. If no elements in the collection satisfy the given predicate, returns `nil`.

### `removeRandomElement()`

SwifterSwift:​ Remove a random value from the collection.

``` swift
@discardableResult
    mutating func removeRandomElement() -> Element? 
```

### `keep(while:)`

SwifterSwift:​ Keep elements of Array while condition is true.

``` swift
@discardableResult
    mutating func keep(while condition: (Element) throws -> Bool) rethrows -> Self 
```

``` 
   [0, 2, 4, 7].keep(while: { $0 % 2 == 0 }) -> [0, 2, 4]
```

#### Parameters

  - condition: condition to evaluate each element against.

#### Throws

provided condition exception.

#### Returns

self after applying provided condition.

### `take(while:)`

SwifterSwift:​ Take element of Array while condition is true.

``` swift
func take(while condition: (Element) throws -> Bool) rethrows -> Self 
```

``` 
   [0, 2, 4, 7, 6, 8].take( where: {$0 % 2 == 0}) -> [0, 2, 4]
```

#### Parameters

  - condition: condition to evaluate each element against.

#### Returns

All elements up until condition evaluates to false.

### `skip(while:)`

SwifterSwift:​ Skip elements of Array while condition is true.

``` swift
func skip(while condition: (Element) throws-> Bool) rethrows -> Self 
```

``` 
   [0, 2, 4, 7, 6, 8].skip( where: {$0 % 2 == 0}) -> [6, 8]
```

#### Parameters

  - condition: condition to evaluate each element against.

#### Returns

All elements after the condition evaluates to false.

### `removeDuplicates(keyPath:)`

SwifterSwift:​ Remove all duplicate elements using KeyPath to compare.

``` swift
mutating func removeDuplicates<E: Equatable>(keyPath path: KeyPath<Element, E>) 
```

#### Parameters

  - path: Key path to compare, the value must be Equatable.

### `removeDuplicates(keyPath:)`

SwifterSwift:​ Remove all duplicate elements using KeyPath to compare.

``` swift
mutating func removeDuplicates<E: Hashable>(keyPath path: KeyPath<Element, E>) 
```

#### Parameters

  - path: Key path to compare, the value must be Hashable.
