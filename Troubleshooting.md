These are common issues that some users will run into and how to resolve them.

## NetPad cannot find my .NET SDK installation

NetPad will search the following locations by default (in order):

Windows:
* `C:\Program Files\dotnet\x64`
* `C:\Program Files\dotnet`
* `{HomeDirectory}\.dotnet`

Linux/macOS:
* `/usr/local/share/dotnet`
* `/usr/share/dotnet`
* `/usr/lib/dotnet`
* `/opt/dotnet`
* `{HomeDirectory}/.dotnet`

If it cannot find your .NET SDK installation in any of those locations it will attempt to execute `dotnet` from your `$PATH` and use it if it's found. Otherwise it will show you a message that it cannot find the installation path.

You can tell NetPad where your SDK is installed by going to <kbd><kbd>Settings</kbd> > <kbd>General</kbd> > <kbd>Folders</kbd></kbd> and adding the full path to your .NET SDK installation directory in the <kbd>.NET SDK</kbd> setting.

## "NetPad" is damaged and can't be opened

![image](https://github.com/tareqimbasher/NetPad/assets/8684786/297046d3-d183-4120-b76f-c4423dd644b1)

If you get this message on macOS this means your system is configured to not allow unsigned apps to run. NetPad is not yet a signed application and on most macOS systems users are likely to receive this message.

To resolve this issue, open a terminal and execute:

```shell
xattr -cr /path/to/NetPad.app
```

NetPad will run normally afterwards. See [this discussion](https://github.com/tareqimbasher/NetPad/discussions/90) for a tip.

## NetPad does not start on Windows [Error: listen EACCES: permission denied]

![image](https://github.com/tareqimbasher/NetPad/assets/8684786/c8bb306c-355d-4004-b221-943b6d658f97)

If you get this message when starting NetPad on Windows, try these possible solutions:
1. Disable then re-enable one or more of your network interfaces. See issues [#159](https://github.com/tareqimbasher/NetPad/issues/159) and [#111](https://github.com/tareqimbasher/NetPad/issues/111).
2. Restart `winnat`. See [this SO answer](https://stackoverflow.com/a/67968597) for details.