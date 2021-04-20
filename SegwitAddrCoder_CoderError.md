# SegwitAddrCoder.CoderError

``` swift
public enum CoderError
```

## Inheritance

`LocalizedError`

## Enumeration Cases

### `hrpMismatch`

``` swift
case hrpMismatch(: String, : String)
```

### `checksumSizeTooLow`

``` swift
case checksumSizeTooLow
```

### `dataSizeMismatch`

``` swift
case dataSizeMismatch(: Int)
```

### `segwitVersionNotSupported`

``` swift
case segwitVersionNotSupported(: UInt8)
```

### `segwitV0ProgramSizeMismatch`

``` swift
case segwitV0ProgramSizeMismatch(: Int)
```

### `encodingCheckFailed`

``` swift
case encodingCheckFailed
```

## Properties

### `errorDescription`

``` swift
var errorDescription: String?
```
