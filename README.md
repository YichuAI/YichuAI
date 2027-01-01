<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img src="assets/banner-light.svg" alt="易触AI · Lucas liang（易老师）— LLM Infra · Agent Runtime · Embedded" width="100%">
</picture>

## Hi, I'm Lucas (易老师)

I'm the independent engineer behind **易触AI**, working on **LLM infrastructure, agent runtimes and embedded software**. C/C++ is home turf; these days most of my time goes to where a model runtime meets the tools people actually use — the editor client, the session protocol, the kernel, the diff.

I like problems where "done" is measurable: a handshake that survives every host version, a kernel that gets faster for a reason I can explain, and an honest record of what did *not* work.

**Building** · [DeepSeek Harness Connector for VS Code](https://github.com/YichuAI/deepseek-harness-vscode)<br>
**Exploring** · local inference, GPU kernels, dynamic model routing<br>
**Based in** · Shanghai, China

## Selected work

### [DeepSeek Harness Connector for VS Code](https://github.com/YichuAI/deepseek-harness-vscode)

<p>
  <a href="https://marketplace.visualstudio.com/items?itemName=lucasliang.harness-connector-deepseek"><img src="https://badgen.net/vs-marketplace/v/lucasliang.harness-connector-deepseek" alt="VS Code Marketplace version"></a>
  <a href="https://open-vsx.org/extension/lucasliang/harness-connector-deepseek"><img src="https://img.shields.io/open-vsx/v/lucasliang/harness-connector-deepseek?style=flat-square&label=Open%20VSX" alt="Open VSX version"></a>
  <a href="https://github.com/YichuAI/deepseek-harness-vscode/releases"><img src="https://img.shields.io/github/v/release/YichuAI/deepseek-harness-vscode?style=flat-square&label=release" alt="Latest release"></a>
  <a href="https://github.com/YichuAI/deepseek-harness-vscode/blob/main/LICENSE"><img src="https://img.shields.io/github/license/YichuAI/deepseek-harness-vscode?style=flat-square&label=license" alt="MIT license"></a>
</p>

A native VS Code client for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness). Point it at a `dsh web` you already have running, and the workspaces and sessions of *that* Harness continue inside VS Code — browser and editor read the same session.

- **Version-agnostic by design** — endpoint style, auth gate, event socket, method aliases and file-tool shapes are negotiated at connect time. One VSIX works across `dsh` versions; nothing is pinned to a release.
- **A native review loop** — approvals, agent questions and file diffs are handled in VS Code itself. No webview, no second agent runtime; orchestration stays in the Harness.
- **Remote-ready** — attaches to the Harness on the same machine as the extension host: local, Remote-SSH, WSL or dev containers, through local credentials or an authorization-code handshake.

```bash
code --install-extension lucasliang.harness-connector-deepseek
```

[VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=lucasliang.harness-connector-deepseek) · [Open VSX](https://open-vsx.org/extension/lucasliang/harness-connector-deepseek) · [Releases](https://github.com/YichuAI/deepseek-harness-vscode/releases) · [Changelog](https://github.com/YichuAI/deepseek-harness-vscode/blob/main/CHANGELOG.md) · [How it got built](https://github.com/YichuAI/deepseek-harness-vscode/blob/main/STORY.md)

<sub>An independent, unofficial community project — not affiliated with, endorsed by, or published by DeepSeek.</sub>

### [s3-op-challenge](https://github.com/YichuAI/s3-op-challenge)

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/TileLang-0D9488?style=flat-square" alt="TileLang">
  <img src="https://img.shields.io/badge/MUSA-BC3A2B?style=flat-square" alt="MUSA">
  <img src="https://img.shields.io/badge/license-MIT-6E7781?style=flat-square" alt="MIT license">
</p>

TileLang implementations of two operators for the Moore Threads S3 Operator Challenge — **Indexer TopK** and **Fused MOE** — plus the part most write-ups leave out: what didn't work.

| Operator | OJ score | Equivalent time |
| --- | --- | --- |
| Indexer TopK | **87.31** | 4,642 μs |
| Fused MOE | **81.53** | 21,706 μs |

Both stopped short of the leaderboard top. The real payload is the method: 26 structural directions tested and ruled out, each with its numbers and mechanism — radix-select trade-offs, CTA-count dead ends, and why block-merging weight-sharing schemes lose more than they save. If you are about to walk into one of those walls, start with [`docs/NEGATIVE-RESULTS.md`](https://github.com/YichuAI/s3-op-challenge/blob/main/docs/NEGATIVE-RESULTS.md).

<sub>Unofficial record of a competition entry; scores are as submitted on the OJ and belong to the organizer's leaderboard.</sub>

## Currently digging into

- **Local inference on modest hardware** — llama.cpp ARM NEON paths, low-resource inference, and pooling machines with Mesh-LLM.
- **Dynamic model routing** — letting an agent pick its model per task at runtime instead of hard-wiring one.
- **Kernels with numbers** — TileLang, Triton and CUDA on whatever GPU is within reach.
- **Local-first developer tooling** — including the Windows-on-ARM corners most tools forget.

## Toolbox

<p>
  <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=00599C" alt="C">
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="CUDA">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/TileLang-0D9488?style=flat-square" alt="TileLang">
  <img src="https://img.shields.io/badge/Triton-6B46C1?style=flat-square" alt="Triton">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
</p>

## 中文

我是易老师，独立工程师，账号「易触AI」（GitHub: YichuAI）。C/C++ 出身，做 **LLM 基础设施、Agent 运行时和嵌入式软件**。更喜欢边界清楚、结果可量化的问题：跨版本的协议握手、微秒级预算的算子，以及把「此路不通」连数字一起记下来的负结果。

目前主要在维护 [DeepSeek Harness Connector](https://github.com/YichuAI/deepseek-harness-vscode)——把已经跑起来的 DeepSeek Harness 接进 VS Code，让浏览器和编辑器共用同一个会话；另外整理了摩尔线程 S3 算子挑战赛的 TileLang 实现和 26 条判负记录。

<p align="center"><sub>「致广大而尽精微，极高明而道中庸」 —— 《中庸》</sub></p>
