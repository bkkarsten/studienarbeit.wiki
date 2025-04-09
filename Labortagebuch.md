## 07.02.
- Einrichten von Qt
- Grundlagen ausprobieren
- Problem: Destruktor von `QString` löst Programmabsturz aus

## 09.02.
- Problem gelöst (lag daran, dass eine andere Compilerversion benutzt wurde als die, mit der Qt kompiliert ist)
- weiter Einarbeiten in Qt-Grundlagen

## 13.02.
- Einrichten von und einarbeiten in QuickQanava
- wie Beschriftung an Kante anzeigen?

## 16.02.
- für beschriftete Kanten:
  - Custom Delegate (EdgeItem) in QML definieren. Wenn es Qan.EdgeTemplate beinhaltet, wird der Standardpfeil dargestellt.
  - C++ Funktion `delegate` overriden
- für Speichern der Graphen:
  - einlesen/schreiben mit boost (GraphML)
  - eine `dynamic_properties` mappt dabei Eigenschaften des Graphen auf die Bezeichnungen in der GraphML-Datei
  - dann halt die QuickQanava Nodes & Edges aus den Properties konstruieren und in einen QuickQanava Graphen einfügen.
- Fazit bzgl. QuickQanava: geeignet 👍 auch wenn Dokumentation nicht so gut

## 18.02.
- Main Window mit Menüleiste hinzugefügt
- QuickWidget für Anzeige von QML hinzugefügt
- Problem: QML nimmt nicht die Größe des Fensters an
- manuelles Setzen bei Größenänderung des Fensters, aber erzeugt Flackereffekte
- lieber alles in QML machen
- Menüleiste mit File -> New, Open, Save, Save As; Review
- darunter ein Feld welches mit beliebigen QML-Inhalten belegt werden kann
- alles in einer Klasse verwaltet
- Funktionalität zum Öffnen von Dateien hinzugefügt (es wird außer einem Platzhalter aber noch nichts angezeigt)

## 19.02.
- Fehlermeldungen hinzugefügt

## 20.02.
- Funktionalität zum Speichern, Speichern als, und erzeugen neuer Dateien hinzugefügt
- dabei wird darauf geachtet, ob ungespeicherte Änderungen vorhanden sind. Falls ja, erhält man bei New File, Open und beim Schließen des Fensters die Möglichkeit, zu Speichern, Abzubrechen oder zu Verwerfen.
- um das Ändern zu simulieren, gibt es auf dem Platzhalterinhalt einen Button der dies tut
- im Dokumente-Verzeichnis des Nutzers wird ein Ordner erzeugt, in dem standardmäßig Dateien abgelegt werden können
- Titel des Fensters wird dynamisch geändert (Welche Datei geöffnet & geändert oder nicht)

## 21.02.
- Close Button hinzugefügt
- refactoring

## 26.02.
- Content-Klasse hinzugefügt
- ConceptNode-Klasse begonnen
- Herausforderungen bei der dynamischen Erzeugung des QML-Objekts

## 01.03.
- viel rumprobieren bzgl der dynamischen Erzeugung der Quick-Objekte innerhalb der Knoten
- nun eigene QML Datei für content (Column + Funtkionen zum Hinzufügen von Text und Bildern sowie zurücksetzen)
- ContentOwner abstract class statt Content member
- Frage: ContentOwner ruft besagte Funktionen auf oder signal an Content.qml und der macht das?
- eher letzteres
- aber Problem durch Rautenvererbung bzw Erbung mehrerer QObject-Erber

## 02.03. 
- ContentOwner implementiert
- aber irgendwie führt es zu einem Seg-Fault innerhalb von QuickQanava wenn eine Node mit mehreren Basisklassen in einen Graphen eingefügt wird >:(
- also doch wieder Content; CONTENTOWNER makro soll Methoden zur Verwaltung des Contents zu einer Klasse hinzufügen 
- implementiert
- Question implementiert
- EdgeBase implementiert
- QuestionEdge implementiert
- ConceptNode::getOutgoingQuestions und ::getIncomingQuestions implementiert

## 06.03.
- NodeBase hinzugefügt
- ConnectorEdge, RelationNode implementiert
- getContext und getAnswers implementiert

## 07.03.
- KnowledgeGraph-Klasse hinzugefügt und für QML sichtbar gemacht
- samt Methoden zum Einfügen der jeweiligen Knoten und Kanten
- Boost installiert
- Boost write_graphml leider nicht gut geeignet für Graphen mit verschiedenen Knoten- und Kantentypen
- daher soll einfach json verwendet werden

# 08.03.
- json Speicherung implementiert
- in den WindowManager integriert
- selbiges mit Laden des Graphen aus JSON

# 13.03.
- Einfügen von Knoten per Doppelklick implementiert
- Löschen von Knoten mit Del/Backsp implementiert
- Resizing "zurückgeholt"

# 20.03.
- Standardeditor für Knoten entfernt
- Dialog zur Bearbeitung von Content hinzugefügt
- geöffnet durch Doppelklick
- Verbindung mit dem Tracking der ungespeicherten Änderungen begonnen, aber refactoring der Contents nötig

# 21.03. 
- Content-Funktionalität direkt in entsprechende Klassen (ohne Makro)
- Content-Änderungen gelten als Änderungen
- Bilder einfügen in Content

# 22.03.
- Kanten einfügen hinzugefügt
- Kanten umbiegen begonnen

# 23.03.
- Kanten umbiegen fertig
- Slider für das Ändern der Gewichtung einer Frage hinzugefügt

# 05.04.
- Interface für Karteikartenalgorithmen definiert
- SM-2-Algorithmus implementiert

# 07.04.
- Dummy-UI für Abfragemodus implementiert

# 08.04.
- ReviewModel Interface definiert
- ClassicReview für klassiche (zufällige) Abfrage implementiert
- ReviewSession für UI-Integration implementiert

# 09.04.
- crash bei Antwortabgabe wegen JSON behoben
- jetzt werden nur noch fällige Fragen abgefragt
- Ergebnis-Screen hinzugefügt mit Ton