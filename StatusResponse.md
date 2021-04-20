# StatusResponse

``` swift
public struct StatusResponse<PublicKey: PublicKeyProtocol>: Codable
```

## Inheritance

`Codable`

## Properties

### `nodeInfo`

``` swift
let nodeInfo: Never
```

### `syncInfo`

``` swift
let syncInfo: SyncInfo
```

### `validatorInfo`

``` swift
let validatorInfo: ValidatorInfo<PublicKey>
```
