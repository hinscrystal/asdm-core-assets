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

The AI model should read the following context files:

1. **Task List** (Required - MUST be read first)
   - Path: `.asdm/workspace/features/<feature-id>-<feature-name>/task-list.md`
   - Purpose: Provides the list of tasks and their current status
   - Contains: Task IDs, task names, task descriptions, and current status

2. **Feature PRD** (Required)
   - Path: `.asdm/workspace/features/<feature-id>-<feature-name>/feature-prd.md`
   - Purpose: Provides detailed feature requirements and context
   - Contains: Feature description, user stories, technical requirements, and success criteria

3. **Task PRDs** (On-Demand)
   - Path: `.asdm/workspace/features/<feature-id>-<feature-name>/<task-id>-<task-name>-prd.md`
   - Purpose: Provides detailed requirements for specific tasks
   - Load only for tasks being executed
   - If a task PRD doesn't exist, inform the user and prompt them to use `/asdm-prd-breakdown` to generate it

4. **Additional Context** (Optional - On-Demand)
   - Only after reviewing the task list and feature PRD, if additional context is needed
   - The AI model can request additional context files from `.asdm/contexts/` based on specific task requirements

### Progressive Context Loading Strategy

To avoid overwhelming the AI model with excessive context, follow this progressive loading approach:

1. **Initial Phase** (Before execution starts):
   - Read task list to understand available tasks and their status
   - Read feature PRD to understand feature requirements and context
   - Identify which additional context files might be needed

2. **Selection Phase** (During task selection):
   - Load task PRDs for selected tasks
   - If a task PRD doesn't exist, inform the user and prompt them to use `/asdm-prd-breakdown` to generate it first

3. **Execution Phase** (During task execution):
   - Load additional context files only when specifically needed for implementation
   - Reference project standards and conventions as needed
   - Ensure alignment with coding style and architecture guidelines

4. **Integration with Language Detection**:
   - Context loading should occur **after** language detection but **before** starting execution steps
   - This ensures the AI model uses the correct language for understanding and communication

**IMPORTANT**: Always read the task list and feature PRD before starting the task execution steps. These documents provide the foundation for selecting and executing tasks.

## Steps to Execute Tasks for a Feature

### 1. Identify Feature and Validate Existence
Identify the feature to execute tasks for:
- Accept a feature ID or feature name from the user
- Validate the feature directory exists: `.asdm/workspace/features/<feature-id>-<feature-name>/`
- Validate the task list exists: `.asdm/workspace/features/<feature-id>-<feature-name>/task-list.md`
- If the feature or task list doesn't exist, inform the user and suggest using `/asdm-prd-planning` first

### 2. Load Feature Context
Load the necessary context files:
- Read task list: `.asdm/workspace/features/<feature-id>-<feature-name>/task-list.md`
- Read feature PRD: `.asdm/workspace/features/<feature-id>-<feature-name>/feature-prd.md`
- Load additional context files as needed based on task requirements

### 3. Present Available Tasks
Present the available tasks to the user:
- Display task ID, task name, and current status for all tasks in the task list
- Order tasks logically (e.g., by dependencies, by status, by task ID)
- Highlight tasks that are ready for execution (e.g., `TODO` status, no blocking dependencies)
- If user hasn't specified a task ID, prompt the user to select a task

### 4. Select Task for Execution
Determine which task to execute:
- If user specifies a task ID, select that task
- If user doesn't specify a task ID, prompt the user to select from available tasks
- Validate the selected task exists and is ready for execution
- Check task dependencies and ensure prerequisite tasks are completed

### 5. Check Task PRD Existence
Check if a task PRD exists for the selected task:
- Path: `.asdm/workspace/features/<feature-id>-<feature-name>/<task-id>-<task-name>-prd.md`
- If the task PRD exists, load it
- If the task PRD doesn't exist:
  - Inform the user that the task PRD is missing
  - Explain that task PRD is required for proper task execution
  - Prompt the user to use `/asdm-prd-breakdown` to generate the task PRD first
  - Offer to generate all missing task PRDs or only the selected task's PRD
  - Wait for user confirmation before proceeding
  - Stop the execution process until task PRDs are generated

### 6. Confirm Task Execution
Present the task details to the user and get confirmation:
- Show task ID and task name
- Display task description
- Show acceptance criteria
- Highlight any dependencies or risks
- Ask the user to confirm before proceeding with execution

### 7. Update Task Status to IN PROGRESS
Update the task list to mark the task as in progress:
- Path: `.asdm/workspace/features/<feature-id>-<feature-name>/task-list.md`
- Update task status from `TODO` to `IN PROGRESS`
- Save the updated task list

### 8. Execute the Task
Implement the task based on the task PRD:
- Follow the implementation approach specified in the task PRD
- Adhere to project coding standards and conventions
- Implement acceptance criteria
- Write necessary tests (if required by the task PRD)
- Use available tools to create, modify, or delete files as needed
- Ensure the implementation is complete and functional

**Progressive Validation During Implementation**:
- After making significant code changes, run quick validation checks:
  - For compilation errors: Run compiler (e.g., `mvn compile`, `npm run build`)
  - For syntax errors: Use language-specific validators
- This helps catch issues early before final validation
- Fix any issues immediately before proceeding

### 9. Validate Task Completion
**CRITICAL**: Validation must be performed by **executing** the validation commands, not just displaying them to the user.

#### 9.1 Extract Validation Steps from Task PRD
From the task PRD, identify and extract:
- Validation steps from Section 3.2 "Implementation Steps"
- Validation tools from Section 4.1 "Primary Criteria"
- Any test methods specified in the acceptance criteria

#### 9.2 Execute Validation Commands
**REQUIRED**: Execute each validation command using the terminal:
- **For compilation checks**: Run the compiler command (e.g., `mvn compile`, `npm run build`, `tsc`)
- **For test execution**: Run the test command (e.g., `mvn test`, `npm test`, `pytest`)
- **For code quality**: Run linters and formatters (e.g., `eslint`, `checkstyle`, `pylint`)
- **For type checking**: Run type checkers if applicable (e.g., `tsc --noEmit`, `mypy`)

#### 9.3 Verify Acceptance Criteria
After running validation commands:
- Review all acceptance criteria from the task PRD
- Confirm each criterion is met based on validation results
- Verify alignment with feature PRD requirements
- Check for any unintended side effects
- Ensure code quality and adherence to standards

#### 9.4 Handle Validation Failures
If any validation command fails:
- **DO NOT** mark the task as DONE
- Analyze the error output
- Fix the issues identified by the validation tools
- Re-run the validation commands
- Only proceed to Step 10 when all validations pass

**Important**: The task can only be marked as DONE if ALL validation commands execute successfully. This ensures quality and prevents shipping broken code.

### 10. Update Task Status to DONE or FAILED
Update the task list with the final status:
- Path: `.asdm/workspace/features/<feature-id>-<feature-name>/task-list.md`
- If successful: Update status to `DONE`
- If failed: Update status to `BLOCKED` or `TODO` (depending on the situation)
- Add comments or notes about the execution result
- Save the updated task list

**Check if All Tasks Are Completed**:
After updating a task to `DONE`, check if all tasks in the task list are now completed:
- If all tasks are marked as `DONE`:
  - Update the feature status in `.asdm/workspace/features/features-list.md` from `PLANNED` or `IN PROGRESS` to `COMPLETED`
  - Update the feature's status to `COMPLETED`
  - Update the feature's progress to `100%`
  - Save the updated features-list.md
- If some tasks remain incomplete: Skip this step and continue with next task execution

### 11. Present Execution Summary
Present a summary of the task execution:
- Show task ID, task name, and final status
- Describe what was accomplished
- List any files that were created or modified
- **Report validation results**:
  - List all validation commands that were executed
  - Show validation status (passed/failed) for each command
  - Include relevant output or error messages
  - Confirm all validations passed before marking as DONE
- Highlight any issues or warnings
- Suggest next steps (e.g., execute next task, review changes)

**Validation Results Format**:
```
Validation Results:
PASSED Compilation: mvn compile
PASSED Unit Tests: mvn test (15/15 tests)
PASSED Code Style: mvn checkstyle:check
PASSED Integration Tests: mvn verify
```
