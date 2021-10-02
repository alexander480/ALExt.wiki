# Extensions on URLSession

## Methods

### `dataTask(with:result:)`

``` swift
func dataTask(with url: URL, result: @escaping (Result<(URLResponse, Data), Error>) -> Void) -> URLSessionDataTask 
```
