# SegwitAddrCoder

Segregated Witness Address encoder/decoder

``` swift
public class SegwitAddrCoder
```

## Methods

### `decode(hrp:addr:)`

Decode segwit address

``` swift
public func decode(hrp: String, addr: String) throws -> (version: Int, program: Data)
```

### `encode(hrp:version:program:)`

Encode segwit address

``` swift
public func encode(hrp: String, version: Int, program: Data) throws -> String
```
