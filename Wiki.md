# Notizen
https://web.goodnotes.com/s/bAGpfT3v3KETLKjcQToosX

# Anforderungsdefinition

Zwei übergeordnete Bereiche:

## Karteikartendecks

Zu lösendes Problem: Besonders im Kontext von Sprachen und Grammatik, aber auch in anderen Bereichen, kann es vorkommen, dass man Inhalte lernen möchte, die sich nicht auf zweiseitig beschreibbare Karteikarten abbilden lassen. 

Idee: Karteikarten können beliebig viele "Seiten" haben. Welche dies sind, kann man vorab für ein Karteikartendeck definieren. In welche Richtungen zwischen diesen Kategorien abgefragt wird, kann man in einer Graphstruktur festlegen.

Funktionale Anforderungen:
- Der Nutzer kann durch seine Decks navigieren.
- Der Nutzer kann Decks ex- und importieren.
- Der Nutzer kann ein Deck erstellen und die Graphstruktur dafür festlegen.
- Der Nutzer kann die Graphstruktur eines bestehenden Decks ansehen und ändern. Das Hinzufügen neuer Kategorien führt nicht zu Fehlern wie beispielsweise leeren Karten.
- Der Nutzer kann Karteikarten mit n Seiten zu einem Deck hinzufügen. Karten können Unicode-Text beinhalten. **Optional**: Karten unterstützen weitere Inhaltstypen, wie z.B. Bilder, Latex-Mathe, HTML, Handschrift, ...
- Der Nutzer kann sich abfragen lassen.
  - Dabei basiert die Auswahl der Abgefragten Karten und Kategorien auf der bisherigen Leistung.
  - Mehrdeutigkeiten werden angemessen gehandhabt: Nutzer bekommt die Anzahl der passenden Antworten vorher angezeigt.
  - Es werden keine leeren Felder abgefragt.

## Wissensgraphen

Zu lösendes Problem: Wenn man sich in Vorlesungen Notizen macht, wäre es wünschenswert, dies sowohl in übersichtlicher Form tun zu können, als auch die Inhalte später gut lernen zu können.

Idee: Man kann das Wissen als einen Graphen mit beschrifteten Kanten aufbauen. Die Verbindungen in diesem werden genutzt, um das Wissen abzufragen.

Funktionale Anforderungen:
- Der Nutzer kann durch seine Graphen navigieren.
- Der Nutzer kann einen neuen Wissensgraphen erstellen.
- Der Nutzer kann Graphen ex- und importieren.
- **Optional**: Der Nutzer kann Ontologien aus dem Internet importieren
- Der Nutzer kann sich die Graphen anzeigen lassen.
- Der Nutzer kann die Graphen bearbeiten.
  - Knoten und Kanten löschen
  - Knoten und Kanten hinzufügen (Inhaltstypen s.o.)
- Der Nutzer kann den Graph automatisch neu anordnen lassen.
- Der Nutzer kann sich abfragen lassen. Zwei Modi:
  - rein basierend auf bisheriger Leistung, ansonsten zufällig aus dem Graphen herausgegriffen
  - Abfragereihenfolge folgt einem Pfad im Graphen
- Der Nutzer kann den Graphen als PDF exportieren.