# Nimbus Skills

Project-specific Agent Skills for the Nimbus constellation. General-purpose
workflows stay in their upstream skill repositories. This repository contains
only Nimbus profiles and criteria.

## Install

Install the general review engine first, then the Nimbus profile:

```bash
npx skills add agentstation/skills --skill autoreview -g \
  -a codex -a claude-code -a antigravity -y
npx skills add nimbus/skills --skill nimbus-autoreview -g \
  -a codex -a claude-code -a antigravity -y
```

The skills CLI records both sources in its global lock. Codex, Claude Code,
and Antigravity share the installation in `~/.agents/skills`.

## Included skill

`nimbus-autoreview` delegates bundle creation, isolation, scanning, model
routing, and structured validation to `agentstation/skills@autoreview`. It adds
Nimbus architecture invariants. The general helper selects the reviewer and applies the
configured cadence. Use `--dry-run` to inspect the selection. The default
gate covers substantive code before a pull request.

Validate with:

```bash
scripts/validate-skills
python3 -m unittest skills/nimbus-autoreview/tests/test_nimbus_autoreview.py
```
