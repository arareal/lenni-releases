# Lenni Desktop Downloads

Hier liegen die Installer der Lenni-Desktop-App für Windows, Mac und Linux. Dieses Repo enthält **keinen Quellcode**. Die App holt von hier auch ihre automatischen Updates.

Die App ist ein Fenster um [lenni-eight.vercel.app](https://lenni-eight.vercel.app). Sie braucht Internet.

## Downloads

Alle Dateien: [Releases](https://github.com/arareal/lenni-releases/releases/latest)

| System | Datei |
| --- | --- |
| Windows, Installer | `Lenni-Setup-<Version>.exe` |
| Windows, ohne Installation | `Lenni-<Version>.exe` (portable) |
| Windows, Microsoft Store (Entwurf, nicht eingereicht) | `Lenni-<Version>-windows-x64.appx` |
| Mac, Intel und Apple Silicon | `Lenni-<Version>-universal.dmg` |
| Linux, AppImage | `Lenni-<Version>.AppImage` |
| Linux, Debian/Ubuntu | `lenni-desktop_<Version>_amd64.deb` |

## Hinweise

- **Windows:** Die Dateien sind nicht signiert. SmartScreen zeigt eine Warnung: **Weitere Informationen**, dann **Trotzdem ausführen**.
- **Mac:** Die App ist nicht signiert und nicht notarisiert. Beim ersten Start: **Rechtsklick auf Lenni, Öffnen**. Auto-Update auf dem Mac braucht eine signierte App. Bis dahin öffnet der Hinweis die Release-Seite.
- **Linux AppImage:** `chmod +x Lenni-<Version>.AppImage`, dann starten.
- **Prüfsummen:** `latest.yml` (Windows), `latest-linux.yml` und `latest-mac.yml` enthalten SHA-512-Prüfsummen.

## Ohne Installation

Im Browser (Chrome oder Edge): Lenni öffnen, Einstellungen, **Als App installieren**.
