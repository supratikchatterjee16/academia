# Plans Index

This directory contains structured plans for repository tasks and initiatives. Each plan is identified by a unique ID and follows a standardized format.

## Plan IDs

Plans are identified using the format: `PLAN-{YYYYMMDD}-{description-slug}`

- **PLAN-20261216-frontmatter**: YAML Frontmatter Implementation for Markdown Files

## Active Plans

| ID | Title | Status | Created |
|----|-------|--------|---------|
| [PLAN-20261216-frontmatter](./FRONTMATTER_IMPLEMENTATION_PLAN.md) | YAML Frontmatter Implementation | 🟡 In Progress | 2026-12-16 |

## Completed Plans

| ID | Title | Status | Completed |
|----|-------|--------|-----------|
| - | - | - | - |

## Plan Lifecycle

### Creating a New Plan
1. Create a new markdown file in this directory
2. Use the ID format: `PLAN-{YYYYMMDD}-{description-slug}`
3. Include all necessary documentation, tracking, and style guides
4. Link the plan from relevant documentation

### Plan Statuses
- 🟡 **In Progress**: Actively being worked on
- 🟢 **Completed**: Successfully executed and verified
- 🔴 **Blocked**: Waiting on dependencies or issues
- ⚪ **Archived**: Completed but no longer relevant

### Cleanup Process
After a plan is marked as **Completed**:
1. Verify all tasks are successfully executed
2. Update the plan file with completion notes
3. Archive the plan file (move to `.github/plans/archive/`)
4. Update the plans index
5. Clean up any temporary files or artifacts created during execution

## Plan Structure

Each plan should include:
- **Overview**: Purpose and scope
- **Implementation Strategy**: Step-by-step approach
- **Tracking**: Progress monitoring
- **Style Guide**: Consistency guidelines (if applicable)
- **Cleanup Instructions**: Post-execution steps

---

**Last Updated**: 2026-12-16
