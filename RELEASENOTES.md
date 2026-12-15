## 0.30.0





* NSBundle `loadBundle`/`unloadBundle` now documented as emitting `willLoad`/`didLoad` notifications around the MulleBundle platform hooks ``_loadBundle`/`_unloadBundle`,` which perform the actual `dlopen`/`dlclose`
* `mulleLookupSymbolUTF8String:` documented as delegating to the MulleBundle platform hook ``_lookupSymbolUTF8String:``
* ``_posixExecutablePath`` documented as deriving from `-bundlePath`, with new ``_executablePathUTF8String`` C-string accessor
* `NSTask` `launch` documented as passing `-isNewSession` to mulle-spawn as the ``new_session`` option



feature: run NSTask children in a new session when requested

* POSIX NSTask now honors -isNewSession, spawning the child in a new session so it becomes a session/process-group leader
* NSBundle dynamic loading delegates to MulleBundle's platform hooks `(_loadBundle/_unloadBundle/_lookupSymbolUTF8String:),` leaving willLoad/didLoad notifications in NSBundle
* NSBundle -executablePath is now sourced from the base class `_executablePathUTF8String` storage, removing a redundant NSString cache


## 0.29.1

Various small improvements
