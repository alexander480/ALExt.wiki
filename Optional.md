# Extensions on Optional

## Properties

### `isNilOrEmpty`

SwifterSwift:​ Check if optional is nil or empty collection.

``` swift
var isNilOrEmpty: Bool 
```

### `nonEmpty`

SwifterSwift:​ Returns the collection only if it is not nill and not empty.

``` swift
var nonEmpty: Wrapped? 
```

## Methods

### `unwrapped(or:)`

SwifterSwift:​ Get self of default value (if self is nil).

``` swift
func unwrapped(or defaultValue: Wrapped) -> Wrapped 
```

``` 
let foo: String? = nil
print(foo.unwrapped(or: "bar")) -> "bar"

let bar: String? = "bar"
print(bar.unwrapped(or: "foo")) -> "bar"
```

#### Parameters

  - defaultValue: default value to return if self is nil.

#### Returns

self if not nil or default value if nil.

### `unwrapped(or:)`

SwifterSwift:​ Gets the wrapped value of an optional. If the optional is `nil`, throw a custom error.

``` swift
func unwrapped(or error: Error) throws -> Wrapped 
```

``` 
   let foo: String? = nil
   try print(foo.unwrapped(or: MyError.notFound)) -> error: MyError.notFound

   let bar: String? = "bar"
   try print(bar.unwrapped(or: MyError.notFound)) -> "bar"
```

#### Parameters

  - error: The error to throw if the optional is `nil`.

#### Throws

The error passed in.

#### Returns

The value wrapped by the optional.

### `run(_:)`

SwifterSwift:​ Runs a block to Wrapped if not nil

``` swift
func run(_ block: (Wrapped) -> Void) 
```

``` 
let foo: String? = nil
foo.run { unwrappedFoo in
	// block will never run sice foo is nill
	print(unwrappedFoo)
}

let bar: String? = "bar"
bar.run { unwrappedBar in
	// block will run sice bar is not nill
	print(unwrappedBar) -> "bar"
}
```

#### Parameters

  - block: a block to run if self is not nil.

### `??=`

SwifterSwift:​ Assign an optional value to a variable only if the value is not nil.

``` swift
static func ??= (lhs: inout Optional, rhs: Optional) 
```

``` 
let someParameter: String? = nil
let parameters = [String: Any]() // Some parameters to be attached to a GET request
parameters[someKey] ??= someParameter // It won't be added to the parameters dict
```

#### Parameters

  - lhs: Any?
  - rhs: Any?

### `?=`

SwifterSwift:​ Assign an optional value to a variable only if the variable is nil.

``` swift
static func ?= (lhs: inout Optional, rhs: @autoclosure () -> Optional) 
```

``` 
var someText: String? = nil
let newText = "Foo"
let defaultText = "Bar"
someText ?= newText // someText is now "Foo" because it was nil before
someText ?= defaultText // someText doesn't change its value because it's not nil
```

#### Parameters

  - lhs: Any?
  - rhs: Any?

### `==`

Returns a Boolean value indicating whether two values are equal.

``` swift
@inlinable static func == (lhs: Optional, rhs: Wrapped.RawValue?) -> Bool 
```

Equality is the inverse of inequality. For any values `a` and `b`,
`a == b` implies that `a != b` is `false`.

#### Parameters

  - lhs: A value to compare.
  - rhs: Another value to compare.

### `==`

Returns a Boolean value indicating whether two values are equal.

``` swift
@inlinable static func == (lhs: Wrapped.RawValue?, rhs: Optional) -> Bool 
```

Equality is the inverse of inequality. For any values `a` and `b`,
`a == b` implies that `a != b` is `false`.

#### Parameters

  - lhs: A value to compare.
  - rhs: Another value to compare.

### `!=`

Returns a Boolean value indicating whether two values are not equal.

``` swift
@inlinable static func != (lhs: Optional, rhs: Wrapped.RawValue?) -> Bool 
```

Inequality is the inverse of equality. For any values `a` and `b`,
`a != b` implies that `a == b` is `false`.

#### Parameters

  - lhs: A value to compare.
  - rhs: Another value to compare.

### `!=`

Returns a Boolean value indicating whether two values are not equal.

``` swift
@inlinable static func != (lhs: Wrapped.RawValue?, rhs: Optional) -> Bool 
```

Inequality is the inverse of equality. For any values `a` and `b`,
`a != b` implies that `a == b` is `false`.

#### Parameters

  - lhs: A value to compare.
  - rhs: Another value to compare.
