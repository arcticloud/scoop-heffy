# Scoop bucket for Heffy

[Heffy](https://github.com/arcticloud/heffy) is an open-source voice and screen assistant for Windows. You say what you want, and it clicks and types for you.

```powershell
scoop bucket add heffy https://github.com/arcticloud/scoop-heffy
scoop install heffy/heffy
```

Scoop downloads the installer from the Heffy release, checks its SHA-256 and runs it. Heffy installs into Program Files, so Windows asks for administrator approval once. `scoop uninstall heffy` removes it.

A new Heffy release reaches this bucket by itself within a day.
