# feynman-marketplace

A Claude Code marketplace plugin that packages the [Feynman](https://github.com/getcompanion-ai/feynman) research skills for use with Claude Code's plugin system.

> Skills are sourced from [getcompanion-ai/feynman](https://github.com/getcompanion-ai/feynman) and redistributed under the MIT license.

## Installation

```bash
# Add this repo as a marketplace
claude plugin marketplace add statpods/feynman-marketplace

# Install the feynman plugin
claude plugin install feynman@feynman-marketplace
```

Then restart Claude Code.

## Skills

| Skill | Description |
|---|---|
| `deep-research` | Multi-agent deep investigation with citations |
| `autoresearch` | Automatic research on any topic |
| `alpha-research` | Alpha/signal research for papers |
| `eli5` | Explain papers/research in plain English |
| `literature-review` | Comprehensive literature reviews |
| `paper-writing` | Academic paper writing assistance |
| `peer-review` | Peer review of research papers |
| `paper-code-audit` | Audit code that accompanies papers |
| `replication` | Replicate research results |
| `source-comparison` | Compare multiple sources |
| `session-log` | Log research sessions |
| `session-search` | Search across sessions |
| `watch` | Monitor research topics |
| `preview` | Preview papers/content |
| `modal-compute` | Run compute on Modal |
| `runpod-compute` | Run compute on RunPod |
| `docker` | Docker-related tasks |
| `jobs` | Job/career research |
| `contributing` | Contributing guidance |

## License

Skills are copyright Companion, Inc. and licensed under the [MIT License](LICENSE).
