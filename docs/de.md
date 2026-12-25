# Erste Schritte mit NBNote

[Übersicht](../README.md) · [Beispiele mit Bildern](examples.md) · [CLI und MCP](cli-de.md)

## Programm starten

Lies vor dem Download die [Nutzungsbedingungen](terms-de.md) und die [Datenschutzhinweise](https://nbits.app/de/datenschutz/#nbnote). Sobald eine Ausgabe vorliegt, wähle unter [Releases](https://github.com/NBits-App/NBNote/releases) den Windows-Installer oder das Linux-AppImage und die zugehörige Datei mit der Endung `.sha256`. Vergleiche die SHA-256-Prüfsumme mit `Get-FileHash` in PowerShell oder `sha256sum` unter Linux. Bei einer Abweichung die Datei nicht verwenden.

Unter Windows führst du den Installer aus. Unter Linux gibst du dem AppImage das Ausführungsrecht und startest es. Für lokale Notizen brauchst du kein Konto.

## Erste Notiz

1. Erstelle eine Notiz und schreibe eine Überschrift mit dem Stift oder in ein Textfeld.
2. Speichere mit **Strg+S**. Wähle einen Ordner und einen Namen für die `.nbnote`-Datei.
3. Füge eine PDF-Seite oder ein Bild ein. Schreibe direkt darauf oder daneben. Im geteilten Fenster kannst du zwei Stellen derselben Notiz gleichzeitig sehen.
4. Speichere und öffne die Datei erneut. Für die Weitergabe eignet sich ein PDF. Bewahre die bearbeitbare Notiz auf.

## Sicherung und Updates

Eine offene Notiz sicherst du über **Kopie speichern …**. Vor dem Kopieren im Dateimanager zuerst speichern und schließen. Ein lokaler Entwurf kann neuer sein als die Datei. Bei einem Speicherfehler lass die Notiz geöffnet und versuche, eine Kopie in einem beschreibbaren lokalen Ordner zu sichern.

Bewahre Sicherungen getrennt vom Programm auf. Sichere Notizen und Profil vor dem Update und beachte mögliche Formatänderungen vor der Rückkehr zu einer älteren Version.

Unter **Einstellungen → Allgemein → Updates** stehen drei Möglichkeiten zur Wahl.

- **Benachrichtigen** ist voreingestellt. Ab dem ersten Start fragt NBNote bei GitHub die neueste Version ab. Beim ersten Mal weist eine kurze Meldung in der Statuszeile darauf hin. Erst ein Klick lädt das Update herunter, prüft es und startet die Installation mit Neustart.
- **Nur manuell** unterbindet automatische Anfragen. Die Suche bleibt unter **Hilfe → Nach Updates suchen** erreichbar.
- **Beim Start automatisch installieren** lädt und installiert geprüfte Updates beim Programmstart. Bei laufender Arbeit lässt sich das Update später von Hand starten.

Der Downloadpfeil ist unabhängig davon ausblendbar. Normales Beenden installiert nichts. Ein abgebrochener Speicherdialog bricht auch das Update ab. Die frühere Einstellung „Beim Beenden installieren“ wird zur Benachrichtigung.

Webvorschauen kontaktieren die verlinkte Website. Unter Linux startet der Aufruf `./NBNote-Linux-x64.AppImage --nbnote-cli --help` die mitgelieferte CLI.

Fehler und Wünsche kannst du [auf GitHub melden](https://github.com/NBits-App/NBNote/issues/new/choose), auch auf Deutsch. Meldungen sind öffentlich. Lass deshalb private Notizen und Zugangscodes weg. Bei privaten Fragen schreib an [info@nbits.app](mailto:info@nbits.app).

[Rechte und Fremdlizenzen](../LICENSE.md) · [Sicherheitsmeldungen](../.github/SECURITY.md)
