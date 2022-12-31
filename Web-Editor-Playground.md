## Update

Currently, there is a playground at [playground.cherrilang.org](https://playground.cherrilang.org/). However, it does not have a Mac signing server yet.

----

I am planning to host a web editor for the Cherri compiler that will turn out valid Shortcuts.

Creating a text editor app that then talks to the compiler on the backend and returns the path to download the compiled Shortcut is easy.

The hard part will be getting a hosted Mac server that will receive an unsigned Shortcut and sign it.

### Plan A

Apply to the Open Source program from [MacStadium](https://www.macstadium.com/), which offers [free Mac hosting for open-source projects](https://www.macstadium.com/opensource), but [there are some catches](https://www.macstadium.com/opensource#so:~:text=So%20what%E2%80%99s%20the%20catch%3F), meaning this project will need to mature more before that could happen.

### Plan B (less desirable, but should work)

Pay for some kind of expensive Mac hosting (expensive for hosting) from the small number of cheap Mac hosting options.

### Plan C?

[Darling](https://github.com/darlinghq/darling)?

---

Either way, I really believe that a web editor or playground is the right way to go to get non-technical people interested in using the language, as then anyone with a web browser could use it.

I really like what the [ScPL editor](https://editor.scpl.dev) did, so much so that I had some minor involvement in it. However, it doesn’t support Shortcuts past iOS 13. I think making the editor cross-platform and not iOS only is the best way to go.