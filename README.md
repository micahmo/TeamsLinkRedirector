# Edge PWA Redirector

A Windows system tray app that intercepts links opened by Edge PWAs (Teams, Outlook) and sends them to your default browser instead.

## The problem

When you use Microsoft Teams or Outlook as installed Edge PWAs, clicking any external link opens it in a new Edge window, even if you use a different browser as your default. Edge PWA Redirector fixes this transparently.

## How it works

Edge PWA Redirector installs a system-wide window event hook. When a new Edge window appears that was spawned by a known PWA process, it:

1. Reads the URL from the Edge address bar via Windows UI Automation
2. Opens the URL in your default browser
3. Closes the Edge popup

Auth and login flows (`microsoftonline.com`, etc.) are left alone so they can complete normally. Windows that belong to Teams or Outlook itself (screen share controls, the app window) are never touched.

## Installation

Download the latest installer from the [Releases](https://github.com/micahmo/EdgePwaRedirector/releases) page. The installer optionally adds a startup entry so the app runs automatically when Windows starts.

## Tray menu

Right-click the tray icon to:

- **Pause Redirection**: temporarily disable redirects without exiting
- **Check for updates**: checks GitHub Releases and downloads the installer automatically if an update is available
- See the last redirected URL and when it happened

## Supported PWAs

- Microsoft Teams (`cifhbcnohmdccbgoicgdjpfamggdegmo`)
- Microsoft Outlook (`faolnafnngnfdaknnbpnkhgohbobgegn`)

To add another PWA, find its Edge app ID in `edge://apps` and add it to `KnownPwaAppIds` in `Program.cs`.

## Logs

Diagnostic logs are written to `%LocalAppData%\EdgePwaRedirector\redirect.log`.

## Building

Requires .NET 8 and the [Inno Setup](https://jrsoftware.org/isinfo.php) compiler for the installer.

```
dotnet publish -c Release
iscc installer.iss
```

The installer is output to `installer_output\EdgePwaRedirector-Setup.exe`.
