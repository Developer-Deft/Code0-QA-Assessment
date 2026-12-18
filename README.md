# Code0 QA assessment

**Archana Kumari · Software Test Engineer Intern · Frigga Cloud · 18 December 2026**

[Read the report](Code0-Report.pdf) · [Download the workbook](Code0-QA.xlsx) · [Browse screenshots](Evidence/) · [Tested Flask revision](https://github.com/pallets/flask/tree/49943b5a94413a530761350f04e896f76e8d620e)

## Results

Of 33 cases, 30 were completed. Six accuracy checks failed on generated claims. Two Git Tree checks failed on observed display behavior. These eight failed checks are not eight confirmed product defects.

| Area | Passed | Failed | Blocked |
|---|---:|---:|---:|
| Setup and workspace | 5 | 0 | 0 |
| Repository structure | 5 | 2 | 0 |
| Dependencies and follow-up | 1 | 3 | 0 |
| Cross-file investigation | 3 | 1 | 0 |
| Function lookup and repeatability | 2 | 0 | 0 |
| Missing file handling | 1 | 0 | 0 |
| Git Tree and recovery | 1 | 2 | 1 |
| Chat controls and history | 4 | 0 | 2 |
| **Total** | **22** | **8** | **3** |

## Review guide

1. The PDF covers setup, two Git Tree investigations and five usage examples. [TC-18](TC-18.md) compares stale totals with a clean Git control. [TC-33](TC-33.md) examines misleading repository detection during a Git configuration failure. Both require another UI reproduction.
2. The workbook contains every case, coverage counts, triage decisions and a screenshot index. TC-19 through TC-25 compare saved answers with pinned source. TC-26 through TC-29 use earlier workflow observations. Several checks share a conversation.
3. Live no-match search, whitespace submission and offline recovery remain blocked. The existing session demonstrated provider access. First sign-in and clean installation were outside the captured run.

The test target was Code0 2.3.2 in VS Code 1.148.0 on Windows x64. Flask provided the reference source.
