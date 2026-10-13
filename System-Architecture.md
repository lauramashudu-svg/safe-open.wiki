Components, responsibilities, dependencies and the relationship between intake, analysers, scoring and reporting.

# System Architecture

## 1. Overview

Safe-Open uses a modular architecture. Each module is responsible for a specific part of the scanning process.

The main application coordinates the workflow, while the intake module validates the file, the analysers inspect supported formats, the scoring module evaluates findings and the reporting module presents the results.

The architecture is designed to make the application easier to maintain, test and extend.

## 2. Architecture Diagram

```mermaid
flowchart TD
    A[User selects file] --> B[main.py - User interface]
    B --> C[intake.py - Validation and hashing]
    C --> D[generic.py - Generic file checks]
    D --> E{Detected file format}
    E --> F[pdf.py - PDF analysis]
    E --> G[office.py - Office analysis]
    E --> H[archive.py - ZIP analysis]
    D -. Optional .-> I[reputation.py - Hash lookup]
    F --> J[scoring.py - Risk assessment]
    G --> J
    H --> J
    I --> J
    J --> K[report.py - Report generation]
    K --> L[Findings shown to user]
```

This diagram represents the intended architecture. Some components are still planned and will be connected as implementation progresses.

## 3. Component Responsibilities

### 3.1 User Interface — `src/main.py`

The main module is the application's entry point.

Responsibilities:

- Display the application name.
- Ask the user for a file path.
- Call the intake module.
- Coordinate the analysis process.
- Display errors and final results.

The main module should coordinate components rather than contain every file-analysis rule.

### 3.2 File Intake — `src/intake.py`

The intake module performs initial validation and collects metadata.

Responsibilities:

- Check that the selected path exists.
- Confirm that the path refers to a regular file.
- Check the file extension against the supported list.
- Reject empty files and files exceeding the configured size limit.
- Calculate the SHA-256 hash.
- Return the file metadata to the calling module.

A successful intake check means the file passed the initial checks. It does not mean the file is safe.

### 3.3 Generic Analysis — `src/analysers/generic.py`

The generic analyser performs checks that apply to multiple file formats.

Responsibilities:

- Inspect file signatures where supported.
- Compare detected file types with filename extensions.
- Flag mismatches and unknown file types.
- Identify relevant generic indicators.
- Return findings in a consistent format.

### 3.4 PDF Analysis — `src/analysers/pdf.py`

The PDF analyser focuses on PDF-specific structures and indicators.

Potential checks include:

- JavaScript-related PDF objects.
- Automatic-action indicators.
- Embedded files where detectable.
- Other selected suspicious PDF structures.

The analyser must inspect content without executing embedded actions.

### 3.5 Office Analysis — `src/analysers/office.py`

The Office analyser examines supported Microsoft Office formats.

Potential checks include:

- Macro-enabled file formats.
- VBA macro-related indicators.
- Embedded objects where detectable.
- File structures that do not match the expected format.

The analyser must not execute document macros.

### 3.6 Archive Analysis — `src/analysers/archive.py`

The archive analyser examines ZIP archives and their entry metadata.

Potential checks include:

- Executable files inside archives.
- Suspicious filenames.
- Path traversal patterns.
- Excessive entry counts or suspicious archive structures.

The initial design should avoid extracting archive contents unless necessary and should enforce safe resource limits.

### 3.7 Reputation — `src/analysers/reputation.py`

The reputation module is intended to support optional hash-based reputation checks.

Responsibilities:

- Accept a file hash.
- Query an approved reputation source if configured.
- Distinguish known, unknown and unavailable results.
- Handle connection failures.
- Avoid sharing file contents without explicit consent.

An unavailable reputation service must not cause the entire local scan to fail.

### 3.8 Risk Scoring — `src/scoring.py`

The scoring module combines findings into an overall risk assessment.

Responsibilities:

- Accept findings from analysers.
- Apply documented scoring rules.
- Calculate a score.
- Assign a risk level.
- Explain which findings contributed to the result.

The score is a heuristic assessment, not a definitive malware verdict.

### 3.9 Reporting — `src/report.py`

The reporting module presents the results.

Responsibilities:

- Include file metadata and the SHA-256 hash.
- List findings and their severity.
- Include the score and risk level.
- Provide an explanation of the result.
- Save a structured report, with JSON as the planned initial format.

## 4. Data Flow

The expected data flow is:

1. The user supplies a file path.
2. The intake module validates the file and calculates its hash.
3. Generic checks inspect basic file characteristics.
4. The appropriate format-specific analyser examines the file.
5. Findings are passed to the scoring module.
6. The scoring module calculates a risk assessment.
7. The reporting module produces the final report.
8. The main module presents the result to the user.

## 5. Design Principles

- **Separation of concerns:** Each module has a defined responsibility.
- **Modularity:** Analysers can be developed and tested independently.
- **Error handling:** Invalid files and failed checks should produce understandable errors.
- **Defensive design:** Files must not be executed during static analysis.
- **Consistency:** Analysers should return findings in a standard structure.
- **Transparency:** Risk scores and limitations should be explained.
- **Privacy:** External reputation checks should be optional and should minimise data sharing.