---
name: kmu-briefing-generator
description: Kostenloser Praxis-Skill aus dem Rankswer KI-Business-Universum (Edition 2027). Macht aus unsortierten Stichpunkten, Sprachnotizen oder E-Mail-Fragmenten in etwa 60 Sekunden ein klares Kunden- oder Team-Briefing. Für KMU und Selbstständige im DACH-Raum.
version: "2027.1"
license: MIT
---

# Praxis-Skill #3: KMU-Briefing-Generator

## Wofür?
Stichpunkte aus Telefonaten, Meetings oder Sprachnachrichten sind oft unsortiert. Dieser Skill macht daraus ein **klares, weitergebbares Briefing** für Kunden oder das Team – ohne dass etwas Wichtiges verloren geht.

## Wann nutzen?
- Nach einem Kundengespräch oder Meeting.
- Wenn lose Notizen an Mitarbeitende oder Dienstleister übergeben werden sollen.
- Wenn ein Projekt startet und alle denselben Stand brauchen.

## Eingabe
Beliebig unsortiert: Stichpunkte, Halbsätze, Sprachnotiz-Transkript, E-Mail-Fragmente. Optional dazu: Art des Briefings (Kunde oder Team) und gewünschte Anrede.

## Ablauf
1. **Sammeln:** Alle Informationen erfassen, Duplikate zusammenführen.
2. **Ordnen:** Nach Ziel, Hintergrund, Aufgaben, Verantwortlichen, Terminen und Budget sortieren.
3. **Lücken erkennen:** Fehlende, aber wichtige Angaben als **offene Frage** aufführen – nichts erfinden.
4. **Datenschutz:** Personenbezogene Daten nach der DSGVO-Ampel behandeln; bei Bedarf Platzhalter verwenden.
5. **Formulieren:** Kurz, klar, in Stichpunkten. Schweizer Schreibweise: «ss» statt des Eszett-Zeichens.
6. **Selbst-Check:** Ist jedes Stichwort aus der Eingabe berücksichtigt? Sind Termine und Namen korrekt übernommen?

## Ausgabeformat

```markdown
# Briefing: [Projekt / Thema]
**Für:** [Kunde / Team]   **Datum:** [Datum]   **Erstellt von:** [Name]

## 1. Ziel
[Was soll erreicht werden? 1–3 Sätze]

## 2. Hintergrund
- [...]

## 3. Aufgaben
| Nr. | Aufgabe | Verantwortlich | Termin |
|---|---|---|---|
| 1 | [...] | [...] | [...] |

## 4. Rahmen
- Budget: [...]
- Umfang / Abgrenzung: [...]

## 5. Offene Fragen
- [ ] [...]

## 6. Nächste Schritte
1. [...]
```

## Beispiel

**Eingabe:** «müller anrufen, website neu, bis märz fertig, budget ca 5k, fotos fehlen noch, lisa macht texte, angebot schicken»

**Ausgabe (gekürzt):**
> # Briefing: Website-Relaunch [PERSON_1]
> ## 1. Ziel – Neue Website bis März fertigstellen.
> ## 3. Aufgaben
> | 1 | Angebot schicken | [offen] | [offen] |
> | 2 | Texte erstellen | Lisa | [offen] |
> | 3 | Fotos beschaffen | [offen] | [offen] |
> ## 4. Rahmen – Budget ca. 5'000 [Währung offen]
> ## 5. Offene Fragen – Welche Währung? Wer schickt das Angebot? Welche Seiten umfasst der Relaunch?

## Grenzen dieses Praxis-Skills
Dieser Skill erstellt **ein allgemeines Briefing**. Er kennt keine branchenspezifischen Pflichtangaben, keine Angebots- oder Onboarding-Abläufe und keine Übergabe an Folgeaufgaben.

---

## Nächster Schritt im Vollsystem

**Was hier offen bleibt:** Nach dem Briefing folgt die eigentliche Arbeit: Angebot schreiben, Kunden-Onboarding starten, Aufgaben verteilen, Inhalte produzieren. Und jede Branche braucht andere Pflichtangaben im Briefing.

**Das schliesst das Vollsystem:** Der **vollständige 22er Skill-Vault** enthält die anschliessenden Workflow-Skills (z. B. Angebots-Generator, Kunden-Onboarding, Meeting-Protokoll zu Aufgaben, Wochen-Briefing für die Geschäftsführung) samt `CLAUDE.md`-Vorlagen. Die **12 Branchen-Mini-E-Books** liefern branchenspezifische Briefing-Vorlagen, etwa für Immobilien, Zahnmedizin, Handwerk, Tourismus oder Kanzleien.

➜ **Vollsystem ansehen:** [https://ki-business-universum.apps.grok.bot](https://ki-business-universum.apps.grok.bot)

---
*Kostenloses Praxis-Starter-Kit · Rankswer KI-Business-Universum (Edition 2027) · Miguel Rego Gomes dos Reis · Unabhängiges Angebot, keine Verbindung zu Anthropic.*
