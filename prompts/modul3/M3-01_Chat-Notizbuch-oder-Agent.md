# M3-01 · Chat, Notizbuch oder Agent – das richtige Copilot-Werkzeug wählen

| Modul | Werkzeug | Übung | Dauer |
|---|---|---|---|
| 3 | Microsoft 365 Copilot (App oder `copilot.cloud.microsoft`), Excel, PowerPoint | Ü3.1 | 10 min |

## Wofür
Copilot ist nicht ein Werkzeug, sondern mehrere: Einzelchat, Notizbuch (Copilot Notebook), vorgefertigte Agenten
sowie Copilot direkt in Excel und PowerPoint. Am häufigsten verwechselt werden **Einzelchat und Agent**: Beide sehen
aus wie ein Chatfenster, verhalten sich aber grundverschieden. Diese Datei klärt zuerst die Abgrenzung, führt dann
durch die Bestandsaufnahme – was Sie sehen, hängt von Lizenz und Freigaben Ihres Unternehmens ab – und hilft bei der
Wahl. Die Theorie dazu steht in der [Einordnung zu Modul 3](../../uebungen/Modul3_Einordnung.md), Abschnitte A bis C.

**Die Abgrenzung in einer Tabelle**

| | **Einzelchat** | **Notizbuch** | **Agent** |
|---|---|---|---|
| Was es ist | Allrounder: antwortet universell und offen, kein festgelegter Zweck | Arbeitsbereich mit Ihren Referenzen und Ihrer Anweisung | spezialisierter, geführter Helfer für **eine** konkrete Aufgabe |
| Wie es sich verhält | reagiert frei auf das, was Sie schreiben | wie der Chat, aber gestützt auf die Referenzen | vordefiniert und fokussiert: fragt nach, führt durch den Anwendungsfall, erledigt Teile eigenständig |
| Wer legt die Regeln fest? | Sie – in jedem Prompt neu | Sie – einmal für alle Chats darin | der Hersteller des Agenten; Sie liefern nur den Auftrag |
| Was bleibt erhalten? | nichts über diesen Chat hinaus | Referenzen und Anweisung | das eingebaute Verhalten – nicht Ihre Daten |
| Woran Sie es erkennen | „Neuer Chat“, leeres Eingabefeld | Bereich „Notizbücher“, Liste der Referenzen | Name und Symbol des Agenten, Startvorschläge, Markierung im Eingabefeld |

Merksatz: **Der Einzelchat tut, was Sie sagen. Ein Agent tut, wofür er gebaut wurde.** Ein Agent ist deshalb nicht
„der bessere Chat“ – er ist der engere. Passt die Aufgabe zu seinem Zweck, sparen Sie sich Rolle, Ablauf und
Ausgabeformat im Prompt. Passt sie nicht, ist der Einzelchat mit einem guten Prompt die bessere Wahl.

> Sie brauchen für dieses Modul **keine eigenen Agenten**. Die Schaltfläche „Neuer Agent“ bzw. „Agent erstellen“
> (Create agent) ist meist sichtbar, das Erstellen aber in vielen Unternehmen nicht freigegeben – selbst erstellte
> Agenten werden dort nach kurzer Zeit automatisch gelöscht. Alle Übungen funktionieren mit dem, was vorhanden ist.

## Vorbereitung – Bestandsaufnahme „Was sehe ich in meinem Copilot?“ (5 min)
1. Copilot öffnen und mit dem **Unternehmenskonto** anmelden. Prüfen: Kennzeichnung „Arbeit“ (Work) und grünes
   Schild-Symbol (Enterprise Data Protection). Die App heißt inzwischen „Microsoft Copilot“ bzw. „Copilot Chat“.
2. Linke Navigation: Gibt es **Chat**, **Notizbücher** (Notebooks) und **Agents**?
3. Unter **Agents**: Welche Agenten stehen dort bereits? Dann **Alle Agents** bzw. **Weitere Agents** öffnen (Agent
   Store) und die Namen der Microsoft-Agenten notieren.
4. **Einen Agenten hinzufügen und anpinnen:** im Store einen Agenten wählen (Vorschlag: Prompt Coach) ›
   **Hinzufügen**. Er erscheint danach links unter *Agents*; über sein Menü (…) lässt er sich anpinnen.
5. Den Agenten öffnen und fragen: **„Was kannst du?“** (Prompt unten). So erfahren Sie Zweck und Grenzen, ohne zu raten.
6. Im Eingabefeld das Menü **Tools** öffnen (je nach Version stehen die Einträge auch unter *Agents*): Sehen Sie
   **Researcher** (Recherche-Agent) und **Analyst**? Weitere Einträge (z. B. Word-, Excel-, PowerPoint-Agent) notieren.
7. Excel und PowerPoint öffnen: Gibt es die Copilot-Schaltfläche? In Excel zusätzlich: Gibt es
   „Mit Copilot bearbeiten“ (Edit with Copilot, früher „Agent Mode“)?
8. Ergebnis notieren – es bestimmt, welchen Weg Sie in den folgenden Übungen gehen.

> **Datenschutz:** Nur im unternehmensfreigegebenen Copilot arbeiten (Anmeldung mit Unternehmenskonto, grünes Schild).
> Keine personenbezogenen Daten einfügen oder anhängen. Im Training nur die fiktiven Dateien aus
> [`uebungsdaten/modul3/`](../../uebungsdaten/modul3/) verwenden.

**Welche Agenten sind üblich?** Typische Verteilung – abhängig von Lizenz und Freigabe in Ihrem Unternehmen:

| Verfügbarkeit | Agenten | Für die Datenanalyse relevant |
|---|---|---|
| **Für alle** – Copilot Chat ohne Zusatzlizenz und mit Lizenz | Prompt Coach, Idea Coach, AI Learning Advisor | Prompt Coach ([M3-11](M3-11_Prompt-Coach-Analyseprompt-verbessern.md)); Idea Coach für Hypothesen und Gliederungen |
| **Nur mit Microsoft-365-Copilot-Lizenz** | Analyst, Recherche-Agent (Researcher), Writing Coach, Learning Coach (mancherorts durch den „Learning Agent“ abgelöst), Plan My Day, Planner | Analyst ([M3-04](M3-04_Analyst-Datenanalyse-nachvollziehbar.md)); Recherche-Agent ([M3-03](M3-03_Researcher-Recherche-mit-Quellen.md)) |

Nicht jeder Agent im Store lässt sich hinzufügen; „Zugriff anfordern“ führt nicht überall zu einer Freigabe.

## Entscheidungshilfe

| Werkzeug | Nehmen Sie es, wenn … | Stärke | Grenze |
|---|---|---|---|
| **Einzelchat** (Copilot Chat, Datei anhängen) | eine einmalige Frage zu einer Datei oder einem Text ansteht | sofort da, funktioniert immer, für jede Aufgabe offen | Kontext ist nach dem Chat weg; Regeln müssen Sie selbst schreiben; rechnet nicht immer nachvollziehbar |
| **Notizbuch** (Copilot Notebook) | Sie wiederholt mit denselben Regeln und Dateien arbeiten (Monatsbericht) | Referenzen und Anweisungen bleiben erhalten | liest Referenzen als Text – exakte Rechnung besser mit Analyst oder Excel |
| **Prompt Coach / Idea Coach** (Agenten, typisch für alle) | ein Prompt besser werden soll bzw. Ideen und Struktur gesucht sind | fragen nach und führen, ohne dass Sie das verlangen müssen | kennen Ihre Daten nicht, führen nichts aus, prüfen keine Fakten |
| **Recherche-Agent (Researcher)**\* | Sie eine Recherche mit Quellen brauchen (Doku, Methoden, Best Practices) | mehrstufige Suche, Bericht mit Quellenangaben | dauert Minuten; Quellen stichprobenartig öffnen |
| **Analyst**\* | Zahlen aus Excel/CSV gerechnet werden müssen (Profil, Abgleich, Ranking) | rechnet mit Python und zeigt die Schritte | Ergebnis steht im Chat, nicht in Ihrer Datei |
| **Copilot in Excel** | das Ergebnis **in der Arbeitsmappe** bleiben soll (Formel, Pivot, Diagramm, Prüfspalte) | reproduzierbar, rechnet bei neuen Daten mit | Datei muss in OneDrive/SharePoint liegen; ändert die Mappe |
| **Copilot in PowerPoint** | aus Gliederung oder Datei Folien entstehen oder Folien überarbeitet werden | Layout, Sprechernotizen, Umformulieren | Zahlen auf Folien immer gegen die Quelle prüfen |

\* nur mit Microsoft-365-Copilot-Lizenz.

Voraussetzungen (Stand Dezember 2026, laut Microsoft Learn): Agenten, die nur auf Anweisungen und öffentlichen
Webinhalten beruhen, sind im Copilot Chat enthalten; Researcher und Analyst sind Teil der Microsoft-365-Copilot-Lizenz
und stehen im Chat unter *Tools*. Copilot in Excel/PowerPoint hängt von Lizenz und Mandanteneinstellung ab. Word-,
Excel- und PowerPoint-Agent im Chat erzeugen Dateien, benötigen aber die Lizenz **und** vom Admin freigeschaltete
Anthropic-Modelle – nur nutzen, sofern in Ihrem Unternehmen freigeschaltet. Welche Agenten Ihr Unternehmen im Einzelnen
bereitstellt, legt dessen Administration fest. **Rückfallweg für alles:** normaler Copilot Chat mit angehängter Datei.

## Prompt
Je Werkzeug ein Startprompt zum Ausprobieren mit [`Kennzahlen_Okt-2026.xlsx`](../../uebungsdaten/modul3/).

Jeder neu hinzugefügte Agent – die erste Frage:
```text
Was kannst du? Antworte in höchstens acht Zeilen: wofür du gedacht bist, welche Angaben du von mir brauchst, auf
welche Quellen oder Werkzeuge du zugreifst und was du ausdrücklich nicht kannst. Nenne zwei Beispielaufträge aus
der Datenanalyse im Controlling.
```

Direkter Vergleich – **wortgleich** einmal im Einzelchat und einmal im Agenten senden (Prompt Coach oder Idea Coach):
```text
Ich möchte die Abweichungen zwischen Ist und Plan aus einem Kennzahlenexport für [EINFÜGEN: Zielgruppe, z. B. die
Bereichsleitung] aufbereiten. Hilf mir dabei.
```
Beobachten Sie drei Dinge: Wer stellt Rückfragen? Wer führt Sie durch Schritte? Wer bleibt bei einem Zweck?

Einzelchat (Datei anhängen):
```text
Du bist Controller*in im Produktionscontrolling. Angehängt ist [EINFÜGEN: Kennzahlen_Okt-2026.xlsx].
Bestätige nur, was du erhalten hast: Blätter, Tabellen, Spalten, Zeilenzahl je Blatt. Analysiere noch nichts.
Wenn du einen Teil nicht lesen konntest, sag das ausdrücklich.
```

Notizbuch (nach dem Einrichten, siehe [M3-02](M3-02_Notizbuch-fuer-Datenanalyse-einrichten.md)):
```text
Welche Referenzen liegen in diesem Notizbuch und welche Regeln gelten laut K01 und K04 für deine Antworten?
Antworte als Liste mit Dateiname und je einem Satz Inhalt.
```

Recherche-Agent (Researcher) – nur mit Microsoft-365-Copilot-Lizenz (Tools › Researcher):
```text
Recherchiere: [EINFÜGEN: Frage, z. B. Welche Excel-Funktionen eignen sich für Stammdatenabgleiche in Exporten?]
Nur offizielle Microsoft-Quellen (Learn, Support). Jede Aussage mit Link. Stell mir zuerst deine Rückfragen.
```

Analyst – nur mit Microsoft-365-Copilot-Lizenz (Tools › Analyst, Datei anhängen):
```text
Rechne für das Blatt Regionen_Okt nach, ob Abw_Kosten = Ist_Kosten − Plan_Kosten in jeder Zeile stimmt.
Zeig den Code bzw. die Rechenschritte und das Ergebnis als Tabelle. Prozentwerte: 6,87 bedeutet 6,87 %.
```

Copilot in Excel (Datei aus OneDrive geöffnet):
```text
Verwende die Tabelle tblRegionOkt. Erstelle auf einem neuen Blatt „Analyse“ eine Formel, die Ist_Kosten über alle
Regionen summiert. Schreib eine Formel in die Zelle, keinen festen Wert. Ändere tblRegionOkt nicht.
```

Copilot in PowerPoint (leere Präsentation):
```text
Erstelle eine Folie mit dem Titel „[EINFÜGEN: Aussage als ganzer Satz]“ und drei Stichpunkten aus diesem Text:
[EINFÜGEN: Text]. Keine Zahlen ergänzen, die nicht im Text stehen.
```

## Nachschärfen

Wenn unklar ist, welches Werkzeug passt:
```text
Ich möchte [EINFÜGEN: Aufgabe]. Zur Verfügung stehen: Copilot Chat mit Dateianhang, Notizbuch, die Agenten
[EINFÜGEN: Ihre Agenten, z. B. Prompt Coach, Idea Coach, Analyst], Copilot in Excel, Copilot in PowerPoint.
Welches Werkzeug empfiehlst du und warum? Nenne auch, was bei diesem Werkzeug schiefgehen kann und wie ich das
Ergebnis prüfe.
```

Einen hinzugefügten Agenten im normalen Chat nutzen: im Eingabefeld `@` tippen, den Agenten wählen, Auftrag
schreiben. Eine Markierung im Eingabefeld zeigt, dass der Agent antwortet und nicht der Einzelchat.

Wenn ein Coach-Agent fehlt – das Verhalten im Einzelchat selbst festlegen (ein Agent ist im Kern genau das):
```text
Du bist [EINFÜGEN: Rolle des fehlenden Agenten, z. B. Prompt-Coach für Data Analysts]. Deine einzige Aufgabe:
[EINFÜGEN: Zweck, z. B. meine Prompts verbessern – du führst sie nicht aus].
Vorgehen: Stell mir zuerst höchstens fünf Rückfragen und warte auf meine Antworten. Arbeite danach Schritt für
Schritt und sag nach jedem Schritt, was als Nächstes kommt. Bleib bei dieser Aufgabe; wenn ich etwas anderes
frage, weise mich darauf hin.
```

Wenn Analyst fehlt: denselben Prompt im normalen Chat stellen und ergänzen:
```text
Rechne mit dem Analysewerkzeug (Python), wenn es verfügbar ist, und sag mir, ob du gerechnet oder geschätzt hast.
```

## Ergebnis prüfen
- [ ] Bestandsaufnahme notiert: Notizbücher, sichtbare Agenten, Researcher, Analyst, Copilot in Excel und
      PowerPoint – ja/nein.
- [ ] Ein Agent ist hinzugefügt und angepinnt; seine Antwort auf „Was kannst du?“ nennt Zweck **und** Grenzen.
- [ ] Vergleich durchgeführt: derselbe Satz im Einzelchat und im Agenten – Unterschiede in Rückfragen, Führung und
      Zweckbindung notiert.
- [ ] Grünes Schild bzw. Kennzeichnung „Arbeit“ gesehen – sonst nicht weiterarbeiten.
- [ ] Für jedes fehlende Werkzeug ist der Rückfallweg klar (Chat mit Dateianhang, Verhalten selbst vorgeben).
- [ ] Der Einzelchat hat Blätter und Tabellen der Datei richtig aufgezählt (gegen die geöffnete Datei prüfen).
- [ ] Analyst bzw. Chat sagt, ob gerechnet oder geschätzt wurde.

## Stolperfallen
- **Agent und Einzelchat verwechselt.** Nach dem Öffnen eines Agenten oder einer `@`-Erwähnung antwortet der Agent
  weiter. Für eine freie Frage einen neuen Chat beginnen – sonst wundern Sie sich über enge oder ausweichende Antworten.
- **Agent ist kein Gütesiegel.** Darunter arbeitet dasselbe Sprachmodell. Ergebnisse prüfen Sie wie im Einzelchat.
- **Gleicher Prompt, anderes Werkzeug, andere Qualität.** Der Einzelchat schätzt Summen manchmal aus dem Text der
  Datei; Analyst und Excel rechnen. Bei Zahlen immer ein rechnendes Werkzeug wählen.
- **Oberfläche ändert sich.** Namen und Menüs wandern (Agent Mode → Edit with Copilot, Tools ↔ Agents, Researcher ↔
  Recherche-Agent). Suchen Sie nach der Funktion, nicht nach der exakten Beschriftung.
- **„Agent“ heißt nicht „selbst gebaut“.** Die Agenten dieses Moduls stellt Microsoft bereit. Eigene Agenten sind
  nicht Teil dieses Trainings und in vielen Unternehmen nicht freigegeben.
- **Nicht alles, was sichtbar ist, ist freigegeben.** Einträge können erscheinen und trotzdem gesperrt oder
  verbrauchsabhängig abgerechnet sein (z. B. Cowork). Im Zweifel beim internen Copilot-Ansprechpartner nachfragen.

Mehr dazu: [Einordnung zu Modul 3](../../uebungen/Modul3_Einordnung.md) · [M3-11 Prompt Coach](M3-11_Prompt-Coach-Analyseprompt-verbessern.md) · [00 · Prompting-Grundregeln](../00_Prompting-Grundregeln.md) · [Kontextdateien](../kontext/README.md)
