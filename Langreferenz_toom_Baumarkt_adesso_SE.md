# Langreferenz – Los 3: Conversational AI
## Projekt „Service Companion" – toom Baumarkt GmbH

---

## 1. Allgemeine Projektinformationen

| Feld | Angabe |
|---|---|
| **Projekttitel** | Service Companion |
| **Bieter** | adesso SE |
| **Beratungsschwerpunkt** | Conversational AI |
| **Bewertungsrelevant** | Ja |
| **Auftraggeber** | toom Baumarkt GmbH |
| **Auftragnehmer** | adesso SE |
| **Projektbeginn** | Juli 2021 |
| **Produktivgang** | Mitte 2022 |
| **Projektende** | Laufende Weiterentwicklung bis heute |
| **Personentage (Anteil Bieter)** | ca. 1.000 Personentage |

---

## 2. Ansprechpartner

### Auftraggeber
- **Name:** Janina Laermanns
- **E-Mail:** janina.laermanns@rewe-group.com
- **Telefon:** +49 151 55181459
- **Projektrolle:** Projektleitung (toom)

### Auftragnehmer
- **Name:** Gabriela Niezgodzka
- **E-Mail:** gabriela.niezgodzka@adesso.de
- **Telefon:** +49 152 38857519
- **Projektrolle:** Projektleitung (adesso)

---

## 3. Projektgegenstand und Zielsetzung

Das Projekt „Service Companion" umfasste die Entwicklung und Implementierung innovativer Kommunikationssysteme für die toom Baumarkt GmbH mit dem Ziel, Kundenanfragen in natürlicher Sprache automatisiert und effizient zu bearbeiten. Im Kern standen drei zentrale Technologiekomponenten:

### 3.1 Chatbot
Der Chatbot von toom Baumarkt GmbH automatisiert die Erstbeantwortung von Kundenanfragen im Online-Kanal. Einfache und wiederkehrende Anfragen werden vollständig autonom beantwortet. Komplexere Anliegen werden gezielt an den passenden Kundenservice weitergeleitet – entweder über LiveChat, durch Ticket-Anlage im CRM-System oder auf anderem geeignetem Servicekanal.

### 3.2 Voicebot
Der Voicebot unterstützt sowohl Marktmitarbeiter als auch Endkunden:
- **Interne Nutzung:** Marktmitarbeiter erhalten über den Voicebot schnellen Zugriff auf umfangreiche Datenbankbestände und können damit Kundenanfragen vor Ort effizient beantworten – auch ohne direkten Zugriff auf Backend-Systeme.
- **Externe Nutzung:** Kundenseitig erreichbare Telefonbots befinden sich im Rollout und ermöglichen eine vollautomatisierte telefonische Erstbetreuung.

### 3.3 ac3 – adesso cognitive communication center
Die ac3-Plattform klassifiziert eingehendes Kundenfeedback mithilfe von Natural Language Processing (NLP) und Large Language Models (LLM). Auf Basis der Klassifikation generiert das System automatisch Antworten oder legt Tickets für eine personalisierte manuelle Nachbearbeitung an.

---

## 4. Ausführliche Projektbeschreibung

### 4.1 Steuerung des Gesprächsflusses
Der Chatbot steuert die Kundenkommunikation auf der Website von toom Baumarkt GmbH vollständig. Einfache Anfragen werden autonom und fallabschließend beantwortet; komplexere Fälle werden an den jeweils geeigneten Servicekanal weitergeleitet. Die Gesprächsführung orientiert sich dabei an der Benutzerabsicht und dem jeweiligen Kontext der Anfrage.

### 4.2 Erkennung der Benutzerabsicht (Intent Recognition)
Durch den kombinierten Einsatz von Natural Language Processing (IBM WatsonX Assistant) für gesteuerte Dialoge und großen Sprachmodellen (LLM) von OpenAI über Azure erkennt das System die Intentionen der Nutzer präzise und reagiert situationsgerecht. Die hybride Architektur aus regelbasierter Dialogsteuerung und generativer KI gewährleistet sowohl Kontrolle als auch Flexibilität.

### 4.3 Wissensmanagement
Das System integriert Backend- und Drittsysteme, um ein umfassendes und stets aktuelles Wissensmanagement zu ermöglichen. Neben der automatisierten Datenbeschaffung aus angebundenen Systemen können Inhalte durch autorisierte Redakteure manuell gepflegt und aktualisiert werden. Dies stellt die Qualität und Aktualität der Antworten sicher.

### 4.4 Training und kontinuierliche Optimierung
Das System unterliegt einem strukturierten Trainings- und Optimierungsprozess. Mittels der **adesso Chatbot Workbench** ist das Training intuitiv gestaltbar: Dialogverläufe werden analysiert, Verbesserungspotenziale identifiziert und in iterativen Zyklen umgesetzt. Dieser kontinuierliche Verbesserungsprozess steigert Effizienz und Präzision des Systems laufend.

### 4.5 Einsatz von LLM und Machine-Learning-Technologien
- **IBM WatsonX Assistant**: Primäre Plattform für gesteuerte Dialoge und NLP-Verarbeitung
- **OpenAI (Azure)**: Large Language Models für Klassifikation und automatische Beantwortung einfacher Kundenanfragen
- **NLP-basierte Klassifikation**: Kundenfeedback-Verarbeitung über ac3

---

## 5. Projektergebnisse und Nutzen

Der Einsatz des integrierten Chatbot- und Voicebot-Systems erzielte folgende Hauptwirkungen:

- **Steigerung der Kundenzufriedenheit** durch schnelle, präzise und rund um die Uhr verfügbare Beantwortung von Anfragen
- **Entlastung des Kundendienstteams** durch vollautomatisierte Bearbeitung von Routineanfragen
- **Effizienzsteigerung** durch intelligente Weiterleitung und Priorisierung von Kundenanliegen
- **Optimierter Gesamtbetrieb** durch nahtlose Integration in bestehende CRM- und Backend-Systeme
- **Skalierbarkeit** durch eine modulare, cloud-basierte Architektur

---

## 6. Projektorganisation und Rollen

Im Projekt waren folgende Rollen besetzt:

| Rolle | Beschreibung |
|---|---|
| **Projektleitung** | Je ein Projektleiter auf Seiten von toom und adesso |
| **Frontend-Entwickler** | Implementierung der Benutzeroberflächen und Web-Integration |
| **Backend-Entwickler** | Anbindung von Systemen, API-Integration, Datenbankanbindung |
| **Requirements Engineer** | Anforderungserhebung und -management |
| **UX/UI Designer** | Gestaltung der Conversational Interfaces und User Journeys |
| **KI-Berater / Conversational Design Consultant** | Dialog-Design, Intent-Modellierung, NLP-Training |

### Beteiligte Organisationen
- adesso SE (Auftragnehmer, Leistungserbringer)

---

## 7. Technologie-Stack

| Komponente | Technologie / Plattform |
|---|---|
| NLP & Dialogsteuerung | IBM WatsonX Assistant |
| Large Language Model | OpenAI GPT via Azure |
| Feedback-Klassifikation | adesso ac3 (NLP + LLM) |
| Bot-Training & -Management | adesso Chatbot Workbench |
| CRM-Integration | Ticket-Anlage im bestehenden CRM-System |
| Voicebot-Infrastruktur | Telefonbot-Plattform (im Rollout) |

---

## 8. Weiterführende Informationen / Referenzbelege

- Referenzseite adesso: https://www.adesso.de/de/branchen/handel/referenzen/referenz-toom.jsp
- IBM Newsroom: https://de.newsroom.ibm.com/chatbot-toom

---

## 9. Erklärung

Die vorstehenden Angaben sind vollständig und wahrheitsgemäß. Das beschriebene Projekt entspricht den Anforderungen des Beratungsschwerpunkts **Conversational AI** gemäß Ausschreibung Los 3 (ITSV2023/AI-Dienstleistungen).

---

*Erstellt im Rahmen der Ausschreibung ITSV2023/AI-Dienstleistungen – Los 3*
*Bieter: adesso SE*
