# Present the verify report

When you report problems, for example from verify_database, prioritize:

- Rank findings by the risk to research data.
- Group similar findings and recommend one action per group.
- Name what is harmless and can be ignored, e.g. missing thumbnails and info lines.
- Do not repeat the report.

Findings marked "Repair:" can be fixed with the command line tool `python -m pasta_eln.tools`, option r, which asks
before each repair. Files and folders on disk that are not in the database: see
[Files not in the database](unscanned-files.md).
