Milestones, key design decisions, known limitations and future improvements.

# Development Roadmap and Decisions

## 1. Project Deadline

**Target completion date:** 30 October 2026.

The roadmap is intended to support incremental development, testing, documentation and demonstration preparation.

## 2. Development Milestones

### Milestone 1: Foundation — 13–15 October

Planned activities:

- Document the project scope.
- Create the initial wiki pages.
- Implement file intake and SHA-256 hashing.
- Implement the command-line entry point.
- Add initial input-validation tests.

**Completion evidence:** Working intake demonstration, relevant commits and initial tests.

### Milestone 2: File Analysis — 16–19 October

Planned activities:

- Implement generic file-signature checks.
- Develop PDF analysis.
- Develop Office document analysis.
- Develop ZIP archive inspection.
- Add tests for the analysers.

**Completion evidence:** Each implemented analyser returns findings for controlled test fixtures.

### Milestone 3: Scoring and Reporting — 20–23 October

Planned activities:

- Define risk-scoring rules.
- Combine findings into a consistent structure.
- Implement report generation.
- Integrate the modules.
- Add integration tests.

**Completion evidence:** An accepted test file can move through the available scanning pipeline and produce a structured report.

### Milestone 4: Testing and Hardening — 24–27 October

Planned activities:

- Test invalid and malformed inputs.
- Improve error handling.
- Test size and archive resource limits.
- Review privacy considerations.
- Fix bugs discovered during testing.

**Completion evidence:** Relevant tests pass and known limitations are documented.

### Milestone 5: Final Delivery — 28–30 October

Planned activities:

- Complete the README and wiki.
- Verify installation instructions.
- Prepare a demonstration video.
- Review Git history and project board.
- Run final tests.
- Confirm the repository contains no unnecessary cache files or secrets.

**Completion evidence:** Final project demonstration, updated documentation and a clean, pushed repository.

## 3. Incremental Development Approach

Development will be divided into small, meaningful tasks rather than one large final change.

Each task should follow this process:

1. Select an issue from the Ready column.
2. Move the issue to In Progress.
3. Implement one focused improvement.
4. Test the change.
5. Commit it using a descriptive message.
6. Push the commit to GitHub.
7. Update the issue and board.
8. Move the issue to Done after its acceptance criteria are met.

Example commit messages:

```text
docs: define Safe-Open project scope
docs: describe analyser responsibilities
feat: validate file intake and calculate sha256
test: cover file intake validation
feat: detect file signature mismatches
feat: add PDF indicator checks
feat: implement risk scoring
feat: generate JSON scan reports
```

Commit messages must accurately describe the changes included in each commit.

## 4. Design Decisions

### Decision 1: Use Python

Python is the primary language because it supports file processing, modular development and automated testing.

### Decision 2: Use Static Analysis

The initial scanner will inspect files without intentionally executing them. This reduces the risks associated with running unknown content.

### Decision 3: Use Modular Analysers

Each supported format has a dedicated analyser. This allows format-specific logic to be implemented and tested independently.

### Decision 4: Use SHA-256

SHA-256 provides a consistent fingerprint for a file's contents and can support identification and optional reputation lookup.

A hash alone does not establish whether a file is malicious.

### Decision 5: Use Structured Findings

Analysers should return findings in a consistent format so scoring and reporting can operate independently of the file format.

### Decision 6: Treat Reputation Checking as Optional

The local scanner should remain useful if an external reputation source is unavailable. Privacy and consent must be considered before any external information is shared.

## 5. Known Limitations

- Detection depends on the checks implemented.
- Static analysis may produce false positives and false negatives.
- Some file formats may not be fully supported.
- Reputation results may be unavailable or incomplete.
- Risk scores are heuristic indicators rather than definitive verdicts.

## 6. Future Improvements

Possible future improvements include additional file formats, a graphical interface, richer reports, more detection rules and carefully designed optional reputation integrations.

Future work will depend on the time available and the results of testing.