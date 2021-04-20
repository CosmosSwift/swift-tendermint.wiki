# KeyValuePair

``` swift
public struct KeyValuePair: Hashable
```

## Inheritance

`Comparable`, `Hashable`

## Initializers

### `init(key:value:)`

``` swift
public init(key: Data, value: Data)
```

## Properties

### `key`

``` swift
let key: Data
```

### `value`

``` swift
let value: Data
```

## Methods

### `<(lhs:rhs:)`

``` swift
public static func <(lhs: KeyValuePair, rhs: KeyValuePair) -> Bool
```
