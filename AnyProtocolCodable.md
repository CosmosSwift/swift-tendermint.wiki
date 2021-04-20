# AnyProtocolCodable

``` swift
public struct AnyProtocolCodable: ProtocolCodable
```

## Inheritance

[`ProtocolCodable`](./ProtocolCodable)

## Initializers

### `init(_:)`

``` swift
public init(_ value: ProtocolCodable)
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `metaType`

``` swift
let metaType
```

### `value`

``` swift
let value: ProtocolCodable
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
