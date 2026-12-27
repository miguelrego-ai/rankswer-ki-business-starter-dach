# DSGVO-Ampel – Kurzreferenz für KMU-Teams im DACH-Raum

> Kostenloses Praxis-Starter-Kit aus dem **Rankswer KI-Business-Universum (Edition 2027)**.
> Vor jeder Eingabe in Claude AI, Claude Cowork oder Claude Code kurz prüfen. *Allgemeine Praxishilfe, keine Rechtsberatung.*

## Die drei Stufen

| Stufe | Regel | Beispiele |
|---|---|---|
| 🟢 **Grün** | Direkt nutzbar | Öffentliche Websites, Gesetzestexte, Fachartikel · eigene Marketing-Texte, Produktideen, Social-Posts · vollständig anonymisierte oder fiktive Daten · eigener Code ohne Zugangsdaten |
| 🟡 **Gelb** | Erst anonymisieren, Konto-Einstellungen prüfen | Kunden-E-Mails und Angebote mit Namen · Meeting-Notizen · Verträge · interne Umsatz- oder CRM-Exporte |
| 🔴 **Rot** | Nicht in normale Prompts eingeben | Gesundheits- und Patientendaten, andere besondere Datenkategorien (Art. 9 DSGVO) · Mandantengeheimnisse (z. B. Anwälte, Steuerberater, Ärzte) · Passwörter, API-Keys, Konto-, Karten-, Ausweisdaten · Personalakten, Abmahnungen, Bewerbungen mit Klarnamen |

## 5 Regeln für den Alltag
1. **Höchste Stufe zählt:** Ein roter Inhalt macht den ganzen Text rot.
2. **Anonymisieren bei Gelb:** Namen → `[PERSON_1]`, Firmen → `[FIRMA_A]`, E-Mail → `[EMAIL_1]`, Telefon → `[TEL_1]`, IBAN → `[IBAN_1]`. Gleiche Angaben immer mit gleichem Platzhalter.
3. **Datensparsamkeit:** Nur eingeben, was für die Aufgabe wirklich nötig ist.
4. **Indirekte Rückschlüsse beachten:** Seltene Berufsbezeichnung + kleiner Ort kann eine Person erkennbar machen.
5. **Im Zweifel fragen:** Datenschutzbeauftragte oder verantwortliche Person im Team einbeziehen.

## Einmalige Konto- und Team-Hygiene
- [ ] Trainingsdaten-Nutzung in den Konto-Einstellungen geprüft
- [ ] Für gewerbliche Nutzung: Auftragsverarbeitungsvertrag (AVV/DPA) geklärt und abgelegt
- [ ] Verzeichnis von Verarbeitungstätigkeiten um den KI-Einsatz ergänzt
- [ ] Diese Ampel im Team geteilt (ausgedruckt oder im Intranet)
- [ ] Zugriffe angebundener Werkzeuge auf das Nötigste beschränkt

## Automatisch prüfen
Nutze den kostenlosen Praxis-Skill [`02-dsgvo-ampel-check`](../skills/02-dsgvo-ampel-check/SKILL.md): Er stuft Eingaben ein und erstellt bei Gelb direkt eine anonymisierte Fassung.

---

**Mehr Datenschutz-Praxis für ganze Arbeitsabläufe und sensible Branchen:** vollständiger 30er Skill-Vault und 12 Branchen-Mini-E-Books im Vollsystem ➜ [https://ki-business-universum.apps.grok.bot](https://ki-business-universum.apps.grok.bot)

*Rankswer KI-Business-Universum (Edition 2027) · Miguel Rego / Rankswer LLC · Unabhängiges Angebot, keine Verbindung zu Anthropic. Claude, Claude AI, Claude Cowork und Claude Code sind Marken von Anthropic PBC.*
