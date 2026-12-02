# Modul 2 · Einordnung: die Theorie vor der Übung

Diese Datei gibt Ihnen zu jedem Themenblock von Modul 2 die Einordnung, bevor es in die Praxis geht: was dahintersteckt,
warum es wichtig ist und wo die Grenzen liegen. Sie wiederholt weder die [Übungen](Modul2_Uebungen.md) noch die
Prompt-Dateien und Kontextdateien, sondern verlinkt dorthin.

| Block | Thema | Übung |
|---|---|---|
| [M2.1](#m21--daten-für-copilot-bereitstellen-und-plausibilität) | Daten für Copilot bereitstellen und Plausibilität | Ü2.1, Ü2.2 |
| [M2.2](#m22--kommentare) | Kommentare | Ü2.3, Ü2.4, Ü2.8 |
| [M2.3](#m23--korrelation) | Korrelation | Ü2.5, Ü2.6 |
| [M2.4](#m24--maßnahmentracking) | Maßnahmentracking | Ü2.7 |

Alle Zahlenbeispiele in dieser Datei sind frei erfunden und stammen nicht aus den Übungsdaten.

## M2.1 · Daten für Copilot bereitstellen und Plausibilität

**In einem Satz:** Ein Sprachmodell liest eine Tabelle als Text und schätzt Zahlen, statt zu rechnen – deshalb geben Sie
ihm kleine, eindeutige Tabellen, lassen ein Werkzeug rechnen und prüfen die Daten, bevor der erste Kommentarsatz entsteht.

**Warum das wichtig ist:** Ihr Bericht ist für Microsoft 365 Copilot unsichtbar; was nicht als Tabelle mitkommt, existiert
nicht. Fehler entstehen beim Lesen (Format, Einheit), beim Rechnen (Schätzung) und in den Daten selbst – und in einem
flüssig formulierten Kommentar sehen alle drei gleich überzeugend aus.

**So funktioniert es:**

- **Lesen:** Eine CSV- oder Excel-Datei wird für das Sprachmodell zu einer Zeichenfolge, zerlegt in Bruchstücke (Token).
  `1.234.567,89` ist dann kein Wert mit Datentyp, sondern eine Folge von Textstücken; Zellen, Formate und Formeln gibt es
  nicht mehr. Ob `7,12` ein Prozentwert oder `0,0712` ein Anteil ist und welches Trennzeichen gilt, muss im Prompt stehen.
- **Grenzen bei der Zeilenzahl:** Das Modell verarbeitet nur eine begrenzte Textmenge und berücksichtigt von langen
  Tabellen einen Teil – ohne das zu melden. Geben Sie die Tabelle in der Granularität, die der Kommentar braucht, und
  lassen Sie zuerst bestätigen, was angekommen ist: Zeilenzahl, Zeitraum, Ausprägungen, eine Beispielzeile.
- **Rechnen:** Ohne Werkzeug sagt das Modell auch eine Summe als wahrscheinliche Zeichenfolge voraus. Bei wenigen Werten
  stimmt sie oft, bei vielen Zeilen nicht – und sie sieht in beiden Fällen gleich exakt aus.

| Aufgabe | Chat ohne Werkzeug | Wer rechnen sollte |
|---|---|---|
| Wert ablesen, zwei Werte vergleichen, formulieren | geeignet – Zahl im Bericht nachsehen | – |
| Summen, Mittelwerte, Anteile, Rangfolgen über viele Zeilen | Schätzung | Excel (Formel, Pivot), Copilot in Excel |
| Datenprofil, Ausreißer, Dubletten, Korrelation | Schätzung | Analyst-Agent oder Copilot in Excel mit Python |
| Kennzahl nach der Logik des Modells | – | DAX-Abfrage: die Engine rechnet mit Ihren Measures |

**Faustregel:** Sobald gezählt, summiert, gemittelt, sortiert oder korreliert wird, rechnet ein Werkzeug – erkennbar an
sichtbarer Formel oder sichtbarem Code. Ohne sichtbaren Rechenweg ist jede Zahl eine Schätzung, egal wie genau sie aussieht.

*Erst Datenprofil, dann Kommentar.* Ein Sprachmodell erklärt jede Zahl, die es bekommt – auch eine falsche. Das Profil
fragt: vollständig (jede Periode, jede Einheit)? eindeutig (keine doppelten Zeilen)? plausibel (Wertebereiche,
Verhältnisse, Sprünge)? einheitlich (Einheiten, Vorzeichen)? Es trennt „wahrscheinlicher Datenfehler“ von „erwartetem
Muster“, etwa einer Saison. Ein Datenfehler wird gemeldet, nicht kommentiert.

**Grenzen:**
- Ob der normale Chat mit angehängter Datei rechnet, hängt von Version, Lizenz und Freigaben ab – verlassen Sie sich nur
  auf Ergebnisse mit sichtbarem Code oder sichtbarer Formel.
- Auch Gerechnetes kann falsch sein (falsche Spalte, falsche Einheit): Eine Stichprobe gegen den Bericht gehört dazu.
- Ein Profil findet Auffälligkeiten, keine Wahrheit: Ob ein Sprung ein Fehler oder ein Ereignis ist, klärt die Quelle.

**Danach:** [Ü2.1, Ü2.2](Modul2_Uebungen.md) · Prompts [M2-01](../prompts/modul2/M2-01_Daten-fuer-Copilot-bereitstellen.md),
[M2-02](../prompts/modul2/M2-02_KPI-Export-per-DAX-Abfrage.md),
[M2-03](../prompts/modul2/M2-03_Datenprofil-und-Plausibilitaetscheck.md)

## M2.2 · Kommentare

**In einem Satz:** Ein Kennzahlenkommentar ist eine Aussage mit Beleg – Botschaft, Zahl mit Vergleich, Ursache nur mit
Nachweis, Handlungsbedarf.

**Warum das wichtig ist:** Formulieren kann Copilot gut, und genau darin liegt das Risiko: Ein flüssiger Text unterscheidet
nicht zwischen dem, was in den Daten steht, und dem, was plausibel klingt. Fester Aufbau und festes Vokabular machen den
Unterschied sichtbar.

**So funktioniert es:**

| Baustein | Leitfrage | Typischer Fehler im Copilot-Entwurf |
|---|---|---|
| Aussage | Was ist die Botschaft? | beschreibt das Diagramm, statt zu werten |
| Zahl mit Vergleich | Wie viel, gegen Plan oder Vorjahr, absolut und relativ, in welchem Zeitraum? | Zahl ohne Bezug, falsch gerundet oder in keiner Quelle zu finden |
| Ursache | Woher weiß ich das? | plausible Ursache ohne Beleg |
| Handlungsbedarf | Wer tut was bis wann – oder ausdrücklich nichts? | allgemeine Empfehlung |

*Beobachtung gegenüber Vermutung.* Drei Stufen, drei Formulierungen: Die **Beobachtung** steht in den Daten („liegt 3,2 %
über Plan“). Der **Zusammenhang** verbindet zwei Beobachtungen, die sich gemeinsam bewegen („passt zu“, „geht einher
mit“). Die **Ursache** braucht einen Beleg außerhalb der Zahlen, etwa Einsatzplan oder Rückmeldung des Fachbereichs
(„wegen“, „durch“). Copilot springt gern von Stufe 1 auf Stufe 3.

*Prozent gegenüber Prozentpunkten.* Steigt eine Quote von 4,0 % auf 5,0 %, sind das +1,0 Prozentpunkte – oder +25 %.
Beides ist richtig gerechnet, aber nur die Prozentpunkte sind bei Quoten unmissverständlich: Kosten, Stunden und Mengen
ändern sich in Prozent, Quoten in Prozentpunkten. Notation, Formate je Berichtstyp und ein Beispielkommentar stehen im
[K04 Kommentar-Leitfaden](../prompts/kontext/K04_Kommentar-Leitfaden-KPI.md).

**Grenzen:**
- Copilot kennt keine Ursache, die nicht in den Daten oder im mitgegebenen Kontext steht.
- Ob eine Abweichung günstig oder ungünstig ist, hängt von der Kennzahl ab; ohne Glossar rät Copilot die Wertung.
- Ein Faktencheck findet falsche Zahlen, aber keine fehlenden Themen: Was wesentlich ist, entscheiden Sie.

**Danach:** [Ü2.3, Ü2.4, Ü2.8](Modul2_Uebungen.md) · Prompts [M2-04](../prompts/modul2/M2-04_Kommentar-Kennzahlenuebersicht.md),
[M2-05](../prompts/modul2/M2-05_Kommentar-Detailbericht.md), [M2-10](../prompts/modul2/M2-10_Faktencheck-Kommentar.md) ·
[K04](../prompts/kontext/K04_Kommentar-Leitfaden-KPI.md), [K05](../prompts/kontext/K05_Kennzahlen-Glossar.md)

## M2.3 · Korrelation

**In einem Satz:** Ein Korrelationskoeffizient misst, wie eng sich zwei Kennzahlen gemeinsam bewegen – nicht, warum, nicht,
wie stark die eine die andere verändert, und bei wenigen Monatswerten auch das nur ungenau.

**Warum das wichtig ist:** Korrelationen sind schnell gerechnet und klingen nach Erkenntnis. Monatsreihen im Controlling
sind aber kurz, saisonal und trendbehaftet – die Bedingungen, unter denen Zufall und Schein am häufigsten sind.

**So funktioniert es:**

*Was r misst – und was nicht.* Der Koeffizient liegt zwischen −1 und +1: Das Vorzeichen gibt die Richtung an, der Betrag
die Enge des gemeinsamen Verlaufs. Er sagt nichts über die Größe des Effekts (r = 0,9 kann eine winzige Veränderung
begleiten), nichts über Ursache und Wirkungsrichtung, und r nahe 0 schließt einen nicht linearen Zusammenhang nicht aus.

- **Pearson r** rechnet mit den Werten selbst und misst den linearen Zusammenhang. Ein einzelner Extremwert kann r stark
  verschieben – nach oben wie nach unten.
- **Spearman ρ** rechnet mit den Rangplätzen und misst, ob zwei Reihen gleichsinnig steigen und fallen. Das macht ihn
  robust gegen Extremwerte und offen für gekrümmte Verläufe; weichen beide Maße stark ab, hilft ein Streudiagramm.

*Zeitversatz (Lag).* Bei Lag 1 steht Kennzahl A aus dem Monat t neben Kennzahl B aus dem Monat t+1, also Januar neben
Februar. Ist der Zusammenhang bei Lag 1 deutlich enger als bei Lag 0, folgt B zeitlich auf A: ein Hinweis auf die
Reihenfolge, kein Beleg für eine Wirkung. Jeder Lag kostet ein Wertepaar, und wer viele Lags probiert, findet einen, der passt.

*Stichprobengröße.* Ab welchem |r| ist ein Zusammenhang von Zufall unterscheidbar (5 %-Niveau, zweiseitig)? Bei 10
Wertepaaren ab 0,63, bei 22 ab 0,42, bei 50 ab 0,28, bei 100 ab 0,20. Bei rund 22 Monatswerten sagt also erst etwa
|r| ≥ 0,42 überhaupt etwas – und das gilt für unabhängige Werte; Monatsreihen mit Trend oder Saison sind das nicht, dort
braucht es mehr. „Signifikant“ heißt nur „kaum durch Zufall erklärbar“, nicht stark und nicht ursächlich. Wer viele Paare
testet, findet bei 5 % etwa jedes zwanzigste rein zufällig.

*Scheinkorrelation durch eine Drittvariable.* Beispiel: Kühlkosten eines Lagers und Überstundenquote, acht Monate.

| | vier kühle Monate | vier heiße Monate |
|---|---|---|
| Kühlkosten (T€) | 10 · 12 · 11 · 13 | 30 · 32 · 31 · 33 |
| Überstundenquote (%) | 2,9 · 2,7 · 2,7 · 2,9 | 4,4 · 4,2 · 4,2 · 4,4 |

Über alle acht Monate ist r = 0,99; innerhalb der kühlen Monate ist r = 0,00, innerhalb der heißen ebenfalls. Beide
Kennzahlen sind im Sommer hoch – die eine wegen der Hitze, die andere wegen der Urlaubszeit. Die Saison erzeugt den
gesamten Zusammenhang. Der Test ist immer derselbe: die Drittvariable festhalten (nur innerhalb der Saison rechnen,
saisonbereinigen, gegen den Vorjahresmonat vergleichen) und sehen, was übrig bleibt.

*Korrelation ist keine Ursache.* Für jede Korrelation gibt es vier Erklärungen: A wirkt auf B, B wirkt auf A, ein Drittes
wirkt auf beide, oder es ist Zufall. Daten allein machen einzelne Erklärungen unwahrscheinlicher, beweisen aber keine.
Das Prüfraster mit fünf Fragen steht in [M2-07](../prompts/modul2/M2-07_Korrelationen-bewerten.md).

**Grenzen:**
- Copilot muss Korrelationen rechnen, nicht schätzen: Ohne sichtbaren Code oder Formel sind die Werte wertlos.
- Werden mehrere Gruppen zusammengeworfen, mischen sich deren Niveauunterschiede hinein – immer auch je Gruppe rechnen.
- Auch eine Korrelation, die alle Prüfungen besteht, trägt höchstens „passt zu“; „verursacht“ braucht einen fachlichen Beleg.

**Danach:** [Ü2.5, Ü2.6](Modul2_Uebungen.md) · Prompts [M2-06](../prompts/modul2/M2-06_Korrelationen-finden.md),
[M2-07](../prompts/modul2/M2-07_Korrelationen-bewerten.md) · [Spickzettel](../Spickzettel.md), Abschnitt 9

## M2.4 · Maßnahmentracking

**In einem Satz:** Maßnahmentracking stellt zwei verschiedene Fragen – „Stimmt die Liste?“ beantworten feste Regeln,
„Wirkt die Maßnahme?“ nur ein Vergleich, der Saison und allgemeine Entwicklung herausrechnet.

**Warum das wichtig ist:** Maßnahmenlisten werden von vielen gepflegt und widersprechen sich schnell; ein Statuskommentar
darauf berichtet die Widersprüche weiter. Und „nach der Maßnahme ist die Kennzahl besser“ ist ein naheliegender
Fehlschluss, den Copilot bereitwillig formuliert.

**So funktioniert es:**

*Konsistenzregeln als Prüfung.* Eine Regel ist eine Bedingung, die jede Zeile erfüllen muss: ausdrücklich formuliert, mit
Ja oder Nein zu beantworten, von Ihnen vorgegeben. Typen: Feld gegen Feld (passen Status und Fortschritt zusammen?), Feld
gegen Stichtag (passt der Status zum Zieltermin?), Wertebereich, Vollständigkeit, Plausibilität (gemeldete Einsparung im
Verhältnis zum Plan). Copilot wendet Regeln an und formuliert Rückfragen; es erfindet keine Regeln und korrigiert keine
Werte. Weil Regeln eindeutig sind, lässt sich jede auch als Excel-Formel nachrechnen.

*Wirkungsnachweis.* Jeder Vergleich rechnet eine andere Störgröße heraus:

| Vergleich | Rechnet heraus | Beispiel: Stunden je Monat |
|---|---|---|
| Vorher gegen nachher | nichts | sechs Monate davor gegen sechs Monate danach: −12 % |
| Gegen den Vorjahreszeitraum | Saison | dieselben sechs Monate im Vorjahr: −8 % |
| Gegen eine Vergleichsgruppe | allgemeine Entwicklung | gleiche Leistungsart ohne Maßnahme, ebenfalls zum Vorjahr: −3 % |
| Differenz der beiden letzten | – | gestützte Wirkung: rund −5 Prozentpunkte |

Ein belastbarer Wirkungsnachweis braucht:
1. eine Zielkennzahl und einen Startzeitpunkt, die vorher feststanden – nicht nachträglich unter vielen Kennzahlen gesucht;
2. vergleichbare Zeiträume (gleiche Monate, gleiche Länge) und eine Vergleichsgruppe ohne Maßnahme;
3. genug Monate nach dem Abschluss, damit der Effekt größer ist als die übliche Schwankung;
4. keine anderen Änderungen im selben Zeitraum (Mengen, Preise, Organisation) und bereinigte Datenfehler;
5. den Blick auf den Startpunkt: Maßnahmen beginnen oft, wenn eine Kennzahl besonders schlecht ist – ein Teil der
   Erholung käme auch von allein.

**Grenzen:**
- Auch mit Vergleichsgruppe ist das kein Experiment: Die Gruppen unterscheiden sich, der Vergleich bleibt eine Annäherung.
- Gemeldete Einsparung (Liste) und gemessene Veränderung (Kennzahl) sind zwei Quellen – eine Abweichung ist ein Befund für
  die Rückfrage, nicht automatisch ein Fehler.
- Die Formulierung folgt der Beweislage: „Wirkung gestützt“, „Hinweis“ oder „nicht belegbar“ – nie „nachgewiesen“ aus
  einem Vorher/Nachher allein.

**Danach:** [Ü2.7](Modul2_Uebungen.md) · Prompts [M2-08](../prompts/modul2/M2-08_Massnahmentracking-Konsistenzcheck.md),
[M2-09](../prompts/modul2/M2-09_Massnahmen-Statuskommentar-und-Wirkung.md) ·
[K04](../prompts/kontext/K04_Kommentar-Leitfaden-KPI.md), Format „Maßnahmentracking“
