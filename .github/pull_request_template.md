## Summary

-

## Validation Checklist

- [ ] Docs are synced across onboarding/reference files (`README.md`, `docs/getting-started/HERMES-CONFIGURATION.md`, `docs/reference/KUU-AI-SETUP-GUIDE.md`)
- [ ] Ran `./scripts/validate-docs-safety.sh` locally
- [ ] Ran `./scripts/smoke-test-onboarding-commands.sh` locally (non-destructive)
- [ ] For shipped fixes: updated both `CHANGELOG.md` and `docs/roadmap/ISSUE-STACK.md` per `docs/operations/STATUS-SYNC-POLICY.md`
- [ ] Artifact hygiene checked (`.gitignore` updated as needed; no local runtime artifacts like `pilot-results.jsonl` committed)
- [ ] Breaking changes documented in `CHANGELOG.md` (new dated entry) and version/date markers updated across affected docs
- [ ] Metadata is consistent (validation date/version markers and command examples align across docs)

## Additional Notes

-
