The sequence of steps followed when a user submits a file.

# File Scanning Workflow

## 1. Purpose

This page describes the intended sequence of operations performed when a user submits a file to Safe-Open.

The workflow is designed to validate the file first, analyse it without executing it and present findings in a structured report.

## 2. Workflow Diagram

```mermaid
flowchart TD
    A[Start Safe-Open] --> B[Enter file path]
    B --> C{File exists and is regular?}
    C -- No --> D[Display validation error]
    C -- Yes --> E{Extension supported?}
    E -- No --> D
    E -- Yes --> F{File size within limits?}
    F -- No --> D
    F -- Yes --> G[Calculate SHA-256]
    G --> H[Inspect file signature]
    H --> I[Select format analyser]
    I --> J[Collect findings]
    J --> K[Calculate risk score]
    K --> L[Generate report]
    L --> M[Display findings]
    M --> N[End]
    D --> N
```

## 3. Workflow Steps

### Step 1: File Selection

The user enters the path to the file they want to inspect.

The application accepts a path as input and passes it to the intake module.

### Step 2: Initial Validation

The intake module checks whether:

- The path exists.
- The path points to a regular file.
- The extension is supported.
- The file is not empty.
- The file does not exceed the configured maximum size.

If a validation check fails, the application displays an error and stops processing that file.

### Step 3: Metadata Collection

The application collects basic metadata such as:

- File name.
- File size.
- File extension.
- SHA-256 hash.

The hash is a fingerprint of the file's contents. It can help identify whether two files have identical contents, but it does not determine whether a file is malicious.

### Step 4: Generic Checks

The generic analyser examines basic file characteristics, including the relationship between the file's extension and its detected signature.

For example, a file named `invoice.pdf` that contains a Windows executable signature may be flagged for investigation.

A mismatch is suspicious, but it is not conclusive proof of malware.

### Step 5: Format-Specific Analysis

The application selects the relevant analyser based on the detected format.

- PDF files are sent to the PDF analyser.
- Microsoft Office files are sent to the Office analyser.
- ZIP archives are sent to the archive analyser.

Unsupported or unknown formats should be handled safely and reported clearly.

### Step 6: Finding Collection

Each analyser returns structured findings describing the indicators it detected.

A finding should ideally include:

- A finding identifier.
- A description.
- A severity.
- Evidence or the reason for the finding.
- The analyser that produced it.

### Step 7: Risk Assessment

The scoring module evaluates the findings according to documented rules.

The application maps the resulting score to a risk level. The score should reflect the findings collected and should not be presented as a guarantee that the file is safe or malicious.

### Step 8: Report Generation

The reporting module combines the metadata, findings, score, risk level and disclaimer into a readable report.

The initial report format is planned to be JSON.

### Step 9: Display Results

The application presents the result to the user, including relevant findings and any limitations.

The user should be encouraged to treat suspicious results cautiously.

## 4. Error Handling

Safe-Open should handle:

- Missing files.
- Directories supplied instead of files.
- Unsupported extensions.
- Empty files.
- Files exceeding the size limit.
- Unrecognised file signatures.
- Corrupted documents and archives.
- Errors from optional external reputation services.

Errors should be recorded or displayed clearly without exposing unnecessary sensitive information.

## 5. Security Considerations

- Do not execute the submitted file.
- Do not execute document macros or embedded scripts.
- Do not extract archives without appropriate safeguards.
- Limit processing time, file size and archive resources.
- Avoid uploading private file contents to third-party services.
- Treat file contents and filenames as untrusted input.

## 6. Expected Output

A completed scan should provide:

1. File metadata.
2. SHA-256 hash.
3. Detected file type, where supported.
4. Findings from the applicable analysers.
5. A risk score and risk level.
6. A summary explaining the result.
7. A disclaimer describing the limitations of static analysis.