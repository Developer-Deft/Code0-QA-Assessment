# Code0 QA assessment

**Archana Kumari · Software Test Engineer Intern · Frigga Cloud · 18 December 2026**

[Read the report](Code0-Report.pdf) · [Download the Excel workbook](Code0-QA.xlsx) · [Browse screenshots](Evidence/) · [Inspect the tested Flask revision](https://github.com/pallets/flask/tree/49943b5a94413a530761350f04e896f76e8d620e)

## Results

| Area | Passed | Failed |
|---|---:|---:|
| Setup and workspace | 5 | 0 |
| Repository structure | 5 | 2 |
| Dependencies and follow-up | 1 | 3 |
| Cross-file investigation | 3 | 1 |
| Function lookup and repeatability | 2 | 0 |
| Missing file handling | 1 | 0 |
| Git Tree and recovery | 1 | 1 |
| **Total** | **18** | **7** |

The workbook contains 25 scored checks and no blocked cases. Six failures concern inaccurate claims in AI responses. [TC-18](TC-18.md) documents a stale Git Tree file count after a shallow checkout gained history. It needs another independent reproduction. No issue is classified as a confirmed repeatable defect.

## Review guide

1. Start with the PDF for environment details, the refresh investigation and five Code0 examples.
2. Use the workbook's Coverage, Cases, Triage and Evidence tabs. Match screenshot IDs to the Evidence folder. The workbook is the complete test log.
3. Open the supplemental notes for TC-14 through TC-25 for detailed comparisons. TC-19 through TC-25 independently verify saved Code0 answers against the pinned source. Multiple checks can share a prompt.

The assessment covers Code0 2.3.2 in VS Code 1.148.0 on Windows x64. Flask served as the test repository. The existing session allowed provider access testing. Fresh sign-in and a clean installation were outside the captured run.
