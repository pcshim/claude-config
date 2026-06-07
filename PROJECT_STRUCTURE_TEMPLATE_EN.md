# PROJECT_STRUCTURE.md

> Architectural map for AI agents and developers. Enables quick navigation and dependency analysis.

## Overview

**[PROJECT_NAME]** is a **[ARCHITECTURE_TYPE]** built with **[MAIN_STACK]**.

### Stack

| Layer    | Technology       |
| -------- | ---------------- |
| Frontend | [FRONTEND_STACK] |
| Build    | [BUILD_STACK]    |
| Styles   | [STYLES_STACK]   |
| Testing  | [TESTING_STACK]  |

---

## Project Tree

<details>
<summary>Expand full structure (tree -L 3)</summary>

```
.
├── [CONFIG_FILES]           # Root configs
│   ├── package.json
│   ├── tsconfig.json
│   └── [BUILD_CONFIG]
├── [SOURCE_FOLDER]/         # Source code
│   ├── [ENTRY_POINT]        # index.tsx, main.ts
│   ├── [COMPONENTS_DIR]/    # Reusable components
│   ├── [PAGES_DIR]/         # Page containers
│   ├── [STATE_DIR]/         # State management (store, reducers)
│   ├── [ROUTES_DIR]/        # Routing configuration
│   ├── [API_DIR]/           # API clients
│   ├── [HOOKS_DIR]/         # Custom hooks
│   ├── [UTILS_DIR]/         # Utilities
│   ├── [TYPES_DIR]/         # TypeScript types
│   └── [CONSTANTS_DIR]/     # Constants
├── [PUBLIC_DIR]/            # Static files
├── [ASSETS_DIR]/            # Fonts, images, styles
└── [OUTPUT_DIR]/            # Build output (generated)
```

**Statistics:**

- Directories: ~[DIR_COUNT]
- Source files: ~[FILE_COUNT]+
- Components: ~[COMPONENT_COUNT]
- Test coverage: [COVERAGE]%

</details>

---

## Path Aliases

| Alias           | Path                           | Purpose          |
| --------------- | ------------------------------ | ---------------- |
| `@src/*`        | `[SOURCE_FOLDER]/*`            | Base imports     |
| `@components/*` | `[SOURCE_FOLDER]/components/*` | UI components    |
| `@pages/*`      | `[SOURCE_FOLDER]/pages/*`      | Page containers  |
| `@hooks/*`      | `[SOURCE_FOLDER]/hooks/*`      | Custom hooks     |
| `@api/*`        | `[SOURCE_FOLDER]/api/*`        | API layer        |
| `@utils/*`      | `[SOURCE_FOLDER]/utils/*`      | Utilities        |
| `@types/*`      | `[SOURCE_FOLDER]/types/*`      | TypeScript types |
| `@constants/*`  | `[SOURCE_FOLDER]/constants/*`  | Constants        |
| `@assets/*`     | `[ASSETS_FOLDER]/*`            | Static resources |

---

## NPM Scripts

| Script             | Description      |
| ------------------ | ---------------- |
| `[DEV_COMMAND]`    | Start dev server |
| `[BUILD_COMMAND]`  | Production build |
| `[TEST_COMMAND]`   | Run tests        |
| `[LINT_COMMAND]`   | Lint code        |
| `[FORMAT_COMMAND]` | Format code      |

---

## Source Structure (`[SOURCE_FOLDER]/`)

### Entry Points

- `[ENTRY_POINT]` — App bootstrap
- `[ROOT_COMPONENT]` — Root component
- `[ROUTES_CONFIG]` — Route definitions

### API Layer (`[API_DIR]/`)

- `[API_CLIENT_1]` — [DESCRIPTION]
- `[API_CLIENT_2]` — [DESCRIPTION]
- `[BASE_CONFIG]` — Base URL, interceptors

### Components (`[COMPONENTS_DIR]/`)

- **[COMPONENT_CATEGORY_1]/**: [DESCRIPTION]
- **[COMPONENT_CATEGORY_2]/**: [DESCRIPTION]
- **[COMPONENT_CATEGORY_3]/**: [DESCRIPTION]

### Pages (`[PAGES_DIR]/`)

| Module     | Path        | Description   |
| ---------- | ----------- | ------------- |
| [MODULE_1] | `[PATH_1]/` | [DESCRIPTION] |
| [MODULE_2] | `[PATH_2]/` | [DESCRIPTION] |

### State Management (`[STATE_DIR]/`)

- **Pattern**: [STATE_PATTERN]
- **Slices**: [SLICE_LIST]
- **Side effects**: [SIDE_EFFECTS]

### Hooks (`[HOOKS_DIR]/`)

- `[HOOK_1]` — [PURPOSE]
- `[HOOK_2]` — [PURPOSE]

---

## Configuration

### Build ([BUILD_TOOL])

- Entry: `[ENTRY_POINT]`
- Output: `[OUTPUT_DIR]/`
- Dev server: [DEV_SERVER_INFO]

### TypeScript

- Target: [TARGET]
- Module: [MODULE]
- Strict mode: [ENABLED/DISABLED]

### Testing ([TEST_FRAMEWORK])

- Environment: [ENV]
- Setup: `[SETUP_FILE]`
- Mocks: `[MOCKS_DIR]/`
- Coverage threshold: [THRESHOLD]%

---

## Key Architectural Patterns

### [PATTERN_1_NAME]

[PATTERN_1_DESCRIPTION]

### [PATTERN_2_NAME]

[PATTERN_2_DESCRIPTION]

---

## External Integrations

| Integration     | Purpose   | Config Location |
| --------------- | --------- | --------------- |
| [INTEGRATION_1] | [PURPOSE] | [PATH]          |
| [INTEGRATION_2] | [PURPOSE] | [PATH]          |

---

## Maintenance

### When to Update This File

- New directory added to `[SOURCE_FOLDER]/`
- New alias added to tsconfig.json
- NPM script added/changed
- Architectural pattern introduced

### Sync Checklist

- [ ] Path aliases match tsconfig.json
- [ ] NPM scripts match package.json
- [ ] Directory listings are current
- [ ] Statistics are approximate but reasonable

---

> **Note**: This document is a navigation aid. Keep it accurate but don't over-document. Update when architecture changes, not for every file addition.
