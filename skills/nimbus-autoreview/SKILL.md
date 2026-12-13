---
name: nimbus-autoreview
description: Use instead of the general autoreview skill for pre-PR and configured checkpoint reviews across Nimbus repositories.
---

# Nimbus autoreview

Run the thin wrapper, which delegates to the globally installed `autoreview`
helper while attaching the Nimbus architecture contract:

```bash
export NIMBUS_AUTOREVIEW="${AGENTS_HOME:-$HOME/.agents}/skills/nimbus-autoreview/scripts/nimbus-autoreview"
"$NIMBUS_AUTOREVIEW" --gate pre-pr --mode auto
```

Use this profile throughout the Nimbus constellation: `nimbus`, engine forks,
sandbox/runtime repositories, desktop, machine images, adapters, and release
tooling. The wrapper adds the Nimbus review criteria. The general helper
owns reviewer selection and cadence. Use `--dry-run` to check the effective
reviewer and scope without a model call. The helper rejects `--profile`
and ignores the legacy profile and policy keys in `autoreview.toml`.

Manual review and configured plan checkpoints use the same arguments as the
general helper:

```bash
"$NIMBUS_AUTOREVIEW" --mode local
"$NIMBUS_AUTOREVIEW" --gate phase --mode auto
```

Apply every rule in
[`review-context/nimbus.md`](review-context/nimbus.md).
The owning repository must pass criteria under `.agents/autoreview/*.md` explicitly
until the general helper gains safe directory discovery.

Treat findings as advisory and verify them against the real code path.
Keep fixes inside the original task and owner boundary.
Run focused proof and one more review after an accepted finding changes code.
