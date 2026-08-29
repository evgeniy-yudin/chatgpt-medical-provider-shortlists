# ChatGPT Named Most Final-Shortlist Medical Providers in Its First Search Queries

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22003037.svg)](https://doi.org/10.5281/zenodo.22003037)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

Version 1.0 data and documentation for a descriptive US-English benchmark of medical-provider names observable in query strings of the first returned web-search action and in the final four-provider shortlist from one `chat-latest` Responses API configuration.

- Canonical study: https://rotgar.com/medical/resources/chatgpt-medical-provider-shortlists
- Version DOI: https://doi.org/10.5281/zenodo.22003037
- Zenodo record: https://zenodo.org/records/22003037
- Publication date: 2026-08-18
- Author: Evgeniy Yudin, Rotgar Research
- ORCID: https://orcid.org/0009-0007-8400-9561
- License: [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)

## Headline result

Across 180 commercial medical-provider responses, 612 of 720 final provider positions (85.0%) were occupied by organizations already named in the query strings of the first returned web-search action. At least one provider appeared there in 179 of 180 responses (99.4%).

## Study design

- 180 commercial medical-provider responses
- 72 frozen prompt cells
- 6 service lines × 3 US metros
- 3 commercial scenarios
- 144 complete repeat pairs in the public stability table
- 10-sheet XLSX workbook plus CSV and JSON outputs

## Repository layout

- `package-v1.0/`: immutable mirror of the published v1.0 package, including analytical tables, prompt manifest, methodology, data dictionary, charts, citation files, manifest, and checksums.
- GitHub release `v1.0`: exact archive `chatgpt-medical-provider-shortlists-v1.0.zip` matching the Zenodo upload.

The public package contains anonymous derived metrics and aggregate tables. It does not contain raw API payloads, full answers, returned query strings, provider-level mention records, response IDs, credentials, or internal collection identifiers.

## Interpretation boundary

This is a dated descriptive benchmark of observable stages. It establishes that provider names appeared in query strings of the first returned web-search action and later appeared in final shortlists. It does not identify hidden model reasoning, show that providers were chosen before search results returned, attribute names to training data or memory, establish causality, or assess provider or clinical quality.

## Methodology review

Boris Teplyakov reviewed the research methodology as SEO Lead. This was not a clinical subject-matter review or an assessment of the providers named in the responses.

## Citation

Yudin, Evgeniy. “ChatGPT Named Most Final-Shortlist Medical Providers in Its First Search Queries.” Version 1.0. Rotgar Research, August 18, 2026. https://doi.org/10.5281/zenodo.22003037.

## Integrity

Verify package files with `package-v1.0/SHA256SUMS.txt`. The `v1.0` release archive has SHA-256:

`fcc0c430da0ad98c38702a0114c4a98b74435614356da81f7a0399570f916500`
