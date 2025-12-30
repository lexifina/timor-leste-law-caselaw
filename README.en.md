# Timor-Leste: case law

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Timor-Leste's case law, which global-law reads at `timor-leste/national/caselaw/`.

[Português](README.md)

Decisions of the courts of Timor-Leste as officially published: judgments and decisions of the Tribunal de Recurso (Court of Appeal; including constitutional review, electoral proceedings and party registration) printed in the Jornal da República, the Ministry of Justice's collection of Tribunal de Recurso decisions, and the Câmara de Contas (audit chamber) decisions listed on tribunais.tl. One file and one commit per decision, in date order, each commit dated the day of the decision and credited to the court. The text is the published PDF's text layer (no corrections), except for 23 decisions published only as scans with no text layer: their text is read by OCR, and each says so in its front matter (`text_source`) and its commit (`Text-source: text by OCR ...`). OCR text is checked (the process number, a vocabulary test, a date that fits the process year) and held when it fails. Cases about minors, family and sexual offences are left out, and so are scans not yet read. Layout: `<court>/<year>/<case-number>.md`, each with YAML front matter (court, date, number, url, source).

Currently: 78 decisions from 2003-06-30 to 2025-12-30 (95.1% of the 82 published decisions found in the official sources); 1 held back as protected, 3 scans without a text layer.

| Court | Decisions here |
|---|---:|
| Tribunal de Recurso | 68 |
| Câmara de Contas do Tribunal Superior Administrativo, Fiscal e de Contas (exercida pelo Tribunal de Recurso) | 9 |
| Tribunal Distrital de Díli, Colectivo Especial para os Crimes Graves | 1 |

Legislation: [lexifina/timor-leste-law](https://github.com/lexifina/timor-leste-law). Licence: [`LICENSE`](LICENSE).
