<!-- id: 01a29841-beac-7c49-bf68-594a5ac977ae -->
# Open Knowledge Format (OKF)

Status: 🟡

Open Knowledge Format (OKF) is an open, vendor-neutral format for representing knowledge as a directory of Markdown files with YAML frontmatter metadata. An OKF bundle is just a directory tree of Markdown documents called concepts. Humans can read them, AI agents can load them verbatim into context, Git can version them, etc. Index files enable progressive disclosure, so an agent can navigate a bundle level by level instead of loading all of it into context.

OKF was introduced by Google Cloud in 2026 and its development has since moved to the [open-knowledge-format](https://github.com/open-knowledge-format/open-knowledge-format) GitHub organization, under the Apache 2.0 license. OKF gained traction fast within the community. However the specification is still not GA (v0.3 at the time of writing). OKF also competes with other emerging approaches to agent knowledge, such as the plain [LLM wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) pattern it formalizes, and it is too early to tell which of them will become the standard.

We recommend trying OKF for new agent-facing knowledge bases (for example data catalogs or project knowledge), but we don't recommend migrating existing knowledge bases to it yet. We will revisit the status once the format stabilizes and we can see how it compares against other emerging knowledge formats.
