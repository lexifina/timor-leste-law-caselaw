# Timor-Leste: jurisprudência

Parte de [lexifina/global-law](https://github.com/lexifina/global-law), uma história git do direito de cada país: esta é a jurisprudência de Timor-Leste, que o global-law lê em `timor-leste/national/caselaw/`.

[English](README.en.md)

Decisões dos tribunais de Timor-Leste tal como publicadas oficialmente: acórdãos e decisões do Tribunal de Recurso (incluindo fiscalização da constitucionalidade, processos eleitorais e inscrição de partidos) impressos no Jornal da República, a Colecção de Acórdãos do Tribunal de Recurso do Ministério da Justiça e as decisões da Câmara de Contas publicadas em tribunais.tl. Um ficheiro e um commit por decisão, por ordem de data, cada commit datado do dia da decisão e atribuído ao tribunal. O texto é a camada de texto do PDF publicado (sem correções), exceto em 23 decisões publicadas apenas como digitalizações sem camada de texto: o seu texto foi lido por OCR, e cada uma o indica no cabeçalho (`text_source`) e no commit (`Text-source: text by OCR ...`). O texto de OCR é verificado (o número do processo, um teste de vocabulário, uma data que condiz com o ano do processo) e retido quando falha. Ficam de fora os processos sobre menores, família e crimes sexuais, e as digitalizações ainda não lidas. Estrutura: `<tribunal>/<ano>/<processo>.md`, com cabeçalho YAML (court, date, number, url, source).

Atualmente: 78 decisões de 2003-06-30 a 2025-12-30 (95.1% das 82 decisões publicadas encontradas nas fontes oficiais); 1 retidas por proteção, 3 digitalizações sem texto.

| Tribunal | Decisões |
|---|---:|
| Tribunal de Recurso | 68 |
| Câmara de Contas do Tribunal Superior Administrativo, Fiscal e de Contas (exercida pelo Tribunal de Recurso) | 9 |
| Tribunal Distrital de Díli, Colectivo Especial para os Crimes Graves | 1 |

Legislação: [lexifina/timor-leste-law](https://github.com/lexifina/timor-leste-law). Licença: [`LICENSE`](LICENSE).
