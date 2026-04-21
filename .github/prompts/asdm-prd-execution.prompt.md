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
   - Examples of additional context files:
     - `.asdm/contexts/standard-project-structure.md`
     - `.asdm/contexts/standard-coding-style.md`
     - `.asdm/contexts/data-models.md`
     - `.asdm/contexts/api.md`
     - `.asdm/contexts/architecture.md`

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
  - Use `run_in_terminal` to execute the command
  - Capture and analyze the output
  - Verify there are no compilation errors
- **For test execution**: Run the test command (e.g., `mvn test`, `npm test`, `pytest`)
  - Use `run_in_terminal` to execute the command
  - Verify all tests pass
  - Check test coverage if specified
- **For code quality**: Run linters and formatters (e.g., `eslint`, `checkstyle`, `pylint`)
  - Use `run_in_terminal` to execute the command
  - Verify no linting errors or warnings
  - Apply auto-fixes if applicable
- **For type checking**: Run type checkers if applicable (e.g., `tsc --noEmit`, `mypy`)
  - Use `run_in_terminal` to execute the command
  - Verify no type errors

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
  - Update the Last Updated timestamp to the current date
  - Update the Summary table to reflect the new status counts
  - Update the feature's Status column to `COMPLETED`
  - Update the feature's Progress to `100%`
  - Update the feature's Updated Date to the current date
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
✓ Compilation: mvn compile - PASSED
✓ Unit Tests: mvn test - PASSED (15/15 tests)
✓ Code Style: mvn checkstyle:check - PASSED
✓ Integration Tests: mvn verify - PASSED
```

## Execution Guidelines

### Task Execution Best Practices

#### 1. Follow Task PRD
- Strictly follow the task PRD's requirements and acceptance criteria
- Implement all specified features and functionality
- Do not deviate from the implementation approach without user approval
- If the task PRD is unclear, ask for clarification before proceeding

#### 2. Code Quality
- Adhere to project coding standards and conventions
- Write clean, readable, and maintainable code
- Include appropriate comments and documentation
- Follow language-specific best practices
- **Execute validation tools** to verify code quality (not just plan to run them)
- Address all issues reported by linters, formatters, and type checkers

#### 3. Testing
- Write unit tests as specified in the task PRD
- **Execute test suites** using the terminal to verify all tests pass
- Test acceptance criteria thoroughly
- Ensure edge cases are handled
- Verify no regressions in existing functionality
- **Capture and review test results** before marking task as complete

#### 4. Status Updates
- Update task list immediately when status changes
- Keep the user informed of progress
- Report any blockers or issues promptly
- Maintain accurate tracking of task progress

#### 5. Validation Execution (MANDATORY)
**Critical Requirement**: Validation must be performed by **executing commands**, not by describing what should be run.

- **Extract validation commands** from the task PRD
- **Execute each validation command** using `run_in_terminal`
- **Analyze results**:
  - Check exit codes (0 = success, non-zero = failure)
  - Review error messages and warnings
  - Verify all tests pass
  - Ensure no compilation or linting errors
- **Fix issues before completion**:
  - If validation fails, fix the issues
  - Re-run validation commands after fixes
  - Do not mark task as DONE until all validations pass

**Never skip this step**: Validation execution is mandatory for all code-related tasks.

## Continuous Execution Mode

### Execute All Tasks
For executing all tasks in a feature:
- Present all tasks in execution order
- Explain the execution plan and dependencies
- Get user confirmation to proceed
- Execute tasks sequentially
- **After each task implementation**:
  - Execute all validation commands specified in task PRD
  - Verify all validations pass
  - Only mark task as DONE if validations succeed
  - If validation fails, stop and fix issues
  - **After marking a task as DONE**:
    - Check if all tasks in the feature are now DONE
    - If yes: Update feature status to `COMPLETED` in `features-list.md`
    - If no: Continue with next task
- After each task completion, present summary with validation results
- Ask to continue to next task
- Stop if a task fails validation or is blocked
- **When all tasks are complete**: Feature status will be automatically updated to `COMPLETED` in `features-list.md`

## Error Handling

### Common Scenarios and Solutions

#### Feature Not Found
- **Error**: Feature directory or task list doesn't exist
- **Solution**: Inform the user and suggest using `/asdm-prd-planning` to create the feature first

#### Task Not Found
- **Error**: Specified task ID doesn't exist in the task list
- **Solution**: Present available tasks and ask user to select a valid task

#### Task Already Completed
- **Error**: Task is already marked as `DONE`
- **Solution**: Inform the user and ask if they want to re-execute the task or select a different task

#### Task Blocked
- **Error**: Task is marked as `BLOCKED`
- **Solution**: Identify blocking issues, resolve them, or ask user for direction

#### Execution Failed
- **Error**: Task execution encountered errors or issues
- **Solution**: Update status to `BLOCKED` with explanation, identify root cause, suggest solutions, and ask user for direction

#### Validation Failed
- **Error**: Validation commands failed (compilation errors, test failures, linting errors, etc.)
- **Solution**:
  - Do not mark task as DONE
  - Analyze the error output from validation commands
  - Fix the issues reported by the validation tools
  - Re-run the validation commands
  - Only mark as DONE when all validations pass
  - If unable to fix, mark as BLOCKED with detailed explanation

#### Task PRD Missing
- **Error**: Task PRD doesn't exist for the selected task
- **Solution**: Prompt user to use `/asdm-prd-breakdown` to generate the task PRD first
  - Explain that task PRD is required for proper execution
  - Offer to generate all missing task PRDs or only the selected task's PRD
  - Wait for user to complete task breakdown before proceeding with execution

## Integration with Other Actions

### asdm-prd-planning
- Use `/asdm-prd-planning` to create new features and task plans
- Ensure feature and task list exist before attempting execution

### asdm-prd-breakdown
- Use `/asdm-prd-breakdown` to generate task PRDs for all tasks before execution
- Task PRDs must exist before task execution can proceed
- If task PRD is missing during execution, user will be prompted to use `/asdm-prd-breakdown` first

### Context Builder
- Reference project context from `.asdm/contexts/`
- Ensure task execution aligns with project standards and architecture
- Use context files for implementation guidance
