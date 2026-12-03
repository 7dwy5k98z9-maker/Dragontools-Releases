# DragonTools Releases

Öffentliche Veröffentlichungsinformationen unter dem Entwicklernamen **Dragon Developer**.

## DragonTools 9.9.8 · 03.12.2026

Ausgewählte SRT-Spuren lassen sich im Konverter, beim Remux und beim Einfügen global als ASS formatieren. MKV übernimmt die formatierte Spur. MP4/MOV erhält einen ASS-Sidecar. Der HDR10+-Generator verarbeitet auch geeignete HDR10-Quellen mit Dolby Vision Profil 8. Einzelheiten stehen in den [Release-Hinweisen](RELEASE_NOTES_v9.9.8.md).

## Windows-Paket

- ZIP `artifacts/DragonToolsV9.9.8-win64.zip`
- ZIP-Prüfsumme `artifacts/DragonToolsV9.9.8-win64.zip.sha256`
- Anwendung `artifacts/DragonToolsV9.9.8/DragonToolsV9.9.8.exe` mit dem Ordner `Daten`
- EXE-Prüfsumme `artifacts/DragonToolsV9.9.8.exe.sha256`
- Paketgröße 207033531 Bytes mit 411 Dateien
- ZIP-SHA-256 `b8e23522da980d0cd8a2f08ab3966ae284e19fffaaab812d8a88536ed4b06420`
- EXE-SHA-256 `2c6057cc7c2e55d88df956e2541e0c4862f29a8c18922b4c43f825f3e206b8cf`

Entpacke die ZIP vollständig und lass die EXE neben dem Ordner `Daten`. Das Paket enthält die Python- und Qt-Laufzeit, die Hilfe und das PDF-Handbuch mit 417 Seiten. Die [Werkzeuganleitung](TOOLS_INSTALLIEREN.txt) beschreibt die separate Einrichtung von FFmpeg, MediaInfo und MKVToolNix.

## Prüfungen

Datenschutzprüfung, Paketprüfung, Starttest der gebauten EXE und ZIP-CRC-Prüfung sind bestanden. Die nativen DV/HDR-Medientests wurden unter Windows ausgeführt.

## Lizenz

Für DragonTools wurde noch keine Open-Source-Lizenz erteilt. Downloads und Quelltext gewähren keine darüber hinausgehenden Nutzungsrechte. Mitgelieferte Laufzeitbibliotheken unterliegen ihren jeweiligen Lizenzen.
