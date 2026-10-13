Each Python file, its purpose, inputs, outputs and responsibilities.

# Module Design

## 1. Purpose

This page documents the responsibilities and expected interfaces of Safe-Open's Python modules.

The purpose of this design is to make the application modular, readable, maintainable and easier to test.

## 2. Project Structure

```text
safe-open/
├── src/
│   ├── __init__.py
│   ├── main.py
│   ├── intake.py
│   ├── scoring.py
│   ├── report.py
│   └── analysers/
│       ├── __init__.py
│       ├── generic.py
│       ├── pdf.py
│       ├── office.py
│       ├── archive.py
│       └── reputation.py
├── tests/
├── README.md
├── plan.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

The `tests/` directory will contain automated tests as they are introduced. Some files or features in this structure may still be under development.

## 3. Module Specifications

### `main.py`

**Purpose:** Application entry point.

**Input:** User-supplied file path.

**Responsibilities:**
- Read user input.
- Call the intake module.
- Coordinate scanning.
- Display errors and results.

**Expected output:** User-facing scan information.

### `intake.py`

**Purpose:** Initial file validation and metadata collection.

**Input:** File path.

**Responsibilities:**
- Validate the path and file.
- Enforce the size limit.
- Check supported extensions.
- Calculate SHA-256.

**Expected output:** A dictionary containing metadata such as file name, size, extension and hash.

### `analysers/generic.py`

**Purpose:** Format-independent checks.

**Input:** File path and relevant metadata.

**Responsibilities:**
- Detect file signatures where supported.
- Compare detected types with extensions.
- Produce generic findings.

**Expected output:** A collection of structured findings.

### `analysers/pdf.py`

**Purpose:** PDF-specific static analysis.

**Input:** PDF file.

**Responsibilities:**
- Inspect supported PDF structures.
- Detect selected suspicious indicators.
- Report evidence without executing embedded content.

**Expected output:** PDF findings.

### `analysers/office.py`

**Purpose:** Microsoft Office document analysis.

**Input:** Supported Office document.

**Responsibilities:**
- Inspect the supported document structure.
- Detect selected macro-related or embedded-content indicators.
- Report suspicious characteristics.

**Expected output:** Office findings.

### `analysers/archive.py`

**Purpose:** ZIP archive inspection.

**Input:** ZIP file.

**Responsibilities:**
- Inspect archive entries.
- Identify suspicious paths and file types.
- Apply limits to avoid excessive resource consumption.

**Expected output:** Archive findings.

### `analysers/reputation.py`

**Purpose:** Optional hash reputation checking.

**Input:** SHA-256 hash.

**Responsibilities:**
- Query an approved source when configured.
- Handle unavailable or unknown results.
- Respect privacy and avoid unnecessary file uploads.

**Expected output:** A reputation result with its source and status.

### `scoring.py`

**Purpose:** Risk assessment.

**Input:** Findings produced by the analysers.

**Responsibilities:**
- Apply scoring rules.
- Calculate a score.
- Determine a risk level.
- Explain the main contributing findings.

**Expected output:** A structured score and risk assessment.

### `report.py`

**Purpose:** Report generation.

**Input:** Metadata, findings and risk assessment.

**Responsibilities:**
- Combine the results.
- Produce a readable summary.
- Format the results as JSON.
- Include the static-analysis disclaimer.

**Expected output:** A report that can be displayed or saved.

## 4. Suggested Finding Structure

To keep results consistent, analysers should return findings using a common structure.

Example:

```python
finding = {
    "id": "GEN-001",
    "analyser": "generic",
    "title": "File signature mismatch",
    "description": "The detected file type differs from the extension.",
    "severity": "medium",
    "evidence": "Expected PDF signature was not detected."
}
```

This is an example of the planned interface. Individual analysers should only include evidence they can actually verify.

## 5. Separation of Concerns

The modules should not duplicate responsibilities.

- `intake.py` validates and fingerprints the file.
- The analysers inspect file characteristics.
- `scoring.py` evaluates findings.
- `report.py` formats the results.
- `main.py` coordinates the application.

This structure allows a module to be tested or improved without rewriting the entire application.

## 6. Error Handling

Modules should handle expected errors explicitly. Examples include unreadable files, malformed archives, unsupported formats and unavailable reputation services.

A failure in one optional check should be represented clearly rather than silently treated as a clean result.

## 7. Future Improvements

Potential improvements include:

- A graphical user interface.
- Additional file formats.
- More detailed reporting.
- Configurable risk-scoring rules.
- Additional local detection rules.
- Safer optional reputation integrations.