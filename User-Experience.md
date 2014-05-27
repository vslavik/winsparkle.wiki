The following briefly describes how WinSparkle-enabled apps behave from the user's point of view:

## Enabling and checking for updates

When the application is launched for the first time, WinSparkle does nothing yet, so that it doesn't distort user's first impression of the app. It's only when the user uses this app for the _second_ time that they are asked if they want to check for updated versions:

[[images/updates-ask.png]]

If the user agrees, then WinSparkle will look for updates periodically on app startup. No UI is shown during the check, everything happens silently in the background. When a newer version appears in the appcast, WinSparkle pops up a window with information about the update, including HTML release notes (if they are provided):

[[images/updates-available.png]]

As you can see, users have the option to skip this update if it's not worth downloading for them or if they're too busy at the moment. _Remind me later_ simply postpones this notification until the next time the app is used.

_Install update_ downloads the new version's installer and launches it.