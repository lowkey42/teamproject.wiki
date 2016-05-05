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


# Workarounds
* Aktuell wird immer das selbe Level geladen/gespeichert, dass sich unter Windows im Benutzerverzeichnis unter %USERPROFILE%\Documents\My Games\IntoTheLight\levels\level_test.map
* Verwalten/Editieren mehrer Level: Umbenennen der Level-Dateien abhängig davon welche bearbeitet werden soll
* Ändern des Hintergrunds oder der Lichtstimmung: Öffnen der Level-Datei in einem Text-Editor und anpassen der Werte für "environment_id" (asset-name des Hintergrunds), "environment_light_color", "environment_light_direction", "ambient_brightness"
* Hinzufügen neuer Entities zum Level: Öffnen der Level-Datei in einem Text-Editor und anfügen eines neuen Eintrags zu der "entities"-Liste, nach dem Schema: 

        {
            "$Blueprint": {
                "name": "player"
            },
            "Transform": {
                "position": {
                    "x": 0,
                    "y": 0,
                    "z": 0
                }
            }
        }

* Erstellen einer neuen Art von Entity (Blueprint): 
    * Anlegen einer neuen Datei in assets_ext/blueprints die dem Schema der existierenden Dateien in dem Ordner folgt und alle gewünschten Komponenten + Eigenschaften enthält
    * assets_ext_blueprints.map editieren und eine Zeile für den neuen Blueprint einfügen
    * Das neue Entity ggf. wie oben beschrieben in ein Level einfügen
