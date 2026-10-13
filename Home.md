Project overview, purpose, scope, links to other wiki pages and current development status.

# Safe-Open Wiki

## 1. Project Overview

Safe-Open is a Python-based static file security scanner designed to inspect potentially suspicious files before a user opens them.

The application aims to identify suspicious characteristics in supported files, including PDFs, Microsoft Office documents and ZIP archives. It collects file metadata, examines selected structural indicators, evaluates findings and produces a report.

Safe-Open is being developed as a defensive cybersecurity project to demonstrate file handling, static analysis, risk assessment, software testing and modular application design.

## 2. Problem Statement

Files received through email, websites, messaging platforms and other sources may contain potentially harmful content. Opening an unsafe file can expose a user or computer system to security risks.

Users may not have the technical knowledge or tools needed to identify suspicious files before opening them.

Safe-Open aims to provide a simple way to inspect supported files and highlight characteristics that may require further investigation.

## 3. Project Objectives

The objectives of Safe-Open are to:

- Validate selected files before analysis.
- Collect file metadata and calculate SHA-256 hashes.
- Detect file extension and file signature mismatches.
- Identify selected suspicious indicators in PDFs, Office documents and ZIP archives.
- Assign a risk score based on detected findings.
- Generate a readable scan report.
- Provide useful error messages for invalid or unsupported files.
- Apply modular software design and automated testing.

## 4. Scope

### Included in the project

- File intake and validation.
- File metadata collection and hashing.
- Static analysis of supported file formats.
- Suspicious-indicator detection.
- Risk scoring and report generation.
- Automated testing and documentation.

### Outside the initial scope

- Executing files to observe their behaviour.
- Guaranteeing that a file is completely safe.
- Replacing antivirus or endpoint detection software.
- Automatically deleting or quarantining files.
- Uploading private files to external services without explicit consent.

## 5. Supported File Types

The initial planned formats are:

- PDF: `.pdf`
- Microsoft Word: `.doc`, `.docx`, `.docm`
- Microsoft Excel: `.xls`, `.xlsx`, `.xlsm`
- Microsoft PowerPoint: `.ppt`, `.pptx`, `.pptm`
- ZIP archives: `.zip`

Support for an extension does not necessarily mean that all versions or features of that format can be fully analysed.

## 6. Technologies

- **Python:** Main programming language.
- **Git:** Version control.
- **GitHub:** Source-code hosting, issue tracking and project documentation.
- **pytest:** Planned automated testing framework.
- **SHA-256:** File fingerprinting.
- **JSON:** Planned structured scan-report format.

## 7. Security Disclaimer

Safe-Open performs static analysis, meaning that it examines file properties and content without intentionally executing the submitted file.

A suspicious indicator does not automatically prove that a file is malicious. Similarly, the absence of suspicious indicators does not prove that a file is safe.

Users should continue to follow appropriate security practices and use trusted security tools.

## 8. Wiki Navigation

- [[System Architecture](https://chatgpt.com/c/System-Architecture)](System-Architecture)
- [[File Scanning Workflow](https://chatgpt.com/c/File-Scanning-Workflow)](File-Scanning-Workflow)
- [[Module Design](https://chatgpt.com/c/Module-Design)](Module-Design)
- [[Testing Strategy](https://chatgpt.com/c/Testing-Strategy)](Testing-Strategy)
- [[Development Roadmap and Decisions](https://chatgpt.com/c/Development-Roadmap-and-Decisions)](Development-Roadmap-and-Decisions)

## 9. Current Development Status

The initial project structure, planning documentation and basic file-intake functionality are being developed. Further analysis modules, risk scoring, reporting and automated tests remain part of the development roadmap until implemented and verified.