---
name: practices-verify
description: Verify that current project follows the curated best practices installed locally.
---

This skill checks the current project against a set of best practices that have been installed locally (usually in `specs/practices`), ensuring adherence to recommended standards and guidelines.

This skill performs verification only and doesn't change the project files or configuration. It may however suggest improvements or actions to align the project with the best practices.

## Output

Skill should output a summary of the verification results, indicating which best practices are being followed and which are not. The output may include:

- A list of practices that are correctly implemented.
- A list of practices that are missing or incorrectly implemented.
- Recommendations for fixing any issues found.
- Overall status indicating whether the project meets the required best practices.