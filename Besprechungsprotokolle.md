# 04.11.
- Empfehlung: Labortagebuch führen
- zu schreiben:
  - (Einleitung)
  - Motivation
  - Problembeschreibung
  - strukturierte Aufgabenstellung (wenn auch nur in Anfängen)
- von Studie vehement abgeraten
- Fokus zunächst auf Idee 2 "Wissensgraph"
- nächster Termin 18.11. 17:45

# 18.11.
- strukturierte Aufgabenstellung:
  - abarbeitbar
  - am Ende Ergebnis: welcher Aspekt wurde erfolgreich umgesetzt
  - viel allgemeiner als Anforderungsdefinition
  - beinhaltet auch Aspekt "Requirements Management"
  - beinhaltet nicht "Recherche"
  - Referenz auf Zeug aus Grundlagenkapitel möglich
- zum nächstem Mal
  - Strukturierte Aufgabenstellung
  - Recherche
- nächster Termin 2.12. 17:45

# 02.12.
- strukturierte Aufgabenstellung in Stichpunkten
  - keine weichen Ziele
  - konsistent, vollständig
- alles muss begründet werden anhand von Kriterien (-> technische Entscheidungen)
- Quelle der Quelle muss nicht angegeben werden
- wenn zu wenig Quellen: Originalzitate machen ;)
- zum nächsten Mal:
  - alte strukt. Aufgst. in  Problembeschreibung integrieren
  - strukt. Aufgst. in Stichpunkten
  - weiterarbeiten an Grundlagen, aufbereiten 
  - Kriterien für technische Entscheidungen
  - ((Anforderungen))
- nächster Termin 13.01. 17:45 (ab dann wöchentlich!)

# 13.01.
- strukturierte Aufgabenstellung:
  - in eigenes Kapitel
  - Nummerierung A.B.
- nächster Schritt: Anforderungen
- Ziele -> Anforderungen
  - Zieldefinition (was erreichen?)
  - Zielgruppenanalyse (für wen?)
  - vergleichbare Software betrachten
  - ggf. siehe UE Handout aus SE
- falls zu viel vorneweg genommen würde: "Objektivierung des Ziels xy" als Anforderung aufnehmen
- nächster Termin 20.01. 17:45

# 20.01.
- Anforderungen nummerieren
- visuelle Effekte definieren (mehrere Möglichkeiten kann man aufschreiben)
- positiver Ton -> bloß "Ton", später spezifizieren. Oder Fanfarenton
- positiver Ton & visuelle Effekte zu funktional
- nächster Schritt: technische Entscheidungen treffen. Nebenher Grundlagen ausformulieren
- nächster Termin 27.01. 17:45 (kann ggf. übersprungen werden, falls durch die Exkursion kein Fortschritt zustande kommt)

# 27.01.
- Anforderungen passen
- nächster Termin 03.02. 17:45

# 03.02.
- nicht viel geschafft wegen Krankheit
- Schultheis stimmt zu: Datenbank nicht zwingend erforderlich
- zum nächsten Mal: ausprobieren, wie zum Beispiel boost-Graphen oder Graphdatenbanken für C++ mit QuickQanava zusammen funktionieren (können)
- nächster Termin 10.02. 17:45

# 10.02.
- nur ein bisschen in Qt einarbeiten gekonnt
- Plan für Februar: 
  - Einarbeiten in Qt & QuickQanava
  - technische Entscheidungen fertig schreiben
  - erste Sachen ins Konzeptionskapitel
  - entsprechende Sachen implementieren
- am Ball bleiben, Fokus auf Praxis
- nächster Termin 17.02. 17:45

# 17.02.
- praktisch anfangen!
- Vorschlag: visuelles Design, UX, technisches Design klar trennen
- Wahl der Testtrategie rausnehmen aus technischen Entscheidungen
- 2 Unterkapitel: 
  - UX, visuelles
  - funkionales: technisches Design, Implementierung
  - dabei nicht zu hyper-detailliert
- Bibliotheken in "Methoden & Verfahren". Dies kommt nach der strukturierten Aufgabenstellung. Versionsnummern müssen enthalten sein.
- nächster Termin 24.02. 17:45

# 24.02.
- ganz gut vorangekommen
- riesiges UML-Diagramm darf ruhig auf eine Seite, ist eh digital und man kann zoomen
- zum nächsten Mal: 
  - Datenstrukturen implementieren
  - Graph visualisieren

# 03.03.
- wie genau Klassendiagramm? Pointer kennzeichnen? Alle Getter und Setter?
  - Vereinfachte Version, die nur das nötigste und vor allem die Struktur zeigt
  - im Anhang vollständige Klassen mit allen Methoden aber ohne Beziehungen untereinander
- Content, ConceptNode, Question, EdgeBase, QuestionEdge implementiert
- zum nächsten Mal: RelationNode, ConnectorEdge, KnowledgeGraph implementieren, sowie Dateispeicherung und -einlesen

# 10.03.
- fehlende Knoten und Kanten implementiert
- sowie Speicherung und Laden der Graphen
- für Verlängerung Mail an Schultheis (1 / 2 Wochen)
- zum nächsten Mal:
  - schreiben zu Datenmodell
  - Kontrollschema überlegen
  - ggf implementieren

# 24.03.
- UI-Bearbeitung implementiert
- zum nächsten Mal:
  - schreiben zu UI-Bearubeitung
  - recherchieren zu Anki
  - ggf. Abfragemodus zu implmenetieren anfangen
- Termine ab jetzt um 20:00
- nächster Termin: 31.03. 20:00

# 31.03.
Termin verpasst

# 07.04.
- geschafft:
  - recherchiert zu Spaced Repetition
  - SM-2 implementiert sowie Teile der Abfrage-UI
- Überlegungen zur Graphtraversierung:
  - Gewichte = Tage bis zur gewünschten Wiederholung der Frage
  - wie geht man mit Sackgassen um? 
    - Rücksprung erlaubt? -> Redunktion zu typischem Algorithmus schwierig
    - nullgewichtete Rückwegkanten einfügen? -> sich ändernde Topologie macht das ganze sehr schwierig.
    - alle Kanten bidirektional? Abfragen in andere Richtung inhaltlich nicht immer sinnvoll, aber das wird inkauf genommen.
  - zu wiederholende Knoten auswählen -> **Problem: eigentlich sollen Kanten abgefragt werden**
  - kürzesten Weg zwischen allen diesen berechnen
  - daraus neuen Graphen bauen
  - darauf mTSP anwenden 
- Fragen
  - Didaktisch sinnvoll, genaue Beschreibung des MS-2-Algorithmus in den Grundlagenteil zu packen oder vergisst man das zu schnell wieder?
    - egal, alles dahin wo es hingehört
  - Wo sollen Überlegungen bzgl. Graphtraversierung oder TSP hin?
    - strukturierte Aufgabenstellung betrachten und anpassen!
    - wahrscheinlich nahe 4.4/4.5
- Unittest passen zeitlich nicht mehr. Rausnehmen
- Schultheis' Telefonnummer
- zum nächsten Mal:
  - "klassisches Abfragen" fertigstellen
  - darüber schreiben
- nächster Termin: 14.04. 20:00

# 14.04.
- Abfragemodus klassische Abfrage implementiert
- Am Ende:
  - Ergebnis -> strukt abhaken
  - Reflexion/Diskussion/Fazit
  - Ausblick
- bis zum nächsten Montag: Implementierung graphbasierter Modus fertig bzw. so weit wie möglich (harte deadline)
- nächster Termin: Dienstag 22.04. 18:30

# 22.04.
- graphbasierte Abfrage implementiert 💪
- darüber geschrieben
- TODO Text:
  - [x] Grundlagen -> CPP und RPP
  - [x] Ergebnisteil
  - [x] Grundlagen ausformulieren
  - [x] Einleitung (neu) schreiben
  - [x] "Methoden und Verfahren"
  - [ ] UML aktualisieren
  - [ ] TODOs im Text abarbeiten
  - [x] Abstract schreiben
- Methoden und Verfahren -> Tabelle Software & Version
- Repository verlinken im Ergebnisteil/Fazit sowie Anhang
- Abgabe
  - Moodle bis Samstag 23:59
  - Mail an Schultheis -> um Empfangsbestätigung bitten
  - Versenden mit Einschreiben am Tag der Abgabe
  - WICHTIG: vorher schauen wo man drucken kann und ob die Post am Samstag geöffnet hat!!!
- nächster Termin: Freitag 25.04. 19:00

# 25.04.
- Feedback dann für Bachelorarbeit:
  - in Methoden und Verfahren das SE-Vorgehen mit beschreiben
  - für Grundlagen -> Autornamen aufführen
  - Anforderungsdefinitionnen benötigen Begründungen
  - Generell alles nicht so aus der Luft greifen
  - so soll klar werden von wem was kommt: von einem Autor oder von mir?
  - mehr Eigenlob 
- Für Einleitung:
  - Abstract ignorieren
  - und darf Sachen beinhalten die in Motivation/Problembeschreibung kommen
- mögliche Bachelorbetreuer: Gerhards, Kaiser
- noch Einleitung schreiben & über den Text gehen und dann: FERTIG