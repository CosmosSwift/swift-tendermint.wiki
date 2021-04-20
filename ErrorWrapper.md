# ErrorWrapper

``` swift
public struct ErrorWrapper: Error, Codable
```

## Inheritance

`Codable`, `Error`

## Initializers

### `init(code:message:data:)`

``` swift
public init(code: Int = -1, message: String = "Unknown", data: String = "Can't deserialize error.")
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

### `init(error:)`

``` swift
public init(error: Error)
```

## Properties

### `code`

``` swift
let code: Int
```

### `message`

``` swift
let message: String
```

### `data`

``` swift
let data: String
```
