# Extensions on String

## Initializers

### `init(randomOfLength:)`

SwifterSwift:​ Create a new random string of given length.

``` swift
init(randomOfLength length: Int) 
```

``` 
String(randomOfLength: 10) -> "gY8r3MHvlQ"
```

#### Parameters

  - length: number of characters in string.

## Properties

### `charactersArray`

SwifterSwift:​ Array of characters of a string.

``` swift
var charactersArray: [Character] 
```

### `containEmoji`

SwifterSwift:​ Check if string contains one or more emojis.

``` swift
var containEmoji: Bool 
```

``` 
"Hello 😀".containEmoji -> true
```

### `firstCharacterAsString`

SwifterSwift:​ First character of string (if applicable).

``` swift
var firstCharacterAsString: String? 
```

``` 
"Hello".firstCharacterAsString -> Optional("H")
"".firstCharacterAsString -> nil
```

### `hasLetters`

SwifterSwift:​ Check if string contains one or more letters.

``` swift
var hasLetters: Bool 
```

``` 
"123abc".hasLetters -> true
"123".hasLetters -> false
```

### `hasNumbers`

SwifterSwift:​ Check if string contains one or more numbers.

``` swift
var hasNumbers: Bool 
```

``` 
"abcd".hasNumbers -> false
"123abc".hasNumbers -> true
```

### `isAlphabetic`

SwifterSwift:​ Check if string contains only letters.

``` swift
var isAlphabetic: Bool 
```

``` 
"abc".isAlphabetic -> true
"123abc".isAlphabetic -> false
```

### `isAlphaNumeric`

SwifterSwift:​ Check if string contains at least one letter and one number.

``` swift
var isAlphaNumeric: Bool 
```

``` 
// useful for passwords
"123abc".isAlphaNumeric -> true
"abc".isAlphaNumeric -> false
```

### `isPalindrome`

SwifterSwift:​ Check if string is palindrome.

``` swift
var isPalindrome: Bool 
```

``` 
"abcdcba".isPalindrome -> true
"Mom".isPalindrome -> true
"A man a plan a canal, Panama!".isPalindrome -> true
"Mama".isPalindrome -> false
```

### `lastCharacterAsString`

SwifterSwift:​ Last character of string (if applicable).

``` swift
var lastCharacterAsString: String? 
```

``` 
"Hello".lastCharacterAsString -> Optional("o")
"".lastCharacterAsString -> nil
```

### `int`

SwifterSwift:​ Integer value from string (if applicable).

``` swift
var int: Int? 
```

``` 
"101".int -> 101
```

## Methods

### `toURL()`

``` swift
func toURL() -> URL? 
```

### `getMilitaryTime()`

``` swift
func getMilitaryTime() -> String 
```

### `truncate(length:)`

``` swift
func truncate(length: Int) -> String 
```

### `parseAddress()`

``` swift
func parseAddress() -> String 
```

### `loremIpsum(ofLength:)`

SwifterSwift:​ Lorem ipsum string of given length.

``` swift
static func loremIpsum(ofLength length: Int = 445) -> String 
```

#### Parameters

  - length: number of characters to limit lorem ipsum to (default is 445 - full lorem ipsum).

#### Returns

Lorem ipsum dolor sit amet... string.

### `mostCommonCharacter()`

SwifterSwift:​ The most common character in string.

``` swift
func mostCommonCharacter() -> Character? 
```

``` 
"This is a test, since e is appearing everywhere e should be the common character".mostCommonCharacter() -> "e"
```

#### Returns

The most common character.

### `unicodeArray()`

SwifterSwift:​ Array with unicodes for all characters in a string.

``` swift
func unicodeArray() -> [Int] 
```

``` 
"SwifterSwift".unicodeArray() -> [83, 119, 105, 102, 116, 101, 114, 83, 119, 105, 102, 116]
```

#### Returns

The unicodes for all characters in a string.

### `camelize()`

SwifterSwift:​ Converts string format to CamelCase.

``` swift
@discardableResult
    mutating func camelize() -> String 
```

``` 
var str = "sOme vaRiabLe Name"
str.camelize()
print(str) // prints "someVariableName"
```

### `firstCharacterUppercased()`

SwifterSwift:​ First character of string uppercased(if applicable) while keeping the original string.

``` swift
mutating func firstCharacterUppercased() 
```

``` 
   "hello world".firstCharacterUppercased() -> "Hello world"
   "".firstCharacterUppercased() -> ""
```

### `hasUniqueCharacters()`

SwifterSwift:​ Check if string contains only unique characters.

``` swift
func hasUniqueCharacters() -> Bool 
```

### `ends(with:caseSensitive:)`

SwifterSwift:​ Check if string ends with substring.

``` swift
func ends(with suffix: String, caseSensitive: Bool = true) -> Bool 
```

``` 
"Hello World!".ends(with: "!") -> true
"Hello World!".ends(with: "WoRld!", caseSensitive: false) -> true
```

#### Parameters

  - suffix: substring to search if string ends with.
  - caseSensitive: set true for case sensitive search (default is true).

#### Returns

true if string ends with substring.

### `random(ofLength:)`

SwifterSwift:​ Random string of given length.

``` swift
static func random(ofLength length: Int) -> String 
```

``` 
String.random(ofLength: 18) -> "u7MMZYvGo9obcOcPj8"
```

#### Parameters

  - length: number of characters in string.

#### Returns

random string of given length.

### `reverse()`

SwifterSwift:​ Reverse string.

``` swift
@discardableResult
    mutating func reverse() -> String 
```

### `slicing(from:length:)`

SwifterSwift:​ Sliced string from a start index with length.

``` swift
func slicing(from index: Int, length: Int) -> String? 
```

``` 
   "Hello World".slicing(from: 6, length: 5) -> "World"
```

#### Parameters

  - index: string index the slicing should start from.
  - length: amount of characters to be sliced after given index.

#### Returns

sliced substring of length number of characters (if applicable) (example:​ "Hello World".slicing(from:​ 6, length:​ 5) -\> "World")

### `slice(from:length:)`

SwifterSwift:​ Slice given string from a start index with length (if applicable).

``` swift
@discardableResult
    mutating func slice(from index: Int, length: Int) -> String 
```

``` 
var str = "Hello World"
str.slice(from: 6, length: 5)
print(str) // prints "World"
```

#### Parameters

  - index: string index the slicing should start from.
  - length: amount of characters to be sliced after given index.

### `slice(from:to:)`

SwifterSwift:​ Slice given string from a start index to an end index (if applicable).

``` swift
@discardableResult
    mutating func slice(from start: Int, to end: Int) -> String 
```

``` 
var str = "Hello World"
str.slice(from: 6, to: 11)
print(str) // prints "World"
```

#### Parameters

  - start: string index the slicing should start from.
  - end: string index the slicing should end at.

### `slice(at:)`

SwifterSwift:​ Slice given string from a start index (if applicable).

``` swift
@discardableResult
    mutating func slice(at index: Int) -> String 
```

``` 
var str = "Hello World"
str.slice(at: 6)
print(str) // prints "World"
```

#### Parameters

  - index: string index the slicing should start from.

### `starts(with:caseSensitive:)`

SwifterSwift:​ Check if string starts with substring.

``` swift
func starts(with prefix: String, caseSensitive: Bool = true) -> Bool 
```

``` 
"hello World".starts(with: "h") -> true
"hello World".starts(with: "H", caseSensitive: false) -> true
```

#### Parameters

  - suffix: substring to search if string starts with.
  - caseSensitive: set true for case sensitive search (default is true).

#### Returns

true if string starts with substring.

### `truncate(toLength:trailing:)`

SwifterSwift:​ Truncate string (cut it to a given number of characters).

``` swift
@discardableResult
    mutating func truncate(toLength length: Int, trailing: String? = "...") -> String 
```

``` 
var str = "This is a very long sentence"
str.truncate(toLength: 14)
print(str) // prints "This is a very..."
```

#### Parameters

  - toLength: maximum number of characters before cutting.
  - trailing: string to add at the end of truncated string (default is "...").

### `truncated(toLength:trailing:)`

SwifterSwift:​ Truncated string (limited to a given number of characters).

``` swift
func truncated(toLength length: Int, trailing: String? = "...") -> String 
```

``` 
"This is a very long sentence".truncated(toLength: 14) -> "This is a very..."
"Short sentence".truncated(toLength: 14) -> "Short sentence"
```

#### Parameters

  - toLength: maximum number of characters before cutting.
  - trailing: string to add at the end of truncated string.

#### Returns

truncated string (this is an extr...).

### `padStart(_:with:)`

SwifterSwift:​ Pad string to fit the length parameter size with another string in the start.

``` swift
@discardableResult
    mutating func padStart(_ length: Int, with string: String = " ") -> String 
```

"hue".padStart(10) -\> "       hue"
"hue".padStart(10, with: "br") -\> "brbrbrbhue"

#### Parameters

  - length: The target length to pad.
  - string: Pad string. Default is " ".

### `paddingStart(_:with:)`

SwifterSwift:​ Returns a string by padding to fit the length parameter size with another string in the start.

``` swift
func paddingStart(_ length: Int, with string: String = " ") -> String 
```

"hue".paddingStart(10) -\> "       hue"
"hue".paddingStart(10, with: "br") -\> "brbrbrbhue"

#### Parameters

  - length: The target length to pad.
  - string: Pad string. Default is " ".

#### Returns

The string with the padding on the start.

### `padEnd(_:with:)`

SwifterSwift:​ Pad string to fit the length parameter size with another string in the start.

``` swift
@discardableResult
    mutating func padEnd(_ length: Int, with string: String = " ") -> String 
```

"hue".padEnd(10) -\> "hue       "
"hue".padEnd(10, with: "br") -\> "huebrbrbrb"

#### Parameters

  - length: The target length to pad.
  - string: Pad string. Default is " ".

### `paddingEnd(_:with:)`

SwifterSwift:​ Returns a string by padding to fit the length parameter size with another string in the end.

``` swift
func paddingEnd(_ length: Int, with string: String = " ") -> String 
```

"hue".paddingEnd(10) -\> "hue       "
"hue".paddingEnd(10, with: "br") -\> "huebrbrbrb"

#### Parameters

  - length: The target length to pad.
  - string: Pad string. Default is " ".

#### Returns

The string with the padding on the end.

### `removingPrefix(_:)`

SwifterSwift:​ Removes given prefix from the string.

``` swift
func removingPrefix(_ prefix: String) -> String 
```

"Hello, World\!".removingPrefix("Hello, ") -\> "World\!"

#### Parameters

  - prefix: Prefix to remove from the string.

#### Returns

The string after prefix removing.

### `removingSuffix(_:)`

SwifterSwift:​ Removes given suffix from the string.

``` swift
func removingSuffix(_ suffix: String) -> String 
```

"Hello, World\!".removingSuffix(", World\!") -\> "Hello"

#### Parameters

  - suffix: Suffix to remove from the string.

#### Returns

The string after suffix removing.

### `withPrefix(_:)`

SwifterSwift:​ Adds prefix to the string.

``` swift
func withPrefix(_ prefix: String) -> String 
```

``` 
"www.apple.com".withPrefix("https://") -> "https://www.apple.com"
```

#### Parameters

  - prefix: Prefix to add to the string.

#### Returns

The string with the prefix prepended.

### `*`

SwifterSwift:​ Repeat string multiple times.

``` swift
static func * (lhs: String, rhs: Int) -> String 
```

``` 
   'bar' * 3 -> "barbarbar"
```

#### Parameters

  - lhs: string to repeat.
  - rhs: number of times to repeat character.

#### Returns

new string with given string repeated n times.

### `*`

SwifterSwift:​ Repeat string multiple times.

``` swift
static func * (lhs: Int, rhs: String) -> String 
```

``` 
   3 * 'bar' -> "barbarbar"
```

#### Parameters

  - lhs: number of times to repeat character.
  - rhs: string to repeat.

#### Returns

new string with given string repeated n times.
