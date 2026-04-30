# ASDM Core Assets

Essential resources for the [ASDM](https://asdm.ai) (AI-First System Development Methodology) system, including toolsets, specifications, skills, and contexts. This repository is synced with the [ASDM Platform](https://platform.asdm.ai), which provides a centralized UI for managing and sharing these resources.

## Directory Structure

```
README.md                             # This file
.github/
  workflows/                          # GitHub Actions CI/CD pipelines
    asdm-workspace-init-pipeline.yml  # Workspace initialization
    asdm-workspace-execution.yml      # Workspace task execution
    asdm-context-space-sync.yml       # Context registry synchronization
    toolsets-package.yml              # Toolset packaging
    specs-package.yml                 # Spec packaging
    skill-package.yml                 # Skill packaging
.jenkins/
  workflows/                          # Jenkins CI/CD pipelines
    asdm-context-space-sync.Jenkinsfile
    asdm-context-space-sync.k8s.Jenkinsfile
    asdm-context-space-sync.k8s.selfhosted.Jenkinsfile
    asdm-context-space-sync.no-docker.Jenkinsfile
    asdm-workspace-exec.k8s.Jenkinsfile
    asdm-workspace-exec.no-docker.Jenkinsfile
.codebuddy/                           # CodeBuddy AI assistant configuration
  rules/                              # Project rules
  commands/                           # Slash commands for AI workflows
tools/                                # Utility tools
  codebuddy-log-parser/               # CodeBuddy log parser CLI
asdm-core-assets/                     # Core assets directory
  toolsets/                           # Toolsets
  skills/                             # Skills
  specs/                              # Specifications
  contexts/                           # Context spaces
```

## Components

### Toolsets

Toolsets provide reusable functionality for AI-assisted development. Each toolset includes:

- **Actions** - Slash commands for AI coding tools
- **Specs** - Internal specifications and rules
- **Tools** - CLI utilities for various tasks

| ID | Name | Version | Description |
|----|------|---------|-------------|
| `basic-tools` | Basic Tools | 0.0.2 | Basic tools for AI-assisted software development (git commit, project start) |
| `context-builder` | Context Builder | 0.0.1 | Build context from workspaces |
| `prd-builder` | PRD Builder | 0.0.2 | Plan and execute tasks for a workspace |
| `sample-toolset` | Sample Toolset | 0.0.1 | Demonstrates the structure and components of an ASDM toolset |

### Skills

Skills provide specialized capabilities for AI coding assistants. Each skill includes:

- **SKILL.md** - Main skill documentation with comprehensive workflows
- **Scripts** - Automation scripts for specific tasks
- **Documentation** - Supporting documentation for detailed usage

| ID | Name | Version | Key Capabilities |
|----|------|---------|-----------------|
| `pdf-official` | PDF Processing Official Skills | 1.0.0 | Text/table extraction, PDF creation, merge/split, form filling, OCR, watermarks |
| `pptx` | PPTX Presentation Skills | 1.0.0 | Create/edit presentations, HTML-to-PPTX, OOXML manipulation, thumbnails |

### Specs

General specifications (rules) for various technology stacks. These specs are automatically added by `asdm-bootstrapper` as needed.

| ID | Name | Topic |
|----|------|-------|
| `reactjs` | React.js Development Specs | Coding standards, performance, testing |
| `nextjs-react-tailwind` | Next.js React Tailwind Dev Specs | Component structure, conventions, styling |
| `playwright-accessibility-testing` | Playwright Accessibility Testing | WCAG, ARIA, axe-core, keyboard navigation |
| `playwright-integration-testing` | Playwright Integration Testing | API mocking, component interaction, state management |
| `playwright-e2e-testing` | Playwright E2E Testing | User flow testing, selectors, API mocking |
| `java-springboot-jpa` | Java Spring Boot JPA Specs | Architecture, DTOs, entities, services, REST controllers |
| `java-general` | Java General Purpose Specs | Effective Java: objects, generics, lambdas, streams, concurrency |
| `vue3-composition-api` | Vue 3 Composition API Specs | Accessibility, performance, testing, composables |
| `typescript-vite-vue-tailwind-daisyui` | TypeScript Vite Vue Tailwind DaisyUI | Code style, performance, build optimization, VueUse |

### Contexts

Storage for all context spaces processed by ASDM, creating a unified repository for AI context. Context spaces use GUID-based directories with `README.md` and `manifest.json`.

## Tools

### CodeBuddy Log Parser

A TypeScript CLI tool for parsing and formatting CodeBuddy conversation logs.

**Requirements:** Node.js >= 18.0.0

```bash
cd tools/codebuddy-log-parser
npm install
npm run build
```

**Usage:**

```bash
# Parse a log file
codebuddy-log-parser log.txt

# Specify input/output files
codebuddy-log-parser -i log.txt -o output.txt

# Output as JSON
codebuddy-log-parser -i log.txt -f json -o result.json

# Human-readable chat format
codebuddy-log-parser -i log.txt -f human-chat

# Read from stdin
cat log.txt | codebuddy-log-parser --stdin -f human-chat
```

Supported output formats: `text`, `json`, `human-chat`.

## Usage

1. Browse the `asdm-core-assets/toolsets/` directory for available tools
2. Check `toolsets-registry.json` for toolset metadata
3. Review `asdm-core-assets/skills/` for specialized capabilities
4. Check `skills-registry.json` for skill metadata
5. Review `asdm-core-assets/specs/` for coding standards and guidelines
6. Use context spaces for AI-assisted development

## Integration

This repository integrates with:

- **[ASDM Platform](https://platform.asdm.ai)** - For managing and sharing resources
- **AI coding assistants** - For context injection and tool usage
- **`asdm-bootstrapper`** - For automatic installation and updates
- **CodeBuddy** - AI coding assistant with slash commands for ASDM workflows

## Contributing

Contributions are welcome! Please:

1. Follow the existing directory structure
2. Add appropriate documentation
3. Update registry files as needed
4. Submit pull requests for review

## License

See [LICENSE](LICENSE) for details.

## Support

For questions and support, visit [ASDM Platform](https://platform.asdm.ai).
