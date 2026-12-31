# Kobrix Plugins — Agent Guide (`AGENTS.md`)

- **Purpose:** Official & community plugin registry for **Kobrix Code**.
- **Index:** `plugins.json` (`format: kobrix-plugin-index`, `format_version: 1`).
- **Structure:** Each plugin lives at `plugins/<slug>/` with:
  - `plugin.json` (`id`, `name`, `version`, `description`, `skills`, `mcp`)
  - `SKILL.md` (YAML frontmatter `name` + `description` + concise engineering instructions)
- **Safety:** Never include secrets, competitor branding, or Play Store-risky terms.
- **Git privacy:** Commit using your GitHub noreply email.
