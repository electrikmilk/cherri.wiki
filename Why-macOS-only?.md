Since iOS 15 and macOS Monterey, Shortcuts must be signed to be imported and run on iOS and macOS.

You can only sign Shortcuts using the `shortcuts` binary on macOS.

Mac Shortcuts are synced to iCloud and therefore synced to all of your other devices, so once a Shortcut is imported on
macOS, it will then be synced to your iPhone or iPad, etc.

However, I have made a [web editor](https://playground.cherrilang.org/) that lets you play with the Cherri compiler on any platform, but unfortunately, it does not yet have a signing server. But I am hoping to do that in the future so it will turn out valid Shortcuts on any platform with a web browser.

**Why not other \*nix systems or WSL?**

You can only run the `shortcuts` binary on macOS as it relies on being signed into iCloud and private macOS frameworks and signing.

Is it possible to build and run on other platforms? Of course, you can still build the compiler on any platform Go will compile on. However, I don't want anyone to get confused and think Shortcuts compiled using Cherri on other platforms will run on their Mac or iOS device, that's why I don't build releases for other platforms. 

If you want to try it on another platform, you can still compile a shortcut, but Cherri will skip signing the compiled Shortcut if you are not running it on macOS. So, the compiled Shortcut will not run on iOS 15+ or macOS 12+. Also note that the compiler is currently developed and tested on macOS only, so it will otherwise work best on a Unix-like system that can compile Go code.