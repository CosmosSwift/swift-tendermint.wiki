# PublicKeyProtocol

``` swift
public protocol PublicKeyProtocol: ProtocolCodable
```

## Inheritance

[`ProtocolCodable`](./ProtocolCodable)

## Requirements

### address

``` swift
var address: Address
```

### data

``` swift
var data: Data
```

### verify(message:​signature:​)

``` swift
func verify(message: Data, signature: Data) -> Bool
```

### equals(publicKey:​)

``` swift
func equals(publicKey: PublicKeyProtocol) -> Bool
```
