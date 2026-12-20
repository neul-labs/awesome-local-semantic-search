# Contribution guidelines

Thank you for helping to improve this list. Please read these guidelines before opening a pull request.

## What belongs on the list

An entry must meet all of the following:

1. **Open source.** It is released under an open source licence. Read the licence file if GitHub does not detect one; "source available" licences with use restrictions do not qualify.
2. **Runs locally.** It helps people search their own files or documents by meaning on hardware they control: a laptop, a workstation or a self-hosted server. Tools that need a cloud service for the core search step do not qualify; if a tool works locally but uses a hosted service for an optional step, the entry should say so.
3. **Relevant.** It is a search app or tool, an embedded vector index or store, a local embedding model runtime, a document parser used for indexing, or a retrieval library. General-purpose tools are included only when they are commonly used for this purpose.
4. **Active.** It has been updated in roughly the last two years and the repository is not archived.
5. **Substantive.** It is not a marketing page, product landing page or marketplace listing. Commercial projects are welcome when the linked page is open source code.

## Entry format

```markdown
- [Name](https://link) - One factual sentence ending with a period.
```

- Use the project's own name and link to its canonical home (usually its repository).
- Keep the description to one sentence. Say what it is and what it does in plain language.
- Use neutral, factual wording. Avoid superlatives, marketing terms and pricing or business language.
- Do not add badges, emoji or star counts.

## Ordering

Entries are ordered alphabetically by name within each section, ignoring case. Place your entry in the right position; do not append it to the end of a section.

## Pull requests

- **One entry per pull request.** This keeps review and discussion focused. Fixes to several existing entries (for example several broken links) may be grouped.
- Use a title of the form `Add <Name> to <Section>`.
- In the description, say why the item meets the criteria above, and link to evidence of recent activity (for example a recent release or commit).
- If a section does not fit your entry, explain in the pull request; new sections need at least three entries.

## Disclose affiliation

If you maintain, work for, or are otherwise affiliated with the project you are adding, say so in the pull request. Affiliated entries are welcome and are judged by the same criteria. The list maintainers mark their own projects with "(maintained by the list authors)" and projects of organisations run by the same people with "(maintained by the list authors' affiliates)".

## AI-assisted contributions

Pull requests written with the help of AI tools are fine. The human opening the pull request is responsible for it and must have opened every link and checked that each description is accurate.

## Link check

Every pull request runs an automated link check (`.github/workflows/links.yml`). It must pass before a pull request can be merged. The same check also runs weekly, and dead links found there are fixed or removed.

## License

By contributing, you agree that your contribution is released under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/).
