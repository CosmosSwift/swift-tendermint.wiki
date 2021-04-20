# MetaType

``` swift
public struct MetaType: Codable
```

## Inheritance

`Codable`

## Initializers

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `key`

``` swift
let key: String
```

### `type`

``` swift
let type: ProtocolCodable.Type
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
