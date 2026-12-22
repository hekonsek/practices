<!-- id: 01a29ccd-fd41-7875-8a26-710d3b8c3af4 -->
# Official OKF skills

Status: 🟡

To produce and use [OKF](01-okf.md) bundles reliably, AI agents need to know the specification: required frontmatter keys, reserved file names, trust and freshness rules, etc. The official [OKF repository](https://github.com/open-knowledge-format/open-knowledge-format) ships two [Agent Skills](../../skills/01-skills.md) that teach agents exactly that:
- [`okf-generate`](https://github.com/open-knowledge-format/open-knowledge-format/tree/main/skills/okf-generate) creates, updates, migrates and validates OKF bundles
- [`okf-consume`](https://github.com/open-knowledge-format/open-knowledge-format/tree/main/skills/okf-consume) answers questions from a bundle and reports the trust tier, freshness and attestation status of every concept it used


Community OKF skills are emerging as well, but we prefer sticking to the standard before reaching for community alternatives. The official skills live in the same repository as the specification, so they are updated together with the format and are the reference interpretation of it. Community skills may lag behind specification changes or introduce their own conventions on top of it. Consider community skills only when the official ones don't cover your use case. If you decide to try OKF, we recommend using the official skills with it.
