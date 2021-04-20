# Ed25519PrivateKey

``` swift
public struct Ed25519PrivateKey: PrivateKey
```

## Inheritance

[`PrivateKey`](./PrivateKey)

## Initializers

### `init(data:)`

``` swift
public init(data: Data) throws
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `metaType`

``` swift
var metaType: MetaType
```

### `data`

``` swift
var data: Data
```

### `publicKey`

``` swift
var publicKey: PublicKeyProtocol
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```

### `sign(message:)`

``` swift
public func sign<D>(message: D) throws -> Data where D: DataProtocol
```
