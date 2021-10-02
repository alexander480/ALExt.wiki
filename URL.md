# Extensions on URL

## Initializers

### `init(unsafeString:)`

SwifterSwift:​ Initializes a forced unwrapped `URL` from string. Can potentially crash if string is invalid.

``` swift
init(unsafeString: String) 
```

#### Parameters

  - unsafeString: The URL string used to initialize the `URL`object.

## Properties

### `queryParameters`

SwifterSwift:​ Dictionary of the URL's query parameters.

``` swift
var queryParameters: [String: String]? 
```

## Methods

### `syncFetch()`

``` swift
func syncFetch() -> Data? 
```

### `appendingQueryParameters(_:)`

SwifterSwift:​ URL with appending query parameters.

``` swift
func appendingQueryParameters(_ parameters: [String: String]) -> URL 
```

``` 
let url = URL(string: "https://google.com")!
let param = ["q": "Swifter Swift"]
url.appendingQueryParameters(params) -> "https://google.com?q=Swifter%20Swift"
```

#### Parameters

  - parameters: parameters dictionary.

#### Returns

URL with appending given query parameters.

### `appendQueryParameters(_:)`

SwifterSwift:​ Append query parameters to URL.

``` swift
mutating func appendQueryParameters(_ parameters: [String: String]) 
```

``` 
var url = URL(string: "https://google.com")!
let param = ["q": "Swifter Swift"]
url.appendQueryParameters(params)
print(url) // prints "https://google.com?q=Swifter%20Swift"
```

#### Parameters

  - parameters: parameters dictionary.

### `queryValue(for:)`

SwifterSwift:​ Get value of a query key.

``` swift
func queryValue(for key: String) -> String? 
```

var url = URL(string: "https://google.com?code=12345")\!
queryValue(for: "code") -\> "12345"

#### Parameters

  - key: The key of a query value.

### `deleteAllPathComponents()`

SwifterSwift:​ Remove all the path components from the URL.

``` swift
mutating func deleteAllPathComponents() 
```

``` 
   var url = URL(string: "https://domain.com/path/other")!
   url.deleteAllPathComponents()
   print(url) // prints "https://domain.com/"
```
