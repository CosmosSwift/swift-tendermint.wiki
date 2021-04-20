# FilePrivateValidatorKey

``` swift
public struct FilePrivateValidatorKey: Codable
```

## Inheritance

`Codable`

## Initializers

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

### `init(privateKey:)`

``` swift
public init(privateKey: Ed25519PrivateKey)
```

## Properties

### `address`

``` swift
let address: Address
```

### `publicKey`

``` swift
let publicKey: PublicKeyProtocol
```

### `privateKey`

``` swift
let privateKey: PrivateKey
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
