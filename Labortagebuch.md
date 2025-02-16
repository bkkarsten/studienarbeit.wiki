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