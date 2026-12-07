# Scripts

Practical shell scripts for managing an Hermes setup.

## Quick Start

```bash
# Make scripts executable
chmod +x *.sh

# Run quick setup (creates workspace structure; no auto-commit by default)
./quick-setup.sh

# Optional: include initial git commit for a new workspace
./quick-setup.sh --auto-commit
```

## Available Scripts

All scripts in this directory are canonical (actively maintained and used by CI).
Legacy/deprecated automation lives under `tools/automation/` (see that directory's
canonical-vs-legacy matrix), not here.

| Script | Purpose | Status |
|--------|---------|--------|
| `quick-setup.sh` | Create workspace structure and identity templates (optional `--auto-commit`) | Canonical |
| `security-audit.sh` | Check file permissions and exposed secrets | Canonical |
| `backup-workspace.sh` | Backup workspace to external location (private destination directory required) | Canonical |
| `session-stats.sh` | Display session and token usage stats | Canonical |
| `memory-search-test.sh` | Test memory search quality | Canonical |
| `validate-docs-safety.sh` | CI gate: denylist commands, backup hardening, approval workflow markers | Canonical (CI) |
| `smoke-test-onboarding-commands.sh` | CI gate: onboarding command smoke tests | Canonical (CI) |
| `check-markdown-links.sh` | CI gate: markdown relative link check | Canonical (CI) |
| `run-adversarial-checks.sh` | CI gate: prompt-injection / approval-gate / secret-pattern tests | Canonical (CI) |

## Usage Examples

```bash
# Initial setup
./quick-setup.sh

# Run security check
./security-audit.sh

# Backup to cloud folder (dry-run)
./backup-workspace.sh ~/Dropbox/ai-backup

# Apply destructive sync only with explicit confirmation flags
./backup-workspace.sh ~/Dropbox/ai-backup --delete --confirm-delete

# Check session status
./session-stats.sh

# Test memory search
./memory-search-test.sh
```

## Requirements

- Hermes installed (`pip install hermes-agent` in a venv — see HERMES-INSTALLATION.md)
- Bash shell
- Standard Unix tools (grep, stat, rsync)

## Notes

- Scripts assume default Hermes paths (`~/.hermes`)
- Set `HERMES_STATE_DIR` environment variable to override
- Most scripts are non-destructive by default; `backup-workspace.sh` can run destructive sync only with explicit `--delete --confirm-delete` safeguards
