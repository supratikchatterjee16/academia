# YAML Frontmatter Implementation Plan

**Plan ID**: PLAN-20261216-frontmatter

## Overview
This plan outlines the systematic approach to adding YAML frontmatter to all markdown files in the key folders of the academia repository.

## Repository Structure

### Key Folders (Scope of Work)
1. **business/** - Business topics including leadership, finance, marketing, operations, etc.
2. **decision_science/** - Statistics, probability, and decision-making frameworks
3. **systems/** - Systems concepts and methodologies
4. **sustainability/** - Economic, environmental, and social sustainability
5. **technology/** - Tech sectors including ICT, engineering, agriculture, statistics

### Excluded Folders
- `.parent/` - Parent repository sync directory
- `assets/` - Static assets
- `books/` - PDF books
- `exams/` - Exam preparation materials
- `humanities/` - Humanities content
- `others/` - Personal/miscellaneous content
- `research/` - Research projects
- `research_for_higher_ed/` - Higher education research
- `data_sources/` - Data source materials
- `.github/` - GitHub configuration
- `.git/` - Git metadata

## Current State Analysis

### File Statistics
- **Total markdown files in repository**: 642
- **Total markdown files in key folders**: ~341 (excluding .parent)
- **Files with existing YAML frontmatter**: 0 (none found)

### Frontmatter Format
Based on Vitepress documentation and common practices, the frontmatter format will be:

```yaml
---
title: "Page Title"
description: "Brief description of the page content"
---
```

## Implementation Strategy

### Phase 1: Analysis and Planning
**Status**: ✅ Complete

1. ✅ Identify all key folders
2. ✅ Count total markdown files
3. ✅ Review existing file formats
4. ✅ Understand repository structure and conventions

### Phase 2: File-by-File Processing
**Approach**: Process files in batches by folder to maintain organization and track progress.

#### Processing Order
1. **business/** (highest priority - largest folder)
   - business/index.md (main index)
   - business/leadership/ (subfolder with multiple pages)
   - business/finance/
   - business/marketing/
   - business/operations/
   - business/industries/
   - business/sales/
   - business/research_and_development/
   - business/technology/
   - business/capability/

2. **decision_science/**
   - decision_science/index.md
   - decision_science/distributions/
   - decision_science/basic_statiscal_models.md
   - decision_science/CLT.md

3. **systems/**
   - systems/index.md

4. **sustainability/**
   - sustainability/index.md
   - sustainability/economic/
   - sustainability/environmental/
   - sustainability/social/

5. **technology/**
   - technology/index.md
   - technology/information_and_communication_technologies/
   - technology/engineering, manufacturing & construction/
   - technology/statistics/
   - technology/agriculture, forestry, fisheries and veterinary/

### Phase 3: Implementation Steps

For each markdown file:

1. **Read file content** - Understand the topic and structure
2. **Extract key information**:
   - Main heading (H1) → title
   - First paragraph or summary → description
   - Subheadings and structure for context
3. **Generate frontmatter**:
   ```yaml
   ---
   title: "Extracted Title"
   description: "2-3 sentence description capturing the essence"
   ---
   ```
4. **Insert frontmatter** at the beginning of the file
5. **Validate** - Ensure YAML syntax is correct

### Phase 4: Quality Assurance

1. **Syntax validation** - Check all YAML frontmatter is valid
2. **Content verification** - Ensure titles and descriptions accurately reflect content
3. **Consistency check** - Verify uniform formatting across all files
4. **Test build** - Run `make deploy` to verify Vitepress builds successfully

## Frontmatter Generation Guidelines

### Title Extraction Rules
1. Use the H1 heading as the base title
2. For index files, use the folder name + " - Overview" or similar
3. For subfolder index files, use descriptive title based on content
4. Keep titles concise (under 60 characters when possible)

### Description Generation Rules
1. **Length**: 2-3 sentences, 100-200 characters
2. **Content**:
   - First sentence: What is this page about?
   - Second sentence: Key topics covered or main value proposition
   - Third sentence (optional): Target audience or use case
3. **Tone**: Professional, informative, consistent
4. **Keywords**: Include relevant terms for searchability

### Special Cases

#### Index Files (index.md)
```yaml
title: "Business - Overview"
description: "Comprehensive guide to business concepts, functions, and practices."
```

#### Single-Page Content
```yaml
title: "Decision Making"
description: "Types and classifications of decisions in organizational and personal contexts."
```

#### Multi-Page Sections
```yaml
title: "Modern Portfolio Theory"
description: "Foundational theory of asset allocation and risk management in finance."
```

## Implementation Tools

### Manual Approach (Recommended for Quality)
- Use VS Code to read and edit files
- Generate frontmatter based on content analysis
- Review and refine each file

### Semi-Automated Approach (Optional)
1. Create a Python script to extract H1 headings
2. Use NLP to generate descriptions from first paragraphs
3. Manual review and refinement of all generated frontmatter

## Progress Tracking

### Tracking Method
Create a progress file to track completion:

```markdown
# Frontmatter Implementation Progress

## Business Folder
- [ ] business/index.md
- [ ] business/leadership/index.md
- [ ] business/leadership/decision_making/index.md
- [ ] business/finance/index.md
- [ ] business/marketing/index.md
- [ ] business/operations/index.md
- [ ] business/industries/index.md
- [ ] business/sales/index.md
- [ ] business/research_and_development/index.md
- [ ] business/technology/index.md
- [ ] business/capability/index.md

## Decision Science Folder
- [ ] decision_science/index.md
- [ ] decision_science/distributions/index.md
- [ ] decision_science/basic_statiscal_models.md
- [ ] decision_science/CLT.md

## Systems Folder
- [ ] systems/index.md

## Sustainability Folder
- [ ] sustainability/index.md
- [ ] sustainability/economic/index.md
- [ ] sustainability/environmental/index.md
- [ ] sustainability/social/index.md

## Technology Folder
- [ ] technology/index.md
- [ ] technology/information_and_communication_technologies/index.md
- [ ] technology/engineering, manufacturing & construction/index.md
- [ ] technology/statistics/index.md
- [ ] technology/agriculture, forestry, fisheries and veterinary/index.md
```

## Risk Assessment

### Potential Issues
1. **Time-intensive**: Processing 300+ files manually will take significant time
2. **Consistency**: Maintaining uniform style across all files
3. **Accuracy**: Ensuring descriptions accurately reflect content
4. **Testing**: Verifying all changes work with Vitepress build

### Mitigation Strategies
1. **Batch processing**: Work on one folder at a time
2. **Style guide**: Create a frontmatter style guide for consistency
3. **Review process**: Peer review for quality assurance
4. **Incremental deployment**: Test each folder before moving to next

## Timeline Estimate

### Conservative Estimate (Manual Processing)
- **Analysis phase**: ✅ Complete
- **Business folder**: 2-3 days (50+ files)
- **Decision Science**: 1 day (4 files)
- **Systems**: 2-4 hours (1 file)
- **Sustainability**: 1 day (4 files)
- **Technology**: 1-2 days (5+ files)
- **QA and testing**: 1 day
- **Total**: 6-8 working days

### Optimized Estimate (With Semi-Automation)
- **Script development**: 4-6 hours
- **Batch processing**: 2-3 days
- **Review and refinement**: 2-3 days
- **QA and testing**: 1 day
- **Total**: 5-7 working days

## Success Criteria

1. ✅ All markdown files in key folders have valid YAML frontmatter
2. ✅ Titles accurately reflect page content
3. ✅ Descriptions are informative and consistent
4. ✅ Vitepress builds successfully without errors
5. ✅ No existing content is modified or lost
6. ✅ Frontmatter follows consistent formatting

## Next Steps

1. **Approve this plan** - Confirm the approach and timeline
2. **Create tracking file** - Set up progress tracking
3. **Start with business/** - Begin implementation with largest folder
4. **Document style guide** - Create frontmatter style examples
5. **Execute in batches** - Process folders sequentially
6. **Validate and deploy** - Test and commit changes

## Cleanup Instructions

After successful execution of this plan:

### Files to Archive
- Move this plan to `.github/plans/archive/PLAN-20261216-frontmatter.md`
- Move `Frontmatter_Tracking.md` to `.github/plans/archive/`
- Move `Frontmatter_Style_Guide.md` to `.github/plans/archive/` (if still needed)

### Cleanup Commands
```bash
# Archive completed plan
mv .github/plans/FRONTMATTER_IMPLEMENTATION_PLAN.md .github/plans/archive/
mv .github/plans/Frontmatter_Tracking.md .github/plans/archive/
mv .github/plans/Frontmatter_Style_Guide.md .github/plans/archive/

# Verify cleanup
git status

# Commit and deploy
make commit MSG="Cleanup after frontmatter implementation"
make deploy
```

### Verification Checklist
- [ ] All markdown files in key folders have YAML frontmatter
- [ ] No temporary tracking files remain in root directory
- [ ] No temporary style guide files remain in root directory
- [ ] Plan files are archived in `.github/plans/archive/`
- [ ] Vitepress builds successfully
- [ ] Changes are committed and deployed

---

**Created**: 2026-12-16
**Status**: Planning Phase
**Priority**: High
**Estimated Effort**: 6-8 working days (manual), 5-7 days (optimized)
