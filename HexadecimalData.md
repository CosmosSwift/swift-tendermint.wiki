# HexadecimalData

``` swift
public struct HexadecimalData: DataProtocol, RawRepresentable, Codable, CustomStringConvertible
```

## Inheritance

`Codable`, `CustomStringConvertible`, `DataProtocol`, `RawRepresentable`

## Nested Type Aliases

### `Regions`

``` swift
public typealias Regions = Data.Regions
```

### `Element`

``` swift
public typealias Element = Data.Element
```

### `Index`

``` swift
public typealias Index = Data.Index
```

### `SubSequence`

``` swift
public typealias SubSequence = Data.SubSequence
```

### `Indices`

``` swift
public typealias Indices = Data.Indices
```

## Initializers

### `init?(rawValue:)`

``` swift
public init?(rawValue: Data)
```

### `init(_:)`

``` swift
public init<D: DataProtocol>(_ data: D)
```

### `init(_:)`

``` swift
public init<S: Sequence>(_ sequence: S) where S.Element == UInt8
```

### `init?(_:)`

``` swift
public init?<S: StringProtocol>(_ string: S)
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `regions`

``` swift
var regions: Data.Regions
```

### `startIndex`

``` swift
var startIndex: Data.Index
```

### `endIndex`

``` swift
var endIndex: Data.Index
```

### `rawValue`

``` swift
var rawValue: Data
```

### `isEmpty`

``` swift
var isEmpty: Bool
```

### `description`

``` swift
var description: String
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
