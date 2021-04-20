# Configuration

``` swift
public struct Configuration: Codable
```

## Inheritance

`Codable`

## Properties

### `` `default` ``

``` swift
var `default`: Configuration
```

### `rootDirectory`

``` swift
var rootDirectory: String
```

### `moniker`

``` swift
var moniker: String
```

### `genesisFilePath`

``` swift
var genesisFilePath: String
```

### `privateValidatorKeyFile`

``` swift
var privateValidatorKeyFile: String
```

### `privateValidatorStateFile`

``` swift
var privateValidatorStateFile: String
```

### `nodeKeyFilePath`

``` swift
var nodeKeyFilePath: String
```

## Methods

### `writeConfigurationFile(atPath:)`

``` swift
public func writeConfigurationFile(atPath path: String)
```

### `set(rootDirectory:)`

``` swift
public mutating func set(rootDirectory: String)
```
