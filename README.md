# 产品管理 Codex Plugin

This repository contains the local Codex plugin named `product-management`.

It also bundles the supporting skills used by the product-management router, including Figma,
Notion, Linear, OpenAI docs, ChatGPT apps, PDF, transcription, notebooks, Playwright, and security
threat-model workflows.

Some workflows still require the corresponding external service connection or local runtime. For
example, Figma work still needs Figma access, Linear work still needs Linear access, and browser
validation still needs a working browser/runtime on that computer.

## Install On Another Computer

Clone this repository into the personal marketplace plugin source path:

```bash
mkdir -p ~/plugins
git clone <REPO_URL> ~/plugins/product-management
```

Create or update the personal marketplace file:

```bash
mkdir -p ~/.agents/plugins

cat > ~/.agents/plugins/marketplace.json <<'JSON'
{
  "name": "personal",
  "interface": {
    "displayName": "Personal"
  },
  "plugins": [
    {
      "name": "product-management",
      "source": {
        "source": "local",
        "path": "./plugins/product-management"
      },
      "policy": {
        "installation": "AVAILABLE",
        "authentication": "ON_INSTALL"
      },
      "category": "Productivity"
    }
  ]
}
JSON
```

Install the plugin:

```bash
/Applications/Codex.app/Contents/Resources/codex plugin add product-management@personal
```

Restart the Codex desktop app after installing. The plugin should appear as `产品管理`.

Start a new Codex thread before testing newly installed skills.

## Update

```bash
cd ~/plugins/product-management
git pull
/Applications/Codex.app/Contents/Resources/codex plugin add product-management@personal
```

Restart Codex after updating.

## Structure

```text
.codex-plugin/plugin.json
skills/*/SKILL.md
```

The repository root is the plugin root.
