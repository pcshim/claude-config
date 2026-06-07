RUN:
eza -T --git-ignore . 2>/dev/null || tree -L 3 --gitignore . 2>/dev/null || find . -name "_.md" -not -path "_/node_modules/_" -not -path "_/.git/\*"

READ:
@CLAUDE.md
@PROJECT_STRUCTURE.md
@README.md

**Task**: Ultrathink and perform a comprehensive documentation consistency audit and synchronisation across all project docs.

**Document Roles & Boundaries**:

- **README.md**: Human-targeted. Accessible, welcoming, explains "what this project does." Include basic setup commands. Link to detailed docs rather than duplicating content. No LLM-specific instructions here.
- **CLAUDE.md**: LLM-targeted (Claude specifically). Project context, architectural principles, coding standards, verification steps, and commands. This is attached to every request — keep it focused and under 500 lines.
- **PROJECT_STRUCTURE.md**: Navigation map for LLMs and developers. Accurate directory tree, path aliases, entry points, and module responsibilities. Update when structure changes, not for every file addition.
- **Any other docs in `docs/` or `ai_docs/`**: Respect their existing purpose. Technical docs stay technical. Product docs stay product-focused.

**Content Governance Rules**:

- Coding standards & LLM instructions → CLAUDE.md ONLY
- Directory structure, aliases, entry points → PROJECT_STRUCTURE.md ONLY
- Human-readable project overview & setup → README.md ONLY
- Real code samples in docs → replace with pseudo code or remove (they rot)
- No content duplication — choose the right home, cross-reference from others
- No circular cross-references

**Markdown Formatting Standards**:

- Numbered lists: use `1.` for ALL items (auto-increments, cleaner diffs)
- Bullet lists: use `-` consistently (not `*` or `+`)
- Nested lists: 2-space indentation
- Headers: ATX-style (`#` not `===`), don't skip levels, max 4 deep
- Code blocks: always specify language (` ```bash `, ` ```typescript `, ` ```pseudocode `)
- Inline code: backticks for file paths, commands, technical terms
- Bold: `**text**` for important concepts
- Links: descriptive text, relative paths for internal docs
- Spacing: blank line before/after headers, lists, code blocks

**Instructions**:

1. **Cross-Reference Analysis** — compare all docs for inconsistencies in:
   - Tech stack descriptions and versions
   - Architecture patterns and principles
   - Commands (dev, build, test, lint)
   - Directory structure and file locations
   - Coding standards and constraints

2. **Identify Drift** — look for:
   - Info present in one doc but missing or contradicting another
   - Outdated content that doesn't reflect current code
   - Role boundary violations (e.g. LLM instructions in README, dir structure in CLAUDE.md)
   - Real code samples that will rot
   - Duplicated content that should be a cross-reference

3. **Synchronisation Plan** — plan to:
   - Fix inconsistencies while respecting each doc's purpose
   - Move content to its correct home
   - Add cross-references instead of duplicating
   - Remove version-specific or implementation-specific details that cause churn

4. **Execute** — make all changes, ensuring:
   - Each document serves its specific audience
   - No content boundary violations
   - Consistent terminology across all docs
   - CLAUDE.md stays focused and under 500 lines
   - PROJECT_STRUCTURE.md reflects the actual current structure

**Maintenance Strategy**:

- Prefer stable architectural descriptions over specific library/version references
- Use conceptual descriptions where possible — they don't go stale
- If a detail belongs in code (config, package.json), don't duplicate it in docs — reference it
- Documentation should change only when architecture or requirements fundamentally change

**Cross-Reference Hierarchy**:

```
README.md → CLAUDE.md, PROJECT_STRUCTURE.md (for details)
CLAUDE.md → PROJECT_STRUCTURE.md (for structure), README.md (for setup)
PROJECT_STRUCTURE.md → CLAUDE.md (for standards)
```

**Success Criteria**: All docs form a cohesive, accurate set. Each serves its specific audience. No conflicting information. No content in the wrong home. A developer reads README and knows what the project does. An LLM reads CLAUDE.md and knows how to work in the codebase.
