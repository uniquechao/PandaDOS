# Contributing to PandaDOS

[简体中文](CONTRIBUTING.zh-CN.md)

Contributions to code, documentation, translations, tests, and accessibility are welcome.
Please follow our [Code of Conduct](CODE_OF_CONDUCT.md). Issues and pull requests may be
written in English or Chinese.

## Choose the right channel

- Report reproducible defects with the [bug report form](https://github.com/uniquechao/PandaDOS/issues/new?template=bug_report.yml).
- Describe a use case and its desired outcome with the [feature request form](https://github.com/uniquechao/PandaDOS/issues/new?template=feature_request.yml).
- Report barriers with the [accessibility form](https://github.com/uniquechao/PandaDOS/issues/new?template=accessibility.yml).
- Report vulnerabilities privately using the [security policy](SECURITY.md).

Search existing issues and pull requests before opening one. For a substantial behavior or
architecture change, discuss the problem and approach in an issue before starting implementation.
Small fixes and documentation improvements can go directly to a pull request.

## Set up a development checkout

You need Bun, Git, and tmux. Working with real agents also requires an authenticated
Claude Code or Codex CLI on the executor. Follow [README.md](README.md) and
[DEPLOY.md](DEPLOY.md) for runtime setup.

```bash
git clone https://github.com/YOUR-USERNAME/PandaDOS.git
cd PandaDOS
git switch -c fix/describe-your-change
bun install --frozen-lockfile
```

Fork the repository into your account before cloning it. Read [CLAUDE.md](CLAUDE.md) and
[AGENTS.md](AGENTS.md) for the engineering conventions, module boundaries, and safety requirements.
Use disposable repositories, temporary data, and example identities when testing agent workflows.

## Make a focused change

- Follow the dependency direction `core ← executor ← issues ← agents`, with `web` and
  `notify` at the application boundary. Route executor operations through `ExecutorDriver`.
- Keep code, documentation, and tests relevant to the reported problem. Explain changes to
  APIs, database migrations, runtime behavior, or deployment requirements in the pull request.
- Use the [localization guide](docs/i18n-contributing.md) for product text and translations.
  Public documentation uses English with a corresponding `*.zh-CN.md` document.
- Follow [ACCESSIBILITY.md](ACCESSIBILITY.md) when changing user interactions. Check keyboard
  access, focus visibility, readable labels, and narrow-screen layouts for affected controls.
- If an AI tool helped, review the complete diff yourself and verify commands, claims,
  dependencies, and tests. You are responsible for the submitted contribution.
- Keep credentials, `.env` files, databases, SSH keys, agent sessions, private project data,
  and generated build outputs out of commits. Redact logs and screenshots before sharing them.

## Verify the change

Run the relevant tests while working. Before submitting code changes, run the repository checks
from the root directory and include their actual results in the pull request.

```bash
bun run check-i18n
bun run typecheck
bun test
bun run build-ui
git diff --check
```

For documentation or template changes, also check links, examples, Markdown, and YAML syntax.
Describe any check you could not run and its reason so reviewers can assess the result.

## Submit a pull request

1. Push your branch to your fork and open a pull request against `uniquechao/PandaDOS`'s `main` branch.
2. Explain the problem, the resulting behavior, and the related issue, if there is one.
3. Fill in the pull request template with verification results and relevant UI screenshots.
4. Respond to review feedback with focused follow-up commits.

Maintainers may ask for revisions before merging. Contributions are distributed under the
project's [Apache License 2.0](LICENSE). Submit only material you have the right to contribute.
