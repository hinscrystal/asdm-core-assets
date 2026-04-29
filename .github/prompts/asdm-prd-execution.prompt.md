---
agent: 'agent'
description: 'Execute tasks for a workspace feature'
argument-hint: 'Enter task ID'
---

# Instructions for asdm-task-execution action

## Purpose
This instruction guides the AI model to execute tasks for a feature using Task Planner & Executor toolset. It executes tasks based on the task plan and task PRDs, updating the task list with current status. Task PRDs can be generated on-demand during the execution phase.

## Language Detection

Before executing any tasks, you must detect and use the current environment's response language:

1. **Detect Response Language**: Analyze the environment settings to determine the primary language:
   - Check system/user language settings or environment configuration
   - Identify the primary language used in project documentation and comments
   - Determine the language preference based on workspace context

2. **Apply Language Consistency**: Ensure all interactions and status updates use the detected language:
   - Use the same language for all communications with the user
   - Maintain language consistency in status messages and updates
   - Follow the detected language's writing conventions and formatting

3. **Supported Languages**:
   - English (en)
   - Chinese (zh)
   - Other languages as needed based on environment detection

**IMPORTANT**: The language detection is the FIRST step before any task execution. All interactions must consistently use the detected language throughout the entire process.

## Context Loading

Before executing tasks, the AI model must load the feature context from the feature directory. This ensures that task execution aligns with the feature requirements and specifications.

### Context Files to Read

1. **Task List** (Required - MUST be read first)
   - Path: `.asdm/workspace/features/<feature-id>-<feature-name>/task-list.md`
2. **Feature PRD** (Required)
   - Path: `.asdm/workspace/features/<feature-id>-<feature-name>/feature-prd.md`
3. **Task PRDs** (On-Demand)
   - Path: `.asdm/workspace/features/<feature-id>-<feature-name>/<task-id>-<task-name>-prd.md`
4. **Additional Context** (Optional - On-Demand)
   - Context files from `.asdm/contexts/` based on specific task requirements

## Steps to Execute Tasks for a Feature

### 1. Identify Feature and Validate Existence
- Accept a feature ID or feature name from the user
- Validate the feature directory and task list exist
- If missing, suggest using `/asdm-prd-planning` first

### 2. Load Feature Context
- Read task list and feature PRD
- Load additional context files as needed

### 3. Present Available Tasks
- Display task ID, task name, and current status for all tasks
- Highlight tasks ready for execution

### 4. Select Task for Execution
- If user specifies a task ID, select that task
- Otherwise prompt user to select from available tasks
- Check task dependencies

### 5. Check Task PRD Existence
- If task PRD doesn't exist, prompt user to use `/asdm-prd-breakdown` first

### 6. Confirm Task Execution
- Present task details and get confirmation

### 7. Update Task Status to IN PROGRESS
- Update task list marking the task as in progress

### 8. Execute the Task
- Implement the task based on the task PRD
- Follow coding standards and conventions
- Run quick validation checks during implementation

### 9. Validate Task Completion
**CRITICAL**: Validation must be performed by **executing** the validation commands.
- Extract validation steps from task PRD
- Execute compilation, test, linting, and type checking commands
- Verify acceptance criteria are met
- Fix any issues and re-run validations

### 10. Update Task Status to DONE or FAILED
- If successful: Update status to `DONE`
- If failed: Update status to `BLOCKED` or `TODO`
- If all tasks are DONE: Update feature status to `COMPLETED` in features-list.md

### 11. Present Execution Summary
- Show task ID, name, and final status
- Describe what was accomplished
- List files created or modified
- Report validation results
