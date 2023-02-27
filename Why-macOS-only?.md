Since iOS 15 and macOS Monterey, Shortcuts must be signed to be imported and run on iOS and macOS.

You can only sign Shortcuts using the `shortcuts` binary on macOS.

Mac Shortcuts are synced to iCloud and therefore synced to all of your other devices, so once a Shortcut is imported on
macOS, it will then be synced to your iPhone or iPad, etc.

However, I have made a [web editor](https://playground.cherrilang.org/) that lets you play with the Cherri compiler on any platform, but unfortunately, it does not yet have a signing server. But I am hoping to do that in the future so it will turn out valid Shortcuts on any platform with a web browser.

## Other *nix systems or WSL?

You can only run the `shortcuts` binary on macOS as it relies on being signed into iCloud and private macOS frameworks and signing.

Is it possible to build and run on other platforms? Of course, you can still build the compiler on any platform Go will compile on. However, I don't want anyone to get confused and think Shortcuts compiled using Cherri on other platforms will run on their Mac or iOS device, that's why I don't build releases for other platforms. 

If you want to try it on another platform, you can use the `--unsigned` (or `-u` for short) to skip signing the compiled Shortcut if you really need to, but the compiled Shortcut will not run on iOS or macOS. Also note that the compiler is currently developed and tested on macOS only, so it will otherwise work best on a Unix-like system that can compile Go code.

---

## Personal Opinions

### Why no iOS app?

Making an iOS app is kind of an expensive pain in the ass in my experience. The developer program is $99/yr, and they
expect your app to work perfectly 100% of the time and comply perfectly with their guidelines. I understand they have
their reasons and standards for apps, but as a solo developer, I just prefer not to deal with this. Writing only a
compiler (at least for now) is much easier in my opinion given that it is very practical to do this on macOS only.

Also, programming on a smartphone sucks IMO. The most comfortable you will get is a tablet version of an app with a Bluetooth keyboard, and that's just sad.

Either way, that indicates to me that most people would prefer at least a standard desktop display and full-size
keyboard. Making an app for programming, even if you add helpful keys to the top of the keyboard, is just a bandaid on
the real problem. In my experience, programming on a mobile device is just painful.

In my opinion, [playground.cherrilang.org](https://playground.cherrilang.org) solves this problem since then you can use it on any platform you prefer that has a web browser. Unfortunately, it doesn't yet have a Mac signing server, but once it does this problem will truly be solved.

### Is Apple locking Shortcuts down?

Since the [Workflow](https://workflow.is/) app was purchased by Apple and rebranded as "Shortcuts", it has been
integrated more and more into iOS itself. It went from being a downloadable app to a stock app installed by default.
Shortcuts can now do more than ever for better or for worse for Apple.

It's not hard to understand even though it is unfortunate why the experience of making custom Shortcuts using a
programming language or otherwise is getting harder and harder to do with every release of iOS and macOS (a huge blow being signing), so much so that [some projects have been abandoned](https://github.com/gonzula/splash#project-being-archived).

Shortcuts can now do some very scary things, and I think Apple wants to make sure the Shortcuts ecosystem not only stays within
the Apple ecosystem, but also that you can only share Shortcuts using an Apple device, especially since it now has also found a home on macOS where you can run shell scripts (if the user enables it, but still).