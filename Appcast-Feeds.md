WinSparkle shares its updates checking mechanism with [OS X Sparkle](http://sparkle.andymatuschak.org/). It reads information about available versions from an [appcast](http://connectedflow.com/appcasting/) — a RSS 2.0 feed with some extensions.

See [Sparkle documentation](https://github.com/sparkle-project/Sparkle/wiki/Publishing-An-Update) for detailed information about the feed format.  Currently not all options are supported by WinSparkle such as DSA signatures.  Valid ```sparkle:os``` values currently are *"windows"*, *"windows-x64"*, and *"windows-x86"*, where the latter two are only used when the bitness of WinSparkle matches it.

## Publishing the appcast

Appcasts are accessed over HTTP, so it's enough to upload its XML file to your web server.