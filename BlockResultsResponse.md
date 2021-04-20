# BlockResultsResponse

``` swift
public struct BlockResultsResponse: Codable
```

## Inheritance

`Codable`

## Properties

### `height`

``` swift
var height: Int64
```

### `transactionResults`

``` swift
let transactionResults: [ResponseDeliverTx]
```

### `beginBlockEvents`

``` swift
let beginBlockEvents: [Event]
```

### `endBlockEvents`

``` swift
let endBlockEvents: [Event]
```

### `validatorUpdates`

``` swift
let validatorUpdates: Never
```

### `consensusParameterUpdates`

``` swift
let consensusParameterUpdates: Never
```
