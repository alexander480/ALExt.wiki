# Extensions on Collection

## Methods

### `group(by:)`

SwifterSwift:​ Returns an array of slices of length "size" from the array. If array can't be split evenly, the final slice will be the remaining elements.

``` swift
func group(by size: Int) -> [[Element]]? 
```

``` 
[0, 2, 4, 7].group(by: 2) -> [[0, 2], [4, 7]]
[0, 2, 4, 7, 6].group(by: 2) -> [[0, 2], [4, 7], [6]]
```

#### Parameters

  - size: The size of the slices to be returned.

#### Returns

grouped self.

### `indices(where:)`

SwifterSwift:​ Get all indices where condition is met.

``` swift
func indices(where condition: (Element) throws -> Bool) rethrows -> [Index]? 
```

``` 
[1, 7, 1, 2, 4, 1, 8].indices(where: { $0 == 1 }) -> [0, 2, 5]
```

#### Parameters

  - condition: condition to evaluate each element against.

#### Returns

all indices where the specified condition evaluates to true. (optional)

### `forEach(slice:body:)`

SwifterSwift:​ Calls the given closure with an array of size of the parameter slice.

``` swift
func forEach(slice: Int, body: ([Element]) throws -> Void) rethrows 
```

``` 
[0, 2, 4, 7].forEach(slice: 2) { print($0) } -> // print: [0, 2], [4, 7]
[0, 2, 4, 7, 6].forEach(slice: 2) { print($0) } -> // print: [0, 2], [4, 7], [6]
```

#### Parameters

  - slice: size of array in each interation.
  - body: a closure that takes an array of slice size as a parameter.

### `average()`

SwifterSwift:​ Average of all elements in array.

``` swift
func average() -> Double 
```

#### Returns

the average of the array's elements.

### `average()`

SwifterSwift:​ Average of all elements in array.

``` swift
func average() -> Element 
```

``` 
   [1.2, 2.3, 4.5, 3.4, 4.5].average() = 3.18
```

#### Returns

average of the array's elements.
