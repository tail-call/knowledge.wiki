# MacOS, Xcode, and Swift

## This is how you install cocoapods actually
i guess

    sudo gem install -n /usr/local/bin cocoapods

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

## When your custom NSTableCellView won't work
Try removing File's owner

## Lint xcodeproj after merge
    xcodeproj show MyProject.xcodeproj

## Comparing [String: Any] to [String: Any]
```swift
public func ==(lhs: [String: Any], rhs: [String: Any] ) -> Bool {
    return NSDictionary(dictionary: lhs).isEqual(to: rhs)
}
```
From [here](https://stevenpcurtis.medium.com/compare-dictionaries-with-a-value-of-any-type-swift-3d3073f02f9e) *([archived](/tail-call/knowledge-base/blob/master/compare-dictionaries-with-a-value-of-any-type.pdf))*

## Why string concatenation is bad
Apparently it may [affect compiler performance](https://stackoverflow.com/questions/39455123/how-to-avoid-force-unwrapping-a-variable#comment66231724_39455186) if overdone.

## Redundant conformance in unit tests only
This happens when you make an extension for a standard class (like `CGPoint` or `CLLocation`) to conform to a protocol (like `Encodable` or `Equatable`). Your mistake is very likely attempting to add file containing to your unit tests target. This isn't what you should do: add `@testable import ModuleName` instead. [Source](https://stackoverflow.com/a/53340922).

## Building .frameworks
Go to Build Settings of a .framework target, set "Skip install" to NO. Otherwise build will not produce any frameworks...

# Useful links
* http://www.openradar.me/ – community bug tracker for Apple products since they don't have their own that's public
* http://awesomeios.com/ – list of cool libraries and services

## GitHub repos
* [Clickable links in NSTextField that we deserve](https://github.com/15458434/LinkInNSTextField)
NB: I made my own implementation meanwhile, might as well post it

## Stackoverflow answers
* [How can I extend typed Arrays in Swift?](https://stackoverflow.com/a/33557647/11691337)
* [Is it possible to view the contents of files in the iOS Application sandbox while debugging?](https://stackoverflow.com/a/7716617/11691337)
* [Xcode exception breakpoint doesn't print details of the exception being thrown](https://stackoverflow.com/a/27356008) – was a lifesaver for me once

## Articles
* [Yet Another iOS Post About Creating Views Programmatically! - Medium](https://medium.com/@hooliooo/yet-another-ios-post-about-creating-views-programmatically-9249a7ab1e93) | [dump](https://gist.githubusercontent.com/tail-call/40f7fc21c2c96e5ecb7458546810dfca/raw/010bdda6d4777f5c0b00469749dda0ddd24187c7/ios-programmatic-views.txt)
* [Custom UIView in Swift done right](https://blog.usejournal.com/custom-uiview-in-swift-done-right-ddfe2c3080a)
* [Using The Responder Chain](https://useyourloaf.com/blog/using-the-responder-chain/)
* [Debugging EXC_BAD_ACCESS](https://habr.com/ru/post/90725/)
* [Disposing RxSwift’s Memory Leaks](https://medium.com/gett-engineering/disposing-rxswifts-memory-leaks-6ceb73162170) – Pay extra attention to `UITableViewCell` example
* [Realm Lightweight Migration
](https://medium.com/@shenghuawu/realm-lightweight-migration-4559b9920487)
* [Apple's official constraints tutorial](https://developer.apple.com/library/archive/documentation/UserExperience/Conceptual/AutolayoutPG/ProgrammaticallyCreatingConstraints.html)
* [iOS Code Signing Troubleshooting](https://developer.apple.com/library/archive/technotes/tn2250/_index.html) *([archived](https://github.com/tail-call/knowledge-base/blob/master/ios-code-signing-troubleshooting.pdf))*