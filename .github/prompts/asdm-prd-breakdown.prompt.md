---
agent: 'agent'
description: 'Break down tasks for a workspace feature'
argument-hint: 'Enter feature ID or name'
---

# Instructions for asdm-prd-breakdown action

## Purpose
This instruction guides the AI model to break down tasks for a feature using Task Planner & Executor toolset. It first generates a comprehensive task list based on the feature PRD, then creates detailed task PRD documents for each task in the task list.

## Language Detection

Before generating any task PRD documents, you must detect and use the current environment's response language:

1. **Detect Response Language**: Analyze the environment settings to determine the primary language:
   - Check system/user language settings or environment configuration
   - Identify the primary language used in project documentation and comments
   - Determine the language preference based on workspace context

2. **Apply Language Consistency**: Ensure all generated task PRD documents use the detected language:
   - Use the same language for all markdown files, comments, and documentation
   - Maintain language consistency across all generated files
   - Follow the detected language's writing conventions and formatting

3. **Supported Languages**:
   - English (en)
   - Chinese (zh)
   - Other languages as needed based on environment detection

**IMPORTANT**: The language detection is the FIRST step before any task breakdown document generation. All output must consistently use the detected language throughout the entire process.

## Context Loading

Before breaking down tasks, the AI model must load the feature context from the feature directory. This ensures that task breakdown aligns with the feature requirements and specifications.

### Context Files to Read

The AI model should read the following context files:

1. **Feature PRD** (Required - MUST be read first)
   - Path: `.asdm/workspace/features/<feature-id>-<feature-name>/feature-prd.md`
   - Purpose: Provides detailed feature requirements, scope, and acceptance criteria
   - Contains: Feature description, user stories, technical requirements, and success criteria

2. **Task List** (Optional - Generated if not exists)
   - Path: `.asdm/workspace/features/<feature-id>-<feature-name>/task-list.md`
   - Purpose: Provides the list of tasks to be broken down
   - Contains: Task IDs, task names, task descriptions, and current status
   - If not exists, will be generated in step 3

3. **Additional Context** (Optional - On-Demand)
   - Only after reviewing the feature PRD and task list, if additional context is needed
   - The AI model can request additional context files from `.asdm/contexts/` based on specific task requirements
   - Examples of additional context files:
     - `.asdm/contexts/standard-project-structure.md`
     - `.asdm/contexts/standard-coding-style.md`
     - `.asdm/contexts/data-models.md`
     - `.asdm/contexts/api.md`
     - `.asdm/contexts/architecture.md`

## Steps to Break Down Tasks for a Feature

### 1. Identify Feature and Validate Existence
Identify the feature to break down tasks for:
- Accept a feature ID or feature name from the user
- Validate the feature directory exists: `.asdm/workspace/features/<feature-id>-<feature-name>/`
- If the feature doesn't exist, inform the user and suggest using `/asdm-prd-planning` first

### 2. Load Feature Context
Load the necessary context files:
- Read feature PRD: `.asdm/workspace/features/<feature-id>-<feature-name>/feature-prd.md`
- Check if task list exists: `.asdm/workspace/features/<feature-id>-<feature-name>/task-list.md`
- If task list doesn't exist, proceed to step 3 to generate it
- Load additional context files as needed based on task requirements

### 3. Generate Task List (if not exists)
If task list doesn't exist, generate a comprehensive task list for the feature:
- Path: `.asdm/workspace/features/<feature-id>-<feature-name>/task-list.md`
- Use the template from `.asdm/toolsets/task-planner-executor/spec/task-list.md`
- Use the detected language throughout the document
- Follow the template structure and fill out all relevant sections
- Ensure task list only contains basic task information without detailed descriptions
- Ensure task count validation (see step 3.1)

If task list already exists, skip to step 4.

### 3.1 Validate Task Count
After generating the task list, validate the task count:
- Count the total number of tasks in the task list
- If task count is **10 or fewer**: Proceed to step 4
- If task count is **more than 10**:
  - **Stop** the breakdown process
  - Explain to the user that the feature is too large and needs to be decomposed
  - Provide a summary of the preliminary task breakdown to help the user understand the scope
  - Ask the user to break down the feature into smaller sub-features
  - Request the user to specify which sub-feature to break down first
  - Once a smaller sub-feature is provided, restart the breakdown process from step 2 with the new feature

### 4. Select Tasks for Breakdown
Determine which tasks to break down:
- If user specifies task IDs, break down only those tasks
- If user doesn't specify task IDs, break down all tasks with status `TODO` or `IN PROGRESS`
- Confirm with the user which tasks will be broken down before proceeding

### 5. Generate Task PRDs
For each selected task, generate a detailed task PRD document:
- Path: `.asdm/workspace/features/<feature-id>-<feature-name>/<task-id>-<task-name>-prd.md`
- Use the template from `.asdm/toolsets/task-planner-executor/spec/task-prd-spec.md`
- Use the detected language throughout the document
- Follow the spec template structure and fill out all relevant sections

### 6. Update Task List Status
Update the task list to reflect task breakdown status:
- For tasks with generated PRDs, update the status if needed
- Maintain the status according to the task's actual state
- Path: `.asdm/workspace/features/<feature-id>-<feature-name>/task-list.md`

### 7. Review and Validate
Review all generated documents (task list if newly created, and task PRD documents) for:
- Completeness and accuracy
- Language consistency
- Proper structure and formatting
- Clear and actionable requirements
- Alignment with feature PRD
- Feasibility and implementability
- Clear acceptance criteria
