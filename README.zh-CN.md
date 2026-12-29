# macOS Launchpad Organizer

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/songoao25/macos-launchpad-organizer)](https://github.com/songoao25/macos-launchpad-organizer/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/songoao25/macos-launchpad-organizer)](https://github.com/songoao25/macos-launchpad-organizer/forks)
[![Last commit](https://img.shields.io/github/last-commit/songoao25/macos-launchpad-organizer)](https://github.com/songoao25/macos-launchpad-organizer/commits)
[![Issues](https://img.shields.io/github/issues/songoao25/macos-launchpad-organizer)](https://github.com/songoao25/macos-launchpad-organizer/issues)

[English](README.md) | **简体中文**

[![Validate](https://github.com/songoao25/macos-launchpad-organizer/actions/workflows/validate.yml/badge.svg)](https://github.com/songoao25/macos-launchpad-organizer/actions/workflows/validate.yml)
[![Release](https://img.shields.io/github/v/release/songoao25/macos-launchpad-organizer?display_name=tag)](https://github.com/songoao25/macos-launchpad-organizer/releases)
[![Codex skill](https://img.shields.io/badge/Codex-skill-412991)](SKILL.md)

一个用于**规划与校验**的 Codex 技能，安全地批量整理 **macOS 原生 Launchpad（启动台）**。
它帮 Agent 盘点当前布局、调研不熟悉的 App、给出自然的文件夹命名建议，并校验审核过的布局有没有遗漏或重复。
**它不含写数据库的能力。**

## 范围

- 保留 macOS 原生 Launchpad，**不是**替代品启动器。
- 任何外部写入方改动原生布局前，都必须先获得用户明确批准。
- 不打包、也不推荐任何私有数据库写入方。布局校验器是只读的。
- 不支持 macOS Tahoe 26+ 的原生 Launchpad 整理——Apple 在该版本移除了这个功能。

动手写入前先读[兼容性策略](docs/COMPATIBILITY.md)与[写入方契约](docs/WRITER-CONTRACT.md)。

## 特点

- 规划有目的性的自然文件夹，而不是笼统的自动分类。
- 以导出的布局为准，任何可见 App 都不会被悄悄丢掉。
- 交给写入方之前，先检查遗漏、重复、根级图标、页数与空文件夹。
- 把私有数据库写入方当成显式的信任边界，而不是把风险藏起来。

## 为什么做成技能，而不是一篇拖拽教程？

当 Launchpad 里 App 很多时，手工整理又慢又容易出错。这个技能给 Agent 一套谨慎的流程：

1. 用与当前 macOS 版本兼容的写入方导出一份独立备份。
2. 读取导出文件里的**每一个 App**，而不只是磁盘上能找到的那些。
3. 对不熟悉的软件，查 bundle 元数据与权威产品页。
4. 给出一份完整、人能读懂的文件夹方案请你批准。
5. 在单独的写入方执行前后，分别校验这套布局。

该技能会在用户的 App 确实需要细分时，区分 `AI`、`剪辑`、`看视频`、`听音乐`、`截图和录屏`，
不会默认满足于笼统分类。

## 安装到 Codex

克隆仓库，再把项目文件夹复制进 Codex 的技能目录：

```sh
git clone https://github.com/songoao25/macos-launchpad-organizer.git
cp -R macos-launchpad-organizer ~/.codex/skills/
```

技能没马上出现就重启或刷新 Codex。用法：

```text
Use $macos-launchpad-organizer to audit and organize my native macOS Launchpad.
```

## 项目结构

| 路径 | 用途 |
| --- | --- |
| `SKILL.md` | Codex 在处理原生 Launchpad 整理请求时加载的指令 |
| `scripts/validate_layout.rb` | 只读的 YAML 方案与结果校验器 |
| `tests/` | 公开的正例与反例校验夹具 |
| `docs/` | 兼容性、外部写入方与发版说明 |

## 校验一套布局

校验器接受 Launchpad 导出工具（如 `lporg`）常用的 YAML 结构：把基线导出与目标布局对比，
**绝不写入 macOS**。

```sh
ruby scripts/validate_layout.rb \
  --baseline path/to/launchpad-before.yml \
  --target path/to/launchpad-organized.yml \
  --one-page --folders-only --no-empty-folders
```

它会拒绝：

- 缺失或多出来的 App；
- 基线或目标里的重名；
- 要求「只留文件夹」时仍有根级 App；
- 要求单页时出现多个根页；
- 空文件夹；
- 嵌套文件夹或重复的文件夹名（与常见的 `lporg` 文件夹页格式不兼容）；
- 格式错误或过大的 YAML 输入。

## 测试

跑公开的夹具套件：

```sh
ruby tests/run.rb
```

覆盖合法布局，以及重复、缺失、根级、多页、空文件夹、格式错误等失败路径。

## 隐私与安全

**绝不**提交真实导出、备份、SQLite 数据库、WAL/SHM 文件、截图、日志、账号标识或文件系统路径。
`.gitignore` 已拦下常见的布局与数据库文件；仓库里有意保留的 YAML 只有技能元数据与公开测试夹具。

不要声称「重启 Dock」就证明了完整重启后仍然保留。写入方建了部分文件夹、但报了警告或非零退出时，
不要直接重试私有数据库写入。

## 发布版本

按[发版清单](docs/RELEASING.md)操作，并在仓库设置里打开私有漏洞报告。
`scripts/package_release.sh X.Y.Z` 会从已提交的树生成干净的 ZIP 与 SHA-256 校验值，顶层文件夹名正确。

## 贡献与安全

- [贡献指南](CONTRIBUTING.md)
- [安全策略](SECURITY.md)
- [变更记录](CHANGELOG.md)

## 社区贡献与致谢

<!-- COMMUNITY-CREDITS:START -->

感谢每一位通过代码、报告、测试、建议和有价值的问题帮助项目的人。未直接合并的 PR 也可以获得如实致谢；这不是 Git 提交作者统计。

目前尚无核实的外部贡献记录。欢迎通过 Issue 或 PR 分享你的发现。

[贡献依据与记录](CONTRIBUTORS.md) · [贡献指南](CONTRIBUTING.md)

<!-- COMMUNITY-CREDITS:END -->

## 许可证

采用 [MITNC-1.0](LICENSE)（MIT + No Claude）许可：除 Anthropic, PBC 及其关联方外，任何人均可按 MIT 式条款使用。
