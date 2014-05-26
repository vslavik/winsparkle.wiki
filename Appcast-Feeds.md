WinSparkle shares its updates checking mechanism with [OS X Sparkle](http://sparkle.andymatuschak.org/). It reads information about available versions  from an [appcast](http://connectedflow.com/appcasting/) — a RSS 2.0 feed with some extensions.

See [Sparkle documentation](http://wiki.github.com/andymatuschak/Sparkle/publishing-an-update) for detailed information about the feed format (note that some parts, such as DSA signatures, are not yet applicable to WinSparkle).

## Publishing the appcast

Appcasts are accessed over HTTP, so it's enough to upload its XML file to your web server.