# Ed25519PublicKey

``` swift
public struct Ed25519PublicKey: PublicKeyProtocol
```

## Inheritance

[`PublicKeyProtocol`](./PublicKeyProtocol)

## Initializers

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `metaType`

``` swift
var metaType: MetaType
```

### `address`

``` swift
var address: Address
```

### `data`

``` swift
var data: Data
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```

### `verify(message:signature:)`

``` swift
public func verify(message: Data, signature: Data) -> Bool
```
