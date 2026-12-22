# Contributing to the consolidations review

[Project](README.md) · [Open work](docs/current_status.md) · [Questions by topic](docs/research_questions.md) · [Field definitions](literature/fields.md)

## Your first change

Pick one claim in a [review](literature/README.md) and follow its citation. Find the estimate in the source. Check the sample, comparison group, year, units and table or page. If the source says something different, preserve the original citation and explain what changed in the pull request.

A reader should be able to follow your argument in Markdown before opening a PDF, a spreadsheet or a research database.

## Finding evidence

Include U.S. public K–12 closures, consolidations and mergers from any year. Exclude temporary pandemic closures and studies outside the United States. Label indirect evidence, such as a study about bus eligibility that did not examine closure, and explain why you included it.

- Search Google Scholar, NBER, EdWorkingPapers, ERIC and SSRN. Follow references backward and forward.
- Check reports from the UChicago Consortium, Research for Action, Pew, CRPE, the Urban Institute, PACE and the California Legislative Analyst’s Office.
- For district decisions, look for board packets and votes, facility plans, equity analyses, enrollment reports, statutes and agency guidance. Use news accounts to locate original documents or establish specific events.
- Record search terms, dates and gaps. If you use AI for discovery, vary the search terms and check what the results leave out. Read every source you enter and verify each key conclusion, number and citation in the original.

## Recording one source

1. Search the [index](literature/source_index.csv) and the [working bibliography](https://docs.google.com/spreadsheets/d/1gc_dCaWXScxwRjyBqqUBnvAmKN5VzMZ9AoFpSbWcaRk/edit) before adding a row. Choose one primary topic. Cross-reference related topics and identify distinct samples or outcomes when reusing a study.
2. Keep the existing IDs stable. Use the next free ID in the topic. Check both hyphenated and unhyphenated forms. A02 and A-02 refer to the same entry. In E, the two-digit district ID comes first and the remaining digits identify the document.
3. Write the [catalog entry](literature/catalog/README.md) or [district case](district_cases/README.md). Include a full citation, an original link, population, design, key result, limitations and relevance to Los Angeles. Use the [field definitions](literature/fields.md). Write “Not reported” for information the source omits. Explain uncertainties in your notes.
4. Add a row to the [index](literature/source_index.csv) with the relative path to the note. If a copy can be shared, save it under `literature/sources/` with its ID and extension. Retain multiple formats where they carry different evidence. Keep restricted publications, student records and credentials out of the repository.
5. Keep the working bibliography in sync if you have access. If you do not, include the complete entry in the pull request and flag the pending spreadsheet update. The Sheet and the repository do not synchronize automatically.

## Writing a review

Aim for a one- or two-page overview. Longer evidence tables and district comparisons can follow it. Answer each [assigned question](docs/research_questions.md), lead with a conclusion, then show the evidence and disagreements. Cite the source ID and author-year together and link to the local note. End with implications for Los Angeles and a bibliography.

Keep proposal, vote and implementation dates separate. Label whether an outcome was projected, observed or estimated. A useful account of a decision makes it clear what happened to students, staff and the site.

## Before requesting review

- Work on a branch. Keep the change focused on a single question, correction or case.
- Preview Markdown on GitHub. Follow the links from the homepage through the review and source note to the document. Avoid any path tied to your own computer.
- Update the status and source index when applicable. When updating an authored companion PDF, check page breaks, numbers and references. Leave original PDFs intact and distinguish revised editions.
- Ask another reader to verify the main claims and inspect the change before merging. Identify any unresolved evidence in the pull request.

[Issue template](.github/ISSUE_TEMPLATE/research.md) · [Guidance for coding assistants](AGENTS.md)
