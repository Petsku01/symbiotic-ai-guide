# Example Templates

This directory contains template files you can copy and customize for your own symbiotic AI setup.

## Files

- **IDENTITY-template.md** - AI's core identity and purpose
- **SOUL-template.md** - Personality and behavioral guidelines
- **USER-template.md** - Information about the human partner
- **BOOTSTRAP-template.md** - Session startup instructions
- **MEMORY-examples.md** - Sample memory entries for reference

## Required vs Optional vs Auto-generated

`./scripts/quick-setup.sh` auto-generates a minimal workspace subset; the rest are
optional manual copies. The single source of truth for each template is this directory.

| File | Category | Source | Created by quick-setup.sh? |
|------|----------|--------|----------------------------|
| `IDENTITY.md` | Mandatory | `IDENTITY-template.md` | Yes (auto-generated) |
| `MEMORY.md` | Mandatory | `MEMORY-examples.md` (reference) | Yes (auto-generated) |
| `BOOTSTRAP.md` | Recommended | `BOOTSTRAP-template.md` | Yes (auto-generated) |
| `SOUL.md` | Optional | `SOUL-template.md` | No (copy manually) |
| `USER.md` | Optional | `USER-template.md` | No (copy manually) |

- **Mandatory** files are required for a working identity/memory baseline and are
  created automatically by `quick-setup.sh`.
- **Recommended** files improve session continuity; `BOOTSTRAP.md` is also auto-created.
- **Optional** files enrich personality/context but are not required; copy them from
  this directory and drop the `-template` suffix.

## How to Use

1. Copy each template to your Hermes workspace directory
2. Remove the `-template` suffix from filenames
3. Replace placeholder text with your specific information
4. Customize the content to match your AI's purpose and personality

## Customization Tips

- **Be specific** about your AI's mission and values
- **Include constraints** that matter for your use case
- **Write in a voice** that matches how you want the AI to communicate
- **Update regularly** as your partnership evolves

Remember: These files become your AI's persistent memory and identity across sessions. Take time to craft them thoughtfully!
