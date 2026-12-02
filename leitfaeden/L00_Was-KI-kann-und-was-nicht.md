# L00 · Was KI kann – und was nicht

> **Wofür:** die Einordnung vor allem anderen. Welche Aufgaben sind echte Anwendungsfälle für ein Sprachmodell wie
> Copilot, welche werden nur dazugezählt – und welches Werkzeug passt stattdessen? **Für wen:** alle, die Copilot in der
> Datenanalyse einsetzen. **Bezug:** Einstieg in Modul 1; die Unterscheidung zieht sich durch alle Module.

## Auf einen Blick

1. **„KI“ ist kein einzelnes Werkzeug.** Copilot ist ein Sprachmodell: stark bei Sprache, Code und Struktur – nicht bei
   exakter Rechnung, vollständigem Lesen großer Mengen oder verlässlicher Wiederholung.
2. **Ein Sprachmodell sagt das wahrscheinlichste nächste Wort voraus.** Es „weiß“ nichts über Ihre Daten, das nicht im
   Prompt oder in einer angehängten Datei steht.
3. **Rechnen lässt man rechnen.** Summen, Quoten und Korrelationen gehören in Excel, DAX oder Python. Copilot schreibt
   die Formel – das Werkzeug rechnet.
4. **Wiederkehrendes gehört in eine Abfrage oder ein Skript.** Copilot hilft beim Bauen; die Ausführung muss jedes Mal
   dasselbe Ergebnis liefern.
5. **Viele Dokumente sind kein Chat-Thema.** Bei großen Mengen arbeitet ein Chat mit Auszügen. Vollständigkeit gibt es
   nur mit einem festen Verfahren je Dokument.
6. **Vorhersagen sind Statistik, nicht Sprachmodell.** Eine Prognose braucht ein Modell mit Daten – sonst erfindet
   Copilot eine plausible Zahl.
7. **Ein guter Anwendungsfall ist prüfbar.** Wenn Sie das Ergebnis nicht testen, nachzählen oder gegen eine Quelle
   halten können, ist es kein guter Anwendungsfall.
8. **Die Verantwortung bleibt bei Ihnen.** Copilot schlägt vor, Sie prüfen und entscheiden.

## Vier Dinge, die oft unter „KI“ laufen

| | Was es tut | Beispiel im Controlling | Gleiches Ergebnis bei Wiederholung? | Typisches Werkzeug |
|---|---|---|---|---|
| **Generative KI (Sprachmodell)** | versteht und erzeugt Sprache, Code, Struktur | Measure erklären, Kommentar entwerfen, Abfrage schreiben | nein, nur ähnlich | Copilot-Chat, Notizbuch, Agenten |
| **Maschinelles Lernen und Statistik** | lernt Muster aus Zahlen, sagt Werte voraus | Prognose, Ausreißererkennung, Korrelation | ja, bei gleichen Daten | Prognosefunktionen, Python, Fabric |
| **Regelbasierte Automatisierung** | führt feste Schritte aus | Export laden, bereinigen, Bericht aktualisieren | ja, immer | Power Query, Dataflows, Skripte, Power Automate |
| **Abfrage und Berichtswesen** | holt und verdichtet vorhandene Daten | „Wie hoch waren die Kosten im Oktober?“ | ja, immer | DAX, SQL, Power BI |

Vieles, was als „KI-Projekt“ beginnt, ist in Wahrheit Zeile drei oder vier. Das ist keine schlechte Nachricht: Diese
Lösungen sind zuverlässiger – und Copilot hilft sehr gut dabei, sie zu **bauen**.

## Gute Anwendungsfälle für Copilot

| Aufgabe | Beispiel aus dem Training |
|---|---|
| Code erklären, formatieren, kommentieren, verbessern | DAX, M und SQL in Modul 1 |
| Code schreiben, wenn der Kontext mitgegeben wird | Measure aus dem TMDL, Power-Query-Abfrage aus einer unsauberen Datei |
| Struktur in Unstrukturiertes bringen | Problemliste einer Excel-Datei, Storyline für Folien |
| Texte entwerfen, die Sie prüfen | Kennzahlenkommentar, Modelldokumentation, Beschreibungen |
| Gegenlesen und kritisieren | Faktencheck eines Kommentars, Review eines Modells gegen eine Checkliste |
| Hypothesen und Rückfragen sammeln | „Welche Ursachen kämen infrage, und woran würde ich sie in den Daten erkennen?“ |
| Recherche mit Quellen | Dokumentation nachschlagen, Vorgehen vergleichen |

Gemeinsames Merkmal: Das Ergebnis ist **Text oder Code, den ein Mensch liest und prüft** – oder der anschließend von
einem Werkzeug ausgeführt wird.

## Was oft erwartet wird – und was stattdessen funktioniert

| Erwartung | Warum das Sprachmodell allein scheitert | Besserer Weg |
|---|---|---|
| „Rechne mir die Summe über 50.000 Zeilen aus.“ | rechnet nicht, sondern formuliert eine plausible Zahl; liest lange Tabellen nur teilweise | Formel, Pivot, DAX oder Python rechnen lassen – Copilot schreibt sie |
| „Mach das jeden Monat genauso.“ | jede Antwort fällt etwas anders aus | Power Query, Makro oder Skript bauen (mit Copilots Hilfe), dann ausführen |
| „Sag mir die Kosten im nächsten Quartal.“ | kennt keine Zukunft, erfindet eine passende Zahl | Prognosefunktion oder statistisches Modell auf den Daten |
| „Lies alle 100 PDFs und fasse zusammen.“ | arbeitet bei vielen Dokumenten mit Auszügen, nicht mit jedem ganzen Dokument | festes Extraktionsschema je Dokument, Ergebnis als Tabelle – siehe unten |
| „Wie ist der aktuelle Stand im ERP-System?“ | hat keinen Zugriff, wenn die Daten nicht mitgegeben werden | Abfrage, Bericht, Export |
| „Finde alle Fehler in der Datei.“ | „alle“ kann es nicht belegen; ohne Regeln findet es nur Auffälliges | Regelkatalog prüfen lassen, mit Formeln nachzählen (Modul 3) |
| „Entscheide, ob wir das freigeben.“ | trägt keine Verantwortung, kennt den Kontext nur aus dem Prompt | Entscheidungsvorlage erstellen lassen, selbst entscheiden |

## Beispiel: Dokumentenanalyse mit über 100 PDFs

Die Frage kommt in jedem Training: „Kann ich Copilot hundert PDFs geben und fragen, was darin steht?“
Technisch nimmt Copilot Dateien an – aber für diese Aufgabe ist ein Chat das falsche Werkzeug:

- **Menge:** Anzahl und Größe der Anhänge sind begrenzt.
- **Auszüge statt Volltext:** Bei vielen oder langen Dokumenten sucht Copilot passende Stellen heraus und antwortet
  aus diesen Auszügen. Es hat dann nicht jedes Dokument vollständig gelesen.
- **Keine Vollständigkeit:** „In keinem der Dokumente steht …“ kann ein Chat nicht belegen. Auch „in 37 von 100“ ist
  ohne Zählverfahren eine Schätzung.
- **Nicht wiederholbar:** Dieselbe Frage morgen ergibt eine andere Antwort.
- **Nicht jedes PDF enthält Text:** Gescannte Seiten und Screenshots sind Bilder. Ohne Texterkennung gibt es dort
  nichts zu lesen – und Copilot sagt das nicht immer dazu.

So wird ein lösbarer Anwendungsfall daraus:

1. **Schema festlegen:** Welche Felder brauche ich je Dokument? (z. B. Dokument, Datum, Vertragspartner, Betrag, Frist)
2. **Je Dokument dieselbe Extraktion** mit demselben Prompt – mit Fundstelle (Seite) zu jedem Wert und „nicht gefunden“
   statt geratener Werte.
3. **Ergebnis als Tabelle** sammeln: eine Zeile je Dokument.
4. **Auswerten mit dem passenden Werkzeug:** zählen, filtern, summieren in Excel oder Power BI.
5. **Stichprobe prüfen:** zehn Dokumente von Hand gegen die Tabelle halten, Fehlerquote notieren.

Bei wenigen Dokumenten geht das von Hand in Portionen. Bei hundert und mehr braucht es eine Automatisierung, die
jedes Dokument einzeln verarbeitet – das Sprachmodell ist dann **ein Baustein in einem Verfahren**, nicht das Verfahren.

## Drei Prüffragen vor jedem Einsatz

1. **Geht es um Sprache, Code oder Struktur – oder um Rechnen und Nachschlagen?**
   Rechnen und Nachschlagen übernimmt ein Werkzeug; Copilot liefert den Weg dorthin.
2. **Einmalig oder regelmäßig gleich?**
   Regelmäßiges wird einmal gebaut und dann ausgeführt.
3. **Kann ich das Ergebnis prüfen?**
   Kontrollwert, Test, Quelle oder Stichprobe – ohne Prüfung kein Einsatz.

## Wo das im Training wieder auftaucht

| Grundsatz | Modul |
|---|---|
| Kontext mitgeben statt beschreiben (TMDL) | 1 |
| Code ausführen und alt gegen neu vergleichen, statt Copilots Aussage zu glauben | 1 |
| Erst Daten prüfen, dann kommentieren; rechnen lassen statt schätzen | 2 |
| Korrelation rechnen, Ursache nicht behaupten | 2 |
| Regelkatalog und Prüfformeln statt „finde Auffälligkeiten“ | 3 |
| Jede Zahl in Bericht und Folie gegen die Quelle prüfen | 3 |

Weiter: [Prompting-Grundregeln](../prompts/00_Prompting-Grundregeln.md) · [Spickzettel](../Spickzettel.md)
