# Figma Console MCP

**Connect Codex to Figma Desktop through Desktop Bridge, from locating a frame to producing an editable layout.**

Codex · 2026.12.24 · [Русский](README.md)

[Features](#features) · [Install](#install) · [Commands](#commands) · [FAQ](#faq)

<a name="features"></a>

## What it does

```text
$figma-console-mcp Check which file and page the bridge is connected to. Make no changes.
```

File, page and connection status.

## Why use it

Two frames can share a name. Checking the file, page and node helps avoid editing the original instead of a copy. Editable text stays text rather than pixels.

## How it works

1. Verify the bridge and active file.
2. Locate the frame and identify the requested change.
3. Check layers and the result on the intended page.

<a name="install"></a>

## Installation

Paste into Codex:

```text
Install the Codex skill from https://github.com/NGerasimoB/figma-console-mcp, branch main.
Copy the root contents including resources, excluding .git, to $CODEX_HOME/skills/figma-console-mcp/
(normally ~/.codex/skills/figma-console-mcp/). Preserve local edits.
Check dependencies and skill discovery without running production tasks.
```

<details>
<summary><strong>Requirements</strong></summary>

Figma Desktop, Desktop Bridge, Node.js 20+ and a local Southleft Figma Console MCP installation. See SKILL.md for setup.

</details>

<details>
<summary><strong>Manual setup</strong></summary>

Download and extract the [ZIP](https://github.com/NGerasimoB/figma-console-mcp/archive/refs/heads/main.zip) or run:

```sh
git clone --depth 1 https://github.com/NGerasimoB/figma-console-mcp.git
```

Copy the extracted contents without `.git` to `$CODEX_HOME/skills/figma-console-mcp/`. Defaults: `~/.codex` or `%USERPROFILE%\.codex` on Windows. Check this path: `skills/figma-console-mcp/SKILL.md`.

</details>

<details>
<summary><strong>Verification, updates and removal</strong></summary>

In a new chat type `$figma-console-mcp` and check the skill picker. Save local edits and replace only this skill folder to update. To uninstall, remove it and start a new chat.

</details>

<a name="commands"></a>

## Commands

| Prompt | Result |
| :--- | :--- |
| `$figma-console-mcp Diagnose No files connected` | Bridge connection checks |
| `$figma-console-mcp Replace only the date in a duplicate frame` | An editable copy with the new date |

<a name="faq"></a>

## FAQ

<details>
<summary><strong>Is this the MCP server itself?</strong></summary>

No. It guides work with the Southleft server.

</details>

<details>
<summary><strong>What if no file is listed?</strong></summary>

Check the active desktop file and the bridge connection.

</details>

<details>
<summary><strong>Change history</strong></summary>

2026.12.24 · First publication of this package.

</details>

<details>
<summary><strong>Technical documentation</strong></summary>

- [SKILL.md](SKILL.md)

</details>

<details>
<summary><strong>License and sources</strong></summary>

No separate license is specified for this package.

</details>

---

Packaged by [NGerasimoB](https://github.com/NGerasimoB) · [Skill catalog](https://github.com/NGerasimoB)
