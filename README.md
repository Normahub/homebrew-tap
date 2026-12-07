# Homebrew Tap for Norma

Install CLI packages released under [`github.com/normahub`](https://github.com/normahub) with Homebrew on macOS and Linux.

## Available Packages

| Package | Formula | What it does |
| --- | --- | --- |
| [`mcpsheriff`](https://github.com/normahub/mcpsheriff) | [`Formula/mcpsheriff.rb`](Formula/mcpsheriff.rb) | Audits MCP servers, IDE configs, skills, hooks, and OAuth 2.1 metadata offline (`v2.0.5`). |

## Install

```bash
brew install normahub/tap/mcpsheriff
```

Or add the tap first and install normally:

```bash
brew tap normahub/tap
brew install mcpsheriff
```

The formula verifies download SHA-256 hashes against release artifacts published on GitHub. Prebuilt binaries cover Apple Silicon (`macos-arm64`), Linux `x86_64`, and Linux `arm64`, while Intel macOS builds cleanly inside a `python@3.12` virtualenv.

## Check & Upgrade

```bash
brew upgrade mcpsheriff
brew test mcpsheriff
mcpsheriff version
```

MIT License. See [LICENSE](LICENSE).
