# EvidenceProtocol

``` swift
public protocol EvidenceProtocol: Codable
```

## Inheritance

`Codable`

## Requirements

### abci()

``` swift
func abci() -> ABCIMessages.Evidence
```

### data()

``` swift
func data() -> Data
```

### hash()

``` swift
func hash() -> Data
```

### height()

``` swift
func height() -> Int64
```

### string()

``` swift
func string() -> String
```

### time()

``` swift
func time() -> Date
```

### validateBasic()

``` swift
func validateBasic() -> Error
```
