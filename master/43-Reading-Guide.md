---
document_id: university_computer_science_de:pfad
series_id: university_computer_science_de:_index
series_part: 89
document_version: 0.1.2
created: '2026-11-12'
updated: '2026-11-27'
title: 'Lernkurs – Informatik: Lesewege und Querverweise'
author: Stephan Kühn
document_type: Begleitdokument
project_name: Learning Courses
course: informatik
language: de
group: Begleitmaterial
study_level: Hochschulstudium (Begleitmaterial)
study_role: Lesewege und Querverweise
categories:
- Bildung/Lernkurse
- Begleitmaterial/Informatik
keywords:
- Informatik
- Begleitmaterial
- Lesewege und Querverweise
website: https://monowlith.com
github: https://github.com/monowlith-com/learning-courses-university-computer-science-de
license: CC BY-NC-SA 4.0 International
---

# Lernkurs – Informatik: Lesewege und Querverweise

Der Kurs bleibt ein **Lesekurs ohne verpflichtende Aufgaben, Programmierübungen, Installationen oder Konteneröffnung**. Die nachfolgende Reihenfolge ist eine Empfehlung; einzelne Lektionen können unabhängig nachgeschlagen werden.

## 1. Kurssystematik und Zählung {#S1}

  Ebene                                      Umfang Charakter                                                                Status
  ----------------------- ------------------------- ------------------------------------------------------------------------ --------------
  Hauptkurs M1–M6                        33 Lektionen Grundkurs zu Informatik, Servern, Datenbanken, Cloud, KI und Robotik     33/33 fertig
  Bachelor-Wahl M8–M10                 9 Lektionen Freiwillige zusätzliche Fachgebiete                                      9/9 fertig
  Master-Kern M7                     6 Lektionen Eigenständiger wissenschaftlich-methodischer Aufbau nach dem Grundkurs   6/6 fertig
  Master-Wahlthemen         8 vorgeschlagene Themen Freiwillige zukünftige Speziallektionen; noch keine Texte                0/8 geplant

Die beiden zusätzlichen Wahllektionen [M11-L1](30-M11-L01.md) und [M11-L2](30-M11-L02.md) ergänzen den Kurs auf insgesamt 50 Lektionen.

„Bachelor“ und „Master“ beschreiben hier ausschließlich **didaktische Vertiefungsniveaus**. Es handelt sich nicht um einen akkreditierten Hochschulstudiengang oder einen akademischen Abschluss. Prüfberichte und Entscheidungsleitfäden im Anhang sind zusätzliche Lektüre und werden **nicht** als weitere Lektionen gezählt.

## 2. Empfohlener durchgehender Leseweg {#S2}

1.  **M1-L1–M1-L7:** Begriffe, Rechner, Algorithmen, Software, Daten, Netzwerke und angrenzende Fachgebiete.
2.  **M2-L1–M2-L5:** Der Weg von lokaler Software zu Servern, APIs, Hosting und Skalierung.
3.  **M3-L1–M3-L6:** Datenhaltung, Replikation, Sharding, Transaktionen und Wiederherstellung.
4.  **M4-L1–M4-L5:** Worker, Betrieb, Sicherheit, Kosten und mögliche Bereitstellungsmodelle.
5.  **M5-L1–M6-L7:** KI-Grundlagen, Lernen, Sprachmodelle, Agenten, multimodale Systeme und Robotik.
6.  **M8-L1–M10-L2:** Interessengeleitet und optional; kein verpflichtender Zwischenabschluss vor M7.
7.  **M7-L1–M7-L6:** Wissenschaftliche Begründungen, formale Verfahren, verteilte Systeme, Sicherheit, KI-Bewertung und fachübergreifende Synthese.

Für die vollständigen Einzellinks jeweils den [Kursindex](42-Subject-Index.md) verwenden. Besonders eng zusammengehörige Kapitel sind unten direkt verlinkt.

## 3. Master-Kern M7: Vorbereitung und Verbindungen {#S3}

Die hier genannten Bachelor-Wahllektionen M8–M10 sind **optionale Vorbereitung**, keine Zulassungsvoraussetzung für den Master-Kern. Die Empfehlungen orientieren sich an den tatsächlich vorhandenen Inhalten.

| Master-Lektion | Sinnvolle vorherige Lektüre | Funktion der Brücke |
| --- | --- | --- |
| [M7-L1 – Wissenschaftliches Prüfen und Begründen](30-M07-L01.md) | [M1-L1](30-M01-L01.md), [M1-L3](30-M01-L03.md), [M9-L2](30-M09-L02.md) | Methodenverständnis; Statistik aus M9-L2 ist hilfreich, aber nicht zwingend |
| [M7-L2 – Korrektheit und Berechenbarkeit](30-M07-L02.md) | [M1-L3](30-M01-L03.md), [M8-L1](30-M08-L01.md), [M8-L2](30-M08-L02.md), [M8-L4](30-M08-L04.md) | M1-L3 bildet die Basis; M8-L1/M8-L2 vertiefen Logik und Automaten, M8-L4 die Algorithmen |
| [M7-L3 – Verteilte Systeme](30-M07-L03.md) | [M2-L5](30-M02-L05.md), [M3-L2](30-M03-L02.md), [M3-L5](30-M03-L05.md), [M4-L1](30-M04-L01.md) | Ausfälle, Konsistenz und Auftragsverarbeitung an konkreten Systemen |
| [M7-L4 – Daten, Schutzbedarf, Architekturwahl](30-M07-L04.md) | [M1-L4](30-M01-L04.md), [M1-L5](30-M01-L05.md), [M3-L2](30-M03-L02.md), [M3-L5](30-M03-L05.md), [M4-L3](30-M04-L03.md), [M10-L1](30-M10-L01.md), [M10-L2](30-M10-L02.md) | Risiko, Rechte, Transaktionen und Datenmodelle zusammenführen |
| [M7-L5 – KI wissenschaftlich bewerten](30-M07-L05.md) | [M5-L2](30-M05-L02.md), [M5-L3](30-M05-L03.md), [M6-L1](30-M06-L01.md), [M6-L4](30-M06-L04.md), [M6-L6](30-M06-L06.md), [M9-L2](30-M09-L02.md) | Kennzahlen, Datensätze, Systemqualität und Grenzen von Bewertungen |
| [M7-L6 – Systeme und Methoden zusammenführen](30-M07-L06.md) | [M7-L1](30-M07-L01.md), [M7-L2](30-M07-L02.md), [M7-L3](30-M07-L03.md), [M7-L4](30-M07-L04.md), [M7-L5](30-M07-L05.md) | Abschlussbrücke: wissenschaftliche und betriebliche Abwägung |

## 4. Fachbezogene Querwege {#S4}

Diese Wege vertiefen je ein Problem über mehrere Kursabschnitte; sie sind **keine zusätzlichen Lektionen** und keine verpflichtenden Studienpläne.

### 4.1 Datenbankarchitekturen und Datenkorrektheit {#41-datenbankarchitekturen-und-datenkorrektheit}

[M1-L5](30-M01-L05.md) → [M3-L1](30-M03-L01.md) → [M3-L2](30-M03-L02.md) → [M3-L3](30-M03-L03.md) → [M3-L5](30-M03-L05.md) → [M3-L6](30-M03-L06.md) → [M10-L2](30-M10-L02.md) → [M7-L3](30-M07-L03.md) → [M7-L4](30-M07-L04.md)

Vom lokalen Datenmodell über Konsistenz und Wiederherstellung zu begründeten Sicherheits- und Architekturentscheidungen.

### 4.2 Server, Cloud und Ausfallsicherheit {#42-server-cloud-und-ausfallsicherheit}

[M1-L4](30-M01-L04.md) → [M2-L3](30-M02-L03.md) → [M2-L4](30-M02-L04.md) → [M2-L5](30-M02-L05.md) → [M4-L1](30-M04-L01.md) → [M4-L2](30-M04-L02.md) → [M4-L4](30-M04-L04.md) → [M8-L3](30-M08-L03.md) → [M10-L1](30-M10-L01.md) → [M7-L3](30-M07-L03.md) → [M7-L6](30-M07-L06.md)

Bereitstellungsentscheidung, Fehlermodelle, Überwachung und Kosten gemeinsam beurteilen.

### 4.3 Algorithmen, Logik und formale Begründung {#43-algorithmen-logik-und-formale-begründung}

[M1-L3](30-M01-L03.md) → [M8-L1](30-M08-L01.md) → [M8-L4](30-M08-L04.md) → [M8-L2](30-M08-L02.md) → [M7-L1](30-M07-L01.md) → [M7-L2](30-M07-L02.md)

Von algorithmischem Aufwand über logische Grundlagen zu Korrektheitsbeweisen und Unentscheidbarkeit.

### 4.4 KI-Systeme und wissenschaftliche Bewertung {#44-ki-systeme-und-wissenschaftliche-bewertung}

[M5-L2](30-M05-L02.md) → [M5-L3](30-M05-L03.md) → [M6-L1](30-M06-L01.md) → [M6-L4](30-M06-L04.md) → [M6-L6](30-M06-L06.md) → [M9-L2](30-M09-L02.md) → [M7-L1](30-M07-L01.md) → [M7-L5](30-M07-L05.md) → [M7-L6](30-M07-L06.md)

Modell und Anwendung unterscheiden: Metriken, Datensätze, Rechte, Ressourcen und wissenschaftliche Aussagen.

### 4.5 Sicherheit und verantwortliche Systeme {#45-sicherheit-und-verantwortliche-systeme}

[M1-L6](30-M01-L06.md) → [M4-L3](30-M04-L03.md) → [M10-L1](30-M10-L01.md) → [M3-L5](30-M03-L05.md) → [M7-L4](30-M07-L04.md) → [M7-L5](30-M07-L05.md)

Sicherheitsgrenzen von Netzwerken, Datenbanken und KI-Anwendungen als Gesamtarchitektur verstehen.

### 4.6 Sensoren, Robotik und praktische Grenzen {#46-sensoren-robotik-und-praktische-grenzen}

[M1-L2](30-M01-L02.md) → [M9-L3](30-M09-L03.md) → [M6-L5](30-M06-L05.md) → [M6-L7](30-M06-L07.md) → [M7-L4](30-M07-L04.md) → [M7-L6](30-M07-L06.md)

Von Messwerten und Geräten zu Robotik-Sicherheit, Systemgrenzen und begründeten Designentscheidungen.

## 5. Ergänzende Leitfäden und Prüfungen {#S5}

Die vorhandenen Querschnittsleitfäden dienen zum Vergleich von Architekturentscheidungen und zur Wiederholung. Sie zählen **nicht** als Haupt- oder Wahllektionen.

- [Grundlagen M1-L3–M1-L7](40-A01.md)
- [Datenhaltung M3-L1–M3-L6](40-A03.md)
- [Hosting und Cloud-Betrieb M2/M4](40-A02.md)
- [KI und Robotik M5/M6](40-A04.md)
- [Bachelor-Wahllektionen M8–M10](40-A05.md)
- [Architekturbeispiele](40-A06.md)
- [Glossar](41-Glossary.md)

Zusätzliche Master-Wahlthemen sind Vorschläge für eine spätere Vertiefung. Dieser Lernpfad verlinkt nur tatsächlich vorhandene Lektionen; die beiden ausgearbeiteten Wahlthemen M11-L1 und M11-L2 stehen im Kursindex.

## 6. Gültigkeit und Weiterarbeit {#S6}
