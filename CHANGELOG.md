# 变更记录

遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/) 和 [SemVer](https://semver.org/lang/zh-CN/)。

## [1.0.1](https://github.com/xuguosheng110/rdk-plugin-claude-code/releases/tag/v1.0.1) - 2026-12-30

- 限制发现子进程和名称解析时间，改进 Linux USB 直连、串口芯片和权限识别。
- 保留原串口错误码并提示原因，乱码时给出速率建议。Linux 过滤不可移动盘和属性不明的介质。
- 移除与四份技能同名的命令副本，保留原斜杠调用名，修复重复展示。
- Linux Claude Code 2.1.296 验证目录、插件与市场清单、本地安装、四个技能、双 MCP 连接及 PreToolUse 注册。按清单单独调用入口和 Hook，未做模型对话。

## [1.0.0](https://github.com/xuguosheng110/rdk-plugin-claude-code/releases/tag/v1.0.0) - 2026-12-30

### 新增

- Claude Code 的 RDK 硬件插件首个正式版本。通过本地市场安装命令、技能、双 MCP 和 PreToolUse。
- 基于 [rdk-hardware-mcp v1.0.0](https://github.com/xuguosheng110/rdk-hardware-mcp/releases/tag/v1.0.0)，提供 11 个本地工具、7 个只读知识工具及四份工作流技能。
- 提供独立包、校验清单、安装和开发文档及 Node 22 CI。

### 适配与安全

- `.claude-plugin/` 定义插件与市场，`commands/` 提供命令。保留 `.mcp.json` 和 `hooks/hooks.json` 中的 `${CLAUDE_PLUGIN_ROOT}`。PreToolUse 拒绝写 stderr 并退出 2，正常输入交回宿主。
- 串口被动采集、单回车唤醒和提示识别，USB 直连保留 IPv6 作用域。镜像摘要、整盘身份和单次确认分阶段检查。

### 验证与限制

- Claude Code 2.1.358 · 临时 CLI 验证过目录、清单和市场。本机未安装 Claude，未做真实会话加载。
- X5 的 115200 已实测英文登录和密码提示，多串口及串口认证未测。USB IPv6 直连仅验证 TCP 22 可达，未认证。六块板经独立 SSH 路径做过 BPU 短测，USB 摄像头预览仅覆盖 X5、S100、S100P。未做 GUI 端到端、真实写盘、实机配网、Windows 或 Linux 开发机硬件验收。Claude 未在本机安装。离线样图不证明相机可用，端口开放不证明 SSH 已登录。
