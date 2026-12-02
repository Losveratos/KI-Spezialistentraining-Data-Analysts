# Modul 1 · Einordnung: die Theorie vor der Übung

Diese Datei gibt Ihnen zu jedem Themenblock von Modul 1 die Einordnung, bevor es in die Praxis geht: was dahintersteckt,
warum es wichtig ist und wo die Grenzen liegen. Sie wiederholt weder die [Übungen](Modul1_Uebungen.md) noch die
Prompt-Dateien und Leitfäden, sondern verlinkt dorthin.

| Block | Thema | Übung |
|---|---|---|
| [M1.1](#m11--prompting-für-die-datenanalyse) | Prompting für die Datenanalyse | – (gilt ab Ü1.1 für alle Übungen) |
| [M1.2](#m12--tmdl-und-power-bi-project-files-pbip) | TMDL und Power BI Project Files (PBIP) | Ü1.1 |
| [M1.3](#m13--stolperfallen-und-halluzinationen) | Stolperfallen und Halluzinationen | Ü1.2 |
| [M1.4](#m14--dax-m-und-sql-formatieren-und-kommentieren) | DAX, M und SQL formatieren und kommentieren | Ü1.3–Ü1.5 (zwei von drei), Ü1.13 |
| [M1.5](#m15--großer-code-analyse-optimierung-fehlerbehebung) | Großer Code: Analyse, Optimierung, Fehlerbehebung | Ü1.6–Ü1.8 |
| [M1.6](#m16--dokumentation) | Dokumentation | Ü1.9, Ü1.10 |
| [M1.7](#m17--modell-ki-fähig-machen) | Modell KI-fähig machen | Ü1.11, Ü1.12, Z1.1 |

Angaben zu Funktionen und Status: Microsoft Learn, geprüft am 01.12.2026 – [Quellen](#quellen) am Ende.

## M1.1 · Prompting für die Datenanalyse

**In einem Satz:** Ein Sprachmodell kennt von Ihrem Modell nur, was im Prompt oder in einer angehängten Datei steht –
ein guter Analyse-Prompt liefert deshalb Kontext, genau eine Aufgabe, Regeln und ein Ausgabeformat.

**Warum das wichtig ist:** Sie wissen, was Sie wollen; Copilot weiß es nicht. Jede Lücke im Prompt füllt das Sprachmodell
mit dem statistisch Naheliegenden – einem Durchschnittsmodell mit Durchschnittsnamen. Die Qualität der Antwort hängt
deshalb stärker am mitgegebenen Kontext als an der Formulierung.

**So funktioniert es:** Ein Analyse-Prompt besteht aus sechs Bausteinen: Rolle, Kontext, Aufgabe, Regeln, Ausgabeformat,
Rückfrage-Klausel. Der Kontext (TMDL, Code, Tabelle) ist das Einzige, was Copilot über Ihr Modell weiß. Verlassen Sie
sich nicht darauf, dass es Ihr Modell aus einem früheren Chat „kennt“; Regeln, die immer gelten (Styleguide, Glossar),
hinterlegen Sie einmal als Datei im Copilot Notebook. Bausteine, zehn Regeln und Prompt-Gerüst stehen in den
[Prompting-Grundregeln](../prompts/00_Prompting-Grundregeln.md).

**Grenzen:**
- Ein guter Prompt senkt die Fehlerquote, er ersetzt keine Prüfung.
- Derselbe Prompt liefert nicht zweimal dieselbe Antwort – Sprachmodelle arbeiten nicht deterministisch.
- Mehr Kontext ist nicht automatisch besser: Aus sehr langen Eingaben wird nicht alles berücksichtigt.

**Danach:** keine eigene Übung – die Bausteine wenden Sie ab [Ü1.1](Modul1_Uebungen.md) an ·
[Spickzettel](../Spickzettel.md), Abschnitt 2 · [L00 Was KI kann – und was nicht](../leitfaeden/L00_Was-KI-kann-und-was-nicht.md)

## M1.2 · TMDL und Power BI Project Files (PBIP)

**In einem Satz:** TMDL ist Ihr semantisches Modell als lesbarer Text, PBIP das Speicherformat, das Modell und Bericht als
Ordner mit Textdateien ablegt – zusammen machen sie ein Modell lesbar für Menschen, für Git und für KI.

**Warum das wichtig ist:** Eine PBIX-Datei ist für Microsoft 365 Copilot eine Blackbox. Als TMDL wird das Modell zu Kontext
mit exakten Namen (`Fakt_Leistung[Ist_Kosten]`, `[Ist Kosten]`), und was Copilot vorschlägt, kommt als Text zurück, den Sie
Zeile für Zeile prüfen, bevor er Ihr Modell ändert.

**So funktioniert es:**

- **Semantisches Modell, technisch:** eine Sammlung von Definitionen – *Tabellen* mit Spalten (Datentyp, Format,
  Sichtbarkeit), *Beziehungen* (welche Spalte welche Tabelle filtert, z. B. `Fakt_Leistung[RegionID]` → `Region[RegionID]`),
  *Measures* (DAX mit Name, Format, Ordner, Beschreibung) und weitere *Metadaten* (Partitionen mit Quelle und Power Query,
  Rollen, Kultur). Das ist die Bauanleitung; die Daten liegen getrennt davon in der Engine oder in der Quelle.
- **PBIX gegenüber PBIP:** PBIX ist eine einzige Binärdatei mit Bericht, Modell und Daten – kein Editor, kein Git-Diff und
  kein Copilot liest hinein. PBIP (Power BI-Projekt) speichert dasselbe als Ordner: das Modell als TMDL, den Bericht als
  PBIR (JSON je Seite und Visual), die Daten als lokalen Cache. Wechsel in beide Richtungen: **Datei › Speichern unter**.

```text
<Name>.pbip                        Einstieg: öffnet Bericht und Modell in Desktop
<Name>.SemanticModel/
├── definition/                    das Modell als TMDL
│   ├── model.tmdl, relationships.tmdl, expressions.tmdl
│   └── tables/
│       ├── Fakt_Leistung.tmdl     Spalten, Measures und Partition der Tabelle
│       └── Kalender.tmdl, Region.tmdl, Leistungsart.tmdl, Massnahmen.tmdl
└── .pbi/cache.abf                 lokaler Datencache, per .gitignore von Git ausgeschlossen
<Name>.Report/
├── definition.pbir                Verweis auf das Modell
└── definition/pages/…/visuals/…/visual.json      der Bericht als PBIR
```

- **TMDL** (Tabular Model Definition Language) beschreibt das Modell als Text. Die Struktur steckt in der Einrückung mit
  Tabs, und ein Objekt ist ein Block: Schlüsselwort und Name, darunter eingerückt Kindobjekte und Eigenschaften. Ausdrücke
  stehen nach `=`, Eigenschaften als `name: wert`. Ausschnitt aus dem Übungsmodell (gekürzt); Syntax:
  [K03 TMDL-Kurzreferenz](../prompts/kontext/K03_TMDL-Kurzreferenz.md).

```tmdl
table Fakt_Leistung

	measure 'Ist Kosten' = SUM ( Fakt_Leistung[Ist_Kosten] )
		formatString: #,0 €

	column Ist_Kosten
		dataType: double
		summarizeBy: sum
		sourceColumn: Ist_Kosten
```

- **Drei Wege zum TMDL:** (1) *TMDL-Ansicht in Desktop* – Objekte aus dem Datenbereich in den Editor ziehen; geht auch mit
  PBIX und ist der Weg, Text mit Vorschau und Anwenden ins Modell zurückzuschreiben. (2) *Als PBIP speichern* – das ganze
  Modell als Dateien zum Lesen, Vergleichen und Versionieren. (3) *Git im Arbeitsbereich* – die Fabric-Git-Integration
  legt veröffentlichte Modelle (TMDL) und Berichte (PBIR) in einem Repository ab (Azure DevOps oder GitHub).
- **Warum das für KI entscheidend ist:** Hin liest Copilot exakte Namen, Datentypen, DAX und Beziehungen, statt sie zu
  erraten. Zurück liefert es Änderungen in derselben Sprache – aus „Copilot hat etwas geändert“ wird ein prüfbarer
  Unterschied in wenigen Zeilen.
- **Was TMDL nicht enthält – und was nie an Copilot geht:** TMDL enthält keine Datenzeilen, aber alles, was in Ausdrücken
  steht: Server, Datenbanken, Pfade, SQL- und SAP-Abfragen, von Hand eingegebene Tabellen. `partition`- und
  `expression`-Blöcke, Rollenmitglieder und Datenwerte gehören deshalb nie in den Prompt; Tabellen, Spalten, Measures und
  Beziehungen genügen. Auch PBIR-Dateien können laut Microsoft Datenwerte enthalten, etwa gespeicherte Filterwerte.
- **Status laut Microsoft Learn (01.12.2026):** TMDL-Ansicht in Desktop allgemein verfügbar, im Service (Web) Vorschau.
  PBIP allgemein verfügbar (seit September 2026); nur das Nachladen externer Dateiänderungen in Desktop ist Vorschau.
  PBIR allgemein verfügbar und Standardformat für Berichte. Fabric-Git-Integration: semantische Modelle weiterhin als
  Vorschau gekennzeichnet; sie setzt eine Fabric- oder Premium-Kapazität und die Freigabe durch den Admin voraus.

**Grenzen:**
- TMDL zeigt, *wie* gerechnet wird, nicht, *ob* es stimmt: keine Datenwerte, keine Verwendung in Visuals, keine Bedeutung
  kryptischer Namen – dafür braucht Copilot das [Glossar K05](../prompts/kontext/K05_Kennzahlen-Glossar.md).
- Zurückschreiben ist mächtiger als Lesen: Ein Skript ersetzt ganze Objekte, Umbenennen im Skript bricht Visuals.
- PBIP: keine Vertraulichkeitsbezeichnungen, kein direktes Speichern in OneDrive oder SharePoint, Pfade bis 260 Zeichen.

**Danach:** [Ü1.1](Modul1_Uebungen.md) · Prompt [M1-01](../prompts/modul1/M1-01_Modellueberblick-aus-TMDL.md) ·
[K03 TMDL-Kurzreferenz](../prompts/kontext/K03_TMDL-Kurzreferenz.md) · Leitfaden [L03 TMDL](../leitfaeden/L03_TMDL.md) ·
[Übungsmodell](../uebungsdaten/modell/README.md)

## M1.3 · Stolperfallen und Halluzinationen

**In einem Satz:** Ein Sprachmodell sagt das wahrscheinlichste nächste Wort voraus – „klingt richtig“ ist sein Maßstab,
„ist richtig“ müssen Sie prüfen.

**Warum das wichtig ist:** Halluzinationen sind kein seltener Defekt, sondern die Arbeitsweise des Modells an Stellen, an
denen ihm Wissen fehlt. Bei BI-Code fällt das besonders schwer auf: Ein erfundener Spaltenname sieht so gut aus wie ein echter.

**So funktioniert es:** Das Modell hat aus sehr viel öffentlichem Text gelernt, welche Zeichenfolgen typischerweise
aufeinander folgen – darunter viel DAX, M und SQL zu fremden Modellen. Ihr Modell kennt es nicht. Fehlt eine Information,
entsteht keine Rückfrage, sondern die plausibelste Fortsetzung; eine Kontrolle, ob das Ergebnis existiert oder läuft, gibt
es im Chat nicht. Die dritte Form ist die gefährlichste – die ersten beiden meldet Desktop als Fehler, die dritte nicht:

| Form bei BI-Code | Woran Sie sie erkennen | Warum sie entsteht |
|---|---|---|
| Erfundene Namen | Tabellen, Spalten oder Measures, die es bei Ihnen nicht gibt | ohne Ihr Modell nimmt Copilot Namen, die in solchen Modellen üblich sind |
| Erfundene oder verwechselte Funktionen und Syntax | Funktion existiert nicht, heißt anders oder stammt aus Excel bzw. SQL | die Sprachen ähneln sich; häufige Muster verdrängen seltene und neue |
| Lauffähig, aber fachlich falsch | Code läuft ohne Fehler und rechnet etwas anderes als verlangt | Filterkontext, Zeitlogik und Aggregation stehen nicht im Code, sondern in Modell und Daten |

Gegenmittel, je in einem Satz:
- **Kontext geben:** Mit dem TMDL im Prompt muss Copilot Namen nicht mehr erraten.
- **Regeln setzen:** „Verwende nur Objekte aus dem Kontext, frag nach, statt zu raten“ macht aus einer Lücke eine Rückfrage.
- **Annahmen auflisten lassen:** Wo Copilot etwas annehmen musste, entstehen die Fehler.
- **Ausführen:** Die DAX-Abfrageansicht entlarvt erfundene Namen und Funktionen in Sekunden.
- **Gegen Bekanntes prüfen:** Ein Wert, den Sie schon kennen (ein Monat, eine Region), entlarvt fachlich falsche Logik.
- **Im neuen Chat gegenprüfen:** Ein frischer Chat verteidigt die erste Antwort nicht.

**Grenzen:**
- Kontext verringert Halluzinationen, er beseitigt sie nicht; und eine Gegenprüfung durch Copilot ist wieder eine Vorhersage.
- Copilot in der DAX-Abfrageansicht prüft erzeugte Abfragen laut Microsoft mit einem DAX-Parser, der Chat in Microsoft 365
  Copilot nicht. Fachliche Fehler fängt keiner von beiden ab.

**Danach:** [Ü1.2](Modul1_Uebungen.md) · Prompts [M1-09](../prompts/modul1/M1-09_Measure-aus-TMDL-Kontext.md),
[M1-02](../prompts/modul1/M1-02_Halluzinationen-gegenpruefen.md) · Warnsignale: [Spickzettel](../Spickzettel.md), Abschnitt 4

## M1.4 · DAX, M und SQL formatieren und kommentieren

**In einem Satz:** Formatieren, Kommentieren und Verbessern sind drei verschiedene Aufträge – wer sie trennt und die Logik
ausdrücklich einfriert, bekommt lesbaren Code, der noch dasselbe rechnet.

**Warum das wichtig ist:** Gewachsener Code wird selten angefasst, weil ihn niemand mehr sicher liest. Copilot macht ihn in
Minuten lesbar – ändert aber ungefragt mit. Eine „Formatierung“, die nebenbei die Berechnung ändert, fällt erst auf, wenn
eine Zahl im Bericht nicht mehr stimmt.

**So funktioniert es:**

| Auftrag | Was sich ändern darf | Wie Sie prüfen |
|---|---|---|
| Formatieren | Leerraum, Zeilenumbrüche, Schreibweise der Schlüsselwörter | ohne Leerraum identisch mit dem Original |
| Kommentieren | zusätzlich Kommentarzeilen | ohne Kommentare und Leerraum identisch mit dem Original |
| Verbessern | Funktionen, Struktur, Logik | Test alt gegen neu ([M1.5](#m15--großer-code-analyse-optimierung-fehlerbehebung)) |

*Warum „Logik nicht ändern“ eine Regel sein muss.* Copilot verschiebt keinen Leerraum, es schreibt den Code Zeichen für
Zeichen neu – und zieht dabei zum häufigsten, „besseren“ Muster. Das sieht nach Kosmetik aus und kann das Ergebnis ändern:
in DAX `DIVIDE` statt `/` (anderes Verhalten bei Nenner 0), in M umbenannte oder zusammengefasste Schritte (Verweise,
Query Folding), in SQL „bereinigte“ Klammerung oder NULL-Behandlung (andere Ergebnismenge). Deshalb zwei getrennte
Ausgaben: der unveränderte Code in lesbarer Form – und Verbesserungen als Liste, über die Sie einzeln entscheiden.

*Rolle des Styleguides.* „Lesbar“ ist ohne Vorgabe Geschmackssache, und Copilot formatiert jedes Mal etwas anders. Ein
Styleguide als Kontextdatei ([K02](../prompts/kontext/K02_DAX-Styleguide.md)) macht das Ergebnis wiederholbar und gibt
Ihnen den Maßstab für die Prüfung; ein formatiertes Beispiel darin wirkt stärker als jede Beschreibung.

**Grenzen:**
- Kommentare können falsch sein: Copilot beschreibt, was der Code vermutlich soll, nicht immer, was er tut.
- Bei langem Code fehlen in der Rückgabe gelegentlich Teile oder werden abgekürzt – Umfang mit dem Original vergleichen.
- Für reines Formatieren ist ein regelbasierter Formatierer sicherer; Copilot lohnt sich, sobald Erklärung dazukommt.

**Danach:** [Ü1.3–Ü1.5](Modul1_Uebungen.md) (zwei von drei), optional Ü1.13 · Prompts
[M1-03](../prompts/modul1/M1-03_DAX-formatieren-kommentieren.md), [M1-04](../prompts/modul1/M1-04_M-formatieren-kommentieren.md),
[M1-05](../prompts/modul1/M1-05_SQL-formatieren-kommentieren.md), [M1-14](../prompts/modul1/M1-14_Excel-Chaos-zu-Power-Query.md) ·
Leitfäden [L01 Power Query](../leitfaeden/L01_Power-Query.md), [L02 DAX](../leitfaeden/L02_DAX.md)

## M1.5 · Großer Code: Analyse, Optimierung, Fehlerbehebung

**In einem Satz:** Großen Code ändern Sie in vier Schritten – verstehen, Tests festlegen, ändern, alt gegen neu
vergleichen –, und nur der Vergleich mit ausgeführtem Code belegt, dass die Logik gleich geblieben ist.

**Warum das wichtig ist:** Je länger ein Measure oder eine Abfrage, desto mehr Sonderfälle stecken darin und desto leichter
geht beim Umbau einer verloren. Copilot baut schnell um und bestätigt gern, dass alles gleich geblieben ist. Diese
Bestätigung ist das Risiko, nicht die Absicherung.

**So funktioniert es:**

```text
1 verstehen             2 Tests festlegen           3 ändern                4 vergleichen
Was rechnet der Code?   Granularität, Sonderfälle,  eine Änderung je        alt und neu nebeneinander
Fälle, Konstanten,      erwartete Werte – bevor     Durchgang, Original     ausführen, Abweichungen
Abhängigkeiten          neuer Code entsteht         bleibt erhalten         zählen: Ziel 0
```

Schritt 2 steht bewusst vor Schritt 3: Wer Tests erst nach dem Umbau schreibt, testet, was der neue Code kann. Für die
Fehlerbehebung gilt dieselbe Reihenfolge – erst die Ursache benennen (Ort, Meldung wörtlich, Code, Kontext), dann korrigieren.

*Warum Copilots Aussage „gleiche Logik“ kein Beweis ist.* Copilot im Chat führt Ihren Code nicht gegen Ihr Modell aus; die
Aussage ist eine Textvorhersage, kein Messergebnis. Ob zwei Fassungen gleich rechnen, hängt an Daten und Filterkontext –
leere Nenner, BLANK, Gesamtsumme, Perioden ohne Daten –, und die sieht Copilot nicht. Der Beleg ist eine Vergleichsabfrage:
alte und neue Fassung als zwei Spalten über die Granularität, in der Ihre Berichte das Measure nutzen, dazu Gesamtzeile
und Sonderfälle aus Schritt 1. Muster: [Spickzettel](../Spickzettel.md), Abschnitt 6.

**Grenzen:**
- Ein Vergleich belegt Gleichheit nur für die geprüften Kombinationen und die heutigen Daten.
- Gewollte Verhaltensänderungen gehören in einen eigenen Schritt – sonst weiß niemand, welche Abweichung beabsichtigt war.
- „Schneller“ ist bei Copilot eine Vermutung, bis eine Messung (Leistungsanalyse) es zeigt.

**Danach:** [Ü1.6–Ü1.8](Modul1_Uebungen.md) · Prompts [M1-06](../prompts/modul1/M1-06_Grosses-Measure-analysieren.md),
[M1-07](../prompts/modul1/M1-07_Measure-refaktorisieren-und-testen.md), [M1-08](../prompts/modul1/M1-08_Fehler-beheben.md) ·
Leitfaden [L02 DAX](../leitfaeden/L02_DAX.md), Abschnitt „Testen in der DAX-Abfrageansicht“

## M1.6 · Dokumentation

**In einem Satz:** In einer Modelldokumentation kommen die Fakten aus dem Modell und der Text von Copilot – nie umgekehrt.

**Warum das wichtig ist:** Dokumentation von Hand veraltet, Dokumentation aus dem Gedächtnis ist lückenhaft – bei Menschen
wie bei Copilot. Weil sich die Metadaten eines Modells abfragen lassen, wird Vollständigkeit zählbar: so viele Measures im
Modell, so viele in der Doku.

**So funktioniert es:**

| Bestandteil der Doku | Woher die Fakten kommen | Was Copilot beiträgt |
|---|---|---|
| Listen: Tabellen, Spalten, Measures mit DAX, Beziehungen | TMDL oder INFO.VIEW-Funktionen | ordnen und tabellieren – nichts ergänzen |
| Fachliche Bedeutung, Einheit, „gut ist“ | Beschreibungen im Modell, Glossar, Fachbereich | formulieren; Fehlendes als „(abgeleitet)“ kennzeichnen |
| Datenquellen, Aktualisierung | Ihr Wissen; Partitionen lesen Sie selbst | übernimmt nur Ihre Zusammenfassung |
| Lesetext, Gliederung, Fassung für Fachanwender | – | hier liegt Copilots Stärke |
| Berichtsseite: Visuals, Felder, Filter | Abfragen der Leistungsanalyse, Screenshot; im PBIP die PBIR-Dateien | beschreiben, nicht interpretieren |

*INFO.VIEW-Funktionen.* Vier DAX-Funktionen geben die Metadaten des geöffneten Modells als Tabelle zurück:
`INFO.VIEW.TABLES`, `.COLUMNS`, `.MEASURES` und `.RELATIONSHIPS`. Sie laufen in der DAX-Abfrageansicht, etwa
`EVALUATE INFO.VIEW.MEASURES ()`; das Ergebnis kopieren Sie für Copilot. TMDL ist die vollständige Definition als Text,
INFO.VIEW liefert flache Listen zum Zählen und Filtern (z. B. alle Measures ohne Beschreibung). Fertige Abfragen:
[`INFO_Abfragen.dax`](../uebungsdaten/modul1/INFO_Abfragen.dax); Gliederung und Vorlage:
[L04](../leitfaeden/L04_Dokumentation-aus-TMDL.md).

**Grenzen:**
- Steht eine fachliche Bedeutung nirgends, erfindet Copilot eine – plausibel und falsch.
- Microsoft 365 Copilot kann eine `.pbix` nicht lesen; für den Bericht brauchen Sie Abfragen, Screenshot oder PBIP.
- Am veröffentlichten Modell hängen die INFO-Funktionen an Berechtigungen (siehe L04), am lokalen Modell in Desktop nicht.

**Danach:** [Ü1.9, Ü1.10](Modul1_Uebungen.md) · Prompts [M1-10](../prompts/modul1/M1-10_Modell-dokumentieren.md),
[M1-11](../prompts/modul1/M1-11_Bericht-dokumentieren.md) · Leitfaden [L04](../leitfaeden/L04_Dokumentation-aus-TMDL.md)

## M1.7 · Modell KI-fähig machen

**In einem Satz:** Copilot in Power BI sieht von Ihrem Modell vor allem die Metadaten und rät, wo diese unklar sind –
„Prepare your data for AI“ gibt Ihnen drei Stellschrauben, um das Raten einzugrenzen.

**Warum das wichtig ist:** Dieselben Metadaten lesen alle KI-Werkzeuge: Copilot in Power BI, Agenten und Microsoft 365
Copilot über das TMDL. Jede Verbesserung wirkt mehrfach und hilft auch den Menschen, die Berichte auf dem Modell bauen.
Das meiste davon setzen Sie ohne Kapazität im Modell selbst um.

**So funktioniert es:** Auf eine Frage liest Copilot das Schema (Namen, Beschreibungen, Beziehungen, Datentypen,
Synonyme), wählt Felder, erzeugt eine DAX-Abfrage – und die Engine rechnet. Die Zahlen stammen also aus der Engine; die
Fehlerquelle liegt davor, bei der Wahl der Felder und der Zeitlogik.

| Was Copilot sieht | Woran es scheitert | Was hilft |
|---|---|---|
| Namen | Kürzel, technische Präfixe, gleiche Namen in mehreren Tabellen | sprechende, eindeutige Namen |
| Beschreibungen | fehlen, oder das Wichtige steht hinten – laut Microsoft zählen nur die ersten 200 Zeichen | Bedeutung, Einheit und Ausschlüsse zuerst |
| Beziehungen | fehlend, mehrdeutig oder inaktiv ohne Hinweis | Sternschema mit klaren 1:n-Beziehungen |
| Datumstabelle | Zeitlogik ohne Kalender, mehrere Datumsspalten ohne erkennbare Bedeutung | eine Kalendertabelle, als Datumstabelle markiert |
| Sichtbarkeit | technische Spalten sind sichtbar und werden summiert | ausblenden – ausgeblendete Felder nutzt Copilot für Datenfragen nicht |

Die Bausteine von „Prepare your data for AI“ (Schaltfläche **Prep data for AI**), je in einem Satz:
- **AI data schema:** Sie wählen die Tabellen, Spalten und Measures aus, auf die Copilot Datenfragen stützen soll.
- **AI instructions:** Sie hinterlegen Fachbegriffe, Synonyme und Regeln als freien Text (höchstens 10.000 Zeichen), den
  das Sprachmodell auslegt, aber nicht garantiert befolgt.
- **Verified answers:** Sie verknüpfen ein geprüftes Visual mit typischen Frageformulierungen, sodass Copilot auf diese
  Fragen die freigegebene Antwort liefert.

*Voraussetzungen und Status laut Microsoft Learn (01.12.2026).* Prep data for AI ist weiterhin als Vorschau
gekennzeichnet; alles wird im semantischen Modell gespeichert, nicht im Bericht. Q&A muss für das Modell aktiviert sein.
Copilot in Power BI setzt einen Arbeitsbereich auf bezahlter Fabric-Kapazität (ab F2) oder Premium (ab P1) voraus –
Testkapazitäten reichen nicht, und der Admin kann Copilot abschalten. In Desktop lassen sich die Bausteine nur für Import-,
DirectQuery- und lokale Composite-Modelle pflegen. Einzelheiten und angekündigte Änderungen:
[M1-13](../prompts/modul1/M1-13_Modell-KI-faehig-machen.md).

**Grenzen:**
- Prep data for AI ersetzt kein sauberes Modell: Ein unklarer Feldname wird durch eine Anweisung nicht eindeutig.
- Copilot antwortet nicht deterministisch – dieselbe Frage kann trotz aller Bausteine verschieden beantwortet werden.
- Vorschau heißt: Oberfläche und Verhalten können sich ändern. Ohne Kapazität bereiten Sie vor und tragen später ein.

**Danach:** [Ü1.11, Ü1.12, Z1.1](Modul1_Uebungen.md) · Prompts [M1-12](../prompts/modul1/M1-12_Beschreibungen-als-TMDL.md),
[M1-13](../prompts/modul1/M1-13_Modell-KI-faehig-machen.md) · Leitfäden [L03 TMDL](../leitfaeden/L03_TMDL.md),
[L05 Checkliste](../leitfaeden/L05_Checkliste-Berichtsveroeffentlichung.md), Abschnitt 9

## Quellen

Microsoft Learn, geprüft am 01.12.2026:
[TMDL-Ansicht](https://learn.microsoft.com/power-bi/transform-model/desktop-tmdl-view) ·
[TMDL-Sprache](https://learn.microsoft.com/analysis-services/tmdl/tmdl-overview) ·
[Power BI-Projekte (PBIP)](https://learn.microsoft.com/power-bi/developer/projects/projects-overview) ·
[Status PBIP und PBIR](https://learn.microsoft.com/power-bi/developer/projects/projects-external-editing) ·
[Berichtsordner und PBIR](https://learn.microsoft.com/power-bi/developer/projects/projects-report) ·
[Fabric-Git-Integration](https://learn.microsoft.com/fabric/cicd/git-integration/intro-to-git-integration) ·
[INFO-Funktionen](https://learn.microsoft.com/dax/info-functions-dax) ·
[Wie Copilot in Power BI arbeitet](https://learn.microsoft.com/power-bi/create-reports/copilot-integration) ·
[Copilot mit semantischen Modellen](https://learn.microsoft.com/power-bi/create-reports/copilot-semantic-models) ·
[Modell für Copilot optimieren](https://learn.microsoft.com/power-bi/create-reports/copilot-evaluate-data) ·
[Prepare your data for AI](https://learn.microsoft.com/power-bi/create-reports/copilot-prepare-data-ai) ·
[Copilot in Power BI, Voraussetzungen](https://learn.microsoft.com/power-bi/create-reports/copilot-introduction)
