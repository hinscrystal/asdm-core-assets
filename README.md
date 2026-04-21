# ASDM Core Assets

Centralized resource repository for the [ASDM](https://asdm.ai) (AI-First System Development Methodology) system. It provides toolsets, specifications, skills, and context spaces that are synced with the [ASDM Platform](https://platform.asdm.ai) and consumed by AI coding assistants.

## Directory Structure

```
README.md                          # This file
.codebuddy/                        # CodeBuddy configuration
├── commands/                      # Slash commands (asdm-git-message, asdm-import-specs, etc.)
└── rules/                         # Project rules
.github/
├── prompts/                       # GitHub Copilot prompt files (7 prompts)
└── workflows/                     # GitHub Actions workflows (6 workflows)
.jenkins/
└── workflows/                     # Jenkins pipelines (6 Jenkinsfiles)
asdm-core-assets/                  # Core assets directory
├── toolsets/                      # Reusable AI workflow packages
│   ├── toolsets-registry.json
│   ├── basic-tools/
│   ├── context-builder/
│   ├── prd-builder/
│   └── sample-toolset/
├── specs/                         # Technology stack specifications
│   ├── specs-registry.json
│   ├── reactjs/
│   ├── nextjs-react-tailwind/
│   ├── playwright-accessibility-testing/
│   ├── playwright-integration-testing/
│   ├── playwright-e2e-testing/
│   ├── java-springboot-jpa/
│   ├── java-general/
│   ├── vue3-composition-api/
│   └── typescript-vite-vue-tailwind-daisyui/
├── skills/                        # Specialized document processing skills
│   ├── skills-registry.json
│   ├── pdf-official/
│   └── pptx/
└── contexts/                      # AI-analyzed workspace knowledge bases
    ├── contexts-registry.json
    └── {context-space-guid}/
tools/
└── codebuddy-log-parser/          # TypeScript CLI for parsing CodeBuddy logs
```

## Components

### Toolsets

Reusable AI workflow packages that include actions (slash commands), internal specifications, and CLI utilities. Each toolset provides an `INSTALL.md` that detects the AI engine provider and creates the appropriate shortcut commands.

| Toolset | ID | Version | Description |
|---|---|---|---|
| Basic Tools | `basic-tools` | 0.0.2 | Git commit message generation, git commit, project startup |
| Context Builder | `context-builder` | 0.0.1 | Build AI context from workspaces (index, architecture, API, data models) |
| PRD Builder | `prd-builder` | 0.0.2 | Feature PRD planning, task breakdown, and task execution management |
| Sample Toolset | `sample-toolset` | 0.0.1 | Reference implementation demonstrating toolset structure |

### Specs

Coding standards and best-practice documents for various technology stacks. Specs are automatically added by `asdm-bootstrapper` as needed.

| Spec | ID | Documents |
|---|---|---|
| React.js | `reactjs` | 3 (coding, performance, testing) |
| Next.js + React + Tailwind | `nextjs-react-tailwind` | 6 |
| Playwright Accessibility Testing | `playwright-accessibility-testing` | 6 |
| Playwright Integration Testing | `playwright-integration-testing` | 5 |
| Playwright E2E Testing | `playwright-e2e-testing` | 5 |
| Java Spring Boot JPA | `java-springboot-jpa` | 7 |
| Java General | `java-general` | 8 |
| Vue 3 Composition API | `vue3-composition-api` | 8 |
| TypeScript + Vite + Vue + Tailwind + DaisyUI | `typescript-vite-vue-tailwind-daisyui` | 6 |

### Skills

Specialized document-processing capabilities for AI coding assistants.

| Skill | ID | Version | Capabilities |
|---|---|---|---|
| PDF Official | `pdf-official` | 1.0.0 | Text extraction, table processing, form filling, PDF creation, merge/split, watermarks, password protection, OCR, batch processing |
| PPTX | `pptx` | 1.0.0 | Create/edit presentations, HTML-to-PPTX conversion, slide rearrangement, text replacement, thumbnail generation, OOXML manipulation |

### Contexts

Storage for AI-analyzed workspace knowledge bases. Each context space is identified by a GUID and contains a `manifest.json` along with resource directories. Currently empty — the structure is prepared for future context spaces.

## Supported AI Providers

Assets are installed in a provider-specific format:

| Provider | Installation Target |
|---|---|
| Claude Code | `.claude/commands/` |
| GitHub Copilot | `.github/prompts/` |
| Tencent CodeBuddy | `.codebuddy/commands/` |

## CI/CD Workflows

### GitHub Actions

| Workflow | Description |
|---|---|
| `asdm-workspace-execution.yml` | Execute tasks via CodeBuddy, commit changes, and create PRs |
| `asdm-workspace-init-pipeline.yml` | Initialize workspaces |
| `asdm-context-space-sync.yml` | Sync and analyze repos into context spaces |
| `specs-package.yml` | Package specs into zip artifacts |
| `skill-package.yml` | Package skills into zip artifacts |
| `toolsets-package.yml` | Package toolsets into zip artifacts |

### Jenkins

Kubernetes, no-Docker, and self-hosted variants of the core workflows are available in `.jenkins/workflows/`.

## Tools

### codebuddy-log-parser

A TypeScript CLI tool that parses CodeBuddy's `stream-json` output and reformats it into `human-chat` or `json` formats. Used in CI/CD pipelines to display real-time AI execution progress.

```bash
cd tools/codebuddy-log-parser
npm install
npm run build       # Compile TypeScript to dist/
npm run start       # Run compiled tool
```

## Integration

- **[ASDM Platform](https://platform.asdm.ai)** — Central management UI for syncing and sharing resources
- **AI Coding Assistants** — Three supported providers (Claude Code, GitHub Copilot, CodeBuddy)
- **asdm-bootstrapper** — Automatically installs specs and toolsets into workspaces

## Contributing

1. Follow the existing directory structure
2. Add appropriate documentation
3. Update registry JSON files as needed
4. Submit pull requests for review

## License

See [LICENSE](LICENSE) for details.
