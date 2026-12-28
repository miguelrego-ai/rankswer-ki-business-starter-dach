# Rankswer KI-Business-Universum (Edition 2027) – Kostenloses Starter-Repo

**Das offizielle kostenlose Praxis-Starter-Kit des Rankswer KI-Business-Universums (Edition 2027).**
Praxissystem für **Claude AI, Claude Cowork & Claude Code** für KMU, Selbstständige und Teams im DACH-Raum – ohne Programmieren.

> 3 kostenlose Praxis-Skills · 1 sofort nutzbare `CLAUDE.md`-Vorlage · 1 DSGVO-Ampel-Kurzreferenz

[![Lizenz: MIT](https://img.shields.io/badge/Lizenz-MIT-blue.svg)](LICENSE)
[![Sprache: Deutsch](https://img.shields.io/badge/Sprache-Deutsch%20(DACH)-red.svg)](#)
[![Vollsystem](https://img.shields.io/badge/Vollsystem-ki--business--universum.apps.grok.bot-black.svg)](https://ki-business-universum.apps.grok.bot)

---

## Was ist dieses Repo?

Ein kostenloser Einstieg in die Arbeit mit Claude AI, Claude Cowork und Claude Code im deutschsprachigen Business-Alltag. Du bekommst drei sofort einsetzbare Skills und eine Start-Vorlage, mit der deine Ergebnisse klarer, sicherer und brauchbarer werden.

Dieses **kostenlose Praxis-Starter-Kit** zeigt dir die Arbeitsweise des vollständigen Praxis-Systems: drei sofort einsetzbare Praxis-Skills, mit denen du noch heute bessere, sicherere Ergebnisse erzielst.

---

## Inhalt

| Datei | Was du bekommst |
|---|---|
| [`templates/CLAUDE.md`](templates/CLAUDE.md) | Starter-Vorlage für deutschsprachige KMU & Selbstständige: Ziel-Definition, Selbst-Check-Regel, de-CH/de-DE-Stilregeln, DSGVO-Leitplanken |
| [`skills/01-ziel-und-selbst-check/SKILL.md`](skills/01-ziel-und-selbst-check/SKILL.md) | **Praxis-Skill #1:** Aufgaben erst mit klarem Ziel bearbeiten und vor der Abgabe selbst prüfen |
| [`skills/02-dsgvo-ampel-check/SKILL.md`](skills/02-dsgvo-ampel-check/SKILL.md) | **Praxis-Skill #2:** Daten vor der Eingabe nach Grün / Gelb / Rot einstufen und anonymisieren |
| [`skills/03-kmu-briefing-generator/SKILL.md`](skills/03-kmu-briefing-generator/SKILL.md) | **Praxis-Skill #3:** Aus unsortierten Stichpunkten in 60 Sekunden ein klares Kunden- oder Team-Briefing |
| [`docs/DSGVO-AMPEL-KURZREFERENZ.md`](docs/DSGVO-AMPEL-KURZREFERENZ.md) | 1-Seiten-Übersicht für KMU-Teams im DACH-Raum |
| [`LICENSE`](LICENSE) | MIT-Lizenz |

---

## Quickstart (ca. 5 Minuten)

### 1. Repo holen

```bash
git clone https://github.com/miguelrego-ai/rankswer-ki-business-starter-dach.git
cd rankswer-ki-business-starter-dach
```

Oder oben rechts auf **Code → Download ZIP** klicken.

### 2. `CLAUDE.md` einrichten

Kopiere die Vorlage in den Ordner deines Projekts bzw. Arbeitsbereichs und fülle die Platzhalter in eckigen Klammern aus:

```bash
cp templates/CLAUDE.md ./CLAUDE.md
```

- **Claude Code:** `CLAUDE.md` im Projektordner wird beim Start automatisch gelesen.
- **Claude AI / Claude Cowork (Projekte):** Inhalt der `CLAUDE.md` als Projektanweisung bzw. Wissensdatei im Projekt hinterlegen.

### 3. Die 3 Praxis-Skills installieren

```bash
mkdir -p .claude/skills
cp -r skills/01-ziel-und-selbst-check skills/02-dsgvo-ampel-check skills/03-kmu-briefing-generator .claude/skills/
```

Alternativ lädst du die `SKILL.md`-Dateien in Claude als Skill hoch bzw. fügst ihren Inhalt als Anweisung in den Chat ein.

### 4. Ausprobieren

```text
Nutze den Skill "kmu-briefing-generator" für diese Stichpunkte:
[deine Notizen einfügen]
```

```text
Prüfe mit dem Skill "dsgvo-ampel-check", ob ich diesen Text eingeben darf:
[Text einfügen]
```

### 5. DSGVO-Ampel im Team teilen

Drucke [`docs/DSGVO-AMPEL-KURZREFERENZ.md`](docs/DSGVO-AMPEL-KURZREFERENZ.md) aus oder lege sie im Intranet ab, damit alle im Team vor der Eingabe dieselben Regeln anwenden.

---

## Die 3 kostenlosen Praxis-Skills im Überblick

### #1 – Ziel & Selbst-Check
Claude formuliert vor der Arbeit ein klares Ziel mit Abnahmekriterien und prüft das Ergebnis vor der Abgabe selbst dagegen. Weniger Nacharbeit, weniger Raten.

### #2 – DSGVO-Ampel-Check
Vor jeder Eingabe werden Daten nach **Grün** (nutzbar), **Gelb** (erst anonymisieren) und **Rot** (nicht eingeben) eingestuft. Bei Gelb liefert der Skill direkt eine anonymisierte Fassung.

### #3 – KMU-Briefing-Generator
Aus losen Stichpunkten, Sprachnotizen oder E-Mail-Fragmenten entsteht ein strukturiertes Briefing mit Ziel, Zielgruppe, Aufgaben, Verantwortlichen, Terminen und offenen Fragen.

Jeder Skill liefert sofort echten Nutzen – und zeigt am Ende, welcher Teil der Arbeit erst im Vollsystem abgedeckt ist.

---

## DSGVO-Ampel – Kurzüberblick

| Stufe | Bedeutung | Beispiele |
|---|---|---|
| 🟢 **Grün** | Direkt nutzbar | Öffentliche Informationen, eigene Marketing-Texte, vollständig anonymisierte Daten |
| 🟡 **Gelb** | Nur anonymisiert bzw. im passenden Business-Tarif | Kunden-E-Mails, Angebote, Meeting-Notizen mit Namen, interne Exporte |
| 🔴 **Rot** | Nicht in normale Prompts eingeben | Gesundheitsdaten, Mandantengeheimnisse, Passwörter, API-Keys, Personalakten |

Details: [`docs/DSGVO-AMPEL-KURZREFERENZ.md`](docs/DSGVO-AMPEL-KURZREFERENZ.md). *Keine Rechtsberatung.*

---

## Vom kostenlosen Starter zum Vollsystem

Diese 3 Skills sind der Anfang. Das vollständige **Rankswer KI-Business-Universum (Edition 2027)** schliesst die Lücken, die der Starter offen lässt:

| Baustein des Vollsystems | Was er ergänzt |
|---|---|
| **125-Seiten-E-Book** | Das komplette Praxis-Handbuch: Arbeitsweise, Workflows und Qualitätsregeln von Grund auf |
| **36-Folien-B2B-Seminar** | 2-Tage-Seminar für Teams und Unternehmen, inkl. Trainer-Leitfaden und Arbeitsbuch |
| **12 Branchen-Mini-E-Books** | Fertige Anwendungsfälle je Branche, z. B. Zahnmedizin, Immobilien, E-Commerce, Tourismus, Kanzleien, Handwerk |
| **Vollständiger 22er Skill-Vault** | 22 wiederverwendbare Business-Skills, `CLAUDE.md`-Vorlagen je Rolle, MCP-Setups und Checklisten |
| **Udemy-Kursstruktur** | Schritt-für-Schritt-Lernpfad vom Einstieg bis zur Automatisierung |

### ➜ Jetzt das Vollsystem ansehen: **[https://ki-business-universum.apps.grok.bot](https://ki-business-universum.apps.grok.bot)**

**Kostenlos vorab:** Die **5 Motion-Reels** zum Rankswer KI-Business-Universum (Edition 2027) findest du ebenfalls über die Landingpage und die Social-Media-Kanäle von Rankswer.

Mehr über Rankswer: [https://rankswer.com/de/](https://rankswer.com/de/)

---

## Autor

**Miguel Rego Gomes dos Reis**
GitHub: [github.com/miguelrego-ai/rankswer-ki-business-starter-dach](https://github.com/miguelrego-ai/rankswer-ki-business-starter-dach)  
[ki-business-universum.apps.grok.bot](https://ki-business-universum.apps.grok.bot) · [rankswer.com/de](https://rankswer.com/de/)

## Lizenz

MIT-Lizenz – siehe [`LICENSE`](LICENSE). Die Lizenz gilt für die Dateien in diesem Starter-Repo, nicht für die Inhalte des kostenpflichtigen Vollsystems.

## Unabhängigkeitshinweis

> Rankswer KI-Business-Universum ist ein unabhängiges Bildungs- und Beratungsangebot von Miguel Rego / Rankswer. Es steht in keiner Verbindung zu Anthropic PBC und wird von Anthropic weder erstellt, gesponsert, autorisiert noch unterstützt. Claude, Claude AI, Claude Cowork, Claude Code und Anthropic sind Marken von Anthropic PBC. Die Nennung erfolgt ausschliesslich zur Beschreibung der behandelten Werkzeuge.
>
> **KI-Transparenzhinweis (EU AI Act, Art. 50):** Teile der Texte, Grafiken, Audios oder Videos dieses Angebots wurden mit Unterstützung von KI-Systemen erstellt und durch Miguel Rego Gomes dos Reis redaktionell geprüft, bearbeitet und freigegeben.

Die Hinweise zur DSGVO in diesem Repo sind allgemeine Praxistipps und ersetzen keine Rechtsberatung.

## Impressum

Angaben gemäß § 5 DDG

Miguel Rego Gomes dos Reis
Raabestraße 38a
45525 Hattingen
Deutschland

**Kontakt**
E-Mail: miguelregoseo@mailfence.com
Telefon: +49 171 519 57 18

**Verantwortlich für den Inhalt nach § 18 Abs. 2 MStV**
Miguel Rego Gomes dos Reis, Anschrift wie oben

**Verbraucherstreitbeilegung**
Ich bin nicht bereit und nicht verpflichtet, an Streitbeilegungsverfahren vor einer Verbraucherschlichtungsstelle teilzunehmen.













