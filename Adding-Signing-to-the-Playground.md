Currently, there is a way to try-out Cherri on any platform at [playground.cherrilang.org](https://playground.cherrilang.org/). However, it does not have a Mac signing server yet. I am hoping to eventually host a Mac signing server.

Through a project recommended to me through an issue on this repo, [Shortcut Signing Server](https://github.com/scaxyz/shortcut-signing-server) it is possible to set this up.

### Option 1: MacStadium

They offer bare metal Macs at around $100/mo. I cannot currently justify this cost, but this would be the easiest and most reliable way to accomplish this, but obviously not the cheapest.

### Option 2: Docker OS X

I am currently pursuing this route as it would be the cheapest, although not the most reliable or easy, but will likely become so overtime.

[Docker OS X](https://github.com/sickcodes/Docker-OSX)

## Emulation?

Shortcut signing requires an iCloud sign-in which (unless you wanna jump through a bunch of hoops) requires a legit Mac.

<s>[Darling](https://github.com/darlinghq/darling)?</s> I tried it, but it currently does not have the ContentKit private framework, and would probably not work for signing shortcuts as iCloud sign-in is needed.

---

The web editor / playground is the right way to get non-technical people interested in using the language in my opinion over an app, as anyone with a web browser can use it.

I really like what the [ScPL editor](https://editor.scpl.dev) did, so much so that I had some minor involvement in it. However, it doesn’t support Shortcuts past iOS 13.