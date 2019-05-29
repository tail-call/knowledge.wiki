# MacOS, Xcode, and Swift

## urlencode string
There's a default String method for that:
```swift
"String with ch@r/\\ct#rs y()u wish to encode".addingPercentEncoding(withAllowedCharacters: .urlHostAllowed)!
```