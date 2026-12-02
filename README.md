# BauLens — Downloads

Hier liegen die veröffentlichten Installationsdateien und die Kommandozeilen-Engine von BauLens. Der Quellcode wird in diesem Repository nicht veröffentlicht.

## Installieren

Unter [Releases](../../releases/latest) stehen die Pakete der aktuellen Version:

| Datei | Wofür |
|---|---|
| `BauLens_<Version>_x64-setup.exe` | Windows 10/11, 64-Bit, NSIS-Installer |
| `BauLens_<Version>_universal.dmg` | macOS, Apple Silicon und Intel |
| `BauLens_<Version>_amd64.AppImage` | Linux, ohne Installation startbar (`chmod +x`) |
| `BauLens_<Version>_amd64.deb` | Debian, Ubuntu und Derivate |
| `baulens-windows-x64.exe`, `baulens-linux-x64`, `baulens-macos-arm64` | Kommandozeilen-Engine ohne Node-Installation |
| `baulens.cjs` | Dieselbe Engine als einzelne Datei für Node.js ab 18 |

Die SHA-256-Prüfsummen aller Dateien stehen in `SHA256SUMS.txt` neben den Downloads.

## Prüfsumme kontrollieren

```
certutil -hashfile BauLens_<Version>_x64-setup.exe SHA256   # Windows
shasum -a 256 BauLens_<Version>_universal.dmg               # macOS, Linux
```

## Hinweise

- Die Pakete sind nicht mit einem Code-Signaturzertifikat signiert. Windows SmartScreen und macOS Gatekeeper warnen deshalb beim ersten Start; die Prüfsumme belegt, dass die Datei unverändert angekommen ist.
- BauLens arbeitet lokal: keine Telemetrie, keine Anmeldung, kein Netzzugriff während der Prüfung.
- Probleme mit einem Download oder einer Installation bitte als Issue melden — mit Dateiname, Betriebssystem und der Fehlermeldung.

Die Produktseite mit Preisen und Leistungsumfang ist <https://lens.kellersystems.dev>.
