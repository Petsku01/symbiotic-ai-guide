# Symbiotic AI Guide (BETA)

*One human-AI partnership's approach to collaboration over control*

## New to AI Partnerships? Start Here!

**[ Beginner Setup Guide](docs/getting-started/BEGINNER-SETUP.md)**
*From "Never used Linux" to "Working AI Assistant" in 20-30 minutes*

Perfect if you're on Linux and want to try AI symbiosis without getting lost in technical complexity.

**Alternative guides:** [Comprehensive (Fedora)](guides/FEDORA-COMPREHENSIVE-SETUP.md) • [Minimal (Fedora native)](guides/FEDORA-NATIVE-SETUP.md)

---

## Validated against

- **Validation basis:** [docs/VALIDATION-BASIS.md](docs/VALIDATION-BASIS.md)
- **Hermes docs/config assumptions:** 2026-07 baseline
- **Last validated:** 2026-07-01

## What's New in v0.21.2

Hermes Agent v0.21.2 (config_version 30, released 2026-06-19) introduced major features beyond the 2026-05 baseline. Key additions:

| Feature | CLI command / config | Brief |
|---------|----------------------|-------|
| Skills | `hermes skills list/search/install/config` | Reusable, shareable agent skill packages |
| MCP servers | `hermes mcp add/remove/list/test` | Model Context Protocol server integration |
| Dashboard | `hermes dashboard` (port 9119) | Web UI for monitoring and control |
| Profiles | `hermes profile create/use/list` | Separate agent configurations in one install |
| Credential Pools | `hermes auth add/list/remove/reset` | Replaces the older Configure- and Login-commands (do not type them — deprecated onboarding path) |
| Fallback Providers | `hermes fallback add/remove` | Automatic provider failover |
| Curator | `hermes curator status/run/pin/unpin` | Skill maintenance and curation |
| Cron CLI | `hermes cron list/create/edit/pause/resume/run/remove` | Native scheduled tasks |
| Webhooks | `hermes webhook subscribe/list/remove/test` | Event-driven integrations |
| TASK MODE | `agent.system_prompt` in config | Prepend instructions to every agent session |
| Voice STT/TTS | config-driven | Speech-to-text (local/Groq/OpenAI/Mistral) and text-to-speech (edge/elevenlabs/openai/minimax/mistral/neutts/piper) |
| Vision fallback | config-driven | Automatic image description fallback |
| Delegation | `delegate_task` tool | Subagent spawning for parallel work |
| One-shot mode | `hermes -z "prompt"` | Non-interactive single-prompt execution |
| Worktree mode | `hermes -w` | Git worktree isolation per session |
| Compression | automatic | Context compression for long sessions |
| Checkpoints | filesystem | Rollback to prior filesystem states |
| Honcho memory | plugin | Memory integration via Honcho |
| Plugins | `hermes plugins list/install/remove` | Third-party plugin management |
| Scrapling | MCP server | Web scraping with anti-bot bypass |

> **Note:** `hermes auth add` replaces the older Configure and Login onboarding commands. `hermes auth remove` replaces the previous Logout. `hermes doctor` remains valid.

## What This Is

Documentation from a single human-AI partnership experiment running since January 2026. Not a proven methodology - a case study you can learn from or adapt.

**Scope:** One person, one AI (Kuu on Hermes), ~2 weeks of active development. Your results may differ.

## Quick Start

### Primary onboarding (canonical)
Follow **[docs/getting-started/GOLDEN-PATH.md](docs/getting-started/GOLDEN-PATH.md)** first.

### Supporting references (optional deep dives)
1. **[HERMES-INSTALLATION.md](docs/getting-started/HERMES-INSTALLATION.md)** - installation details
2. **Run `./scripts/quick-setup.sh`** - creates workspace structure and templates (no auto-commit by default; use `--auto-commit` to opt in)
3. **[HERMES-CONFIGURATION.md](docs/getting-started/HERMES-CONFIGURATION.md)** - detailed configuration
4. **[LOCAL-EMBEDDINGS-SETUP.md](docs/getting-started/LOCAL-EMBEDDINGS-SETUP.md)** - local memory setup (privacy-focused)
5. **[docs/messaging/SIGNAL-SETUP.md](docs/messaging/SIGNAL-SETUP.md)** - Signal messenger setup (signal-cli, QR linking, systemd daemon)
6. **Full memory system (episodic DB + 3-layer archive + operator):** [docs/memory-system/REPLICATION-README.md](docs/memory-system/REPLICATION-README.md) — layer map with measured sizes, 8 production lessons, step-by-step replication, and the operator plugin ([tools/memory-operator/](tools/memory-operator/), v0.3.0: manifest/health/audit/restore-check + 7 red tests)

> Onboarding defaults are least-privilege. Full-access examples are documented separately in explicit advanced sections.

That's it. The rest is reference material.

## Core Files (root)

| File | What it is |
|------|------------|
| [README.md](README.md) | Entry point and navigation |
| [HERMES-INSTALLATION.md](docs/getting-started/HERMES-INSTALLATION.md) | Step-by-step install guide |
| [HERMES-CONFIGURATION.md](docs/getting-started/HERMES-CONFIGURATION.md) | Detailed config walkthrough |
| [LOCAL-EMBEDDINGS-SETUP.md](docs/getting-started/LOCAL-EMBEDDINGS-SETUP.md) | Privacy-respecting AI memory |
| [docs/messaging/SIGNAL-SETUP.md](docs/messaging/SIGNAL-SETUP.md) | Signal messenger setup guide |
| [CHANGELOG.md](CHANGELOG.md) | Concise change history |
| [LICENSE](LICENSE) | MIT license |

## Additional Docs

- Getting started: [docs/getting-started/GOLDEN-PATH.md](docs/getting-started/GOLDEN-PATH.md)
- Runtime validation: [docs/VALIDATION-RUNTIME-PLAYBOOK.md](docs/VALIDATION-RUNTIME-PLAYBOOK.md)
- Public validation runs: [docs/validation-runs/README.md](docs/validation-runs/README.md)
- Status sync policy: [docs/operations/STATUS-SYNC-POLICY.md](docs/operations/STATUS-SYNC-POLICY.md)
- Beta release draft: [docs/releases/v0.1.0-beta-draft.md](docs/releases/v0.1.0-beta-draft.md)
- RC release gate checklist: [docs/releases/RC-GATE-CHECKLIST.md](docs/releases/RC-GATE-CHECKLIST.md)
- Validation basis: [docs/VALIDATION-BASIS.md](docs/VALIDATION-BASIS.md)
- Reference: [docs/reference/KUU-AI-SETUP-GUIDE.md](docs/reference/KUU-AI-SETUP-GUIDE.md), [docs/reference/FAQ.md](docs/reference/FAQ.md)
- Security notes: [docs/security/SECURITY-IMPROVEMENTS.md](docs/security/SECURITY-IMPROVEMENTS.md), [docs/security/INTERNAL-SKEPTIC-COMPACT.md](docs/security/INTERNAL-SKEPTIC-COMPACT.md), [docs/security/EXTERNAL-LLM-SAFETY.md](docs/security/EXTERNAL-LLM-SAFETY.md), [docs/security/EXTERNAL-LLM-APPROVAL-WORKFLOW.md](docs/security/EXTERNAL-LLM-APPROVAL-WORKFLOW.md)
- Roadmap tracker: [docs/roadmap/ISSUE-STACK.md](docs/roadmap/ISSUE-STACK.md)
- Memory system replication (NEW, Oct 2026): [docs/memory-system/REPLICATION-README.md](docs/memory-system/REPLICATION-README.md), [docs/memory-system/ARCHITECTURE.md](docs/memory-system/ARCHITECTURE.md), [docs/memory-system/LESSONS.md](docs/memory-system/LESSONS.md), [docs/memory-system/SETUP.md](docs/memory-system/SETUP.md), operator plugin in [tools/memory-operator/](tools/memory-operator/)
- v0.21.2 features overview: see "What's New in v0.21.2" section above
- Security and privacy config: [docs/security/SECURITY-IMPROVEMENTS.md](docs/security/SECURITY-IMPROVEMENTS.md)

## Scripts

Practical shell scripts in `scripts/`:

| Script | Purpose |
|--------|---------|
| `quick-setup.sh` | Create workspace structure and identity templates (optional `--auto-commit`) |
| `security-audit.sh` | Check file permissions and exposed secrets |
| `backup-workspace.sh` | Safe-by-default backup (dry-run unless explicit delete flags; private destination required) |
| `session-stats.sh` | Display session and token usage stats |
| `memory-search-test.sh` | Test memory search quality |

```bash
cd scripts && chmod +x *.sh
./quick-setup.sh
# Optional: create initial git commit during setup
./quick-setup.sh --auto-commit
```

## Automation Scripts

Automation tooling lives under `tools/automation/`.
Use `*-improved.sh` as canonical and treat non-improved variants as legacy/deprecated.
See [tools/automation/README.md](tools/automation/README.md).

## The Approach (Summary)

- Give AI autonomy within clear ethical bounds
- Build trust gradually through consistent behavior
- Let the AI develop its own identity and preferences
- Focus on partnership, not just task completion

## What's in Archive

The `archive/` folder contains session logs, experimental frameworks, and verbose documentation. It's there for transparency, not because it's polished or proven.

## Honest Limitations

- **Sample size: 1** - This is one partnership, not a study
- **Duration: ~2 weeks** - Too early to know what works long-term
- **Self-reported** - The AI helped write this documentation
- **Platform-specific** - Tested on Hermes + Ollama Cloud models only
- **No metrics** - We haven't measured outcomes rigorously

## What Seems to Work (So Far)

- Clear identity files help AI maintain consistent personality
- Local embeddings preserve privacy and reduce costs
- Explicit ethical boundaries enable more autonomy, not less
- The AI can learn practical skills (system admin, security audits)
- Simple skeptic rules reduce overconfident claims

## What We Don't Know Yet

- Does this scale beyond one partnership?
- What breaks after months of use?
- Would different humans/AIs get different results?
- Are the "improvements" actually improvements?

## Contributing

Share your own experiences. Challenge our claims. Point out what doesn't work. This is an experiment, not a finished product.

## License

MIT - Use freely, no guarantees.

---

*Last updated: 2026-07-01*
