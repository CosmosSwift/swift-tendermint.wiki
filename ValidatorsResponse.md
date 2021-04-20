# ValidatorsResponse

``` swift
public struct ValidatorsResponse<PublicKey: PublicKeyProtocol>: Codable
```

## Inheritance

`Codable`

## Properties

### `blockHeight`

``` swift
var blockHeight: Int64
```

### `validators`

``` swift
let validators: [Validator<PublicKey>]
```

### `count`

``` swift
let count: Int
```

### `total`

``` swift
let total: Int
```
