# Time

``` swift
public enum Time
```

## Inheritance

`Codable`, `CustomStringConvertible`, `RawRepresentable`

## Initializers

### `init?(rawValue:)`

``` swift
public init?(rawValue: Double)
```

## Enumeration Cases

### `nanoSecond`

``` swift
case nanoSecond(: TimeInterval)
```

### `microSecond`

``` swift
case microSecond(: TimeInterval)
```

### `milliSecond`

``` swift
case milliSecond(: TimeInterval)
```

### `second`

``` swift
case second(: TimeInterval)
```

### `minute`

``` swift
case minute(: TimeInterval)
```

### `hour`

``` swift
case hour(: TimeInterval)
```

## Properties

### `rawValue`

``` swift
var rawValue: TimeInterval
```

### `description`

``` swift
var description: String
```
