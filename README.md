# EUA Report

**EU ETS voyage allowances, calculated for you.** EUA Report works out how many EU Allowances (EUAs) a voyage needs. It replaces an Excel process that depended on manual data entry and formulas.

The source code is private. This repository describes the project.

## Before vs. After

**Before:** the calculation was done in Excel. Users typed or pasted in the voyage data, applied the formulas and ran the calculations themselves.

**After:** the user selects a vessel. A FastAPI service retrieves its data from the Noon Reports database, runs the calculations and returns the result.

```mermaid
flowchart LR
    subgraph Before
        A["Collect voyage data"] --> B["Type or paste into Excel"] --> C["Apply formulas"] --> D["EUA result"]
    end
    subgraph After
        E["Select vessel"] --> F["FastAPI service"]
        N[("Noon Reports database")] --> F
        F --> G["Automated calculation"] --> H["EUA result"]
    end
```

| Stage | Before: Excel | After: automated |
|---|---|---|
| **User input** | Enter or paste the voyage data | Select the vessel name |
| **Data ingestion** | Manual copy and paste | Retrieved from the Noon Reports database |
| **Data integration** | The user links the source data to the workbook | The API connects the source database to the calculation |
| **Processing** | Done by hand in the workbook | Handled server-side by the FastAPI service |
| **Calculation logic** | Excel formulas applied by the user | Rules held in code and applied the same way on every run |
| **Repeating it for another vessel** | Go through the steps again | Select another vessel |

## Offline voyage statement tool

A separate browser tool covers voyages supplied as files. It reads a voyage sheet and the Bunker Delivery Notes (BDNs), and works offline: nothing leaves the computer.

```mermaid
flowchart LR
    X["Voyage sheet"] --> V["Validate and clean"]
    B["BDN PDFs and scans"] --> O["Extract text, OCR for scans"]
    V --> C["Consumption per port stay and passage"]
    C --> R["EU ETS rules"]
    V --> M["Match BDNs to bunker entries"]
    O --> M
    R --> S["Voyage statement"]
    M --> S
```

| Area | What it does |
|---|---|
| **Schema validation** | Rejects a voyage sheet whose fuel columns have moved, instead of reading the wrong figures |
| **Data cleaning** | Parses mixed number and date formats, and flags dates that can be read two ways |
| **Data quality checks** | IMO check digit, negative consumption, out-of-order dates and missing remaining-on-board (ROB) figures |
| **Consumption** | Derived per port stay and passage from the ROB balance, including bunkers entered on the wrong row |
| **Port classification** | Automatic; an unknown or conflicting port is left for the user to decide |
| **Document extraction** | Reads BDN PDFs, with OCR for scans and photos |
| **Reconciliation** | Matches each BDN to a bunker entry, and checks quantity against volume × density |
| **Output** | Voyage statement ready to print or save as an A4 PDF |

### Calculation rules

| Step | Rule |
|---|---|
| **Consumption, port stay** | Arrival ROB + bunkers − departure ROB |
| **Consumption, passage** | Departure ROB + bunkers − next arrival ROB |
| **Emissions** | Fuel × emission factor. CH₄ and N₂O are added from 2026 |
| **EU ETS scope** | 100% between EU ports and in EU ports, 50% between an EU and a non-EU port, otherwise 0% |
| **Phase-in** | 40% for 2024, 70% for 2025, 100% from 2026 |
| **Adjustments** | Ice class 1A / 1A Super, and the outermost-region derogation |

**Built with:** Python (FastAPI) for the API service; JavaScript, SheetJS, pdf.js and Tesseract.js for the browser tool.
