# Compound Engineering - Claude Code Plugin Marketplace

This repository is a Claude Code plugin marketplace that distributes the compound-engineering plugin to developers building with AI-powered tools.

## Repository Structure

```
compound-engineering/
├── .claude-plugin/
│   └── marketplace.json          # Marketplace catalog (lists available plugins)
├── plugins/                      # All plugins live here
│   └── <plugin-name>/
│       ├── .claude-plugin/
│       │   └── plugin.json       # Plugin metadata
│       ├── agents/               # Specialized AI agents
│       │   ├── review/           # Code review agents
│       │   ├── research/         # Research and analysis agents
│       │   ├── design/           # Design and UI agents
│       │   ├── workflow/         # Workflow automation agents
│       │   └── docs/             # Documentation agents
│       ├── commands/             # Slash commands
│       │   ├── workflows/        # Core workflow commands (workflows: prefix)
│       │   └── *.md              # Utility commands
│       ├── skills/               # Plugin-specific skills
│       │   └── <skill-name>/
│       │       ├── SKILL.md      # Skill definition (YAML frontmatter + instructions)
│       │       ├── scripts/      # Executable code (optional)
│       │       ├── references/   # Documentation to load as needed (optional)
│       │       └── assets/       # Templates, icons, fonts (optional)
│       ├── README.md             # Plugin documentation
│       └── CHANGELOG.md          # Version history
├── skills/                       # Standalone marketplace skills
│   └── template/
│       └── SKILL.md              # Skill template
├── submodules/                   # Reference repositories
│   ├── compound-engineering-plugin/  # Reference: EveryInc plugin
│   ├── anthropic-skills/             # Reference: Anthropic official skills
│   └── claude-code/                  # Reference: Claude Code source
└── CLAUDE.md                     # This file
```

## Philosophy: Compounding Engineering

**Each unit of engineering work should make subsequent units of work easier—not harder.**

1. **Plan** - Understand the change needed and its impact
2. **Delegate** - Use AI tools to help with implementation
3. **Assess** - Verify changes work as expected
4. **Codify** - Document solutions for future reuse

## Working with This Repository

### Adding a New Plugin

1. Create plugin directory: `plugins/<plugin-name>/`
2. Add required structure:
   ```
   plugins/<plugin-name>/
   ├── .claude-plugin/plugin.json
   ├── agents/
   ├── commands/
   ├── skills/
   ├── README.md
   └── CHANGELOG.md
   ```
3. Update `.claude-plugin/marketplace.json` to include the new plugin
4. Test locally before committing

### Plugin.json Structure

```json
{
  "name": "plugin-name",
  "version": "1.0.0",
  "description": "Plugin description with component counts",
  "author": {
    "name": "Author Name",
    "email": "email@example.com",
    "url": "https://github.com/author"
  },
  "homepage": "https://...",
  "repository": "https://github.com/...",
  "license": "MIT",
  "keywords": ["keyword1", "keyword2"],
  "mcpServers": {}
}
```

### Adding a New Skill

1. Create skill directory: `plugins/<plugin>/skills/<skill-name>/`
2. Add `SKILL.md` with YAML frontmatter:
   ```markdown
   ---
   name: skill-name
   description: This skill should be used when...
   ---
   # Skill Title
   Instructions...
   ```
3. Optional: add `scripts/`, `references/`, `assets/` subdirectories
4. Update plugin.json description with new skill count
5. Update README.md and CHANGELOG.md

### Adding a New Agent

1. Create `plugins/<plugin>/agents/<category>/<agent-name>.md`
2. Categories: `review`, `research`, `design`, `workflow`, `docs`
3. Update plugin.json and README.md with new agent count

### Adding a New Command

1. Create `plugins/<plugin>/commands/<command-name>.md`
2. For workflow commands, use `workflows/` subdirectory with `workflows:` prefix
3. Update plugin.json and README.md with new command count

## Versioning Requirements

Every plugin change MUST update:

1. **`.claude-plugin/plugin.json`** - Bump version (semver)
2. **`CHANGELOG.md`** - Document changes (Keep a Changelog format)
3. **`README.md`** - Verify component counts

### Version Bumping Rules

- **MAJOR** (1.0.0 -> 2.0.0): Breaking changes, major reorganization
- **MINOR** (1.0.0 -> 1.1.0): New agents, commands, or skills
- **PATCH** (1.0.0 -> 1.0.1): Bug fixes, doc updates, minor improvements

## Skill Compliance Checklist

- [ ] `name:` matches directory name (lowercase-with-hyphens)
- [ ] `description:` uses third person ("This skill should be used when...")
- [ ] All `references/` files linked as `[filename.md](./references/filename.md)`
- [ ] All `scripts/` files linked as `[filename](./scripts/filename)`
- [ ] Keep skills under 500 lines (use references/ for large docs)

## Marketplace.json Structure

```json
{
  "name": "marketplace-identifier",
  "owner": { "name": "Owner Name", "url": "https://..." },
  "metadata": { "description": "...", "version": "1.0.0" },
  "plugins": [
    {
      "name": "plugin-name",
      "description": "Plugin description",
      "version": "1.0.0",
      "author": { "name": "...", "url": "...", "email": "..." },
      "homepage": "https://...",
      "tags": ["tag1", "tag2"],
      "source": "./plugins/plugin-name"
    }
  ]
}
```

**Only include fields in the official spec.** Do not add custom fields.

## Reference Submodules

- `submodules/compound-engineering-plugin/` - Reference implementation of a full plugin
- `submodules/anthropic-skills/` - Official Anthropic skills and skill template
- `submodules/claude-code/` - Claude Code source for API reference

## Commit Conventions

- `Add [agent/command/skill name]` - Adding new functionality
- `Remove [agent/command/skill name]` - Removing functionality
- `Update [file] to [what changed]` - Updating existing files
- `Fix [issue]` - Bug fixes
