Korok supports Windows/OSX/Android/iOS in theory. But only OSX/Android/iOS have been tested. 

To run a simple example on Mac, just clone the example from [demo project](https://github.com/KorokEngine/beta-demo). Then use `go run main.go` to run the one of the examples. 

To build for mobile platform, you should known something about gomobile, we use gomobile to build apk/app. For example, to build apk for Android:
```
gomobile build -target=android/arm64 path-to-your-project
```
Feel free to remove `arm64` if you are targeting the other hardware arch.

You need more knowledge to build for iOS, such as signing identity and download provisioning profiles. [Here](https://github.com/golang/go/wiki/Mobile) is a good reference.