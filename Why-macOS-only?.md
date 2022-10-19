Since the [Workflow](https://workflow.is/) app was purchased by Apple and rebranded as "Shortcuts", it has been
integrated more and more into iOS itself. It went from being a downloadable app to a stock app installed by default.
Shortcuts can now do more than ever for better or for worse for Apple.

It's not hard to understand even though it is unfortunate why the experience of making custom Shortcuts using a
programming language or otherwise is getting harder and harder to do on iOS with every
release, [so much that some projects have been abandoned](https://github.com/gonzula/splash#project-being-archived).

Shortcuts can now do some very scary things, and I think Apple wants to make sure the Shortcuts ecosystem stays within
the Apple ecosystem, especially since it now has also found a home on macOS and you can run shell scripts (D:).

Mac Shortcuts are synced to iCloud and therefore synced to all of your other devices, so once a Shortcut is imported on
macOS, it will then be synced to your iPhone or iPad, etc.

Therefore, I think it makes more sense to not try to fight a losing battle on iOS, and instead make macOS the project's
platform as it seems like a more stable option. I would like to eventually make it available though a web editor though.

## Why not other *nix systems or WSL?

You can only sign Shortcuts using the `shortcuts` binary on macOS (as it likely relies
on [Darwin](https://en.wikipedia.org/wiki/Darwin_(operating_system)) syscalls), which since iOS 15 and macOS Monterey,
is a requirement to making them valid Shortcuts that macOS and iOS will run.

---

## Personal Opinions

Let's face it, programming on a smartphone sucks, the most comfortable you will get is a tablet version of a Shortcut
programming language app with a bluetooth keyboard and that's just sad. However, I am hoping to make a web editor
that can turn out valid Shortcuts no matter what platform you prefer.

Either way, that indicates to me that most people would prefer at least a standard desktop display and full-size
keyboard. Making an app for programming, even if you add helpful keys to the top of the keyboard, is just a bandaid on
the real problem. In my experience, programming on a mobile device is just painful.

Making an iOS app is kind of an expensive pain in the ass in my experience. The developer program is $99/yr, and they
expect your app to work perfectly 100% of the time and comply perfectly with their guidelines. I understand they have
their reasons and standards for apps, but as a solo developer I just prefer not to deal with this. Writing only a
compiler (at least for now) is much easier in my opinion given that it is very practical to do this on macOS only, and again, web editor will solve this problem eventually.