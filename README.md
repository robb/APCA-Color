# APCA Color

Implements [APCA](https://git.apcacontrast.com/) in SwiftUI

```swift
HStack {
    Text("Hello World")

    Text("What's Up?!").fontWeight(.black)
}
.foregroundStyle(Color.pink.minimumContrast(over: Color.primary))
.padding()
.background(.primary)
```