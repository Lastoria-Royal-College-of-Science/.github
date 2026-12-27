# Contributing to LRCS projects

The Lastoria Royal College of Science (LRCS) welcomes contributions to its software, teaching materials, and research projects. You can contribute by reporting a problem, correcting an explanation, translating a lesson, or improving code and tests.

## Getting started

Read the project's README and follow the [LRCS Code of Conduct](https://github.com/Lastoria-Royal-College-of-Science/.github/blob/main/CODE_OF_CONDUCT.md). These guidelines apply by default. If the repository provides its own contribution guide, start there. Project-specific instructions take precedence where they differ.

For a change intended for an upstream project, follow that project's contribution process.

## Reporting issues

Search existing issues first. Use the project's issue template when available. Include the steps to reproduce the problem, the expected and actual results, and relevant version information. For a content correction, identify the affected passage, formula, or figure and explain the proposed correction.

Use a small, shareable example. For sensitive reports, follow [Security and privacy](#security-and-privacy).

## Proposing changes

For changes that affect scientific assumptions, course structure, public interfaces, or major dependencies, discuss the intended outcome and trade-offs with maintainers in an issue or discussion before starting substantial work.

## Preparing changes

Follow the project's setup instructions, use its existing tools, and keep unrelated edits separate. Update examples and documentation when behavior changes. Add a regression test for a bug fix where practical and run the checks relevant to your changes.

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/) with a concise English subject that describes the change.

```text
docs: clarify the units in the worked example
```

```text
fix: preserve significant figures in exported results
```

## Pull requests

Target the repository's default branch unless the project specifies another target. Keep each pull request focused on one change and use the project's template when available.

- Explain the problem, the change, and its effect on users or maintainers. Link related issues.
- List the checks you ran and their results. Identify any checks you skipped and explain why.
- Include a before-and-after example, screenshot, or sample output when it helps reviewers assess the change.

## Code review

Explain the reasoning behind feedback and distinguish required changes from suggestions and questions. [Conventional Comments](https://conventionalcomments.org/) can help make that distinction clear. When revising a contribution, address the feedback and repeat any affected checks.

## Research and educational content

Cite sources for claims, data, and adapted material. Respect the project's license and preserve required attribution. Distinguish published findings, theoretical analysis, simulations, and illustrative examples. For numerical results, include enough information about inputs, units, assumptions, and methods for a reviewer to reproduce the result.

## Responsible use of AI

Before asking an AI tool to make changes, read the project's README and contribution guidelines. Ask the tool to read them and identify the rules and checks that apply to your task. If it cannot access the files, provide the relevant excerpts you are authorized to share.

You remain responsible for contributions prepared with AI assistance. Review the changes, verify claims and references against their sources, and check that you can explain the result.

## Security and privacy

Follow the project's security policy when available. Report suspected vulnerabilities privately to the maintainers. Keep exploit details and sensitive reproduction steps out of public issues and pull requests.

Check diffs, logs, screenshots, and attachments for credentials, personal information, and unpublished material before sharing them. Do not send restricted information to third-party services, including AI tools, without authorization.
