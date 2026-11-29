# Search strategy

This file documents the database searches of the literature review (manuscript Sections 4.5 and 4.6, Table 3).

## Search string

The search string was structured with the PICO model. The Context element of the PICOC (repository level) was not included in the string, to keep the search broad, and was applied later as an eligibility criterion during screening.

```
(("Large Language Model" OR LLM OR "Language Models" OR "Code LLMs")
AND ("Dynamic Context" OR "Dynamic Retrieval" OR "Context Management" OR "Context Engineering"
     OR "Context Pruning" OR "Context Selection" OR "Adaptive Context"
     OR "Retrieval-Augmented Generation" OR RAG OR "Agent Memory")
AND ("Static Context" OR "Fixed Context" OR "Limited Context" OR "Basic Prompting"
     OR "Baseline Prompting" OR "Static Prompting" OR "Static Retrieval" OR "Long Context"
     OR "Large Context Window" OR "Single-Turn")
AND ("Functional Correctness" OR "Code Correctness" OR "Pass@k" OR "Code Metrics"
     OR "Structural Metrics" OR "Structural Quality" OR "Code Quality" OR "Software Quality"
     OR "Maintainability" OR "Static Analysis"))
```

| Block | PICO element |
|---|---|
| 1 | Population (P) |
| 2 | Intervention (I) |
| 3 | Comparison (C) |
| 4 | Outcome (O) |

## Databases and settings

The same search string was applied to all four databases using their default broad options. The searches were concluded in September 2026.

| Database | Setting | Records | Raw export |
|---|---|---:|---|
| ACM Digital Library | Default field *All* | 456 | `raw/acm.bib` |
| IEEE Xplore | Default field *All* | 7 | `raw/ieee.bib` |
| Scopus | *Search within — All Fields* | 106 | `raw/scopus.bib` |
| Web of Science | *Smart Search — All Databases* | 36 | `raw/wos.ris` |
| **Total** | | **605** | |

No additional filters were applied in the database interfaces. The eligibility criteria, including the 2024–2026 publication window and the repository-level scope, were applied during screening and full-text reading (Section 4.7).
