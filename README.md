## Daniel Hütte

**Spezialist für KI-Lösungen & Prozessautomatisierung**

Ich entwickle KI-Lösungen mit Schwerpunkt Prozessautomatisierung in n8n und Make, ergänzt durch KI-Agenten auf Basis großer Sprachmodelle, entwickelt in Python und TypeScript. Mein Referenzprojekt ist eine selbst konzipierte Unternehmenssoftware, die Kundenverwaltung und Rechnungsstellung durchgehend automatisiert. Anwendungen betreibe ich auf meinem eigenen Server, abgesichert durch automatische Tests. Die Abläufe, die ich heute automatisiere, kenne ich aus meiner früheren Arbeit in Einkauf und Personalplanung aus erster Hand.

[Vorstellungsseite mit allen KI-Anwendungen](https://daniel-huette.repocity.io) · [LinkedIn](https://www.linkedin.com/in/danielhuette/) · [RepoCity](https://repocity.io)

---

### KI-Projekte

Jede Zahl ist gemessen; Messdaten und Rohantworten liegen im jeweiligen Repository.

**[Digitalisierungstool: KI-Belegerfassung mit Scanner-App](https://github.com/DanielHuette/Digitalisierungstool-KI-Belegerfassung-mit-Scanner-App)** · [Projektseite](https://belegerfassung.repocity.io) · [Live-Demo](https://daniel-huette.repocity.io/belegerfassung/) · [Scanner-App für Android](https://daniel-huette.repocity.io/belegerfassung/ki-belegerfassung-scanner.apk)

Ein eingescannter Papierstapel wird in einzelne Dokumente getrennt, jedes Dokument dem richtigen Kunden zugeordnet und per n8n in der Kundenverwaltung abgelegt. Rechnungen werden nur gebucht, wenn Summen, Steuersatz und Pflichtangaben stimmen; eine Datenbank verhindert Doppelbuchungen.

- Stapel (12 Stapel, 302 Seiten, 240 Dokumente): 100 % richtig getrennt, 232 von 240 Dokumenten exakt richtig erledigt (96,7 %), 0 falsch abgelegt, 0 falsch gebucht, 0,64 $ je 100 Seiten. Jeder Fehler ist eine unnötige Prüfung, nie eine falsche Buchung.
- Die günstigere Stufenlösung (Haiku, bei Unsicherheit Sonnet) kostet 0,40 $ je 100 Seiten, buchte aber eine fehlerhafte Rechnung und wurde deshalb verworfen.
- Einzelne Rechnungen (100 Dokumente): 0 fehlerhafte Rechnungen gebucht, 1,31 $ je 1.000 Dokumente; mehr als 20 Modelle und Modellkombinationen verglichen.

**[Antragshelfer mit Kostenwächter](https://github.com/DanielHuette/Antragshelfer-mit-Kostenwaechter)** · [Projektseite](https://antragshelfer.repocity.io) · [Live-Demo](https://daniel-huette.repocity.io/antragshelfer/)

Beantwortet Fragen zum Grundsicherungsgeld in sechs Sprachen, ausschließlich aus Sozialgesetzbuch II und amtlichen Merkblättern, mit geprüften Quellenzitaten, und hilft beim Ausfüllen der Anträge.

- 101 Prüffragen: 98,7 % richtig, 100 % richtige Quelle, 0 erfundene Antworten, 100 % der Fragen erkannt, die die Quellen nicht beantworten, 11,25 $ je 1.000 Fragen, 51 % günstiger als Claude Sonnet allein. 18 Modelle und Modellkombinationen verglichen.
- Kostenwächter (156 Fragen, mit Umformulierungen in sechs Sprachen): gleiche Qualität mit und ohne Antwortspeicher (97,7 % richtig, 0 erfunden), Kosten von 10,82 $ auf 6,86 $ je 1.000 Fragen gesenkt (37 % weniger). Keine von 8 fast gleich klingenden Fragen mit anderem Inhalt bekam eine gespeicherte Antwort.

**[AI Act Compliance Helper](https://github.com/DanielHuette/ai-act-compliance-helper)** · [Projektseite](https://ai-act.repocity.io) · [Live-Demo](https://daniel-huette.repocity.io/ai-act/)

Stuft ein KI-System über eine Fragefolge nach der KI-Verordnung (EU) 2024/1689 ein und nennt die genaue Rechtsgrundlage.

- 207 von 217 amtlichen Beispielen der EU-Kommission richtig eingestuft (207 von 210 ohne Beispiele, die keinen Einsatzbereich nennen), im Schnitt 5,3 Schritte je Fall, 679 automatische Tests.

**Fortgeschrittenes Projekt: KI-Sekretärin Mia mit [Enterprise Knowledge Guard](https://github.com/DanielHuette/enterprise-knowledge-guard)** · [Mia ausprobieren](https://daniel-huette.repocity.io) · [Live-Demo Knowledge Guard](https://knowledge-guard.repocity.io/app/)

Ein Frage-und-Antwort-System auf Firmenunterlagen, bei dem die Zugriffsrechte in der Datenbank liegen und nicht in der Anweisung an das Sprachmodell. Die KI-Sekretärin Mia nutzt es: Man wählt eine von fünf Personen einer Beispielfirma, und Mia antwortet nur mit dem, was diese Person sehen darf. Praktikant und Geschäftsführer stellen dieselbe Frage und bekommen verschiedene Antworten, weil gesperrte Daten die Datenbank nie verlassen.

- 149 automatische Tests, darunter 7 Angriffsfragen mit je 5 Nutzerrollen: kein gesperrter Abschnitt kommt durch. Suche über 50.015 Abschnitte mit Index 104- bis 121-mal schneller bei 96 bis 99 % Trefferquote.

**[Chatbot-Sammlung](https://github.com/DanielHuette/Chatbot-Sammlung)** · [Schraubi ausprobieren](https://schraubi.repocity.io) · [YouTube Analyzer](https://youtube-analyzer.repocity.io)

- **Schraubi**, Autoteile-Berater: findet das passende Teil in 93,2 % der Fälle statt 50,7 % mit reiner Vektorsuche; ein falsches Teil an erster Stelle nur noch in 1,9 % statt 49,3 % der Fälle. 154 automatische Tests.
- **Multilingual YouTube Analyzer**, Abschlussprojekt des AI Engineering Bootcamps bei Ironhack: beantwortet gesprochene oder getippte Fragen zu einem YouTube-Video in der Sprache der Frage, mit Zeitmarken ins Video. Abruf aus dem Video hebt die Trefferquote von 70 und 80 % auf 100 %, 37 von 37 Antworten vollständig belegt, 7 Messreihen.

---

### RepoCity

**[RepoCity](https://daniel-huette.repocity.io/projekte/repocity/)**: KI-gestützte, automatisierte Unternehmenssoftware mit der Steuerungszentrale RepoCity Zentrale, Kundenverwaltung, Rechnungen, Marketing, der KI-Sekretärin Mia und dem [RadarAuditor](https://radarauditor.repocity.io) (Sichtbarkeitsprüfung für örtliche Betriebe bei Google und KI-Assistenten, 70 Prüfungen in 6 Bereichen).

**[Automatisierungsbeispiele](https://automatisierung.repocity.io)** · [Repository](https://github.com/DanielHuette/Automatisierungsbeispiele)

12 n8n-Abläufe aus dem Betrieb von RepoCity, 35 n8n-Demos mit Erklärfilm, 7 Make-Szenarien mit Erklärfilm und der KI-Agent Rivet (Kurs „Introduction to Agents“ der n8n Academy). Zu jedem Ablauf gibt es Ablaufbild und Ablaufdatei.

---

### Apps

**[App-Sammlung](https://github.com/DanielHuette/App-Sammlung)**

| App | Wofür |
|---|---|
| [KI-Stammtisch Münster](https://stammtisch.repocity.io) | App für den KI-Stammtisch |
| [Flirttrainer](https://flirttrainer.repocity.io) | Übungs-App für Handy und Rechner |
| [RepoCity Scan](https://scannerapp.repocity.io) | Scanner-App für Belege und Dokumente, als PDF verschicken |

---

### Webseiten

[repocity.io](https://repocity.io) · [daniel-huette.repocity.io](https://daniel-huette.repocity.io) · [automatisierung.repocity.io](https://automatisierung.repocity.io) · [scannerapp.repocity.io](https://scannerapp.repocity.io) · [stammtisch.repocity.io](https://stammtisch.repocity.io) · [flirttrainer.repocity.io](https://flirttrainer.repocity.io) · [schraubi.repocity.io](https://schraubi.repocity.io) · [youtube-analyzer.repocity.io](https://youtube-analyzer.repocity.io) · [knowledge-guard.repocity.io](https://knowledge-guard.repocity.io) · [radarauditor.repocity.io](https://radarauditor.repocity.io) · [belegerfassung.repocity.io](https://belegerfassung.repocity.io) · [antragshelfer.repocity.io](https://antragshelfer.repocity.io) · [ai-act.repocity.io](https://ai-act.repocity.io)

Live-Demos: [KI-Belegerfassung](https://daniel-huette.repocity.io/belegerfassung/) · [Antragshelfer](https://daniel-huette.repocity.io/antragshelfer/) · [AI Act Compliance Helper](https://daniel-huette.repocity.io/ai-act/) · [Enterprise Knowledge Guard](https://knowledge-guard.repocity.io/app/) · [Schraubi](https://schraubi.repocity.io) · [Flirttrainer](https://flirttrainer.repocity.io)

---

### Kleine Gadgets

[Trinkspiele mit Android-App](https://trinkspiele-de.repocity.io) · [Rechtschreibprüfung und Textkorrektur](https://rechtschreibpruefung-und-textkorrektur.repocity.io)

| Deutsch | Englisch |
|---|---|
| [Rechner](https://rechenhelfer-de.repocity.io) | [Calculators](https://rechenhelfer-en.repocity.io) |
| [Kosten- und Kreditrechner](https://kostenrechner-de.repocity.io) | [Loan and cost calculators](https://kostenrechner-en.repocity.io) |
| [Küche und Backen](https://kueche-und-backen-de.repocity.io) | [Baking converter](https://kueche-und-backen-en.repocity.io) |
| [Urlaub und Datum](https://urlaubsgadgets-de.repocity.io) | [Date calculator](https://urlaubsgadgets-en.repocity.io) |
| [Zufall und Ausgehen](https://ausgehen-de.repocity.io) | [Random and going out](https://ausgehen-en.repocity.io) |
| [Bildwerkzeuge](https://bildwerkzeuge-de.repocity.io) | [Image tools](https://bildwerkzeuge-en.repocity.io) |
| [PDF-Werkzeuge](https://pdf-werkzeuge-de.repocity.io) | [PDF tools](https://pdf-werkzeuge-en.repocity.io) |
| [QR-Code-Generator](https://qr-code-generator-de.repocity.io) | [QR code generator](https://qr-code-generator-en.repocity.io) |
| [Passwort-Generator](https://passwort-generator-de.repocity.io) | [Password generator](https://passwort-generator-en.repocity.io) |
