# Extensions on StringProtocol

## Methods

### `commonSuffix(with:options:)`

SwifterSwift:​ The longest common suffix.

``` swift
func commonSuffix<T: StringProtocol>(with aString: T, options: String.CompareOptions = []) -> String 
```

``` 
   "Hello world!".commonSuffix(with: "It's cold!") = "ld!"
```

#### Parameters

  - aString: The string with which to compare the receiver.
  - options: Options for the comparison.

#### Returns

The longest common suffix of the receiver and the given String
