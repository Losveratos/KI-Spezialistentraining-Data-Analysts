# Modul 3 · Einordnung: die Theorie vor der Übung

Sechs kurze Abschnitte, je einer vor den zugehörigen [Übungen](Modul3_Uebungen.md): was dahintersteckt, warum es
wichtig ist, wie es funktioniert und wo die Grenzen liegen. Lesezeit je Abschnitt: zwei bis drei Minuten.

| Abschnitt | Thema | Übung |
|---|---|---|
| A | Einzelchat, Notizbuch, Agent – was ist was? | Ü3.1 |
| B | Die vorgefertigten Agenten im Überblick | Ü3.1, Ü3.2 |
| C | Wie ein Agent arbeitet – und warum Sie trotzdem prüfen | Ü3.2 |
| D | Copilot in Excel und PowerPoint oder Copilot-Chat mit Dateianhang? | Ü3.3, Ü3.6 |
| E | Regelkatalog statt „finde Auffälligkeiten“ | Ü3.4 |
| F | Dateien gegeneinander prüfen und von Excel zu PowerPoint | Ü3.5, Ü3.6 |

> **Stand: Dezember 2026.** Namen, Menüs und Lizenzzuordnungen in Copilot ändern sich laufend. Wo dieser Text
> „typisch“ schreibt, heißt das: häufig so anzutreffen, abhängig von Lizenz und Freigabe in Ihrem Unternehmen.

## A · Einzelchat, Notizbuch, Agent – was ist was?

**In einem Satz:** Der Einzelchat ist ein Allrounder ohne festen Zweck, das Notizbuch ein Arbeitsbereich mit Ihren
Dateien und Regeln, ein Agent ein spezialisierter Helfer, dessen Verhalten jemand anderes vorab festgelegt hat.

**Warum das wichtig ist:** Alle drei sehen aus wie ein Chatfenster – deshalb werden sie verwechselt. Wer im Einzelchat
Führung erwartet, bekommt eine freie Antwort; wer einem Agenten eine Aufgabe außerhalb seines Zwecks stellt, eine schwache.

**So funktioniert es:**

| | **Einzelchat** | **Notizbuch** | **Agent** |
|---|---|---|---|
| **Zweck** | Allrounder: antwortet universell und offen, kein festgelegter Zweck | Arbeitsbereich für ein Thema, das wiederkehrt | geführter Helfer für **eine** konkrete Aufgabe |
| **Verhalten** | reagiert frei auf Ihre Anfrage; Qualität hängt an Ihrem Prompt | wie der Chat, stützt sich aber auf die hinterlegten Referenzen | vordefiniert und fokussiert: fragt nach, führt Schritt für Schritt, erledigt Teile eigenständig |
| **Kontext / Gedächtnis** | nur dieser Chat und seine Anhänge; neuer Chat = leeres Blatt | Referenzen und Anweisung bleiben, jeder Chat darin baut darauf auf | bringt Anweisungen (teils auch Wissen und Werkzeuge) mit; **Ihre** Daten kennt er nur, wenn Sie sie mitgeben |
| **Wer legt die Regeln fest?** | Sie – in jedem Prompt neu | Sie – einmal für alle Chats im Notizbuch | der Hersteller des Agenten (Microsoft oder Ihr Unternehmen); Sie liefern nur den Auftrag |
| **Typische Aufgabe in der Datenanalyse** | einmalige Frage zu Code, Text oder einer Datei: „Erkläre dieses Measure“ | Monatsbericht mit Glossar, Kommentar-Leitfaden und aktuellem Export | Prompt verbessern (Prompt Coach), Export nachrechnen (Analyst), Methode mit Quellen recherchieren (Recherche-Agent) |
| **Grenzen** | Kontext ist danach weg; rechnet nicht immer nachvollziehbar | liest Referenzen als Text, rechnet nicht zuverlässig; alte Referenzen verfälschen | kann nur seinen Zweck; Regeln nicht einsehbar; Verfügbarkeit hängt an Lizenz und Freigabe |

Entscheidungshilfe in drei Fragen:

1. **Einmal oder immer wieder?** Einmalige Frage → Einzelchat. Wiederkehrend mit denselben Regeln und Dateien → Notizbuch.
2. **Gibt es dafür einen Agenten, den ich sehe?** Ja → Agent. Nein → Einzelchat mit eigenem Prompt ([sechs Bausteine](../prompts/00_Prompting-Grundregeln.md)).
3. **Muss gerechnet werden, soll das Ergebnis in der Datei stehen?** Analyst oder Copilot in Excel/PowerPoint (Abschnitt D).

Merksatz: **Der Einzelchat tut, was Sie sagen. Ein Agent tut, wofür er gebaut wurde.**

**Grenzen:** Die Trennung ist in der Oberfläche nicht hart: Einen hinzugefügten Agenten rufen Sie auch im normalen Chat
auf (`@` ins Eingabefeld tippen, Agenten wählen). Eine Markierung im Eingabefeld zeigt, wer gerade antwortet.

**Danach:** [Ü3.1](Modul3_Uebungen.md) · Prompts [M3-01](../prompts/modul3/M3-01_Chat-Notizbuch-oder-Agent.md) und
[M3-02](../prompts/modul3/M3-02_Notizbuch-fuer-Datenanalyse-einrichten.md).

## B · Die vorgefertigten Agenten im Überblick

**In einem Satz:** Microsoft liefert fertige Agenten mit – einige typischerweise für alle, andere nur mit
Microsoft-365-Copilot-Lizenz –, und Ihr Unternehmen entscheidet, welche davon Sie tatsächlich nutzen können.

**Warum das wichtig ist:** Die Übungen setzen nur voraus, was Sie wirklich sehen. Wer weiß, welche Agenten ohne
Zusatzlizenz üblich sind, sucht nicht nach Funktionen, die es im eigenen Mandanten nicht gibt.

**So funktioniert es:** Zwei Gruppen, typische Verteilung (abhängig von Lizenz und Freigabe in Ihrem Unternehmen).

*Für alle – mit Copilot Chat ohne Zusatzlizenz (bei Microsoft „Basic“) und mit Lizenz („Premium“):*

| Agent | Wofür gedacht | Nutzen in der Datenanalyse |
|---|---|---|
| **Prompt Coach** | klare Prompts formulieren, vorhandene Prompts verbessern, strukturierte und mehrstufige Prompts, Tonalität | den eigenen Analyse-Prompt schärfen, bevor er auf Daten trifft |
| **Idea Coach** | Brainstorming, Gedanken strukturieren, Workshops vorbereiten, Perspektiven sammeln | Hypothesen zu einer Abweichung sammeln, eine Analyse gliedern, Fragen der Zielgruppe vorwegnehmen |
| **AI Learning Advisor** | Erklärungen und Lernpfade zu Microsofts KI- und Low-Code-Werkzeugen | Begriffe und Werkzeuge einordnen – kein Analysewerkzeug |

*Nur mit Microsoft-365-Copilot-Lizenz („Premium“):*

| Agent | Wofür gedacht | Nutzen in der Datenanalyse |
|---|---|---|
| **Analyst** | Daten auswerten, Trends und Muster erkennen, Kennzahlen und Reports aufbereiten, Ad-hoc-Analysen von Excel-Daten | Export nachrechnen, Blätter abstimmen, Rangfolgen bilden |
| **Recherche-Agent (Researcher)** | Informationen aus Web und Microsoft-365-Daten sammeln und strukturieren, komplexe Themen als Bericht mit Quellen aufbereiten | Methoden, Prüfregeln und Dokumentation recherchieren |
| **Writing Coach** | Texte auf Klarheit, Aufbau und Ton prüfen und umformulieren | Kommentar sprachlich schärfen – Zahlen prüft er nicht |
| **Learning Coach** | Themen erklären, Lernpläne erstellen; mancherorts bereits durch den neueren „Learning Agent“ abgelöst | Einarbeitung in ein neues Thema |
| **Plan My Day**, **Planner** | Tagesüberblick aus Kalender, E-Mails und Teams; Aufgaben und Pläne | kein Analysewerkzeug |

Agent hinzufügen: Copilot-Startseite › **Agents** › **Alle Agents** bzw. **Weitere Agents** (Agent Store) › Agent
wählen › **Hinzufügen**. Danach erscheint er links und lässt sich anpinnen. Erste Frage an jeden neuen Agenten:
**„Was kannst du? Und was kannst du nicht?“**

**Grenzen:**
- Von Microsoft dokumentiert ist nur die Grundregel: Agenten, die allein auf Anweisungen und öffentlichen Webinhalten
  beruhen, sind im Copilot Chat enthalten; Researcher und Analyst gehören zur Lizenz. Der Rest ist Praxiserfahrung.
- **Eigene Agenten sind oft nicht freigegeben.** Die Schaltfläche „Neuer Agent“ ist meist sichtbar; in manchen
  Unternehmen werden selbst erstellte Agenten aber nach kurzer Zeit automatisch gelöscht.
- Nicht jeder Agent im Store lässt sich hinzufügen; „Zugriff anfordern“ führt nicht überall zu einer Freigabe.
- Dieses Training braucht keine eigenen Agenten. Jede Übung hat einen Weg, der nur den normalen Copilot-Chat nutzt.

**Danach:** [Ü3.1 und Ü3.2](Modul3_Uebungen.md) · Prompts [M3-01](../prompts/modul3/M3-01_Chat-Notizbuch-oder-Agent.md)
und [M3-11](../prompts/modul3/M3-11_Prompt-Coach-Analyseprompt-verbessern.md).

## C · Wie ein Agent arbeitet – und warum Sie trotzdem prüfen

**In einem Satz:** Ein Agent ist Copilot mit fest eingebauten Anweisungen, teils ergänzt um Quellen und Werkzeuge –
dasselbe Sprachmodell, nur vorab eingestellt.

**Warum das wichtig ist:** Das erklärt beides: warum ein Agent mit einem kurzen Auftrag oft mehr liefert als der
Einzelchat – und warum „kommt vom Agenten“ kein Gütesiegel ist.

**So funktioniert es:** Ein Agent besteht aus bis zu drei Bausteinen.

| Baustein | Was er bewirkt | Beispiel |
|---|---|---|
| **Anweisungen** | Rolle, Ablauf, Rückfragen und Ausgabeformat sind eingebaut – das, was Sie im Einzelchat selbst schreiben | Prompt Coach fragt nach Ziel und Kontext, bevor er formuliert |
| **Wissen und Quellen** | der Agent durchsucht festgelegte Quellen und zitiert sie | Recherche-Agent: Web und, wo erlaubt, Ihre Arbeitsdaten – mit Quellenangaben |
| **Werkzeuge** | der Agent führt etwas aus, statt nur zu formulieren | Analyst: führt Python aus und zeigt Code und Zwischenschritte |

Die Coaches (Prompt, Idea, Writing) bestehen im Kern nur aus Anweisungen. Deshalb lässt sich ihr Verhalten im
Einzelchat nachbauen, indem Sie die Anweisung selbst schreiben – genau das zeigt der Vergleich in Ü3.2.

**Grenzen – warum Sie trotzdem prüfen:**
- **Dasselbe Sprachmodell.** Auch ein Agent irrt sich und klingt dabei sicher.
- **Anweisungen sind nicht einsehbar.** Sie wissen nicht, welche Regeln gelten – fragen Sie nach Zweck und Grenzen.
- **Werkzeug ≠ richtiges Ergebnis.** Python rechnet exakt, aber vielleicht auf dem falschen Blatt oder mit falsch
  gelesenen Prozentwerten. Lassen Sie sich zeigen, was eingelesen wurde.
- **Quelle ≠ Beleg.** Ein Link beweist nicht, dass die Aussage auf der Seite steht. Stichprobe öffnen.
- **Coaches kennen Ihre Daten nicht.** Prompt Coach führt den Prompt nicht aus, prüft keine Fakten, erfindet Spaltennamen.

**Danach:** [Ü3.2](Modul3_Uebungen.md) · Prompts [M3-11](../prompts/modul3/M3-11_Prompt-Coach-Analyseprompt-verbessern.md),
[M3-03](../prompts/modul3/M3-03_Researcher-Recherche-mit-Quellen.md), [M3-04](../prompts/modul3/M3-04_Analyst-Datenanalyse-nachvollziehbar.md).

## D · Copilot in Excel und PowerPoint oder Copilot-Chat mit Dateianhang?

**In einem Satz:** Im Chat erhalten Sie eine Antwort **über** die Datei, in der App verändert Copilot die Datei selbst.

**Warum das wichtig ist:** Eine Zahl im Chatfenster ist eine Momentaufnahme. Eine Formel in der Arbeitsmappe rechnet
nächsten Monat mit den neuen Daten weiter – und lässt sich von Kolleginnen und Kollegen nachvollziehen.

**So funktioniert es:**

| | Copilot-Chat mit Dateianhang | Copilot **in** Excel / PowerPoint |
|---|---|---|
| Was Copilot sieht | eine Kopie der Datei zum Zeitpunkt des Anhängens | die geöffnete Datei mit Tabellen, Blättern, Folien |
| Wo das Ergebnis steht | im Chat (Text, Tabelle, Formelvorschlag) | in der Datei: Formel, PivotTable, Diagramm, Folie |
| Bei neuen Daten | neu anhängen, neu fragen | Formeln und Pivots rechnen mit |
| Voraussetzung | funktioniert praktisch immer | Datei in OneDrive/SharePoint, AutoSpeichern an; abhängig von Lizenz und Freigabe |
| Hauptrisiko | Zahl ohne sichtbare Rechnung | Copilot ändert die Datei wirklich – in einer Kopie arbeiten |

Faustregel: **Verstehen und prüfen im Chat, bauen in der App.** Fehlt Copilot in Excel, liefert der Chat die Formel
und Sie fügen sie selbst ein – das Ergebnis ist dasselbe, nur mit einem Handgriff mehr.

**Grenzen:** Auch in Excel trägt Copilot manchmal feste Werte statt Formeln ein; ein Blick in die Bearbeitungsleiste
klärt das. Und der Chat liest eine angehängte Datei nicht immer vollständig (Abschnitt F).

**Danach:** [Ü3.3 und Ü3.6](Modul3_Uebungen.md) · Prompts [M3-05](../prompts/modul3/M3-05_Excel-strukturierte-Analyse.md)
und [M3-09](../prompts/modul3/M3-09_Excel-zu-PowerPoint.md).

## E · Regelkatalog statt „finde Auffälligkeiten“

**In einem Satz:** Eine Prüfung ist nur dann vollständig, zählbar und wiederholbar, wenn vorher feststeht, was ein
Verstoß ist.

**Warum das wichtig ist:** „Auffällig“ hat keine Definition. Copilot wählt dann aus, was ihm ins Auge fällt, prüft
oft nur einen Teil der Zeilen und nennt beim nächsten Versuch andere Fälle. Für eine Freigabe reicht das nicht.

**So funktioniert es:** Jede Regel bekommt Nummer, Kurzname und eine prüfbare Bedingung mit Grenzwert, Toleranz und
Bezug (etwa eine Stammdatentabelle). Copilot liefert je Regel eine Anzahl und die betroffenen Belegnummern.

| | „Gibt es Auffälligkeiten?“ | Regelkatalog |
|---|---|---|
| Maßstab | Copilot entscheidet, was auffällig ist | Sie legen fest, was ein Verstoß ist |
| Umfang | oft Stichprobe und einzelne Beispiele | jede Zeile gegen jede Regel |
| Ergebnis | Fließtext, wechselnde Anzahl | Anzahl je Regel mit Belegnummern |
| „Nichts gefunden“ | unklar: nichts da oder nicht geprüft? | „0 Verstöße bei n geprüften Zeilen“ ist ein Ergebnis |
| Wiederholbar | nein | ja – als Prüfformel sogar ohne Copilot |

Zwei unabhängige Wege sichern das Ergebnis ab: die Verstoßliste aus dem Chat und Prüfspalten als Formeln in Excel.
Beide müssen dieselben Anzahlen liefern; wo nicht, steckt der Fehler in der Regel, in der Formel oder in der Zählung.

**Grenzen:** Regeln finden nur, was sie beschreiben – eine offene Frage **nach** der Regelprüfung ergänzt, ersetzt
aber nichts. Copilot legt Grenzen gern anders aus („höchstens 12“ wird zu „unter 12“): Grenzwerte und Toleranzen nennen.

**Danach:** [Ü3.4](Modul3_Uebungen.md) · Prompts [M3-06](../prompts/modul3/M3-06_Excel-Validierung-Regelkatalog.md)
und [M3-07](../prompts/modul3/M3-07_Excel-Pruefspalten-und-Formeln.md).

## F · Dateien gegeneinander prüfen und von Excel zu PowerPoint

**In einem Satz:** Copilot liest aus einer Datei vor allem Text und Tabellen – nicht die Datei, wie Sie sie sehen.

**Warum das wichtig ist:** Eine Prüfung „Folien gegen Excel“ ist nur so gut wie das, was Copilot gelesen hat. Was
nicht gelesen wurde, gilt sonst stillschweigend als richtig.

**So funktioniert es:**

| Datei | Wird in der Regel gelesen | Geht oft verloren oder wird unsicher |
|---|---|---|
| PowerPoint | Folientitel, Textfelder, Tabellen, Sprechernotizen | Diagrammwerte, Zahlen in Bildern und Screenshots, eingebettete Objekte, Hervorhebungen |
| Excel | Zellwerte, Blatt-, Tabellen- und Spaltennamen | Zahlenformate (ist 6,87 ein Prozentwert?), Farben und bedingte Formatierung; bei mehreren Blättern oder vielen Zeilen manchmal nur ein Teil |
| Excel → PowerPoint | Zahlen als Text und Tabelle auf der Folie | die Verbindung zur Quelle: Diagramme und Tabellen auf Folien sind nicht mit der Excel-Datei verknüpft; Rundung, Einheit und Zeitraum verrutschen |

Daraus folgt die Reihenfolge jeder Prüfung: erst **Lesebestätigung** („Was hast du gelesen, was nicht?“), dann
**Behauptung für Behauptung** gegen die Quelle (belegt, abweichend, nicht belegbar), zuletzt Ihre **Stichprobe**.
Von Excel zu PowerPoint: erst die Storyline als Text (prüfbar), dann die Folien, dann die Prüfung in einem **neuen** Chat.

**Grenzen:** Die Prüfung zeigt, ob Folien und Export übereinstimmen – nicht, ob der Export stimmt (dafür Abschnitt E).
Ursachen und Empfehlungen auf Folien sind fast immer „nicht belegbar“: Sie stehen nicht in den Daten.

**Danach:** [Ü3.5 und Ü3.6](Modul3_Uebungen.md) · Prompts [M3-08](../prompts/modul3/M3-08_Office-Dateien-gegeneinander-pruefen.md),
[M3-09](../prompts/modul3/M3-09_Excel-zu-PowerPoint.md) und [M3-10](../prompts/modul3/M3-10_PowerPoint-pruefen-und-nachschaerfen.md).

---

## Quellen

Microsoft Learn, geprüft am 01.12.2026:

- Vorgefertigte Agenten in Copilot Chat (Analyst, Researcher, Prompt Coach, Idea Coach, Writing Coach): https://learn.microsoft.com/training/modules/explore-prebuilt-microsoft-365-copilot-agents/
- Agenten in Copilot Chat – enthalten oder verbrauchsabhängig: https://learn.microsoft.com/copilot/manage/manage-agents-copilot-chat
- Agenten installieren; Researcher und Analyst für lizenzierte Nutzer: https://learn.microsoft.com/copilot/manage/copilot-agent-install
- Agenten über die Navigation und per @-Erwähnung im Chat aufrufen: https://learn.microsoft.com/agents/design-guidelines/agent-entry-points
