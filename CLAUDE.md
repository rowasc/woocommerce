See [AGENTS.md](AGENTS.md) for project context, commands, architecture, skills, and workflow.

## Sub-directory Documentation

- React/TypeScript development → `client/admin/CLAUDE.md`
- Payment gateway UI → `client/admin/client/settings-payments/CLAUDE.md`
- PHP testing patterns → `plugins/woocommerce/tests/php/src/CLAUDE.md`
- JS packages changelog → `packages/js/CLAUDE.md`
- Settings backend → `plugins/woocommerce/src/Internal/Admin/Settings/CLAUDE.md`

## Claude-specific Notes

- AGENTS.md provides context; `.ai/skills/` provide procedures
- When in doubt about HOW to do something, check the skills
- When in doubt about WHAT something is or WHERE it fits, check AGENTS.md
- Skills are invoked automatically when relevant to the task

**CRITICAL:** After reading a skill, check if a personal skill override file exists at
`~/.ai/skills/{skill-name}-personal/SKILL.md` and apply it too.
**Personal override skills take precedence over project-level skills in case of conflict**.
