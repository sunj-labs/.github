# .github

Org-level defaults for [sunj-labs](https://github.com/sunj-labs).

## What's here

**Issue Templates** — Every issue across the org uses one of four types:
- `user-story.yml` — User-facing capability (requires product canvas)
- `bug.yml` — Something is broken
- `spec.yml` — Specification document (size ≥ M requires one)
- `task.yml` — Internal work, chores, spikes

**PR Template** — Enforces the SDLC checklist: issue link, spec link, tests, secret scan, CLAUDE.md update, CHANGELOG entry.

**Reusable Workflows** — Called by individual repos:
- `python-ci.yml` — Secret scan → lint (ruff) → SAST (bandit) → dependency audit (pip-audit) → test (pytest)
- `docker-build.yml` — Build and push to GitHub Container Registry
- `deploy-ec2.yml` — Deploy via SSH over Tailscale

## SDLC Flow

```
Canvas → PR/FAQ → Issue → Spec → Branch → PR → CI → Deploy → Observe
```

Full process documented in [platform-docs/strategy/sdlc-process.md](https://github.com/sunj-labs/platform-docs/tree/main/strategy/sdlc-process.md).
