---
name: practices-adr-generate
description: Generates ADRs from installed practices.
---

When this skill is invoked it should generate Architecture Decision Records (ADRs) based on the best practices installed locally.

ADRs are usually located in `spec/adr/` directory (default). If project uses a different location, the skill should respect that configuration.