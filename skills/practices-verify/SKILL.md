---
name: practices-verify
description: Verify that current project follows the curated best practices installed locally.
---

This skill checks the current project against a set of best practices that have been installed locally (usually in `specs/practices`), ensuring adherence to recommended standards and guidelines.

This skill performs verification only and doesn't change the project files or configuration. It may however suggest improvements or actions to align the project with the best practices.

If you find submodules in project, don't verify them. However you should inform the user about their presence and suggest that you can include them in the verification if desired.

## Output

Skill should output a summary of the verification results. Result should be in the form of a table.

Each row of a table should cover one practice. Practice compliance level should be expressed in % and color (red, yellow, green) depending on the level of compliance. Sort rows by compliance level in ascending order. Don't include findings in summary table (user can ask abou them separately). Don't print findings and suggestions for fixes. Instead ask if you should display them.

Also display summary of the overall compliance level (expressed in % and color).

Don't cover removed practicies.
