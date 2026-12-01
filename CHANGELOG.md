# Changelog

## 0.2.1 · 2026-12-01 · manifest 1.0
- `census check` and `census sign` accept charters written to Delegation Charter Specification v0.1.3,
  which adds the optional `binding` (agent fingerprint). The schema is pinned to the v0.1.3 pull request's
  head commit; repin to the merge commit before tagging.
- A binding does not change the Charter Score: it is optional, and the score measures how the terms are written.

## 0.2.0 · 2026-11-10 · manifest 1.0
- `census/charter.py`: Charter Score for a charter.json on the same 20/10/15/15/10/5/15/10 weights,
  with pass/partial/fail per pillar. Schema check against the delegation-charter JSON Schema.
- `census/attest.py`: Ed25519-signed attestations (format charter-attestation/0) and `verify()`,
  imported by almma-ai/charter-registry.
- New commands: `census check`, `census keygen`, `census sign`. Installable with pip (pyproject.toml).
- Pillar weights now live once, in `signals.PILLAR_MAX`; `aggregate.py` imports them.
- `tool_version` in editions now comes from `census.__version__` (was a separate constant still at 0.1.0).
- New dependencies: jsonschema, cryptography. Scan, aggregate and publish are unchanged.

## 0.1.1 · 2026-11-10 · manifest 1.0
- census.yml: `environment` written in multi-line form; the flow-mapping form with `${{ }}` did not parse on GitHub.
- LICENSE copyright line completed.
- Scheduled run capped at 4,000 files per source; a 2,000-file run takes 1h53m on a GitHub-hosted runner.

## 0.1.0 · 2026-11-09 · manifest 1.0
- First instrument. Sources: Claude Code subagents, Copilot custom agents, CrewAI (crew.py, agents.yaml),
  LangGraph (langgraph.json + graph module, Python and TypeScript), A2A agent cards, MCP client configs
  (claude_desktop_config.json, .mcp.json, librechat.yaml), MCP servers (npm, PyPI, official registry).
- Charter Score v0.1 weights 20/10/15/15/10/5/15/10.
- Outrun flag: consequential capability, no declared owner, no hold. Strict variant counts explicit holds only.
- Pilot run 2026-11 from a sandbox: 120 files per source, per-repo cap 5 at scan, 8 at aggregate.
