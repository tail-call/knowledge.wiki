# MacOS, Xcode, and Swift

## "There was an error sending data to the itunes app store. Scheduling restart shortly" during iOS app upload
Don't worry! Just wait and it will come away.

## -temp-caseinsensitive-rename in Bundle Identifier
See [this SO question](https://stackoverflow.com/questions/12820022/temp-caseinsensitive-rename-in-bundle-identifier).

## Xcode stuck at "Authenticating with the App Store" on app upload
Try everything from [this SO question](https://stackoverflow.com/questions/22443425/application-loader-stuck-at-authenticating-with-the-itunes-store-when-uploadin) until it starts working.

## urlencode string
There's a default String method for that:
```swift
"String with ch@r/\\ct#rs y()u wish to encode".addingPercentEncoding(withAllowedCharacters: .urlHostAllowed)!
```

## Useful links
* http://www.openradar.me/ – community bug tracker for Apple products since they don't have their own that's public

## Articles
[Yet Another iOS Post About Creating Views Programmatically! - Medium](https://medium.com/@hooliooo/yet-another-ios-post-about-creating-views-programmatically-9249a7ab1e93)