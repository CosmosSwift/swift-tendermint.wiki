# Block

``` swift
public struct Block: Codable
```

## Inheritance

`Codable`

## Nested Type Aliases

### `BlockIDFlag`

``` swift
public typealias BlockIDFlag = UInt8
```

## Properties

### `mtx`

``` swift
let mtx: Never? = nil
```

### `header`

``` swift
let header: Header
```

### `data`

``` swift
let data: BlockData
```

### `evidence`

``` swift
let evidence: EvidenceData
```

### `lastCommit`

``` swift
let lastCommit: Commit
```
