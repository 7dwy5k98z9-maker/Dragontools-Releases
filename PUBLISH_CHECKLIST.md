# Veröffentlichung von DragonTools 10.0.2

## Quellstand

### Abgleich und Prüfungen

Privaten und öffentlichen Quellstand abgleichen. Hilfe und Changelog aktuell halten. Datenschutzprüfung, Standardtests und Release-Validierung ausführen.

## Windows-Paket

### Build und Laufzeit

Die EXE mit `build.bat --public` aus dem öffentlichen Quellstand bauen. Den Dragon HDR10+ Generator beilegen. App-Bundle, kompilierte Anwendungsmodule und den Start der tatsächlichen EXE prüfen.

### Artefakte

Die EXE mit vollständigem Daten-Ordner unter artifacts ablegen. Den Anwendungsordner als ZIP verpacken, dessen Inhalt und CRC prüfen sowie SHA-256-Dateien für EXE und ZIP erstellen.

## Veröffentlichung

### Repositories und GitHub-Release

Quellstand und Release-Dokumentation committen und pushen. Das GitHub-Release v10.0.2 mit dem geprüften ZIP und den zugehörigen Prüfsummen veröffentlichen. Die zusätzlichen lokalen Dateien bleiben unter artifacts erhalten.

Das Windows-ZIP und seine SHA-256-Datei bereits im Release-Entwurf hochladen. Größe und SHA-256 der GitHub-Artefakte mit den lokal geprüften Dateien vergleichen. Die stabile Freigabe mit der Option „Als neueste Veröffentlichung festlegen“ veröffentlichen.

Anschließend ohne Anmeldung den Endpunkt /releases/latest der Release-API abfragen. Er muss den neuen Tag mit hochgeladenem ZIP und zugehöriger SHA-256-Datei liefern. Die Updateprüfung mit der Vorgängerversion wiederholen.
