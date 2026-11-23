# Security Policy

[简体中文](SECURITY.zh-CN.md)

## Supported Versions

Security fixes target the latest stable version listed on
[GitHub Releases](https://github.com/uniquechao/PandaDOS/releases). Plan to upgrade older
installations to the latest stable version as part of remediation. For source builds,
include the commit SHA in your report. Maintainers confirm affected version ranges during
the investigation.

## Reporting a Vulnerability

Send a private report to [unqiuechao@qq.com](mailto:unqiuechao@qq.com).
Keep exploit details for unresolved vulnerabilities and real credentials private when
using public issues, pull requests, or discussions.

Helpful reports include the following information.

- Affected version or commit, installation method, and operating system.
- A description of the issue, potential impact, and prerequisites.
- Minimal reproduction steps or a proof of concept using test identities and fictional data.
- Affected endpoints or components and redacted logs.
- Any attempted mitigation or proposed fix.

Test only on systems you own or have permission to assess. Redact tokens, SSH keys,
databases, agent sessions, and private project information before sharing supporting material.

Maintainers follow up by email after reviewing a report and may request more reproduction
details. Once a vulnerability is confirmed, they coordinate remediation, affected versions,
and a public advisory. Please coordinate disclosure timing so users can apply fixes or
mitigations. Follow-up time depends on severity, reproducibility, and maintainer availability.

Ordinary bugs and feature requests can use the
[issue templates](https://github.com/uniquechao/PandaDOS/issues/new/choose).

## Deployment and Operation

PandaDOS can access terminals, files, Git operations, and authenticated coding-agent sessions.
Treat web access as remote shell access. Bind the service to loopback, use a trusted reverse
proxy with TLS and strong authentication for remote access, and use dedicated service and
executor accounts. Follow [DEPLOY.md](DEPLOY.md) for configuration, backup, and operations.
