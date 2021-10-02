# Extensions on Array

## Methods

### `random()`

``` swift
func random() -> Array 
```

### `prepend(_:)`

SwifterSwift:​ Insert an element at the beginning of array.

``` swift
mutating func prepend(_ newElement: Element) 
```

``` 
   [2, 3, 4, 5].prepend(1) -> [1, 2, 3, 4, 5]
   ["e", "l", "l", "o"].prepend("h") -> ["h", "e", "l", "l", "o"]
```

#### Parameters

  - newElement: element to insert.

### `safeSwap(from:to:)`

SwifterSwift:​ Safely swap values at given index positions.

``` swift
mutating func safeSwap(from index: Index, to otherIndex: Index) 
```

``` 
   [1, 2, 3, 4, 5].safeSwap(from: 3, to: 0) -> [4, 2, 3, 1, 5]
   ["h", "e", "l", "l", "o"].safeSwap(from: 1, to: 0) -> ["e", "h", "l", "l", "o"]
```

#### Parameters

  - index: index of first element.
  - otherIndex: index of other element.

### `sorted(like:keyPath:)`

SwifterSwift:​ Sort an array like another array based on a key path. If the other array doesn't contain a certain value, it will be sorted last.

``` swift
func sorted<T: Hashable>(like otherArray: [T], keyPath: KeyPath<Element, T>) -> [Element] 
```

``` 
   [MyStruct(x: 3), MyStruct(x: 1), MyStruct(x: 2)].sorted(like: [1, 2, 3], keyPath: \.x)
       -> [MyStruct(x: 1), MyStruct(x: 2), MyStruct(x: 3)]
```

#### Parameters

  - otherArray: array containing elements in the desired order.
  - keyPath: keyPath indiciating the property that the array should be sorted by

#### Returns

sorted array.

### `removeAll(_:)`

SwifterSwift:​ Remove all instances of an item from array.

``` swift
@discardableResult
    mutating func removeAll(_ item: Element) -> [Element] 
```

``` 
   [1, 2, 2, 3, 4, 5].removeAll(2) -> [1, 3, 4, 5]
   ["h", "e", "l", "l", "o"].removeAll("l") -> ["h", "e", "o"]
```

#### Parameters

  - item: item to remove.

#### Returns

self after removing all instances of item.

### `removeAll(_:)`

SwifterSwift:​ Remove all instances contained in items parameter from array.

``` swift
@discardableResult
    mutating func removeAll(_ items: [Element]) -> [Element] 
```

``` 
   [1, 2, 2, 3, 4, 5].removeAll([2,5]) -> [1, 3, 4]
   ["h", "e", "l", "l", "o"].removeAll(["l", "h"]) -> ["e", "o"]
```

#### Parameters

  - items: items to remove.

#### Returns

self after removing all instances of all items in given array.

### `removeDuplicates()`

SwifterSwift:​ Remove all duplicate elements from Array.

``` swift
@discardableResult
    mutating func removeDuplicates() -> [Element] 
```

``` 
   [1, 2, 2, 3, 4, 5].removeDuplicates() -> [1, 2, 3, 4, 5]
   ["h", "e", "l", "l", "o"]. removeDuplicates() -> ["h", "e", "l", "o"]
```

#### Returns

Return array with all duplicate elements removed.

### `withoutDuplicates()`

SwifterSwift:​ Return array with all duplicate elements removed.

``` swift
func withoutDuplicates() -> [Element] 
```

``` 
[1, 1, 2, 2, 3, 3, 3, 4, 5].withoutDuplicates() -> [1, 2, 3, 4, 5])
["h", "e", "l", "l", "o"].withoutDuplicates() -> ["h", "e", "l", "o"])
```

#### Returns

an array of unique elements.

### `withoutDuplicates(keyPath:)`

SwifterSwift:​ Returns an array with all duplicate elements removed using KeyPath to compare.

``` swift
func withoutDuplicates<E: Equatable>(keyPath path: KeyPath<Element, E>) -> [Element] 
```

#### Parameters

  - path: Key path to compare, the value must be Equatable.

#### Returns

an array of unique elements.

### `withoutDuplicates(keyPath:)`

SwifterSwift:​ Returns an array with all duplicate elements removed using KeyPath to compare.

``` swift
func withoutDuplicates<E: Hashable>(keyPath path: KeyPath<Element, E>) -> [Element] 
```

#### Parameters

  - path: Key path to compare, the value must be Hashable.

#### Returns

an array of unique elements.

### `sorted(by:ascending:)`

SwifterSwift:​ Returns a sorted array based on an optional keypath.

``` swift
@available(*, deprecated, message: "Use sorted(by:with:) instead.")
    func sorted<T: Comparable>(by path: KeyPath<Element, T?>, ascending: Bool) -> [Element] 
```

#### Parameters

  - path: Key path to sort. The key path type must be Comparable.
  - ascending: If order must be ascending.

#### Returns

Sorted array based on keyPath.

### `sorted(by:ascending:)`

SwifterSwift:​ Returns a sorted array based on a keypath.

``` swift
@available(*, deprecated, message: "Use sorted(by:with:) instead.")
    func sorted<T: Comparable>(by path: KeyPath<Element, T>, ascending: Bool) -> [Element] 
```

#### Parameters

  - path: Key path to sort. The key path type must be Comparable.
  - ascending: If order must be ascending.

#### Returns

Sorted array based on keyPath.

### `sort(by:ascending:)`

SwifterSwift:​ Sort the array based on an optional keypath.

``` swift
@available(*, deprecated, message: "Use sort(by:with:) instead.")
    @discardableResult
    mutating func sort<T: Comparable>(by path: KeyPath<Element, T?>, ascending: Bool) -> [Element] 
```

#### Parameters

  - path: Key path to sort, must be Comparable.
  - ascending: whether order is ascending or not.

#### Returns

self after sorting.

### `sort(by:ascending:)`

SwifterSwift:​ Sort the array based on a keypath.

``` swift
@available(*, deprecated, message: "Use sort(by:with:) instead.")
    @discardableResult
    mutating func sort<T: Comparable>(by path: KeyPath<Element, T>, ascending: Bool) -> [Element] 
```

#### Parameters

  - path: Key path to sort, must be Comparable.
  - ascending: whether order is ascending or not.

#### Returns

self after sorting.
