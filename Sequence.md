# Extensions on Sequence

## Methods

### `all(matching:)`

SwifterSwift:​ Check if all elements in collection match a conditon.

``` swift
func all(matching condition: (Element) throws -> Bool) rethrows -> Bool 
```

``` 
   [2, 2, 4].all(matching: {$0 % 2 == 0}) -> true
   [1,2, 2, 4].all(matching: {$0 % 2 == 0}) -> false
```

#### Parameters

  - condition: condition to evaluate each element against.

#### Returns

true when all elements in the array match the specified condition.

### `none(matching:)`

SwifterSwift:​ Check if no elements in collection match a conditon.

``` swift
func none(matching condition: (Element) throws -> Bool) rethrows -> Bool 
```

``` 
   [2, 2, 4].none(matching: {$0 % 2 == 0}) -> false
   [1, 3, 5, 7].none(matching: {$0 % 2 == 0}) -> true
```

#### Parameters

  - condition: condition to evaluate each element against.

#### Returns

true when no elements in the array match the specified condition.

### `any(matching:)`

SwifterSwift:​ Check if any element in collection match a conditon.

``` swift
func any(matching condition: (Element) throws -> Bool) rethrows -> Bool 
```

``` 
   [2, 2, 4].any(matching: {$0 % 2 == 0}) -> false
   [1, 3, 5, 7].any(matching: {$0 % 2 == 0}) -> true
```

#### Parameters

  - condition: condition to evaluate each element against.

#### Returns

true when no elements in the array match the specified condition.

### `last(where:)`

SwifterSwift:​ Get last element that satisfies a conditon.

``` swift
func last(where condition: (Element) throws -> Bool) rethrows -> Element? 
```

``` 
   [2, 2, 4, 7].last(where: {$0 % 2 == 0}) -> 4
```

#### Parameters

  - condition: condition to evaluate each element against.

#### Returns

the last element in the array matching the specified condition. (optional)

### `reject(where:)`

SwifterSwift:​ Filter elements based on a rejection condition.

``` swift
func reject(where condition: (Element) throws -> Bool) rethrows -> [Element] 
```

``` 
   [2, 2, 4, 7].reject(where: {$0 % 2 == 0}) -> [7]
```

#### Parameters

  - condition: to evaluate the exclusion of an element from the array.

#### Returns

the array with rejected values filtered from it.

### `count(where:)`

SwifterSwift:​ Get element count based on condition.

``` swift
func count(where condition: (Element) throws -> Bool) rethrows -> Int 
```

``` 
   [2, 2, 4, 7].count(where: {$0 % 2 == 0}) -> 3
```

#### Parameters

  - condition: condition to evaluate each element against.

#### Returns

number of times the condition evaluated to true.

### `forEachReversed(_:)`

SwifterSwift:​ Iterate over a collection in reverse order. (right to left)

``` swift
func forEachReversed(_ body: (Element) throws -> Void) rethrows 
```

``` 
   [0, 2, 4, 7].forEachReversed({ print($0)}) -> // Order of print: 7,4,2,0
```

#### Parameters

  - body: a closure that takes an element of the array as a parameter.

### `forEach(where:body:)`

SwifterSwift:​ Calls the given closure with each element where condition is true.

``` swift
func forEach(where condition: (Element) throws -> Bool, body: (Element) throws -> Void) rethrows 
```

``` 
   [0, 2, 4, 7].forEach(where: {$0 % 2 == 0}, body: { print($0)}) -> // print: 0, 2, 4
```

#### Parameters

  - condition: condition to evaluate each element against.
  - body: a closure that takes an element of the array as a parameter.

### `accumulate(initial:next:)`

SwifterSwift:​ Reduces an array while returning each interim combination.

``` swift
func accumulate<U>(initial: U, next: (U, Element) throws -> U) rethrows -> [U] 
```

``` 
[1, 2, 3].accumulate(initial: 0, next: +) -> [1, 3, 6]
```

#### Parameters

  - initial: initial value.
  - next: closure that combines the accumulating value and next element of the array.

#### Returns

an array of the final accumulated value and each interim combination.

### `filtered(_:map:)`

SwifterSwift:​ Filtered and map in a single operation.

``` swift
func filtered<T>(_ isIncluded: (Element) throws -> Bool, map transform: (Element) throws -> T) rethrows ->  [T] 
```

``` 
[1,2,3,4,5].filtered({ $0 % 2 == 0 }, map: { $0.string }) -> ["2", "4"]
```

#### Parameters

  - isIncluded: condition of inclusion to evaluate each element against.
  - transform: transform element function to evaluate every element.

#### Returns

Return an filtered and mapped array.

### `single(where:)`

SwifterSwift:​ Get the only element based on a condition.

``` swift
func single(where condition: ((Element) throws -> Bool)) rethrows -> Element? 
```

``` 
[].single(where: {_ in true}) -> nil
[4].single(where: {_ in true}) -> 4
[1, 4, 7].single(where: {$0 % 2 == 0}) -> 4
[2, 2, 4, 7].single(where: {$0 % 2 == 0}) -> nil
```

#### Parameters

  - condition: condition to evaluate each element against.

#### Returns

The only element in the array matching the specified condition. If there are more matching elements, nil is returned. (optional)

### `withoutDuplicates(transform:)`

SwifterSwift:​ Remove duplicate elements based on condition.

``` swift
func withoutDuplicates<T: Hashable>(transform: (Element) throws -> T) rethrows -> [Element] 
```

``` 
   [1, 2, 1, 3, 2].withoutDuplicates { $0 } -> [1, 2, 3]
   [(1, 4), (2, 2), (1, 3), (3, 2), (2, 1)].withoutDuplicates { $0.0 } -> [(1, 4), (2, 2), (3, 2)]
```

> 

#### Parameters

  - transform: A closure that should return the value to be evaluated for repeating elements.

#### Returns

Sequence without repeating elements

### `divided(by:)`

SwifterSwift:​ Separates all items into 2 lists based on a given predicate. The first list contains all items for which the specified condition evaluates to true. The second list contains those that don't.

``` swift
func divided(by condition: (Element) throws -> Bool) rethrows -> (matching: [Element], nonMatching: [Element]) 
```

``` 
let (even, odd) = [0, 1, 2, 3, 4, 5].divided { $0 % 2 == 0 }
let (minors, adults) = people.divided { $0.age < 18 }
```

#### Parameters

  - condition: condition to evaluate each element against.

#### Returns

A tuple of matched and non-matched items

### `sorted(by:with:)`

SwifterSwift:​ Return a sorted array based on a key path and a compare function.

``` swift
func sorted<T>(by keyPath: KeyPath<Element, T>, with compare: (T, T) -> Bool) -> [Element] 
```

#### Parameters

  - keyPath: Key path to sort by.
  - compare: Comparation function that will determine the ordering.

#### Returns

The sorted array.

### `sorted(by:)`

SwifterSwift:​ Return a sorted array based on a key path.

``` swift
func sorted<T: Comparable>(by keyPath: KeyPath<Element, T>) -> [Element] 
```

#### Parameters

  - keyPath: Key path to sort by. The key path type must be Comparable.

#### Returns

The sorted array.

### `sorted(by:and:)`

SwifterSwift:​ Returns a sorted sequence based on two key paths. The second one will be used in case the values of the first one match.

``` swift
func sorted<T: Comparable, U: Comparable>(by keyPath1: KeyPath<Element, T>,
                                              and keyPath2: KeyPath<Element, U>) -> [Element] 
```

#### Parameters

  - keyPath1: Key path to sort by. Must be Comparable.
  - keyPath2: Key path to sort by in case the values of `keyPath1` match. Must be Comparable.

### `sorted(by:and:and:)`

SwifterSwift:​ Returns a sorted sequence based on three key paths. Whenever the values of one key path match, the next one will be used.

``` swift
func sorted<T: Comparable, U: Comparable, V: Comparable>(by keyPath1: KeyPath<Element, T>,
                                                             and keyPath2: KeyPath<Element, U>,
                                                             and keyPath3: KeyPath<Element, V>) -> [Element] 
```

#### Parameters

  - keyPath1: Key path to sort by. Must be Comparable.
  - keyPath2: Key path to sort by in case the values of `keyPath1` match. Must be Comparable.
  - keyPath3: Key path to sort by in case the values of `keyPath1` and `keyPath2` match. Must be Comparable.

### `sum(for:)`

SwifterSwift:​ Sum of a `AdditiveArithmetic` property of each `Element` in a `Sequence`.

``` swift
func sum<T: AdditiveArithmetic>(for keyPath: KeyPath<Element, T>) -> T 
```

``` 
["James", "Wade", "Bryant"].sum(for: \.count) -> 15
```

#### Parameters

  - keyPath: Key path of the `AdditiveArithmetic` property.

#### Returns

The sum of the `AdditiveArithmetic` propertys at `keyPath`.

### `map(by:)`

SwifterSwift:​ Returns an array containing the results of mapping the given key path over the sequence’s elements.

``` swift
func map<T>(by keyPath: KeyPath<Element, T>) -> [T] 
```

#### Parameters

  - keyPath: Key path to map.

#### Returns

An array containing the results of mapping.

### `compactMap(by:)`

SwifterSwift:​ Returns an array containing the non-nil results of mapping the given key path over the sequence’s elements.

``` swift
func compactMap<T>(by keyPath: KeyPath<Element, T?>) -> [T] 
```

#### Parameters

  - keyPath: Key path to map.

#### Returns

An array containing the non-nil results of mapping.

### `filter(by:)`

SwifterSwift:​ Returns an array containing the results of filtering the sequence’s elements by a boolean key path.

``` swift
func filter(by keyPath: KeyPath<Element, Bool>) -> [Element] 
```

#### Parameters

  - keyPath: Boolean key path. If it's value is `true` the element will be added to result.

#### Returns

An array containing filtered elements.

### `contains(_:)`

SwifterSwift:​ Check if array contains an array of elements.

``` swift
func contains(_ elements: [Element]) -> Bool 
```

``` 
   [1, 2, 3, 4, 5].contains([1, 2]) -> true
   [1.2, 2.3, 4.5, 3.4, 4.5].contains([2, 6]) -> false
   ["h", "e", "l", "l", "o"].contains(["l", "o"]) -> true
```

#### Parameters

  - elements: array of elements to check.

#### Returns

true if array contains all given items.

### `containsDuplicates()`

SwifterSwift:​ Check whether a sequence contains duplicates.

``` swift
func containsDuplicates() -> Bool 
```

#### Returns

true if the receiver contains duplicates.

### `duplicates()`

SwifterSwift:​ Getting the duplicated elements in a sequence.

``` swift
func duplicates() -> [Element] 
```

``` 
[1, 1, 2, 2, 3, 3, 3, 4, 5].duplicates().sorted() -> [1, 2, 3])
["h", "e", "l", "l", "o"].duplicates().sorted() -> ["l"])
```

#### Returns

An array of duplicated elements.

### `sum()`

SwifterSwift:​ Sum of all elements in array.

``` swift
func sum() -> Element 
```

``` 
   [1, 2, 3, 4, 5].sum() -> 15
```

#### Returns

sum of the array's elements.
