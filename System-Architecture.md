Components, responsibilities, dependencies and the relationship between intake, analysers, scoring and reporting.

# System Architecture

This page describes Safe-Open's current architecture, component responsibilities, data flow, security principles, and potential future extensions.

## 1. Overview

Safe-Open is a Python-based static file analysis tool. It validates files, calculates SHA-256 hashes, checks file signatures, examines supported file formats for suspicious indicators, assigns a heuristic risk score, and generates scan reports.

The application uses a modular architecture. The main module coordinates the workflow, while dedicated modules handle intake, format-specific analysis, scoring, and reporting.

The current implementation is a command-line application. Its modular design provides a foundation for a future web interface, desktop application, or both.

**Security note:** Safe-Open identifies suspicious indicators; it does not establish a definitive malware verdict.

## 2. Architecture Diagram

```mermaid
flowchart TD
    A[User provides file path] --> B[src/main.py]
    B --> C[src/intake.py]
    C --> D{Input valid?}
    D -- No --> E[Display error]
    D -- Yes --> F[src/analysers/generic.py]
    F --> G{File type and signature}
    G --> H[src/analysers/pdf.py]
    G --> I[src/analysers/office.py]
    G --> J[src/analysers/archive.py]
    H --> K[Collect findings]
    I --> K
    J --> K
    K --> L[src/scoring.py]
    L --> M[src/report.py]
    M --> N[Terminal report]
    M --> O[JSON report]
```

The diagram shows the main processing flow. The actual analyser selected depends on the file type, and some legacy Office formats receive limited analysis.

## 3. Component Responsibilities

### 3.1 Application Entry Point — `src/main.py`

Coordinates the command-line scanning workflow.

Responsibilities:

- Request a file path from the user.
- Invoke file intake and validation.
- Coordinate file identification and analysis.
- Pass findings to the scoring module.
- Generate and present the final report.
- Handle relevant errors without unnecessarily exposing internal details.

The main module coordinates the application rather than implementing every analysis rule itself.

### 3.2 File Intake — `src/intake.py`

Validates the file before analysis.

Responsibilities:

- Check whether the path exists and refers to a file.
- Validate the supported extension.
- Reject empty files and files exceeding the 50 MB limit.
- Calculate the SHA-256 hash.
- Return file metadata for subsequent processing.

Successful validation does not establish that a file is safe.

### 3.3 Generic File Identification — `src/analysers/generic.py`

Provides reusable file-signature checks.

Responsibilities:

- Identify supported file formats using signature bytes.
- Compare signatures against expected formats.
- Report mismatches, unknown signatures, or cases requiring additional container checks.

This module focuses on file identification rather than replacing the format-specific analysers.

### 3.4 PDF Analysis — `src/analysers/pdf.py`

Searches PDF content for selected suspicious indicators, including:

- JavaScript-related markers.
- Automatic-action indicators.
- Embedded-file indicators.
- Launch-action indicators.
- Rich-media indicators.

These checks are based on static content inspection. They do not execute PDF actions.

### 3.5 Office Analysis — `src/analysers/office.py`

Examines supported Office document formats.

Responsibilities include checking for:

- VBA project and macro-related indicators.
- Embedded-object indicators.
- External relationship references.
- Unexpected or incomplete document-container structures.

Legacy Office formats receive limited analysis compared with modern Office containers.

### 3.6 Archive Analysis — `src/analysers/archive.py`

Inspects ZIP archive entries and metadata.

Checks include:

- Suspicious file paths.
- Executable and script entries.
- Nested archives.
- Encrypted entries.
- Unusually high compression ratios.

Archive processing uses resource limits to reduce the risk of excessive memory use or decompression workloads.

### 3.7 Reputation Analysis — `src/analysers/reputation.py`

This module is currently a placeholder for possible future hash-based reputation lookups.

External reputation checks are not implemented in the current version. If introduced later, this feature should be optional, handle service failures, and clearly disclose any sharing of file hashes with external providers.

### 3.8 Risk Scoring — `src/scoring.py`

Converts findings into a numerical risk assessment.

Responsibilities:

- Apply severity-based scoring rules.
- Calculate a score capped at 100.
- Assign a risk level.
- Provide structured information about findings.

The score is a heuristic used to prioritise review. It is not a probability of infection or a definitive malware classification.

### 3.9 Reporting — `src/report.py`

Formats scan results for presentation and storage.

Responsibilities:

- Present file metadata and SHA-256 information.
- Display findings and severity.
- Include the risk score and risk level.
- Communicate the limitations of static analysis.
- Save structured JSON reports.

Generated reports are stored in the `reports/` directory, which is excluded from Git tracking.

## 4. Data Flow

The current scanning workflow follows these stages:

1. **Input:** The user provides a file path.
2. **Validation:** Intake checks the file's existence, type, size, and eligibility.
3. **Identification:** Generic signature checks run where supported by the workflow.
4. **Analysis:** The appropriate analyser examines the supported format.
5. **Scoring:** Findings are evaluated using the configured scoring rules.
6. **Reporting:** The report module formats the results.
7. **Output:** The results are displayed in the terminal and saved as JSON.

If intake or another required stage fails, the application should report the error instead of treating the file as successfully scanned.

## 5. Security Design Principles

- **Static analysis:** The scanner does not intentionally execute submitted files.
- **Input validation:** Unsupported, empty, oversized, and inaccessible files are handled through validation and error handling.
- **File integrity:** SHA-256 identifies the contents of the file that was scanned.
- **Resource limits:** File-size and archive-analysis limits help control resource consumption.
- **Separation of concerns:** Each module has a defined responsibility.
- **Consistent results:** Analysers return structured findings for downstream processing.
- **Transparent reporting:** Scores, indicators, and limitations are communicated clearly.
- **Privacy:** Future external reputation services should be optional and minimise data sharing.

These controls reduce selected risks but do not make Safe-Open a fully isolated malware-analysis sandbox.

## 6. Testing Architecture

Automated tests are maintained in the `tests/` directory.

The test suite covers:

- File intake and validation.
- File-signature detection.
- PDF, Office, and archive analysis.
- Risk scoring.
- Report generation.
- Integration workflows.

Run the tests from the project root:

```powershell
python -m pytest -v
```

The latest recorded result was **46 passing tests**. The suite should be rerun before the final demonstration.

## 7. Current Limitations

- Static indicators can produce false positives and false negatives.
- A clean report does not guarantee that a file is safe.
- Legacy Office formats receive limited analysis.
- External hash-reputation lookups are not implemented.
- The current interface is command-line based.
- The scanner does not replace antivirus software, dynamic analysis, or a properly isolated sandbox.

## 8. Future Architecture

Safe-Open may later support a web application, a desktop application, or both.

The recommended approach is to keep the scanning engine independent of the user interface. A future design could separate:

- **Scanning engine:** Existing intake, analysis, scoring, and reporting logic.
- **Application interface:** A web or desktop interface that accepts user input and presents results.
- **Service layer:** A controlled interface between the application and scanning engine.
- **Security controls:** File isolation, upload limits, temporary-file handling, access controls, and safe report delivery.

A future web application could use a Python web framework such as FastAPI. A desktop application could use PySide6. These are proposed technologies, not features of the current implementation.

## 9. Completion Status

The core command-line scanning workflow, analysers, scoring, report generation, and automated tests have been implemented.

Documentation and final demonstration preparation remain part of the project completion process. Future reputation lookups and graphical interfaces are enhancements rather than completed features.

