# District document archive

[District index](../../district_cases/README.md) · [Review](../summaries/E_law_and_decisions.md) · [All citations](../source_index.csv)

Start with a district page for the title and context of each document. The [archive](E_law_and_decisions/) holds the original filenames so that a cited ID remains searchable.

| File type | Count | How to use it |
|---|---:|---|
| PDF | 163 | Read a report, presentation or board item. Use the cited page if a browser opens at the beginning. |
| HTML | 121 | A saved page may show source text on GitHub. Use the website link in the district case for the live version. |
| XLSX | 1 | The San José record includes a workbook. |
| VTT | 1 | A time-coded transcript from San Francisco. |
| TXT | 1 | The Berryessa file contains a link to the meeting video. |

Two source IDs have multiple formats, E-142 and E-2518. A report shared across several districts also appears under multiple IDs. Keep all IDs when comparing cases.

## Downloading the Ventura board file

[E-282.pdf](E_law_and_decisions/E-282.pdf) uses Git Large File Storage (LFS). The case notes and every topic review are readable on GitHub without installing anything. To open the 192 MB file locally, install Git LFS and run the following from a clone.

```sh
git lfs pull --include="literature/sources/E_law_and_decisions/E-282.pdf"
```

If the file opens as a few lines beginning with a version identifier, your checkout has the pointer. The [Ventura case](../../district_cases/E-28.md#e-282) also links to the original website.
