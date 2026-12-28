---
name: dsgvo-ampel-check
description: Kostenloser Praxis-Skill aus dem Rankswer KI-Business-Universum (Edition 2027). Stuft Texte und Daten vor der Eingabe in Claude nach Grün, Gelb oder Rot ein und erstellt bei Gelb eine anonymisierte Fassung. Für KMU-Teams im DACH-Raum.
version: "2027.1"
license: MIT
---

# Praxis-Skill #2: DSGVO-Ampel-Check

## Wofür?
Bevor Daten in Claude AI, Claude Cowork oder Claude Code eingegeben werden, soll klar sein: **Darf ich das so eingeben?** Dieser Skill stuft den Inhalt ein, erklärt die Einstufung und liefert bei Bedarf eine anonymisierte Fassung.

> Allgemeine Praxishilfe, keine Rechtsberatung.

## Wann nutzen?
- Vor dem Einfügen von E-Mails, Angeboten, Notizen, Tabellen oder Dokumenten.
- Wenn Teammitglieder unsicher sind, welche Daten sie verwenden dürfen.
- Als feste Routine am Anfang eines Arbeitsablaufs.

## Die Ampel

| Stufe | Bedeutung | Typische Inhalte |
|---|---|---|
| 🟢 **Grün** | Direkt nutzbar | Öffentliche Informationen, eigene Marketing-Texte, vollständig anonymisierte oder fiktive Daten, eigener Code ohne Zugangsdaten |
| 🟡 **Gelb** | Erst anonymisieren und Konto-Einstellungen prüfen | Kunden-E-Mails, Angebote, Meeting-Notizen mit Namen, Verträge, interne Exporte mit Kundenbezug |
| 🔴 **Rot** | Nicht in normale Prompts eingeben | Gesundheits- und Patientendaten, andere besondere Datenkategorien (Art. 9 DSGVO), Mandantengeheimnisse, Passwörter, API-Keys, Konto-, Karten- oder Ausweisdaten, Personalakten |

## Ablauf

1. **Scannen:** Suche direkte Identifikatoren (Namen, E-Mail, Telefon, Adresse, IBAN, Kundennummern, Geburtsdaten) und indirekte (seltene Berufsbezeichnung + kleiner Ort, eindeutige Projektnamen).
2. **Einstufen:** Ordne den Inhalt der höchsten zutreffenden Stufe zu. Ein einziger roter Inhalt macht den ganzen Text rot.
3. **Begründen:** Nenne in 1–2 Sätzen, warum die Stufe gilt.
4. **Handeln:**
   - Grün → «Kann so verwendet werden.»
   - Gelb → anonymisierte Fassung erstellen (siehe unten) und auf Konto-Einstellungen hinweisen (Training deaktiviert, passender Business-Tarif mit Auftragsverarbeitungsvertrag).
   - Rot → Eingabe stoppen, Inhalt nicht wiedergeben, sichere Alternative nennen (z. B. manuell schwärzen, nur abstrakte Fragestellung ohne Falldaten stellen).

## Anonymisierung bei Gelb
Ersetze identische Personen oder Angaben **konsistent** durch denselben Platzhalter:

| Inhalt | Platzhalter |
|---|---|
| Personen | `[PERSON_1]`, `[PERSON_2]` |
| Firmen | `[FIRMA_A]`, `[FIRMA_B]` |
| E-Mail / Telefon / Adresse | `[EMAIL_1]` / `[TEL_1]` / `[ADRESSE_1]` |
| IBAN, Kunden-Nr., Geburtsdatum | `[IBAN_1]`, `[ID_1]`, `[GEBURTSDATUM_1]` |
| Ort / Projekt (wenn rückverfolgbar) | `[ORT_1]`, `[PROJEKT_1]` |

## Ausgabeformat

```text
Einstufung: GRÜN / GELB / ROT
Begründung: [...]
Gefundene Datenarten: [z. B. Namen, E-Mail, Telefon]
Empfehlung: [...]

Anonymisierte Fassung (nur bei GELB):
[...]

Hinweis auf indirekte Rückschlüsse: [falls vorhanden]
```

## Beispiel

**Eingabe:** «Kunde Thomas Meier, thomas.meier@example.com, beschwert sich über die verspätete Lieferung von Auftrag 4711.»

**Ausgabe:**
> Einstufung: GELB
> Begründung: Enthält Name und E-Mail-Adresse eines Kunden.
> Gefundene Datenarten: Name, E-Mail, Auftragsnummer
> Empfehlung: Nur die anonymisierte Fassung verwenden.
>
> Anonymisierte Fassung: «Kunde [PERSON_1], [EMAIL_1], beschwert sich über die verspätete Lieferung von Auftrag [ID_1].»

## Grenzen dieses Praxis-Skills
Dieser Skill prüft **einzelne Eingaben**. Er ersetzt keine Datenschutz-Folgenabschätzung, keine Prüfung von Verträgen zur Auftragsverarbeitung und keine internen Richtlinien.

---

## Nächster Schritt im Vollsystem

**Was hier offen bleibt:** Im Alltag geht es nicht nur um einzelne Texte, sondern um ganze Abläufe: Kundenkorrespondenz beantworten, Meetings protokollieren, CRM-Exporte auswerten, Verträge vorprüfen – jeweils mit eigenen Datenschutz-Risiken und Team-Regeln.

**Das schliesst das Vollsystem:** Der **vollständige 22er Skill-Vault** enthält spezialisierte Workflow-Skills (z. B. Support-Antworten, Meeting-Protokolle, Datenanalyse, Vertrags-Vorprüfung), einen ausführlichen Daten-Anonymisierer, MCP-Setups nach dem Prinzip der Datensparsamkeit und Team-Checklisten. Die **12 Branchen-Mini-E-Books** zeigen, welche Daten in sensiblen Branchen wie Zahnmedizin, Kanzleien oder Steuerberatung besonders geschützt werden müssen.

➜ **Vollsystem ansehen:** [https://ki-business-universum.apps.grok.bot](https://ki-business-universum.apps.grok.bot)

---
*Kostenloses Praxis-Starter-Kit · Rankswer KI-Business-Universum (Edition 2027) · Miguel Rego Gomes dos Reis · Unabhängiges Angebot, keine Verbindung zu Anthropic.*
