Bis die UI implementiert ist, erfolgt die Bedienung des Editor gezwungener maßen hauptsächlich über die folgenden Shortcuts und Workarounds.


# Shortcuts
| Key    | Aktion                             |
|--------|------------------------------------|
| Escape | Beenden |
| Z      | Undo |
| Y      | Redo |
| G      | Toggle Grid |
| C      | Ausgewähltes Entity in Zwischenablage kopieren |
| X      | Ausgewähltes Entity in Zwischenablage verschieben |
| V      | Entity aus Zwischenablage einfügen |
| Strg (Links; halten) | Kopiert Entities beim Verschieben |
| Entf   | Ausgewähltes Entity löschen |
| Pfeiltasten | Kamera verschieben |
| F5     | Level speichern |
| F9     | Level neu laden (Änderungen seit letztem Speichern gehen verloren |
| F6     | Level speichern und Spiel starten |
| F12    | Neuladen aller assets (auch während des laufenden Spiels möglich)
| Scrollrad | Kamera Entfernung verändern |
| 1-9    | Neues Entity erzeugen (Nr. ergibt sich aus der Reihenfolge in _assets_ext/settings/editor.json_)


# Workarounds
* Aktuell wird immer das selbe Level geladen/gespeichert, dass sich unter Windows im Benutzerverzeichnis unter %USERPROFILE%\Documents\My Games\IntoTheLight\levels\level_test.map
* Ändern der Auflösung und weiterer Einstellungen in %USERPROFILE%\Documents\My Games\IntoTheLight\graphics-cfg.json
* Da beim Starten des Levels eine lokale Kopie unter oben genanntem Pfad gespeichert wird, muss diese ggf gelöscht werden, damit Änderungen am Level aus assets_ext lokal sichtbar werden.
* Verwalten/Editieren mehrerer Level: Umbenennen der Level-Dateien abhängig davon welche bearbeitet werden soll
* Ändern des Hintergrunds oder der Lichtstimmung: Öffnen der Level-Datei in einem Text-Editor und anpassen der Werte für "environment_id" (asset-name des Hintergrunds), "environment_light_color", "environment_light_direction", "ambient_brightness"
* Erstellen einer neuen Art von Entity (Blueprint): 
    * Anlegen einer neuen Datei in assets_ext/blueprints die dem Schema der existierenden Dateien in dem Ordner folgt und alle gewünschten Komponenten + Eigenschaften enthält
    * assets_ext_blueprints.map editieren und eine Zeile für den neuen Blueprint einfügen
    * ggf ein neues Material in assets_ext/materials anlegen und in assets_materials.map eintragen
    * Das Entity in assets_ext/settings/editor.json eintragen