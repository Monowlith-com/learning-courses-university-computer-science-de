<p align="right"><a href="../README.md"><img src="https://img.shields.io/badge/EN-64717a?style=flat-square" alt="EN" height="24"></a> <a href="../README_de.md"><img src="https://img.shields.io/badge/DE-35434b?style=flat-square" alt="DE" height="24"></a></p>

# Universität – Informatik

Thematisch gegliederter Lernkurs in deutscher Sprache.

![type](https://img.shields.io/badge/type-learning%20course-blue?style=flat-square)
![category](https://img.shields.io/badge/category-education-blue?style=flat-square)
![language](https://img.shields.io/badge/language-DE-blue?style=flat-square)
![level](https://img.shields.io/badge/level-university-blue?style=flat-square)
![subject](https://img.shields.io/badge/subject-Computer%20Science-blue?style=flat-square)
![modules](https://img.shields.io/badge/modules-20-blue?style=flat-square)
![lessons](https://img.shields.io/badge/lessons-78-blue?style=flat-square)
![license](https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-green?style=flat-square)
![Last commit](https://img.shields.io/github/last-commit/monowlith-com/learning-courses-university-computer-science-de?style=flat-square)

**[Kurs öffnen](https://monowlith-com.github.io/learning-courses/?course=university_computer-science&module=M1&lesson=L1&syslang=de&doclang=de&theme=light)**

[Kursübersicht](https://monowlith-com.github.io/learning-courses/?syslang=de&doclang=de&theme=light)

[Monowlith – Startseite](https://monowlith-com.github.io/?syslang=de&doclang=de&theme=light)

## Überblick

Dieser Kurs umfasst 78 Lektionen in 20 Modulen. Die Materialien können der Reihe nach gelesen oder gezielt zum Nachschlagen, Wiederholen und Vertiefen verwendet werden. Sie ersetzen keinen Unterricht, kein Studium und keinen anerkannten Abschluss.

## Inhalte

**Webreader:** Einstieg über `index.html` oder den Kurslink. Der Reader bietet Suche, Kapitel- und Lektionsnavigation, Lesefortschritt, Favoriten, Lesezeichen, persönliche Notizen, Schriftgrößenanpassung und Hell-/Dunkelmodus. Die vollständige Offline-Ausgabe funktioniert nach dem Entpacken ohne Server. Keine Registrierung; Lesedaten bleiben lokal im Browser und lassen sich pro Kurs exportieren, importieren oder löschen. Auch alle lokalen Learning-Courses-Daten einschließlich gemeinsamer Einstellungen können gelöscht werden.

**Markdown-Dokumente:** Die einzelnen Kursdokumente in `master/` der Fach-Repositories besitzen umfangreiche YAML-Frontmatter-Metadaten, die eine automatische oder manuelle Zuordnung und Sortierung ermöglichen.

| Feld | Bedeutung |
|---|---|
| `document_id` | Kursübergreifend eindeutige Dokumentkennung |
| `series_id` | Document-ID des Serienankers (bei nummerierter Struktur: Kursübersicht) |
| `series_part` | Fortlaufende Position ab 1 |
| `document_version` | Dokumentversion |
| `language`, `study_level` | Sprache und Bildungsniveau |
| `categories`, `keywords` | Kategorien und Schlagwörter |
| `author`, `license` | Urheber und Nutzungslizenz |
| `website`, `github` | Website und Fach-Repository |

<details>
<summary>Repository-Struktur</summary>

- `index.html` – Kurseinstieg
- `data/` – JavaScript-Datendateien für den Reader
- `media/img/` – sämtliche Bilder des jeweiligen Kurses
- `docs/` – öffentliche Dokumentation
- `master/` – nummerierte Markdown-Dokumente in Lesereihenfolge: Einführung, Übersicht, Lektionen, Studienweg und Quellen

</details>

## Offline nutzen

1. Das [Reader-Repository learning-courses](https://github.com/Monowlith-com/learning-courses) und die gewünschten Kurs-Repositories herunterladen: **Code → Download ZIP**.
2. ZIPs entpacken und alle Repo-Ordner **nebeneinander** in einen gemeinsamen Ordner legen. Den ZIP-Zusatz `-main` entfernen; die Repository-Namen müssen exakt stimmen.
3. `learning-courses/index.html` im Browser öffnen. Kein Server und keine Installation erforderlich.

```text
Learning/
├── learning-courses/
├── learning-courses-university-art-history-de/
├── learning-courses-university-art-history-en/
└── learning-courses-school-geography-de/
```

Der Reader prüft die lokalen Kurs-Metadaten für Deutsch und Englisch getrennt. Lokal vorhandene Kurse öffnen direkt. Ist nur eine Sprachfassung lokal vorhanden, wird sie bevorzugt geöffnet und am Status genannt. Fehlt der Kurs vollständig, führt die gekennzeichnete Karte zum Online-Kurs. Nach dem Kopieren neuer Kurse die Übersicht neu laden. Für Unterricht: Den gesamten vorbereiteten Learning-Ordner auf die Schülergeräte kopieren und die gewünschten Kurse einmal ohne Internet testen. Notizen und Lesestand bleiben im jeweiligen Browser. Externe Quellen benötigen gegebenenfalls Internet.

## Lizenz

Eigene, entsprechend gekennzeichnete Kursmaterialien: [CC BY-NC-SA 4.0 International](https://creativecommons.org/licenses/by-nc-sa/4.0/); siehe [LICENSE](../LICENSE). Namensnennung: Stephan Kühn / Monowlith. Inhalte Dritter, Markennamen, Logos und nicht ausdrücklich freigegebene Präsentationsbilder behalten ihre jeweiligen Rechte.
