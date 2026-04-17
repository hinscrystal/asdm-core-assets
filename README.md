# ASDM Core Assets

## Overview

ASDM Core Assets is the centralized resource repository for the [ASDM](https://asdm.ai) (AI-First System Development Methodology) system. It provides shared toolsets, specifications, skills, and contexts that the [ASDM Platform](https://platform.asdm.ai) syncs and distributes to AI-assisted development workflows.

The repository also includes **CI/CD pipelines** (GitHub Actions and Jenkins) that integrate with [CodeBuddy](https://www.npmjs.com/package/@tencent-ai/codebuddy-code) to execute AI-driven tasks on target workspace repositories automatically.

## Directory Structure

```
README.md                               # This file
.codebuddy/
│   ├── rules/project-rules.mdc         # Project-level rules (English-only policy)
│   └── commands/                       # CodeBuddy slash commands
│       ├── asdm-git-message.md
│       ├── asdm-import-specs.md
│       ├── asdm-import-skill.md
│       └── summarize.md
.github/
│   └── workflows/                      # GitHub Actions workflows
│       ├── asdm-workspace-execution.yml      # Execute CodeBuddy tasks on a workspace
│       ├── asdm-workspace-init-pipeline.yml  # Workspace initialization pipeline
│       ├── asdm-context-space-sync.yml       # Sync context registry
│       ├── specs-package.yml                  # Package specs
│       ├── skill-package.yml                  # Package skills
│       └── toolsets-package.yml              # Package toolsets
.jenkins/
│   └── workflows/                      # Jenkins pipeline variants (Docker, K8s, no-Docker)
asdm-core-assets/
│   ├── README.md                       # Core assets overview
│   ├── toolsets/                       # Toolsets directory
│   │   ├── toolsets-registry.json      # Toolset registry
│   │   ├── basic-tools/                # Basic development tools
│   │   ├── context-builder/            # Workspace context builder
│   │   ├── prd-builder/               # PRD planning and execution
│   │   └── sample-toolset/            # Sample toolset (structure reference)
│   ├── specs/                          # Specifications directory
│   │   ├── specs-registry.json         # Specs registry
│   │   ├── reactjs/                    # React.js coding standards
│   │   ├── nextjs-react-tailwind/      # Next.js + React + Tailwind guidelines
│   │   ├── playwright-accessibility-testing/  # Playwright accessibility testing
│   │   ├── playwright-integration-testing/    # Playwright integration testing
│   │   ├── playwright-e2e-testing/            # Playwright E2E testing
│   │   ├── java-springboot-jpa/               # Java Spring Boot JPA guidelines
│   │   ├── java-general/                      # General Java best practices
│   │   ├── vue3-composition-api/              # Vue 3 Composition API guidelines
│   │   └── typescript-vite-vue-tailwind-daisyui/  # TS + Vite + Vue + Tailwind + DaisyUI
│   ├── skills/                         # Skills directory
│   │   ├── skills-registry.json        # Skills registry
│   │   ├── pdf-official/               # PDF processing toolkit
│   │   └── pptx/                       # PowerPoint creation and editing
│   └── contexts/                       # Context storage
│       ├── contexts-registry.json      # Context registry
│       └── {context-space-guid}/       # Per-context-space directories
tools/
│   └── codebuddy-log-parser/           # TypeScript CLI for parsing CodeBuddy logs
│       ├── package.json
│       ├── tsconfig.json
│       └── src/                        # Parser, formatter, and type definitions
asdm-workspace-exec-result/             # Execution output directory
```

## Components

### Toolsets

Reusable bundles of actions, specs, and tools for AI coding assistants.

| ID | Name | Description | Version |
|---|---|---|---|
| `basic-tools` | Basic Tools | Basic tools for AI-assisted development (git commit, project start) | 0.0.2 |
| `context-builder` | Context Builder | Build context from workspace sources | 0.0.1 |
| `prd-builder` | PRD Builder | Plan and execute PRD-driven tasks | 0.0.2 |
| `sample-toolset` | Sample Toolset | Structure reference and demonstration | 0.0.1 |

Each toolset contains:
- **Actions** — Slash commands for AI coding tools
- **Specs** — Internal specifications and rules
- **Tools** — CLI utilities for various tasks

### Specs

Coding standards and best-practice guidelines for specific technology stacks. Specs are automatically added by `asdm-bootstrapper` based on project needs.

| ID | Name | Description |
|---|---|---|
| `reactjs` | React.js Development Specs | Coding standards and guidelines for React.js |
| `nextjs-react-tailwind` | Next.js React Tailwind Specs | Standards for Next.js with React, TypeScript, Tailwind CSS, and Shadcn UI |
| `playwright-accessibility-testing` | Playwright Accessibility Testing | Guidelines for accessibility testing with Playwright and axe-core |
| `playwright-integration-testing` | Playwright Integration Testing | Guidelines for integration testing with Playwright and TypeScript |
| `playwright-e2e-testing` | Playwright E2E Testing | End-to-end UI testing guidelines with Playwright |
| `java-springboot-jpa` | Java Spring Boot JPA Specs | Standards for Spring Boot 3 with JPA (SOLID, DRY, KISS, YAGNI) |
| `java-general` | Java General Purpose Specs | Comprehensive Java guidelines based on Effective Java |
| `vue3-composition-api` | Vue 3 Composition API Specs | Guidelines for Vue 3 with Composition API and TypeScript |
| `typescript-vite-vue-tailwind-daisyui` | TS Vite Vue Tailwind DaisyUI Specs | Full-stack guidelines for TS + Vite + Vue + Tailwind + DaisyUI |

### Skills

Specialized capabilities with automation scripts and workflows.

| ID | Name | Capabilities |
|---|---|---|
| `pdf-official` | PDF Processing Official | Text/table extraction, PDF creation, merge/split, form filling, watermarking, OCR, batch processing |
| `pptx` | PPTX Presentation | Create/edit presentations, HTML-to-PPTX conversion, OOXML manipulation, thumbnails, text inventory |

Each skill includes:
- **SKILL.md** — Main documentation with comprehensive workflows
- **Scripts** — Python/JavaScript automation scripts
- **Documentation** — Supporting reference material

### Contexts

Storage for context spaces processed by ASDM, creating a unified repository of AI context for workspaces.

## CI/CD Integration

The repository includes pipeline definitions for automated workspace execution:

- **GitHub Actions** (`.github/workflows/`) — 6 workflows for workspace execution, initialization, context sync, and asset packaging
- **Jenkins** (`.jenkins/workflows/`) — 6 pipeline variants supporting Docker, Kubernetes, and no-Docker execution environments

The main workflow (`asdm-workspace-execution.yml`) clones a target workspace, runs CodeBuddy with a specified prompt, and optionally creates pull requests. It supports both GitHub and Azure DevOps repositories.

## CodeBuddy Log Parser

A TypeScript CLI tool at `tools/codebuddy-log-parser/` for parsing and formatting CodeBuddy conversation logs.

```bash
# Install dependencies
cd tools/codebuddy-log-parser && npm install

# Development
npm run dev -- --input log.jsonl --format human-chat

# Build and run
npm run build && npm start -- --input log.jsonl --format text
```

Supports output formats: `text`, `json`, `human-chat`. Accepts file input or stdin piping, and supports streaming mode for real-time log parsing.

## Usage

1. Browse `asdm-core-assets/toolsets/` for available toolsets; see `toolsets-registry.json` for metadata
2. Browse `asdm-core-assets/skills/` for specialized capabilities; see `skills-registry.json` for metadata
3. Browse `asdm-core-assets/specs/` for coding standards; see `specs-registry.json` for metadata
4. Use context spaces under `asdm-core-assets/contexts/` for AI-assisted development
5. Trigger workspace execution via GitHub Actions or Jenkins pipelines

## Integration

This repository integrates with:

- **[ASDM Platform](https://platform.asdm.ai)** — Centralized management and distribution of assets
- **AI coding assistants** — Context injection, tool usage, and skill execution
- **`asdm-bootstrapper`** — Automatic installation and updates of specs and toolsets
- **CodeBuddy** — AI-driven task execution in CI/CD pipelines

## Contributing

1. Follow the existing directory structure and naming conventions
2. All content must be in English (see `.codebuddy/rules/project-rules.mdc`)
3. Add appropriate documentation (README.md, SKILL.md, etc.)
4. Update registry JSON files as needed
5. Submit pull requests for review

## License

See [LICENSE](LICENSE) for details.

## Support

For questions and support, visit [ASDM Platform](https://platform.asdm.ai).
