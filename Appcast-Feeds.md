WinSparkle shares its updates checking mechanism with MacOS [Sparkle](https://sparkle-project.org/). It reads information about available versions from an appcast — a RSS 2.0 feed with some extensions.

The following snippet shows a sample RSS 2.0 feed with an `item` element representing the appcast:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<rss version="2.0" xmlns:sparkle="http://www.andymatuschak.org/xml-namespaces/sparkle">
    <channel>
        <title>WinSparkle Test Appcast</title>
        <description>Most recent updates to WinSparkle Test</description>
        <language>en</language>
        <item>
            <title>Version 1.5.5880</title>
            <sparkle:version>1.5.5880</sparkle:version>
            <sparkle:releaseNotesLink>
                https://your_domain/your_path/release_notes.html
            </sparkle:releaseNotesLink>
            <pubDate>Fri, 06 Feb 2016 22:49:00 +0100</pubDate>
            <enclosure url="https://your_domain/your_path/setup.exe"
                       sparkle:dsaSignature="MEQCICh10SofkNHa5iJgVWDi2O8RBYyN+nxkFEL7u/tBuWboAiB6VOV/WQMRJE+kRoICZXAhq5b24WkgqcDs0z7gyBkGVw=="
                       length="0"
                       type="application/octet-stream" />
        </item>
    </channel>
</rss>
```

Note that, in this example, the `enclosure` element's `length` is 0. While WinSparkle works without the `length` attribute, the RSS Best Practice Profile recommends setting `length` to 0 in case a publisher can't determine the enclosure's size.

See [Sparkle documentation](https://sparkle-project.org/documentation/publishing/) for detailed information about the feed format.  Currently not all options are supported by WinSparkle. See below for additional supported extensions.

DSA signatures are now supported. Refer to [official documentation](https://github.com/vslavik/winsparkle#dsa-signatures) for details.

## Publishing the Appcast

Appcasts are accessed over HTTPS or HTTP, so it's enough to upload its XML file to your web server.

## Security Considerations

It is essential that all parts of the update are served over secure connections. *Always use HTTPS and never unencrypted plain HTTP!* This means not only the appcast feed itself, but also resources linked from it, namely the release notes (if not embedded) and the downloads itself. Not doing so would expose your users to [MITM](https://en.wikipedia.org/wiki/Man-in-the-middle_attack) attacks in various forms (e.g. hiding an update from them or misrepresenting its contents).

## WinSparkle Specifics and Extensions

### Specifying minimum OS version

Minimum required Windows version can be set by providing `<sparkle:minimumSystemVersion>`, same as on Mac. The value is interpreted as a tuple of 1-3 numbers *major[.minor[.build]]*. Components except *major* are optional and default to 0. Standard Windows versioning is used, e.g. "10.0" for Windows 10, "6.2" for Windows 8, "10.0.22000" for Windows 11 etc; see [this helpful list by Inno Setup](https://jrsoftware.org/ishelp/index.php?topic=setup_minversion).

**Backwards compatibility note:** Support for build numbers was added in WinSparkle 0.8.3. Previous versions interpreted the 3rd component as service pack number. This is still supported, but not recommended. If you have active installs using WinSparkle 0.8.1 or older, you must either limit yourself to only *major.minor* or *major.minor.servicepack* syntaxes, or you can use the alternative syntax of *major.minor-build*, which will be recognized by newer versions of WinSparkle, while older versions will only parse the *major.minor* part.

### Platform-specific Updates

Sparkle feeds format allows specifying update's platform with the `sparkle:os` attribute, which makes it possible to have e.g. files for both MacOS and Windows in a single appcast. WinSparkle adopts and respects `sparkle:os`. The attribute can have one of the following values:

 * `windows` for any Windows downloads
 * `windows-x86` for 32-bit Windows
 * `windows-x64` for 64-bit Windows. Notice that this will only be used by 64-bit WinSparkle.dll, it does *not* check the OS bitness. In other words, 32-bit WinSparkle.dll will not use this item even if running on 64-bit Windows in WoW64 mode.
 * `windows-arm64` for ARM64 Windows. (Same comment as for `windows-64` applies.)
 * `macos` for any MacOS downloads (requires Sparkle >= 1.18.1)

### Installer Arguments

On Windows, the enclosure is typically some kind of installer — a MSI, InnoSetup etc. It is often useful to pass additional arguments to the installer when launching it, e.g. to force non-interactive installation with reduce UI (notice that the installer shouldn’t be *completely* invisible, because neither WinSparkle nor the hosting application is showing any UI at the time). The `sparkle:installerArguments` extension attribute can be used for this purpose.

Useful values for common installers are listed below:

| Installer | `sparkle:installerArguments`   | Notes                                                    |
|-----------|--------------------------------|----------------------------------------------------------|
| InnoSetup | `/SILENT /SP- /NOICONS`        | Shows only progress and errors, no startup prompt ([docs](http://www.jrsoftware.org/ishelp/index.php?topic=setupcmdline), [docs](http://www.jrsoftware.org/ishelp/topic_technotes.htm)). |
| MSI       | `/passive`                     | Unattended mode, shows progress bar only.                |
| NSIS      | `/S`                           | [Silent mode](http://nsis.sourceforge.net/Docs/Chapter4.html#silent). No standard prompts or pages are shown. |