WinSparkle shares its updates checking mechanism with [OS X Sparkle](http://sparkle.andymatuschak.org/). It reads information about available versions from an [appcast](http://connectedflow.com/appcasting/) — a RSS 2.0 feed with some extensions.

See [Sparkle documentation](https://github.com/sparkle-project/Sparkle/wiki/Publishing-An-Update) for detailed information about the feed format.  Currently not all options are supported by WinSparkle such as DSA signatures. See below for additional supported extensions.

## Publishing the Appcast

Appcasts are accessed over HTTP, so it's enough to upload its XML file to your web server.

## WinSparkle Extensions

### Platform-specific Updates

Sparkle feeds format allows specifying update's platform with the `sparkle:os` attribute, which makes it possible to have e.g. files for both OS X and Windows in a single appcast. This was more of a theoretical possibility, but WinSparkle adopts and respects `sparkle:os`. The attribute can have one of the following values:

 * `windows` for any Windows downloads
 * `windows-32` for 32-bit Windows
 * `windows-64` for 64-bit (x64) Windows. Notice that this will only be used by 64-bit WinSparkle.dll, it does *not* check the OS bitness. In other words, 32-bit WinSparkle.dll will not use this item even if running on 64-bit Windows in WoW64 mode.