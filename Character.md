# Extensions on Character

## Properties

### `isEmoji`

SwifterSwift:​ Check if character is emoji.

``` swift
var isEmoji: Bool 
```

``` 
   Character("😀").isEmoji -> true
```

### `int`

SwifterSwift:​ Integer from character (if applicable).

``` swift
var int: Int? 
```

``` 
   Character("1").int -> 1
   Character("A").int -> nil
```

### `string`

SwifterSwift:​ String from character.

``` swift
var string: String 
```

``` 
   Character("a").string -> "a"
```

### `lowercased`

SwifterSwift:​ Return the character lowercased.

``` swift
var lowercased: Character 
```

``` 
   Character("A").lowercased -> Character("a")
```

### `uppercased`

SwifterSwift:​ Return the character uppercased.

``` swift
var uppercased: Character 
```

``` 
   Character("a").uppercased -> Character("A")
```

## Methods

### `randomAlphanumeric()`

SwifterSwift:​ Random character.

``` swift
static func randomAlphanumeric() -> Character 
```

Character.random() -\> k

#### Returns

A random character.

### `*`

SwifterSwift:​ Repeat character multiple times.

``` swift
static func * (lhs: Character, rhs: Int) -> String 
```

``` 
   Character("-") * 10 -> "----------"
```

#### Parameters

  - lhs: character to repeat.
  - rhs: number of times to repeat character.

#### Returns

string with character repeated n times.

### `*`

SwifterSwift:​ Repeat character multiple times.

``` swift
static func * (lhs: Int, rhs: Character) -> String 
```

``` 
   10 * Character("-") -> "----------"
```

#### Parameters

  - lhs: number of times to repeat character.
  - rhs: character to repeat.

#### Returns

string with character repeated n times.
