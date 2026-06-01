# 产品管理 Codex Plugin

This repository contains the local Codex plugin named `product-management`.

## Install On Another Computer

Clone this repository directly into the Codex personal plugin cache path:

```bash
mkdir -p ~/.codex/plugins/cache/personal/product-management
git clone <REPO_URL> ~/.codex/plugins/cache/personal/product-management/0.1.0
```

Restart the Codex desktop app after cloning. The plugin should appear as `产品管理`.

## Update

```bash
cd ~/.codex/plugins/cache/personal/product-management/0.1.0
git pull
```

Restart Codex after updating.

## Structure

```text
.codex-plugin/plugin.json
skills/product-management/SKILL.md
```

The repository root is the plugin root.
