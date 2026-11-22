# ContractGuard

**See which TypeScript callers an OpenAPI change can break, then verify a migration before applying it.**

[简体中文](README.zh-CN.md) · [User guide](docs/v2.0-user-guide.md) · [Release notes](docs/releases/v2.0.0.en.md)

[![CI](https://github.com/Reizen721/ContractGuard/actions/workflows/ci.yml/badge.svg)](https://github.com/Reizen721/ContractGuard/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Reizen721/ContractGuard)](https://github.com/Reizen721/ContractGuard/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Node.js](https://img.shields.io/badge/Node.js-%3E%3D22.13-43853d.svg)](package.json)

ContractGuard is a local workbench for reviewing OpenAPI 3.0/3.1 changes. Compare the released and proposed contracts, trace findings to TypeScript callsites, and inspect which tests or inputs fail. Use the web workbench, the CLI, or a coding agent over MCP. Contract comparison, fixed workflow reviews, and symbolic repair run without a model.

| Start here | What you get |
| --- | --- |
| **Compare contracts** | A directional diff with breaking changes, source locations, and coverage gaps. Agent reviews can combine ContractGuard's native rules with pinned official oasdiff checks. |
| **Review an existing project** | Caller locations, response replay, and, for registered projects, existing Node/Vitest test results from baseline, candidate, and patched copies. |
| **Verify a caller patch** | A unified diff, evidence from four verification gates, and the counterexamples that drove each repair round. |

## Quick start

Use **Node.js 22.13+** and **pnpm 11.19.0**. Install pnpm with `npm install --global pnpm@11.19.0` if needed. In PowerShell, `npm.cmd` and `pnpm.cmd` also work if script execution is restricted.

```bash
git clone https://github.com/Reizen721/ContractGuard.git
cd ContractGuard
pnpm install --frozen-lockfile
pnpm build
pnpm contractguard cegar --preset preset-nested-nullable
```

This preset uses ContractGuard's native engine and runs in symbolic mode. It moves `reviewerName` to `reviewer.name` and allows `reviewer` to be null.

| Repair round | What the report shows |
| --- | --- |
| 1 | The existing unit test passes. The generated `reviewer: null` input raises a `TypeError`. |
| 2 | A null guard lets the caller handle that input. All four checks pass and the diff is marked `verified`. |

The command exits with code **0** for the verified caller patch. The original API release gate remains `blocked`.

## Open the web workbench

Run `pnpm start` and open [127.0.0.1:8080](http://127.0.0.1:8080). Choose **Self-Repair Agent** to run the same preset. Use the language switcher to change between English and Simplified Chinese. On Windows, `.\start-contractguard.bat --install --no-ai` installs dependencies and the pinned oasdiff binary, builds the project, and starts the service.

![ContractGuard web workbench with baseline and candidate OpenAPI inputs](docs/assets/v2.0-workbench.png)

## See an existing test regress

The `orders-migration` example renames `customerName` to `displayName`. It uses an explicit field mapping and runs the same two existing tests across three copies of the project.

```bash
pnpm contractguard review-project orders-migration --registry fixtures/project-tests/demo-registry.json --format markdown --fail-on never
```

| Test phase | Expected result |
| --- | --- |
| Baseline | 2 passed |
| Candidate | 1 passed, 1 failed |
| Patched | 2 passed |

For a browser review, install the pinned engine with `pnpm engine:install`, stop the running service, and restart it with the demo registry. Run from the repository root on macOS or Linux.

```bash
CONTRACTGUARD_PROJECT_CONFIG="$PWD/fixtures/project-tests/demo-registry.json" pnpm start
```

On Windows, run `.\start-contractguard.bat --projects .\fixtures\project-tests\demo-registry.json --no-ai` from the repository root. In **Agent Review**, select the registered project `orders-migration` and run in **Workflow** mode. See the [project registration guide](docs/v1.8-project-agent.md).

## How caller repair is verified

Counterexample-guided abstraction refinement (CEGAR) follows affected fields through a multi-file TypeScript program, proposes a patch, and uses failing evidence to guide the next round. It can synthesize boundary inputs that the new contract allows, such as missing fields, empty arrays, nullable values, and new enum variants.

| Gate | Evidence |
| --- | --- |
| TypeScript | Strict type checking across the supplied caller files |
| Existing behavior | Results from the supplied `node --test` suite |
| Outbound requests | Captured requests checked against the candidate contract |
| Boundary inputs | Results from replaying generated counterexamples against caller entry points |

Patches are returned as diffs for review. Verification applies to the supplied files, tests, and generated inputs. The provider's original release verdict remains visible even when a caller patch passes.

In the included ContractBench evaluation, 14 of 22 regression cases had a verified patch in the first round and 22 of 22 within four rounds. The suite also includes two control cases. Run `pnpm benchmark:cegar` to reproduce the evaluation. See the [benchmark report](benchmarks/contractbench/REPORT.md) and [CEGAR architecture](docs/CEGAR_AGENT_ARCHITECTURE.md).

## CLI and CI

```bash
pnpm demo
pnpm contractguard compare fixtures/petstore-v1.yaml fixtures/petstore-v2-breaking.yaml --format markdown --output contractguard-report.md --fail-on breaking
```

With `--fail-on breaking`, `compare` exits with code **2** when it finds breaking changes, **0** when the threshold is not reached, and **1** on a command or processing error. Use `--bundle` for local multi-file contracts. To combine both contract engines, install oasdiff with `pnpm engine:install` and use `agent`. See the [GitHub Actions example](examples/github-actions-contractguard.yml) and [engine capabilities](docs/oasdiff-capabilities.md).

## Connect a coding agent over MCP

Keep the local service running, then run `pnpm plugin:prepare`. It generates the plugin and client configuration under `.tools/agent-plugin/`. Use `pnpm plugin:prepare --codex` to register with an installed Codex CLI. For another service port, pass `--api-url http://127.0.0.1:18083`. MCP uses local stdio, and its saved reports are available in the web workbench when both use the same service. See the [MCP setup and provider guide](docs/v2.0-user-guide.md).

Try `contractguard_run_cegar` with the prompt below. Use `contractguard_get_cegar_run` to inspect saved rounds and patches, or `contractguard_export_cegar_run` for the full report.

> Run the ContractGuard preset `preset-nested-nullable` in symbolic mode. Show the first counterexample, the result of each verification gate, and the final diff. Leave the source files untouched.

**Workflow** review and **symbolic** repair run locally. Optional model-backed modes and AI report explanations use a configured provider such as DeepSeek. API keys stay in the service process. See [provider configuration](docs/v2.0-user-guide.md#5-配置-deepseek).

## Scope and documentation

- Contract review resolves supported local references and reports coverage gaps. See [compatibility rules](docs/compatibility-rules.md).
- Bounded AST replay interprets supplied TypeScript with response fixtures. Registered project tests and CEGAR verification execute code in temporary copies. Use trusted code and dependencies. CEGAR intercepts supported HTTP transports in Node, and process isolation is at the Node level. See [caller replay](docs/v1.7-caller-migration.md) and [CEGAR verifier details](docs/CEGAR_AGENT_ARCHITECTURE.md).
- `pnpm check` runs build, type checks, tests, and regressions. See [2.0 verification](docs/v2.0-verification.md), the [HTTP API](docs/api-reference.md), the [developer guide](docs/development.md), and the [changelog](CHANGELOG.md).

## License

[MIT](LICENSE). See [third-party notices](THIRD_PARTY_NOTICES.md), including the pinned official oasdiff 1.35.0.
