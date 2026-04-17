# Workspace 执行输出（兜底生成）

> 说明：流水线检测到提示词要求生成 Markdown 文件，但工作区内未找到目标文件；因此将 CodeBuddy 的人类可读输出落盘，以确保结果可追溯且可进入 PR。

I'll thoroughly explore the codebase by examining multiple areas in parallel. Let me start with the top-level structure and key configuration files.Now let me look at some key registry files, workflow configs, and additional details:Now let me check the GitHub workflows and the codebuddy-log-parser source code for more details:Let me check the toolsets in more detail and look at the .codebuddy directory:Now I have a comprehensive understanding of the project. Here is my thorough analysis:

---

## Codebase Exploration Report

### 1. What is this project about?

**ASDM Core Assets** is a centralized repository for the **ASDM (AI-First System Development Methodology)** system, accessible at [asdm.ai](https://asdm.ai). It provides shared resources used by the [ASDM Platform](https://platform.asdm.ai) to manage and enhance AI-assisted software development processes. The repository contains:

- **Toolsets**: Reusable bundles of actions (slash commands), specs, and tools for AI coding assistants
- **Skills**: Specialized capabilities with scripts and workflows (e.g., PDF processing, PPTX generation)
- **Specs**: Coding standards and best-practice guidelines for various technology stacks
- **Contexts**: Storage for context spaces processed by ASDM

The platform syncs this repository's contents as shared resources and provides a UI for managing and utilizing them. The repository also includes **CI/CD workflows** that integrate with CodeBuddy (an AI coding assistant, `@tencent-ai/codebuddy-code`) to execute tasks on workspace repositories automatically.

### 2. Tech Stack

| Category | Technologies |
|---|---|
| **Languages** | Markdown (primary -- most of the repo is documentation/specs), TypeScript, Python, JavaScript |
| **Build Tools** | TypeScript compiler (`tsc`), npm |
| **CI/CD** | GitHub Actions (6 workflow files), Jenkins (6 Jenkinsfiles) |
| **AI Integration** | CodeBuddy (`@tencent-ai/codebuddy-code`) -- used in workflows to execute AI-driven tasks |
| **Package Manager** | npm |
| **Node.js** | >=18.0.0 (tools); Node 20 in CI |
| **Office/XML Schemas** | XSD schemas for Office Open XML (OOXML) |

The only compilable code is in `/var/jenkins_home/workspace/asdm-workspace-exec/asdm-core-assets/tools/codebuddy-log-parser/` -- a TypeScript CLI tool. The rest of the repository is primarily **documentation, specifications, and scripts** (Python and JavaScript).

### 3. Directory Structure

```
/var/jenkins_home/workspace/asdm-workspace-exec/asdm-core-assets/
├── README.md                          # Main project README
├── .codebuddy/
│   ├── rules/project-rules.mdc        # Project-level rules (all content must be in English)
│   └── commands/                      # CodeBuddy slash commands
│       ├── asdm-git-message.md
│       ├── asdm-import-specs.md
│       ├── asdm-import-skill.md
│       └── summarize.md
├── .github/
│   └── workflows/                     # 6 GitHub Actions workflows
│       ├── asdm-workspace-execution.yml      # Main execution workflow (CodeBuddy integration)
│       ├── asdm-workspace-init-pipeline.yml  # Workspace initialization
│       ├── asdm-context-space-sync.yml       # Context sync
│       ├── specs-package.yml                  # Package specs
│       ├── skill-package.yml                  # Package skills
│       └── toolsets-package.yml              # Package toolsets
├── .jenkins/
│   └── workflows/                     # 6 Jenkinsfiles (Docker, K8s, no-Docker variants)
├── asdm-core-assets/                  # Core assets directory
│   ├── README.md
│   ├── toolsets/                      # 4 toolsets
│   │   ├── toolsets-registry.json
│   │   ├── basic-tools/              # Git commit, project start actions
│   │   ├── context-builder/          # Context building from workspaces
│   │   ├── prd-builder/             # PRD planning and execution
│   │   └── sample-toolset/          # Example/demonstration toolset
│   ├── specs/                         # 9 specification sets
│   │   ├── specs-registry.json
│   │   ├── reactjs/
│   │   ├── nextjs-react-tailwind/
│   │   ├── playwright-accessibility-testing/
│   │   ├── playwright-integration-testing/
│   │   ├── playwright-e2e-testing/
│   │   ├── java-springboot-jpa/
│   │   ├── java-general/
│   │   ├── vue3-composition-api/
│   │   └── typescript-vite-vue-tailwind-daisyui/
│   ├── skills/                        # 2 skills
│   │   ├── skills-registry.json
│   │   ├── pdf-official/             # PDF processing (8 Python scripts)
│   │   └── pptx/                     # PowerPoint creation/editing (5 scripts, OOXML schemas)
│   └── contexts/                      # Context storage (currently empty)
│       ├── contexts-registry.json
│       └── README.md
├── tools/
│   └── codebuddy-log-parser/         # TypeScript CLI tool
│       ├── package.json
│       ├── tsconfig.json
│       └── src/
│           ├── index.ts              # CLI entry point
│           ├── parser.ts             # Log parsing logic
│           ├── formatter.ts          # Output formatting
│           └── types.ts              # TypeScript type definitions
└── asdm-workspace-exec-result/       # Empty directory (execution results)
```

### 4. Existing README and Documentation Files

There are **21 README files** and extensive documentation throughout the repository:

**Top-level:**
- `/var/jenkins_home/workspace/asdm-workspace-exec/asdm-core-assets/README.md` -- Main project README (comprehensive overview, directory structure, usage, integration)

**Core assets:**
- `/var/jenkins_home/workspace/asdm-workspace-exec/asdm-core-assets/asdm-core-assets/README.md` -- Core assets overview

**Specs:**
- `/var/jenkins_home/workspace/asdm-workspace-exec/asdm-core-assets/asdm-core-assets/specs/README.md` -- Specs overview with full directory listing and descriptions
- Individual spec READMEs for each technology (reactjs, nextjs-react-tailwind, playwright-*, java-*, vue3-composition-api, typescript-vite-vue-tailwind-daisyui)

**Skills:**
- `/var/jenkins_home/workspace/asdm-workspace-exec/asdm-core-assets/asdm-core-assets/skills/README.md`
- `/var/jenkins_home/workspace/asdm-workspace-exec/asdm-core-assets/asdm-core-assets/skills/pdf-official/README.md`
- `/var/jenkins_home/workspace/asdm-workspace-exec/asdm-core-assets/asdm-core-assets/skills/pptx/README.md`
- SKILL.md files: `/var/jenkins_home/workspace/asdm-workspace-exec/asdm-core-assets/asdm-core-assets/skills/pdf-official/SKILL.md`, `/var/jenkins_home/workspace/asdm-workspace-exec/asdm-core-assets/asdm-core-assets/skills/pptx/SKILL.md`

**Toolsets:**
- `/var/jenkins_home/workspace/asdm-workspace-exec/asdm-core-assets/asdm-core-assets/toolsets/basic-tools/README.md`
- `/var/jenkins_home/workspace/asdm-workspace-exec/asdm-core-assets/asdm-core-assets/toolsets/context-builder/README.md`
- `/var/jenkins_home/workspace/asdm-workspace-exec/asdm-core-assets/asdm-core-assets/toolsets/prd-builder/README.md`
- `/var/jenkins_home/workspace/asdm-workspace-exec/asdm-core-assets/asdm-core-assets/toolsets/sample-toolset/README.md`

**Contexts:**
- `/var/jenkins_home/workspace/asdm-workspace-exec/asdm-core-assets/asdm-core-assets/contexts/README.md`

**Install docs:**
- `/var/jenkins_home/workspace/asdm-workspace-exec/asdm-core-assets/asdm-core-assets/toolsets/basic-tools/INSTALL.md`
- `/var/jenkins_home/workspace/asdm-workspace-exec/asdm-core-assets/asdm-core-assets/toolsets/context-builder/INSTALL.md`
- `/var/jenkins_home/workspace/asdm-workspace-exec/asdm-core-assets/asdm-core-assets/toolsets/prd-builder/INSTALL.md`

### 5. Main Entry Points

**CodeBuddy Log Parser CLI** (the only executable code):
- Source entry: `/var/jenkins_home/workspace/asdm-workspace-exec/asdm-core-assets/tools/codebuddy-log-parser/src/index.ts`
- Built entry: `dist/index.js` (configured via `package.json` `"main"` and `"bin"`)
- Run via: `npm run dev` (ts-node) or `npm run build && npm start`

**Registry files** (used by the ASDM Platform to discover assets):
- `/var/jenkins_home/workspace/asdm-workspace-exec/asdm-core-assets/asdm-core-assets/toolsets/toolsets-registry.json`
- `/var/jenkins_home/workspace/asdm-workspace-exec/asdm-core-assets/asdm-core-assets/specs/specs-registry.json`
- `/var/jenkins_home/workspace/asdm-workspace-exec/asdm-core-assets/asdm-core-assets/skills/skills-registry.json`
- `/var/jenkins_home/workspace/asdm-workspace-exec/asdm-core-assets/asdm-core-assets/contexts/contexts-registry.json`

**CI/CD entry points:**
- `/var/jenkins_home/workspace/asdm-workspace-exec/asdm-core-assets/.github/workflows/asdm-workspace-execution.yml` -- The main workflow that clones a target workspace, runs CodeBuddy with a prompt, and optionally creates PRs (supports GitHub and Azure DevOps)

**CodeBuddy commands (slash commands):**
- `/var/jenkins_home/workspace/asdm-workspace-exec/asdm-core-assets/.codebuddy/commands/asdm-git-message.md`
- `/var/jenkins_home/workspace/asdm-workspace-exec/asdm-core-assets/.codebuddy/commands/asdm-import-specs.md`
- `/var/jenkins_home/workspace/asdm-workspace-exec/asdm-core-assets/.codebuddy/commands/asdm-import-skill.md`
- `/var/jenkins_home/workspace/asdm-workspace-exec/asdm-core-assets/.codebuddy/commands/summarize.md`

### 6. Package.json Analysis

There is only one `package.json` in the project:

**File:** `/var/jenkins_home/workspace/asdm-workspace-exec/asdm-core-assets/tools/codebuddy-log-parser/package.json`

```json
{
  "name": "codebuddy-log-parser",
  "version": "1.0.0",
  "description": "Parse and format CodeBuddy conversation logs",
  "main": "dist/index.js",
  "bin": { "codebuddy-log-parser": "./dist/index.js" },
  "scripts": {
    "build": "tsc",
    "start": "node dist/index.js",
    "dev": "ts-node src/index.ts",
    "clean": "rm -rf dist"
  },
  "keywords": ["log-parser", "codebuddy", "cli"],
  "license": "MIT",
  "devDependencies": {
    "@types/node": "^20.10.0",
    "typescript": "^5.3.0",
    "ts-node": "^10.9.0"
  },
  "engines": { "node": ">=18.0.0" }
}
```

This is a standalone CLI tool that:
- Parses CodeBuddy's stream-json conversation logs
- Outputs in `text`, `json`, or `human-chat` formats
- Supports both file input and stdin piping
- Supports streaming mode for real-time log parsing
- Is used in the GitHub Actions workflow to format CodeBuddy execution logs in real-time

**Project rule note:** The file at `/var/jenkins_home/workspace/asdm-workspace-exec/asdm-core-assets/.codebuddy/rules/project-rules.mdc` enforces that all code, documentation, and embedded content must use English for internationalization purposes.现在让我阅读现有的 README.md 文件，以便了解其中已有的内容。现有的 README.md 在目录结构中包含中文注释，这违反了项目规则（所有内容必须使用英文）。我将根据当前项目状态生成一个完全英文的更新版本。现在我有了足够的信息来生成更新后的 README.md。让我用所有英文内容来编写它，以符合项目规则。README.md 已生成。主要变更：

- **全英文内容** — 移除了原文件目录结构中的中文注释，符合项目规则
- **更新目录结构** — 反映当前实际结构（包括 `prd-builder`、所有9个specs、`tools/`、Jenkins等）
- **新增表格** — Toolsets、Specs、Skills 均使用表格列出，信息更清晰
- **新增 CI/CD 章节** — 描述 GitHub Actions 和 Jenkins 集成
- **新增 Log Parser 章节** — 包含使用说明和命令示例
- **更新 Specs 列表** — 从原来只列 `reactjs` 扩展到当前全部9个规范README.md 已生成。主要变更：

- **全英文内容** — 移除了原文件目录结构中的中文注释，符合项目规则
- **更新目录结构** — 反映当前实际结构（包括 `prd-builder`、所有9个specs、`tools/`、Jenkins等）
- **新增表格** — Toolsets、Specs、Skills 均使用表格列出，信息更清晰
- **新增 CI/CD 章节** — 描述 GitHub Actions 和 Jenkins 集成
- **新增 Log Parser 章节** — 包含使用说明和命令示例
- **更新 Specs 列表** — 从原来只列 `reactjs` 扩展到当前全部9个规范