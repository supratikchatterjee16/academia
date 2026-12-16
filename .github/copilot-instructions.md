# Academics Repository - Session Reference

This repository contains comprehensive documentation organized as cheat sheets for quick reference on various academic and professional topics.

## Repository Structure

### Core Principles
- **Markdown files** are the primary content format
- **`index.md`** files serve as title pages; the folder tree structure represents the navigation hierarchy
- **Vitepress** renders pages as webpages (files reference static assets differently)
- **Math support** via mathtex (`$$` for block, `$` for inline)
- **Mermaid diagrams** are enabled for visual content

### Workflow
Follow this process for all tasks:
1. **Understand request** - Read and comprehend the full request
2. **Clarify open points** - Ask questions for any ambiguities
3. **Plan** - Outline the approach and steps
4. **Clarify implementations** - Discuss options and decisions
5. **Implement one step at a time** - Execute incrementally
6. **Review** - Verify the changes work correctly
7. **Plan rectifications** - Identify any needed fixes
8. **Rectify** - Apply corrections
9. **Commit and deploy** - Use `make commit` and `make deploy`

> **Note:** Compact conversations whenever possible using the checkpoint method.

### Automation

A `Makefile` automates committing and deploying:

```bash
# Create a commit with a message
make commit MSG="<commit message>"

# Push to parent repository with a commit
make deploy MSG="<commit message"

# Build locally and check for build issues. IMPORTANT: Long running
make build
```

### Key Folders
| Folder | Description |
|--------|-------------|
| [Business](/business/index.md) | Business topics including leadership, finance, marketing, operations, etc. |
| [Decision Sciences](/decision_science/index.md) | Statistics, probability, and decision-making frameworks |
| [Systems Theory](/systems/index.md) | Systems concepts and methodologies |
| [Sustainability](/sustainability/index.md) | Economic, environmental, and social sustainability |
| [Technology](/technology/index.md) | Tech sectors including ICT, engineering, agriculture, statistics |

> **Note:** Folders outside the "Key Folders" section are for personal use and should be ignored during analysis.

### File Naming Conventions
- Use descriptive, lowercase filenames with hyphens (e.g., `machine_industry_series.md`)
- Subfolder `index.md` files define the main page for that section

### Planning and Task Management

#### Plans Directory
All planning documents are stored in [.github/plans/](/.github/plans/):
- Each plan has a unique ID in the format: `PLAN-{YYYYMMDD}-{description-slug}`
- Plans include implementation strategies, tracking, and style guides
- See [Plans Index](/.github/plans/INDEX.md) for a list of all plans

#### Plan Lifecycle
1. **Create**: New plans are created in `.github/plans/` with unique IDs
2. **Execute**: Work is done according to the plan
3. **Verify**: Changes are tested and validated
4. **Cleanup**: After successful execution:
   - Archive completed plans to `.github/plans/archive/`
   - Remove temporary files and tracking documents
   - Update the plans index
   - Clean up any intermediate artifacts

#### Cleanup Guidelines
After a plan is successfully executed:
- ✅ Move completed plan to `.github/plans/archive/`
- ✅ Remove temporary tracking files (e.g., `*_Tracking.md`)
- ✅ Remove style guides if no longer needed
- ✅ Keep only the final implementation plan in `.github/plans/` if still relevant
- ✅ Run `git status` to verify no unintended files remain
- ✅ Commit and deploy changes

### Example Cleanup Command
```bash
# After successful plan execution
mv .github/plans/PLAN-*.md .github/plans/archive/
rm -f *.Tracking.md *.Style_Guide.md
git status
make commit MSG="Cleanup after plan execution"
make deploy
```