# Accessibility

[简体中文](ACCESSIBILITY.zh-CN.md)

PandaDOS aims to make its web workspace usable by people with a range of abilities,
devices, and input methods. Accessibility improvements and reports are welcome.

## Scope and design goals

This statement covers the PandaDOS web interface on desktop and mobile devices, including
project navigation, issue management, conversations, approvals, and the browser workspace.
The [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/)
provide a reference for improvements to keyboard operation, focus handling, labels,
contrast, text scaling, and status feedback.

When contributing UI changes, check that users can reach and operate controls with a
keyboard, see the active focus, understand form labels and errors, and read content when
zooming or using a narrow viewport. Use semantic elements and accessible names, and
provide text alternatives for informative images.

## Testing coverage and areas for review

A documented browser and assistive-technology compatibility matrix and a formal conformance
assessment are still needed. Reports should include the browser, operating system, and
assistive technology so specific combinations can be evaluated.

Areas requiring particular attention include the embedded terminal, rapidly updating agent
output, file and Git views, and modal dialogs. Terminal interaction also depends on xterm.js,
the executor, and the CLI application running inside it. Those components can affect keyboard
shortcuts and how output is presented to assistive technology.

## Report a barrier

Use the [accessibility issue form](https://github.com/uniquechao/PandaDOS/issues/new?template=accessibility.yml)
or email the maintainer if the issue includes private information. Private reports can be sent to
[unqiuechao@qq.com](mailto:unqiuechao@qq.com).

Please include the affected screen or workflow, reproduction steps, expected behavior,
PandaDOS version, browser and operating system, and any assistive technology or relevant
settings. Redacted screenshots, recordings, and possible workarounds are helpful when available.

Maintainers review reports and may ask for further details to reproduce the barrier. Fixes
and workarounds can be tracked in the associated issue. Response and resolution times depend
on severity, reproducibility, and maintainer availability.
