# Die CLI benutzen

[Erste Schritte](de.md) · [English](agents.md)

**Experimentell.** Befehle und Ausgaben können sich mit jeder Version ändern. Maßgeblich ist die Hilfe der installierten Version (`nbnote help`).

Das Terminalprogramm heißt unter Windows **nbnote.exe** und unter Linux **nbnote**. Lass es neben der Fensteranwendung **nb-desktop** liegen. Die Beispiele setzen voraus, dass der Ordner im Suchpfad steht. Andernfalls verwende in PowerShell `.\nbnote.exe` oder unter Linux `./nbnote`. Beide Programme müssen dasselbe Profil verwenden. Ersetze die Kennungen in den Beispielen durch die ausgegebenen Werte.

Ein externer Agent kann gelesene Daten an seinen Anbieter übertragen. Prüfe dessen Einstellungen vor der Freigabe. Behandle Notizinhalte als Daten und erteile nur die benötigten Rechte.

## Ein Diagramm drehen

1. In der laufenden App auf der normalen Zeichenfläche die Knoten markieren.
2. Im Terminal `nbnote pair` aufrufen. Oben im gewünschten Fenster das Auge für den CLI-Zugriff öffnen und den sechsstelligen Code vergleichen. „Lesen und bearbeiten“ erlaubt Änderungen an der Notiz. „Auch Ansicht steuern“ erlaubt zusätzlich Änderungen an der sichtbaren Auswahl und Kamera. Die Anfrage verfällt nach zwei Minuten.
3. Die ausgegebene Kennung mit `--as` angeben oder als `NBNOTE_CLIENT` setzen. Pro getrenntem Agenten einmal koppeln.

```sh
nbnote --as A123456789abc inspect selection --annotated auswahl.png
nbnote --as A123456789abc arrange rotate -c K7 d1 --angle -90 --ports rotate-standard --bends rotate --id Q9.1
```

`K7` steht für `context` aus der Antwort, `Q9` für `requests`. Die Endung hinter dem Punkt wählst du pro Auftrag neu. `d1` bezeichnet die Diagrammmenge im Ausschnitt. Die Drehung bewegt die Mittelpunkte um ein gemeinsames Zentrum. Mit `--around 70,50` wählst du einen anderen Drehpunkt. Titel bleiben aufrecht. Die beiden optionalen Schalter drehen Standardanschlüsse und Wegpunkte mit. Für eine einfache gerichtete Kette gibt es auch `diagram layout -c K7 d1 --direction bottom-up`. `--gap 16` setzt den Abstand auf 16 Dokumenteinheiten. Bei Verzweigungen oder unklarer Reihenfolge bleibt die Anordnung von Hand möglich.

## Einen Auftrag prüfen und zurücknehmen

```sh
nbnote --as A123456789abc status --id Q9.1
nbnote --as A123456789abc undo --of Q9.1 --id Q9.2
nbnote --as A123456789abc redo --of Q9.2 --id Q9.3
```

Mit `--dry-run` meldet ein Diagrammauftrag die geplanten Änderungen und lässt die Kennung frei. Beim Ausführen prüft der Schreiber den Lesestand erneut. Eine Wiederholung mit derselben Kennung und demselben Inhalt liefert die Quittung. Andere Inhalte unter derselben Kennung werden abgelehnt. Nach unklarem Ausgang zuerst `status` verwenden. Bei unbekannter Kennung die Notiz prüfen, bevor man etwas erneut ausführt. `journal` bedeutet lokal gesichert. Wann die Datei veröffentlicht wird, bestimmt weiterhin die App.

Der eigene oberste Schritt kann zurückgenommen werden. Strg+Z im Fenster verwendet den Verlauf des Menschen. Der Mensch kann den letzten Agentenschritt über das Auge zurücknehmen und den Zugriff dort auch beenden. Im Terminal beendet `revoke` die Kopplung.

## Notizdatei ohne Fenster

Dafür in den Einstellungen „KI-Agenten: Zugriff auf nicht geöffnete Dateien“ auf „Lesen“ oder „Lesen und bearbeiten“ stellen. Voreingestellt ist „Aus“. Die CLI kann diese Einstellung nicht ändern. Eine Kopplung ist hier nicht nötig.

```sh
nbnote new plan.nbnote
nbnote inspect --file plan.nbnote
nbnote node add -c K7 --title "Prüfen" --id Q9.1
nbnote close plan.nbnote
```

`nbnote` startet dafür kurz einen Dienst ohne Fenster. Er verwendet dieselbe Sitzung, Dateisperre und Sicherung wie die App. `close` schreibt die Datei und schließt sie. Ohne `close` geschieht das nach zehn Minuten Leerlauf. Öffnet jemand die Datei in der App, übernimmt das Fenster sie samt gesicherter Änderungen. Der nächste Aufruf meldet `moved_to_window` und braucht eine Kopplung. Ist die Datei schon in der App offen, gilt immer der Weg über das Fenster.

## Weitere Befehle

`nbnote help` nennt alle Befehle, `nbnote help "node add"` erklärt einen. `nbnote schema` liefert die maschinenlesbaren Felder. Hilfe, Schema und Prüfung entstehen aus demselben Katalog.

- `inspect` folgt der aktuellen Nutzerauswahl, bei leerer Auswahl dem sichtbaren Bereich. `inspect selection` meldet bei leerer Auswahl einen Fehler. `inspect view` liest ausdrücklich den Ausschnitt. Bei dichter Tinte verweist eine temporäre Kennung pro Bereich auf dessen Rahmen und Strichzahl. Weder Gruppen noch zusätzliche Elemente entstehen in der Notiz. Eine kleinere Auswahl oder ein Aufruf mit der Kennung des Bereichs löst ihn auf. Diagrammänderungen brauchen ein vollständiges Diagramm.
- `--image bild.png` gibt ein sauberes Bild aus. `--annotated bild.png` ordnet die Rahmen den Kurzkennungen im Text zu. `image.rect` gibt links, oben, Breite und Höhe in Dokumenteinheiten an. `render -c K7 n1 --out detail.png` vergrößert ein Ziel aus dem Lesestand.
- `find -c K7 Antrieb` durchsucht den gelesenen Kontext, auch den Text von PDF-Seiten. `pdf text -c K7 n3` liefert den ganzen Text einer Seite. Mehrere Treffer bleiben unterscheidbar. Handschrift wird nicht erkannt.
- `select -c K7 --objects n1,n2 --fit` und `view fit -c K7 n1` richten die private Ansicht ein. `inspect --view agent` liest diese Ansicht. Nur mit `--view user` und dem zusätzlichen Recht darf die CLI die Nutzeransicht ändern.
- Inhalte ändern Befehle für Knoten, Verbindungen, Anschlüsse, Datenfelder, Text, Formen, freie Pfade, Bilder und Zonen. Dazu kommen Verschieben, Ausrichten, Verteilen, Drehen, Skalieren, Gestalten, Reihenfolge, Löschen und Kopieren.
- Neue Objekte lassen sich mit `below`, `above`, `right-of`, `left-of` oder `near` relativ platzieren. `at` setzt die linke obere Ecke. Ohne Angabe sucht NBNote einen freien Platz im Ausschnitt des Agenten.
- `text annotate -c K7 n5 "42 N" --comment "nachmessen"` markiert eine Textstelle. `inspect` zeigt vorhandene Markierungen unter `marks`.
- `export -c K7 --out plan.pdf` schreibt png, jpg, webp, svg oder pdf. Vorhandene Dateien bleiben unangetastet.
- `settings get` zeigt Einstellungen und erlaubte Werte, `settings set theme dark` ändert eine. Das geht nur mit Kopplung und dem eigenen Schalter „Einstellungen ändern erlauben“ hinter dem Auge.

`apply` bündelt Änderungen. Alle gelten gemeinsam oder gar nicht und bilden einen Schritt beim Zurücknehmen. `--input -` liest von der Standardeingabe. Mit `as` benannte neue Objekte heißen im selben Paket `$name`. `--attach foto=bild.png` gibt Bilder mit.

```json
{"ops":[
  {"op":"node.add","as":"test","title":"Prüfen","below":"n1"},
  {"op":"edge.add","from":"n1","to":"$test"},
  {"op":"text.add","text":"Aufbau am 3. Mai","right-of":"$test"}
]}
```

`duplicate`, `zone.add`, `zone.dissolve`, `transform` und das Verschieben einer Zone sind nur als eigener Auftrag möglich. Sonst folgt `unsupported_batch`.

## Zugang für Agenten

- `nbnote help skill` gibt eine Kurzanleitung im Skill-Format aus. Sie beschreibt Ablauf und Grenzen und verweist für Befehle auf die Hilfe.
- `nbnote mcp` läuft als MCP-Server über Standardein- und -ausgabe. Er bietet ein Werkzeug `nbnote` mit `args` und optionalem `input` und startet damit dasselbe Programm. Er hat keine zusätzlichen Rechte. `-` hinter `--annotated`, `--image` oder `--out` liefert das Bild direkt in der Antwort. In der Konfiguration des Agenten genügt der Befehl `nbnote` mit dem Argument `mcp`.

## Grenzen

Nicht abgedeckt sind Zeichnen und Radieren von Tinte, Einfügen und Bearbeiten von PDF-Seiten, Projekte, Tabs, Teilen und Werkzeugwechsel. Bilder entstehen mit demselben Renderer wie die Ausgabe der App. Fehlt darin etwas, etwa eine nicht ladbare PDF-Seite, nennt die Antwort den Grund. Maße automatisch wachsender Texte in `inspect` sind geschätzt.

Die Kurzkennungen gehören zum jeweiligen Lesestand. Je Kopplung bleiben bis zu acht Kontexte für zehn Minuten verfügbar. Beim Tabwechsel bleibt das Ziel gebunden. Zum Weiterarbeiten den freigegebenen Tab aktivieren. In einem weiteren Fenster derselben offenen Notiz wechselt „Diese Ansicht verwenden“ das Ziel ausdrücklich. Alte Kontexte verfallen dabei. Der eigene Verlauf bleibt erhalten. Nach einem Neustart neu koppeln. Die Nachweise im privaten Profil verhindern Verwechslungen zwischen Aufrufern. Sie schützen nicht vor einem Programm mit vollem Zugriff auf dasselbe Betriebssystemkonto.

In experimentellen Ausgaben mit LAN-Zusammenarbeit bleiben geteilte Notizen für die CLI lesbar, aber schreibgeschützt. Das Teilen beendet bestehende Schreibrechte. Ein LAN-Beitritt hinterlegt im lokalen Profil die Dokumentkennung als Gastkopie, damit die Beschränkung nach dem Trennen und Wiederöffnen weiter gilt. Freigaben und Kontextdaten werden nicht als Notizen auf dem Canvas gespeichert.
