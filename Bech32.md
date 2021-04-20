# Bech32

Bech32 checksum implementation

``` swift
public class Bech32
```

## Methods

### `convertBits(_:from:to:pad:)`

Convert from one power-of-2 number base to another

``` swift
public static func convertBits(_ idata: Data, from: Int, to: Int, pad: Bool) throws -> Data
```

### `encode(humanReadablePart:data:)`

Encode Bech32 string

``` swift
public static func encode(humanReadablePart: String, data: Data) -> String
```

### `decode(_:)`

Decode Bech32 string

``` swift
public static func decode(_ str: String) throws -> (hrp: String, checksum: Data)
```

### `convertAndEncode(humanReadablePart:data:)`

``` swift
public static func convertAndEncode(humanReadablePart: String, data: Data) throws -> String
```

### `decodeAndConvert(_:)`

``` swift
public static func decodeAndConvert(_ string: String) throws -> (String, Data)
```
