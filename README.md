# EUA Report

**From a manual Excel process to an API-driven data pipeline.** EUA Report replaces copy-and-paste spreadsheet work with a FastAPI service that extracts voyage data from a database, transforms it in code and returns a finished result. The user only picks a vessel.

The source code is private. This repository describes the engineering.

## Before vs. After

### The pipeline

**Before:** the user was the pipeline. They collected the data, pasted it into Excel, applied the formulas and checked the result by eye.

```mermaid
flowchart LR
    A["Collect source data"] --> B["Type or paste into Excel"] --> C["Apply formulas"] --> D["Report"]
```

**After:** the service does the work. A vessel name is the only input.

```mermaid
flowchart LR
    U["Select vessel"] -->|request| API["FastAPI service"]
    DB[("Noon Reports database")] -->|extract| API
    API --> T["Transform and calculate"]
    T -->|response| R["Report"]
```

| Engineering concern | Before: Excel | After: automated |
|---|---|---|
| **Data ingestion** | Manual entry, copy and paste | Automated extraction from the Noon Reports database |
| **Data integration** | The user carries data from source to workbook | The API connects the source database to the calculation |
| **Transformation** | Spreadsheet formulas, applied by hand | Transformation logic in code, run server-side |
| **Interface** | A workbook the user has to know how to fill in | One parameter: the vessel name |
| **Repeatability** | Depends on the person and the copy of the file | The same logic runs on every request |
| **Reuse** | Start again for each vessel | Same service, different vessel |
| **Maintenance** | A formula change has to reach every copy of the workbook | Logic is changed in one place |

### The report

| Before | After |
|:---:|:---:|
| <a href="screens/before-1-summary.png"><img src="screens/before-1-summary.png" width="380" alt="Old report, page 1: summary cards and two bar charts"></a> | <a href="screens/after-1-summary.png"><img src="screens/after-1-summary.png" width="460" alt="New report, page 1: key figure, route, totals and fuel breakdown on one page"></a> |
| <a href="screens/before-2-legs.png"><img src="screens/before-2-legs.png" width="380" alt="Old report, page 2: vessel details, totals and leg table"></a> | <a href="screens/after-2-legs.png"><img src="screens/after-2-legs.png" width="460" alt="New report, page 2: one row per port stay and passage, with totals"></a> |

*Click an image to see it full size. The old report has its identifying details masked. The new one was produced by the file-based tool below from a made-up voyage, so the figures are not comparable.*

## How the API service works

| Layer | Responsibility |
|---|---|
| **Request** | Takes the selected vessel |
| **Extract** | Reads that vessel's records from the Noon Reports database |
| **Transform** | Runs the calculations that used to be Excel formulas |
| **Serve** | Returns the result, ready to use |

## File-based pipeline

Some voyages arrive as files instead: a spreadsheet, plus delivery notes as PDFs, scans or photos. A separate tool runs the whole pipeline in the browser, with no server and no upload.

```mermaid
flowchart LR
    X["Spreadsheet"] --> V["Validate schema"] --> N["Normalise types"] --> C["Transform"]
    P["PDFs, scans, photos"] --> O["Parse text or OCR"] --> E["Extract fields"]
    N --> M["Reconcile"]
    E --> M
    C --> R["Report"]
    M --> R
```

| Stage | Engineering detail |
|---|---|
| **Schema validation** | The column layout is checked before any row is read. A shifted sheet is rejected, never read silently wrong |
| **Type normalisation** | Handles `1,234.5`, `1.234,5` and mixed date formats. An ambiguous date is resolved from the other dates in the file and flagged |
| **Unstructured data extraction** | Uses the PDF's text layer where there is one and falls back to OCR. On scans, key values are cropped and read a second time |
| **Entity classification** | Locations are matched against a reference dictionary, longest match first. Conflicting matches go to the user, and the answer is remembered |
| **Record matching** | Each document is scored against the spreadsheet entries on type, quantity, date and location, then paired with the best match |
| **Data quality checks** | Check-digit validation, impossible negatives, out-of-order timestamps, missing values and cross-field checks |
| **Error handling** | Problems are listed with the cell or file they came from. One unreadable document does not stop the run |
| **Rules as code** | Regulatory rules and yearly rates sit in one calculation function, separate from parsing and display |
| **Packaging** | A Node.js build script bundles libraries, OCR model and fonts into one HTML file that runs offline |

## Tech stack

| Area | Tools |
|---|---|
| **API service** | ![Python](https://img.shields.io/badge/Python-1f6feb?style=flat-square) ![FastAPI](https://img.shields.io/badge/FastAPI-1f6feb?style=flat-square) ![REST API Development](https://img.shields.io/badge/REST_API_Development-1f6feb?style=flat-square) |
| **Data engineering** | ![Data Extraction](https://img.shields.io/badge/Data_Extraction-0f766e?style=flat-square) ![Data Integration](https://img.shields.io/badge/Data_Integration-0f766e?style=flat-square) ![Data Quality](https://img.shields.io/badge/Data_Quality-0f766e?style=flat-square) ![Reconciliation](https://img.shields.io/badge/Reconciliation-0f766e?style=flat-square) |
| **File-based tool** | ![JavaScript](https://img.shields.io/badge/JavaScript-475569?style=flat-square) ![Node.js](https://img.shields.io/badge/Node.js-475569?style=flat-square) ![SheetJS](https://img.shields.io/badge/SheetJS-475569?style=flat-square) ![pdf.js](https://img.shields.io/badge/pdf.js-475569?style=flat-square) ![Tesseract OCR](https://img.shields.io/badge/Tesseract_OCR-475569?style=flat-square) |
