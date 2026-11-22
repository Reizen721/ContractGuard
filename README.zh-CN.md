# ContractGuard

**找出 OpenAPI 变更会影响哪些 TypeScript 调用方，并在应用补丁前验证迁移方案。**

[English](README.md) · [使用指南](docs/v2.0-user-guide.md) · [发布说明](docs/releases/v2.0.0.zh-CN.md)

[![CI](https://github.com/Reizen721/ContractGuard/actions/workflows/ci.yml/badge.svg)](https://github.com/Reizen721/ContractGuard/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Reizen721/ContractGuard)](https://github.com/Reizen721/ContractGuard/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js-%3E%3D22.13-43853d.svg)](package.json)

ContractGuard 是本地运行的 OpenAPI 3.0/3.1 兼容性审查工作台。它比较已发布契约与候选契约，定位受影响的 TypeScript 调用代码，并记录哪些测试或输入触发失败。可通过网页、CLI 或支持 MCP 的编程 Agent 使用。契约对比、固定流程审查和符号修复均可在无模型的情况下运行。

| 使用场景 | 可查看的证据 |
| --- | --- |
| **对比契约** | 从基线到候选版本的差异、破坏性变更、契约位置和覆盖缺口。Agent 审查可结合原生规则和固定版本的官方 oasdiff。 |
| **审查已有项目** | 调用位置、响应重放结果，以及已注册项目在基线、候选和补丁副本上运行已有 Node/Vitest 测试的结果。 |
| **验证调用方补丁** | 供审阅的统一 diff、四项验证结果，以及推动每轮修改的反例。 |

## 快速开始

需要 **Node.js 22.13 及以上**和 **pnpm 11.19.0**。可用 `npm install --global pnpm@11.19.0` 安装 pnpm。若 PowerShell 限制脚本执行，可使用 `npm.cmd` 和 `pnpm.cmd`。

```bash
git clone https://github.com/Reizen721/ContractGuard.git
cd ContractGuard
pnpm install --frozen-lockfile
pnpm build
pnpm contractguard cegar --preset preset-nested-nullable
```

这个预设使用 ContractGuard 原生引擎，以符号模式运行。示例把订单字段 `reviewerName` 迁移到 `reviewer.name`，并允许 `reviewer` 为 `null`。

| 修复轮次 | 报告中的结果 |
| --- | --- |
| 第 1 轮 | 已有单元测试通过。生成的 `reviewer: null` 输入触发 `TypeError`。 |
| 第 2 轮 | 加入空值保护后，调用方能处理该输入。四项检查全部通过，补丁标记为 `verified`。 |

调用方补丁通过验证后，命令返回退出码 **0**。原始 API 契约的发布门禁仍为 `blocked`。

## 打开网页工作台

运行 `pnpm start` 后，打开 [127.0.0.1:8080](http://127.0.0.1:8080)。进入 **自修复 Agent** 可运行同一预设，使用页面上的语言按钮可在简体中文和英文之间切换。Windows 下也可运行 `.\start-contractguard.bat --install --no-ai`，一次完成依赖和固定版本 oasdiff 的安装、构建与启动。

![ContractGuard 网页工作台中的基线与候选契约输入](docs/assets/v2.0-workbench.png)

## 用已有测试复现回归

内置项目 `orders-migration` 把 `customerName` 改为 `displayName`，使用显式字段映射，并在项目的三个副本上运行同一组测试。

```bash
pnpm contractguard review-project orders-migration --registry fixtures/project-tests/demo-registry.json --format markdown --fail-on never
```

| 测试阶段 | 预期结果 |
| --- | --- |
| 基线 | 2 项通过 |
| 候选 | 1 项通过，1 项失败 |
| 补丁 | 2 项通过 |

如需在网页中运行此示例，先用 `pnpm engine:install` 安装固定版本的引擎，再停止已有服务并加载示例注册表。macOS 或 Linux 用户在仓库根目录运行以下命令。

```bash
CONTRACTGUARD_PROJECT_CONFIG="$PWD/fixtures/project-tests/demo-registry.json" pnpm start
```

Windows 用户在仓库根目录运行 `.\start-contractguard.bat --projects .\fixtures\project-tests\demo-registry.json --no-ai`。在 **Agent 审查**中选择已注册项目 `orders-migration`，以 **Workflow** 模式运行。参见[项目注册说明](docs/v1.8-project-agent.md)。

## 调用方补丁如何验证

反例引导的抽象精化（CEGAR）在多文件 TypeScript 程序中追踪受影响的字段，生成候选补丁，再根据失败证据指导下一轮修改。它会构造候选契约允许的边界输入，例如缺失字段、空数组、空值或新增枚举值。

| 验证项 | 可查看的证据 |
| --- | --- |
| TypeScript 类型检查 | 针对所提供调用方源码的严格类型检查结果 |
| 已有行为 | 所提供的 `node --test` 测试结果 |
| 出站请求 | 捕获的请求与候选契约的校验结果 |
| 边界输入 | 生成的反例在调用方入口上的重放结果 |

补丁以 diff 形式供审阅。验证结论适用于所提供的文件、测试和生成的输入。即使调用方补丁通过验证，报告仍保留原始契约的发布判定。

在内置的 ContractBench 评估中，22 个回归用例有 14 个在首轮通过补丁验证，22 个均在四轮内通过。评估还包含 2 个对照用例。用 `pnpm benchmark:cegar` 可复现评估。参见[基准报告](benchmarks/contractbench/REPORT.md)与 [CEGAR 架构](docs/CEGAR_AGENT_ARCHITECTURE.md)。

## 命令行与 CI

```bash
pnpm demo
pnpm contractguard compare fixtures/petstore-v1.yaml fixtures/petstore-v2-breaking.yaml --format markdown --output contractguard-report.md --fail-on breaking
```

使用 `--fail-on breaking` 时，`compare` 发现破坏性变更返回退出码 **2**，未达到该阈值返回 **0**，命令或处理出错返回 **1**。本地多文件契约可加 `--bundle`。如需结合两个契约引擎，先用 `pnpm engine:install` 安装 oasdiff，再使用 `agent` 命令。参见 [GitHub Actions 示例](examples/github-actions-contractguard.yml)与[引擎能力说明](docs/oasdiff-capabilities.md)。

## 通过 MCP 接入编程 Agent

保持本地服务运行，再执行 `pnpm plugin:prepare`，插件和客户端配置会生成到 `.tools/agent-plugin/`。已安装 Codex CLI 时，可用 `pnpm plugin:prepare --codex` 注册。若服务使用其他端口，可加 `--api-url http://127.0.0.1:18083`。MCP 使用本地 stdio，连接同一服务的网页和 MCP 客户端可以查看同一批已保存报告。参见 [MCP 与模型配置指南](docs/v2.0-user-guide.md)。

可用下方提示词调用 `contractguard_run_cegar`，再用 `contractguard_get_cegar_run` 查看各轮记录与补丁，或用 `contractguard_export_cegar_run` 导出完整报告。

> 以 symbolic 模式运行 ContractGuard 的 `preset-nested-nullable` 预设，展示第一轮反例、四项检查结果和最终 diff。保留源文件原样。

**Workflow** 审查和 **symbolic** 修复在本地执行。可选的模型模式与 AI 报告解读使用已配置的模型服务，例如 DeepSeek。API 密钥留在服务进程中。参见[模型配置](docs/v2.0-user-guide.md#5-配置-deepseek)。

## 能力范围与文档

- 契约对比支持解析指定范围内的本地引用，并报告覆盖缺口。参见[兼容性规则](docs/compatibility-rules.md)。
- AST 重放使用响应样例解释支持范围内的 TypeScript。已注册的项目测试与 CEGAR 验证会在临时副本中执行代码，请使用可信的源码与依赖。CEGAR 在 Node 层拦截支持的 HTTP 请求，进程隔离也在 Node 层实现。参见[调用方重放](docs/v1.7-caller-migration.md)与 [CEGAR 验证器](docs/CEGAR_AGENT_ARCHITECTURE.md)。
- `pnpm check` 运行构建、类型检查、测试和回归。参见 [2.0 验证记录](docs/v2.0-verification.md)、[HTTP API](docs/api-reference.md)、[开发指南](docs/development.md)和[变更记录](CHANGELOG.md)。

## 许可

[MIT](LICENSE)。官方 oasdiff 1.35.0 等依赖的许可见[第三方声明](THIRD_PARTY_NOTICES.md)。
