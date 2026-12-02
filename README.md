<p align="right"><a href="README.md"><img src="https://img.shields.io/badge/EN-35434b?style=flat-square" alt="EN" height="24"></a> <a href="README_de.md"><img src="https://img.shields.io/badge/DE-64717a?style=flat-square" alt="DE" height="24"></a></p>

# University · Computer Science

Structured learning course in English.

![type](https://img.shields.io/badge/type-learning%20course-blue?style=flat-square)
![category](https://img.shields.io/badge/category-education-blue?style=flat-square)
![language](https://img.shields.io/badge/language-EN-blue?style=flat-square)
![level](https://img.shields.io/badge/level-university-blue?style=flat-square)
![subject](https://img.shields.io/badge/subject-Computer%20Science-blue?style=flat-square)
![modules](https://img.shields.io/badge/modules-20-blue?style=flat-square)
![lessons](https://img.shields.io/badge/lessons-78-blue?style=flat-square)
![license](https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-green?style=flat-square)
![Last commit](https://img.shields.io/github/last-commit/monowlith-com/learning-courses-university-computer-science-de?style=flat-square)

**[Open course](https://monowlith-com.github.io/learning-courses/?course=university_computer-science&module=M1&lesson=L1&syslang=en&doclang=en&theme=light)**

[Course overview](https://monowlith-com.github.io/learning-courses/?syslang=en&doclang=en&theme=light)

[Monowlith – Home](https://monowlith-com.github.io/?syslang=en&doclang=en&theme=light)

## Overview

This course contains 78 lessons in 20 modules. Study in sequence or use the materials for reference, revision and further study. They do not replace formal education or an accredited qualification.

## Contents

**Web reader:** Open `index.html` or the course link. Features include search, lesson navigation, reading progress, favorites, bookmarks, notes, adjustable font size and light/dark mode. The complete offline edition works without a server after extraction. No registration; reading data stays in the browser and can be exported, imported or deleted per course. All local Learning Courses data, including shared settings, can also be deleted.

**Markdown documents:** Individual documents in the subject repositories’ `master/` folders have extensive YAML frontmatter for automatic or manual categorization and ordering.

| Field | Meaning |
|---|---|
| `document_id` | Unique document identifier across courses |
| `series_id` | ID of the series anchor (numbered structure: course overview) |
| `series_part` | Consecutive position starting at 1 |
| `document_version` | Document version |
| `language`, `study_level` | Language and education level |
| `categories`, `keywords` | Categories and keywords |
| `author`, `license` | Attribution and license |
| `website`, `github` | Website and subject repository |

<details>
<summary>Repository structure</summary>

- `index.html` – course entry
- `data/` – JavaScript data for the reader
- `media/img/` – course images
- `docs/` – public documentation
- `master/` – numbered Markdown documents in reading order: introduction, overview, lessons, study path and sources

</details>

## Offline use

1. Download the [reader repository learning-courses](https://github.com/Monowlith-com/learning-courses) and the desired course repositories: **Code → Download ZIP**.
2. Extract all ZIPs into one parent folder, with the repository folders **side by side**. Remove the `-main` suffix from extracted folder names; use exact repository names.
3. Open `learning-courses/index.html` in a browser. No server or installation is required.

```text
Learning/
├── learning-courses/
├── learning-courses-university-art-history-de/
├── learning-courses-university-art-history-en/
└── learning-courses-school-geography-de/
```

The reader checks local course metadata separately for German and English. Installed courses open locally. If only one language version is installed, it is preferred and named in the status. Courses with no local version are marked and link to the online course. Reload the overview after adding courses. For classrooms, copy the complete prepared Learning folder to student devices and test the selected courses without internet. Notes and reading progress stay in the individual browser. External sources may require internet.

## License

Original course materials: [CC BY-NC-SA 4.0 International](https://creativecommons.org/licenses/by-nc-sa/4.0/); see [LICENSE](LICENSE). Attribution: Stephan Kühn / Monowlith. Third-party materials, names, logos and other unlicensed images retain their rights.
