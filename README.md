# ASDM Core Assets

Centralized repository of reusable resources for the [ASDM](https://asdm.ai) (AI-First System Development Methodology) system. These assets are consumed by the [ASDM Platform](https://platform.asdm.ai) and AI coding assistants (CodeBuddy, Claude Code, GitHub Copilot) to enhance AI-assisted software development workflows.

## Directory Structure

```
asdm-core-assets/
├── README.md                          # This file
├── .github/                           # GitHub Actions workflows and prompts
│   ├── prompts/                       # Prompt templates for ASDM actions
│   └── workflows/                     # CI/CD pipelines
├── .jenkins/                          # Jenkins pipeline alternatives
│   └── workflows/                     # Jenkinsfile variants
├── asdm-core-assets/                  # Shareable assets
│   ├── toolsets/                      # Reusable tool bundles
│   │   ├── toolsets-registry.json     # Toolset registry
│   │   ├── basic-tools/               # Git operations, commit messages
│   │   ├── context-builder/           # Workspace context building
│   │   ├── prd-builder/               # Feature planning and task execution
│   │   └── sample-toolset/            # Template for creating new toolsets
│   ├── specs/                         # Coding standards and guidelines
│   │   ├── specs-registry.json        # Specs registry
│   │   ├── reactjs/                   # React.js standards
│   │   ├── nextjs-react-tailwind/     # Next.js + React + Tailwind + Shadcn
│   │   ├── java-general/              # General Java (Effective Java)
│   │   ├── java-springboot-jpa/       # Spring Boot 3 + JPA
│   │   ├── vue3-composition-api/      # Vue 3 Composition API + TypeScript
│   │   ├── typescript-vite-vue-tailwind-daisyui/
│   │   ├── playwright-e2e-testing/
│   │   ├── playwright-integration-testing/
│   │   └── playwright-accessibility-testing/
│   ├── skills/                        # Specialized AI capabilities
│   │   ├── skills-registry.json       # Skills registry
│   │   ├── pdf-official/              # PDF processing
│   │   └── pptx/                      # PowerPoint creation and editing
│   └── contexts/                      # AI context spaces
│       └── contexts-registry.json
└── tools/                             # Standalone CLI utilities
    └── codebuddy-log-parser/          # CodeBuddy log parser (TypeScript)
```

## Asset Types

### Toolsets

Reusable bundles that provide slash commands, specifications, and CLI utilities for AI-assisted development. Each toolset includes:

- **Actions** — Slash command definitions for AI coding tools
- **Specs** — Internal specifications and templates
- **Tools** — CLI utilities
- **INSTALL.md** — Instructions for AI agents to self-install

| ID | Name | Version | Description |
|---|---|---|---|
| `basic-tools` | Basic Tools | 0.0.2 | Git commit, commit messages, project startup |
| `context-builder` | Context Builder | 0.0.1 | Build context from workspaces |
| `prd-builder` | PRD Builder | 0.0.2 | Feature PRD planning, task breakdown, and execution |
| `sample-toolset` | Sample Toolset | 0.0.1 | Template demonstrating toolset structure |

### Specs

Technology-specific coding standards and guidelines. These are automatically injected by `asdm-bootstrapper` as needed.

| ID | Name | Description |
|---|---|---|
| `reactjs` | React.js Development Specs | Coding standards, performance, and testing for React.js |
| `nextjs-react-tailwind` | Next.js React Tailwind Specs | Best practices for Next.js with React, TypeScript, Tailwind CSS, and Shadcn UI |
| `java-general` | Java General Purpose Specs | Comprehensive guidelines based on Effective Java |
| `java-springboot-jpa` | Java Spring Boot JPA Specs | Spring Boot 3 + JPA following SOLID, DRY, KISS, and YAGNI |
| `vue3-composition-api` | Vue 3 Composition API Specs | Vue 3 with Composition API, TypeScript, accessibility, and testing |
| `typescript-vite-vue-tailwind-daisyui` | TypeScript Vite Vue Tailwind DaisyUI Specs | Code style, performance, and best practices |
| `playwright-e2e-testing` | Playwright E2E Testing Specs | End-to-end UI testing with Playwright and TypeScript |
| `playwright-integration-testing` | Playwright Integration Testing Specs | Integration testing with Playwright and TypeScript |
| `playwright-accessibility-testing` | Playwright Accessibility Testing Specs | Accessibility testing with Playwright, TypeScript, and axe-core |

### Skills

Specialized capability packages with automation scripts and detailed workflow documentation.

| ID | Name | Version | Key Capabilities |
|---|---|---|---|
| `pdf-official` | PDF Processing Official | 1.0.0 | Text/table extraction, merge/split, form filling, OCR, watermarking |
| `pptx` | PPTX Presentation | 1.0.0 | HTML-to-PPTX conversion, OOXML manipulation, thumbnails, text inventory |

### Contexts

Structured analysis results from repositories, stored as context spaces for injection into AI assistants.

## CI/CD

The project supports dual CI/CD pipelines:

- **GitHub Actions** — Asset packaging (toolsets, skills, specs) and workspace execution workflows
- **Jenkins** — Enterprise pipeline equivalents with Kubernetes and self-hosted variants

Packaging workflows automatically zip asset directories on push to `main` and upload as artifacts. The core execution workflow clones a target repository, runs CodeBuddy with a specified prompt, and creates pull requests with the results.

## Tools

### codebuddy-log-parser

TypeScript CLI for parsing CodeBuddy's `stream-json` log output into human-readable or machine-consumable formats.

```bash
cd tools/codebuddy-log-parser
npm install
npm run build

# Usage
codebuddy-log-parser -i log.txt -f human-chat
cat log.txt | codebuddy-log-parser --stdin -f json
```

## Integration

- [ASDM Platform](https://platform.asdm.ai) — Resource management and distribution
- AI coding assistants — Context injection and tool usage (CodeBuddy, Claude Code, GitHub Copilot)
- `asdm-bootstrapper` — Automatic installation and updates

## Contributing

1. Follow the existing directory structure and naming conventions
2. Add appropriate documentation for new assets
3. Update the corresponding registry JSON files (`*-registry.json`)
4. Submit pull requests for review

## License

See [LICENSE](LICENSE) for details.

## Support

For questions and support, visit [ASDM Platform](https://platform.asdm.ai).
