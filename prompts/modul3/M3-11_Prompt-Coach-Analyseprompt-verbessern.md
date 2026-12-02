# M3-11 · Prompt Coach – den eigenen Analyse-Prompt verbessern lassen

| Modul | Werkzeug | Übung | Dauer |
|---|---|---|---|
| 3 | Prompt Coach* (Copilot › Agents), Ausweichweg: derselbe Auftrag im Einzelchat | Ü3.2 (Variante A) | 12 min |

\* Prompt Coach ist ein von Microsoft bereitgestellter Agent. Er ist typischerweise auch ohne
Microsoft-365-Copilot-Lizenz nutzbar – abhängig von Lizenz und Freigabe in Ihrem Unternehmen. Hinzufügen:
*Agents* › *Alle Agents* › Prompt Coach › *Hinzufügen*. Ohne Prompt Coach: Schritt 2 im normalen Copilot Chat.

## Wofür
Ein Analyse-Prompt wie „Analysiere die Kennzahlen und sag mir, was auffällt“ liefert beliebige Ergebnisse. Prompt
Coach macht daraus einen strukturierten Auftrag – und zwar geführt: Er fragt nach, schlägt eine Fassung vor und
erklärt die Änderungen, ohne dass Sie ihn dazu auffordern. Genau dieses eingebaute Verhalten unterscheidet einen
Agenten vom Einzelchat. Sie geben deshalb denselben Auftrag in beide Fenster, vergleichen das Verhalten und messen
das Ergebnis an den sechs Bausteinen aus den [Prompting-Grundregeln](../00_Prompting-Grundregeln.md).
Hintergrund: [Einordnung zu Modul 3](../../uebungen/Modul3_Einordnung.md), Abschnitte A bis C.

## Vorbereitung
- Prompt Coach hinzufügen und anpinnen (siehe [M3-01](M3-01_Chat-Notizbuch-oder-Agent.md), Bestandsaufnahme) und
  einmal fragen: „Was kannst du?“
- Einen **eigenen** Analyse-Prompt aus Ihrem Alltag wählen – oder diesen bewusst schwachen Ausgangsprompt:
  „Analysiere die Kennzahlen für Oktober und sag mir, was auffällt.“
- Zwei Fenster öffnen: **A** Prompt Coach, **B** ein neuer Einzelchat (normaler Copilot Chat, kein Agent gewählt).
- Die sechs Bausteine bereitlegen: Rolle, Kontext, Aufgabe, Regeln, Ausgabeformat, Rückfrage-Klausel.
- `Kennzahlen_Okt-2026.xlsx` aus [`uebungsdaten/modul3/`](../../uebungsdaten/modul3/) geöffnet halten – Sie brauchen
  die echten Blatt- und Spaltennamen für die Rückfragen und für den Test am Ende.

> **Datenschutz:** Nur im unternehmensfreigegebenen Copilot arbeiten (Unternehmenskonto, grünes Schild). Auch ein
> Prompt kann Vertrauliches enthalten: keine personenbezogenen Daten, keine echten Zahlen und keine
> Verbindungszeichenfolgen in den Ausgangsprompt schreiben. Im Training nur die fiktiven Übungsdaten verwenden.

## Prompt

Schritt 1 – derselbe Auftrag, **wortgleich** in Fenster A (Prompt Coach) und Fenster B (Einzelchat):
```text
Verbessere diesen Prompt. Führe ihn nicht aus.

„[EINFÜGEN: Ihr Analyse-Prompt, z. B. Analysiere die Kennzahlen für Oktober und sag mir, was auffällt.]“
```
Noch nicht weiterschreiben. Erst vergleichen: Wer stellt Rückfragen? Wer liefert sofort eine Fassung? Wer erklärt,
was er geändert hat? Wer führt den Prompt aus, obwohl er das nicht soll?

Schritt 2 – Rückfragen beantworten (Fenster A; in Fenster B nur, falls dort Rückfragen kamen):
```text
Zu deinen Rückfragen:
- Ziel: [EINFÜGEN: z. B. Abweichung Ist/Plan je Region für den Monatsbericht Oktober 2026 darstellen]
- Daten: [EINFÜGEN: z. B. Excel-Datei mit Blatt Regionen_Okt, Tabelle tblRegionOkt, Spalten Region, Ist_Kosten,
  Plan_Kosten, Abw_Kosten, Abw_Prozent; Prozentwerte: 6,87 bedeutet 6,87 %]
- Zielgruppe und Ausgabe: [EINFÜGEN: z. B. Bereichsleitung; eine Tabelle und höchstens drei Sätze]
- Was nicht passieren darf: [EINFÜGEN: z. B. keine Ursachen ohne Beleg, keine Spalten erfinden]
Gib mir jetzt den verbesserten Prompt in einem Block zum Kopieren. Sprich Copilot darin mit „du“ an. Erkläre
danach in höchstens fünf Stichpunkten, was du geändert hast und warum.
```

Ausweichweg ohne Prompt Coach – und zugleich die Gegenprobe: Im Einzelchat legen Sie das Verhalten selbst fest.
```text
Du bist Prompt-Coach für Data Analysts im Produktionscontrolling. Du verbesserst Prompts, du führst sie nicht aus.

Vorgehen:
1. Stell mir höchstens fünf Rückfragen zu Ziel, Daten, Zielgruppe, Ausgabeformat und Grenzen. Warte auf meine
   Antworten.
2. Schreib danach den verbesserten Prompt mit sechs Bausteinen: Rolle, Kontext, Aufgabe (ein Verb), Regeln,
   Ausgabeformat, Rückfrage-Klausel („Wenn Informationen fehlen, frag nach statt zu raten“).
3. Erkläre in höchstens fünf Stichpunkten, was du geändert hast.

Regeln: Verwende nur Tabellen- und Spaltennamen, die ich dir nenne. Was du nicht weißt, markierst du im Prompt
mit „OFFEN: …“, statt es zu erfinden. Der Prompt spricht Copilot mit „du“ an und ist höchstens 20 Zeilen lang.

Mein Prompt: „[EINFÜGEN: Ihr Analyse-Prompt]“
```

Schritt 3 – Abgleich mit den sechs Bausteinen (neuer Einzelchat, je verbesserter Fassung einmal):
```text
Prüfe den folgenden Prompt gegen sechs Bausteine: Rolle, Kontext, Aufgabe, Regeln, Ausgabeformat, Rückfrage-Klausel.
Ausgabe: Tabelle „Baustein | vorhanden (ja / teilweise / nein) | Zitat aus dem Prompt | was fehlt“.
Ändere den Prompt nicht und führe ihn nicht aus.

Prompt:
[EINFÜGEN: verbesserter Prompt aus Fenster A bzw. B]
```

Schritt 4 – der Test: Den besseren Prompt in einem **neuen** Einzelchat mit angehängter
`Kennzahlen_Okt-2026.xlsx` ausführen (mit Lizenz: in Analyst, siehe
[M3-04](M3-04_Analyst-Datenanalyse-nachvollziehbar.md)). Prompt Coach selbst führt ihn nicht aus.

## Nachschärfen

Wenn die verbesserte Fassung zu lang oder zu allgemein ist:
```text
Kürze den Prompt auf höchstens 15 Zeilen. Streiche alles, was für [EINFÜGEN: Aufgabe] nicht nötig ist. Behalte
Regeln, Ausgabeformat und Rückfrage-Klausel.
```

Wenn Bausteine fehlen (häufig: Regeln und Rückfrage-Klausel):
```text
Ergänze im Prompt: (1) Regeln – nur Spalten aus der Datei verwenden, Berechnung zeigen, Beobachtung und Vermutung
trennen; (2) Rückfrage-Klausel – bei fehlenden Informationen nachfragen; (3) am Ende „Annahmen“ auflisten lassen.
```

Wenn die Aufgabe zu groß für einen Prompt ist:
```text
Zerlege den Auftrag in höchstens vier aufeinander aufbauende Prompts (einlesen und bestätigen, rechnen, bewerten,
formulieren). Gib jeden als eigenen Block aus und nenne, welches Zwischenergebnis ich jeweils prüfen soll.
```

Wenn der Ton nicht passt oder die Antwort auf Englisch kommt:
```text
Schreib den Prompt auf Deutsch, sachlich und knapp. Copilot wird mit „du“ angesprochen, das Ergebnis richtet sich
an [EINFÜGEN: Zielgruppe] in der Sie-Form.
```

## Ergebnis prüfen
- [ ] Unterschied notiert: Wie hat sich Prompt Coach verhalten, wie der Einzelchat – bei wortgleichem Auftrag?
- [ ] Der verbesserte Prompt enthält alle sechs Bausteine (Tabelle aus Schritt 3) – fehlende haben Sie ergänzt.
- [ ] Jeder Blatt-, Tabellen- und Spaltenname im Prompt existiert in der Datei (gegen die geöffnete Datei prüfen).
- [ ] Der Prompt enthält genau **eine** Aufgabe mit einem Verb – oder ist in Schritte zerlegt.
- [ ] Test in Schritt 4: Das Ergebnis ist besser prüfbar als mit dem Ausgangsprompt (Tabelle statt Fließtext,
      Rechnung sichtbar, Annahmen aufgeführt).
- [ ] Mit dem selbst geschriebenen Coach-Prompt (Ausweichweg) kommt der Einzelchat dem Agenten nahe.

## Stolperfallen
- **Prompt Coach kennt Ihre Daten nicht.** Er sieht weder Datei noch Modell und erfindet plausible Spaltennamen
  („Umsatz“, „Kosten“). Echte Namen in den Rückfragen nennen und im Ergebnis nachprüfen.
- **Besser formuliert ≠ fachlich richtig.** Prompt Coach prüft keine Fakten und keine Rechenlogik. Ob „Abweichung in
  Prozent“ auf Plan oder Vorjahr bezogen ist, müssen Sie festlegen.
- **Er führt nichts aus.** Der verbesserte Prompt gehört anschließend in den Einzelchat, in Analyst oder nach Excel.
- **Länger ist nicht besser.** Coaches blähen Prompts gern auf. Zehn klare Zeilen schlagen eine Seite.
- **Anderes Schema.** Prompt Coach gliedert häufig nach Ziel, Kontext, Quelle und Erwartung. Das deckt Aufgabe,
  Kontext und Ausgabeformat ab – Regeln und Rückfrage-Klausel fehlen dann oft. Deshalb Schritt 3.
- **Falsches Fenster.** Nach dem Öffnen des Agenten antwortet er weiter. Für Fenster B wirklich einen neuen Chat
  ohne Agent beginnen, sonst vergleichen Sie Prompt Coach mit sich selbst.

Mehr dazu: [00 · Prompting-Grundregeln](../00_Prompting-Grundregeln.md) · [M3-01 Werkzeugwahl](M3-01_Chat-Notizbuch-oder-Agent.md) · [Einordnung zu Modul 3](../../uebungen/Modul3_Einordnung.md)
