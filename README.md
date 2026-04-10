# Agent Skills

A collection of reusable development skills for Apple platforms and Swift development.

## Overview

This repository contains focused, self-contained skills that help with recurring engineering tasks. Each skill follows the [Agent Skills](https://skills.sh/) open standard and works across multiple AI coding agents (Claude Code, Codex, Cursor, and more).

## Skills

This repo currently includes 1 skill:

| Skill | Folder | Description |
| --- | --- | --- |
| SPM Bundle.module Fix | `spm-bundle-module-fix` | Fixes the missing `Bundle.module` synthesization in Swift Package Manager targets when no resources are declared, causing the common "type 'Bundle' has no member 'module'" build error. |

## Installation

```bash
npx skills add tomaskraina/agent-skills --all
```

Or install a specific skill for specific agents:

```bash
npx skills add tomaskraina/agent-skills --skill spm-bundle-module-fix --agent claude-code codex
```

## Usage

Each skill is self-contained. Refer to the `SKILL.md` file in each skill directory for triggers, workflow guidance, and examples.

## Contributing

Skills are designed to be focused and reusable. When adding new skills, ensure they:
- Have a clear, single purpose
- Include comprehensive documentation
- Follow consistent patterns with existing skills
- Include an `agents/openai.yaml` for Codex compatibility
