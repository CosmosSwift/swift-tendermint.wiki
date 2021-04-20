# PrivateKey

``` swift
public protocol PrivateKey: ProtocolCodable
```

## Inheritance

[`ProtocolCodable`](./ProtocolCodable)

## Requirements

### data

``` swift
var data: Data
```

### publicKey

``` swift
var publicKey: PublicKeyProtocol
```

### sign(message:​)

``` swift
func sign<D>(message: D) throws -> Data where D: DataProtocol
```

### equals(privateKey:​)

``` swift
func equals(privateKey: PrivateKey) -> Bool
```
