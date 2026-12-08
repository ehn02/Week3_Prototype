# Week3_Prototype

WinForms appointment manager for fictional pet appointments. The original console exercise is kept in `reference/console-prototype/`. The active appointment classes are in `Models/`; the form is in `Form1.cs` and `Form1.Designer.cs`. Audit and wireframe are in `docs/`.

From this directory on Linux:

```bash
dotnet publish -c Release -r win-x64 --self-contained true
wine bin/Release/net10.0-windows/win-x64/publish/Week3_Prototype.exe
```

The app runs as a Windows desktop program under Wine. Appointments are held in memory for the current session. No credentials or real patient data are included.
