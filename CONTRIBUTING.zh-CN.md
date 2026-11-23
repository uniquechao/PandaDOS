# 参与 PandaDOS 贡献

[English](CONTRIBUTING.md)

欢迎贡献代码、文档、翻译、测试和无障碍改进。参与交流时请遵守
[社区行为准则](CODE_OF_CONDUCT.zh-CN.md)。Issue 和 Pull Request 均可使用中文或英文。

## 选择反馈入口

- 可复现的故障请使用[故障报告表单](https://github.com/uniquechao/PandaDOS/issues/new?template=bug_report.yml)。
- 功能建议请使用[功能建议表单](https://github.com/uniquechao/PandaDOS/issues/new?template=feature_request.yml)，说明使用场景和期望结果。
- 无障碍问题请使用[无障碍反馈表单](https://github.com/uniquechao/PandaDOS/issues/new?template=accessibility.yml)。
- 安全漏洞请按[安全政策](SECURITY.zh-CN.md)私下报告。

提交前先搜索已有的 Issue 和 Pull Request。涉及较大行为变化或架构调整时，先在 Issue 中讨论
问题和方案。小修复和文档改进可以直接提交 Pull Request。

## 准备开发环境

开发需要 Bun、Git 和 tmux。连接真实编程代理时，执行机还需要已登录的 Claude Code 或 Codex CLI。
运行环境配置见 [README.zh-CN.md](README.zh-CN.md) 和 [DEPLOY.md](DEPLOY.md)。

先将仓库 Fork 到自己的账号，再克隆并建立分支。

```bash
git clone https://github.com/YOUR-USERNAME/PandaDOS.git
cd PandaDOS
git switch -c fix/describe-your-change
bun install --frozen-lockfile
```

修改前阅读 [CLAUDE.md](CLAUDE.md) 和 [AGENTS.md](AGENTS.md)，了解工程约定、模块边界和安全要求。
测试代理执行流程时使用可丢弃的仓库、临时数据和示例身份。

## 保持改动聚焦

- 遵循 `core ← executor ← issues ← agents` 的依赖方向，`web` 和 `notify` 位于应用边界。
  执行机操作通过 `ExecutorDriver` 完成。
- 代码、文档和测试围绕当前问题展开。在 Pull Request 中说明 API、数据库迁移、运行行为
  或部署要求的变化。
- 产品文案和翻译遵循[国际化贡献指南](docs/i18n-contributing.zh-CN.md)。公开文档以英文为主，
  同时提供对应的 `*.zh-CN.md` 中文版本。
- 修改交互时参照[无障碍说明](ACCESSIBILITY.zh-CN.md)，检查受影响控件的键盘操作、焦点可见性、
  标签和窄屏布局。
- 使用 AI 工具后，仍需逐项审阅完整差异，核对命令、内容、依赖和测试，并对提交的改动负责。
- 提交和反馈中保护凭据、`.env`、数据库、SSH 私钥、代理会话及私人项目数据。
  分享前脱敏日志和截图，提交时排除生成的构建产物。

## 验证改动

开发期间运行相关测试。提交代码改动前，在仓库根目录完成以下检查，并在 Pull Request 中记录实际结果。

```bash
bun run check-i18n
bun run typecheck
bun test
bun run build-ui
git diff --check
```

文档和模板改动还需检查链接、示例、Markdown 和 YAML 语法。
对未能运行的检查，请说明原因，方便维护者评审。

## 提交 Pull Request

1. 将分支推送到自己的 Fork，向 `uniquechao/PandaDOS` 的 `main` 分支提交 Pull Request。
2. 说明问题、改动后的行为，以及关联的 Issue。
3. 填写 Pull Request 模板，附上验证结果和相关界面截图。
4. 根据评审反馈提交聚焦的后续修改。

合并前，维护者可能要求进一步调整。贡献内容将按项目的 [Apache License 2.0](LICENSE) 发布。
请确认自己有权提交所贡献的内容。
