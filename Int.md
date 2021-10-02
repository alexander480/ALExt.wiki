# Extensions on Int

## Properties

### `countableRange`

SwifterSwift:​ CountableRange 0..\<Int.

``` swift
var countableRange: CountableRange<Int> 
```

### `degreesToRadians`

SwifterSwift:​ Radian value of degree input.

``` swift
var degreesToRadians: Double 
```

### `radiansToDegrees`

SwifterSwift:​ Degree value of radian input

``` swift
var radiansToDegrees: Double 
```

### `uInt`

SwifterSwift:​ UInt.

``` swift
var uInt: UInt 
```

### `double`

SwifterSwift:​ Double.

``` swift
var double: Double 
```

### `float`

SwifterSwift:​ Float.

``` swift
var float: Float 
```

### `kFormatted`

SwifterSwift:​ String formatted for values over ±1000 (example:​ 1k, -2k, 100k, 1kk, -5kk..)

``` swift
var kFormatted: String 
```

### `digits`

SwifterSwift:​ Array of digits of integer value.

``` swift
var digits: [Int] 
```

### `digitsCount`

SwifterSwift:​ Number of digits of integer value.

``` swift
var digitsCount: Int 
```

## Methods

### `isPrime()`

SwifterSwift:​ check if given integer prime or not. Warning:​ Using big numbers can be computationally expensive\!

``` swift
func isPrime() -> Bool 
```

#### Returns

true or false depending on prime-ness

### `romanNumeral()`

SwifterSwift:​ Roman numeral string from integer (if applicable).

``` swift
func romanNumeral() -> String? 
```

``` 
10.romanNumeral() -> "X"
```

#### Returns

The roman numeral string.

### `roundToNearest(_:)`

SwifterSwift:​ Rounds to the closest multiple of n

``` swift
func roundToNearest(_ number: Int) -> Int 
```
