# MetaSet

``` swift
public struct MetaSet<M: Meta>: Codable, ExpressibleByArrayLiteral
```

## Inheritance

`Codable`, `ExpressibleByArrayLiteral`

## Initializers

### `init(array:)`

``` swift
public init(array: [M.Element])
```

### `init(arrayLiteral:)`

``` swift
public init(arrayLiteral elements: M.Element)
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `set`

``` swift
var set: [M.Element]
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
