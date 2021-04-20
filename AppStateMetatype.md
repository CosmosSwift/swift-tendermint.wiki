# AppStateMetatype

``` swift
public struct AppStateMetatype: Meta, Hashable
```

## Inheritance

`Hashable`, [`Meta`](./Meta)

## Nested Type Aliases

### `Element`

``` swift
public typealias Element = AppState
```

## Properties

### `typeMap`

``` swift
var typeMap: [String: Element.Type] = [:]
```

## Methods

### `metatype(for:)`

``` swift
public static func metatype(for element: Element) -> String
```

### `register(_:)`

``` swift
public static func register(_ type: Element.Type)
```
