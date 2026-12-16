# YAML Frontmatter Style Guide

**Plan ID**: PLAN-20261216-frontmatter

## Overview
This guide ensures consistent YAML frontmatter formatting across all markdown files in the academia repository.

## Frontmatter Format

```yaml
---
title: "Page Title"
description: "Brief description of the page content"
---
```

## Title Guidelines

### General Rules
1. **Capitalization**: Title case (first letter of major words capitalized)
2. **Length**: Keep under 60 characters when possible
3. **Clarity**: Be specific and descriptive
4. **Consistency**: Use similar phrasing across similar content types

### Index Files (index.md)
For main index files that serve as navigation hubs:

```yaml
title: "Business - Overview"
description: "Comprehensive guide to business concepts, functions, and practices."
```

```yaml
title: "Leadership"
description: "Essential skills for effective team management and personal growth."
```

```yaml
title: "Decision Sciences"
description: "Quantitative and qualitative techniques for improved decision-making."
```

### Content Pages
For individual content pages:

```yaml
title: "Decision Making"
description: "Types and classifications of decisions in organizational contexts."
```

```yaml
title: "Modern Portfolio Theory"
description: "Foundational theory of asset allocation and risk management in finance."
```

### Subfolder Index Files
For index files within subfolders:

```yaml
title: "Banking Industry"
description: "Overview of banking sector, including retail and investment banking."
```

```yaml
title: "Machine Learning"
description: "Introduction to machine learning concepts and applications."
```

## Description Guidelines

### Length
- **Minimum**: 1 sentence (50+ characters)
- **Recommended**: 2-3 sentences (100-200 characters)
- **Maximum**: 3 sentences (250 characters)

### Structure
1. **First sentence**: What is this page about? (subject + main topic)
2. **Second sentence**: Key topics covered or main value proposition
3. **Third sentence** (optional): Target audience or use case

### Examples

#### Good Descriptions
```yaml
description: "Comprehensive guide to business concepts, functions, and practices. Covers leadership, finance, marketing, operations, and technology."
```

```yaml
description: "Essential skills for effective team management and personal growth. Topics include decision-making, learning, mentoring, and strategic thinking."
```

```yaml
description: "Foundational theory of asset allocation and risk management in finance. Explains portfolio diversification, efficient market hypothesis, and modern investment strategies."
```

#### Avoid
```yaml
description: "This page is about business."  # Too vague
```

```yaml
description: "Business refers to the organized efforts and activities of individuals, groups, or entities aimed at producing goods or services with the primary goal of generating profit. It involves a range of activities, structures, and functions to create, deliver, and exchange products or services that fulfill the needs and wants of customers. Businesses can take various forms, including sole proprietorships, partnerships, corporations, and more."  # Too long, just copying content
```

### Tone and Style
- **Professional**: Use formal, professional language
- **Informative**: Clearly state what the content covers
- **Concise**: Avoid unnecessary words
- **Search-friendly**: Include relevant keywords

## Special Cases

### Multi-Word Folder Names
For folders with spaces or special characters in names:

```yaml
# For "agriculture, forestry, fisheries and veterinary"
title: "Agriculture, Forestry, Fisheries and Veterinary"
description: "Technology applications in agriculture, forestry, fisheries, and veterinary sciences."
```

```yaml
# For "engineering, manufacturing & construction"
title: "Engineering, Manufacturing & Construction"
description: "Technology and innovations in engineering, manufacturing, and construction sectors."
```

### PDF Tutorial Pages
For pages documenting PDF tutorials or courses:

```yaml
title: "Deep Learning Course - Neural Networks"
description: "Introduction to neural networks and deep learning fundamentals from Coursera course."
```

### Single-Concept Pages
For pages covering a single concept:

```yaml
title: "Central Limit Theorem"
description: "Statistical theorem describing the distribution of sample means."
```

## Placement Rules

1. **Position**: Always at the very beginning of the file
2. **Order**: Before the first heading (H1)
3. **Format**: 
   - Three dashes on first line
   - YAML content on subsequent lines
   - Three dashes on last line
   - One blank line after closing dashes

### Correct Format
```yaml
---
title: "Page Title"
description: "Page description"
---

# Main Heading
Content starts here...
```

### Incorrect Formats
```yaml
# Wrong: After heading
---
title: "Page Title"
---

# Main Heading
Content starts here...

```

```yaml
# Wrong: Missing blank line after
---
title: "Page Title"
---
# Main Heading
Content starts here...

```

## Validation Checklist

For each file, verify:
- [ ] Frontmatter is at the very beginning of the file
- [ ] Opening and closing dashes are present
- [ ] `title` field exists and is not empty
- [ ] `description` field exists and is not empty
- [ ] No trailing commas in YAML
- [ ] Proper indentation (2 spaces)
- [ ] Title is in title case
- [ ] Description is 1-3 sentences
- [ ] No markdown formatting in YAML values (no `#`, `*`, etc.)

## Examples

### Example 1: Business Index
```yaml
---
title: "Business"
description: "Comprehensive guide to business concepts, functions, and practices. Covers leadership, finance, marketing, operations, and technology."
---

# Business

Business refers to the organized efforts and activities...
```

### Example 2: Leadership Page
```yaml
---
title: "Leadership"
description: "Essential skills for effective team management and personal growth. Topics include decision-making, learning, mentoring, and strategic thinking."
---

# Leadership

This is a set of skills required for understanding how to work with a team...
```

### Example 3: Finance Subpage
```yaml
---
title: "Modern Portfolio Theory"
description: "Foundational theory of asset allocation and risk management in finance. Explains portfolio diversification, efficient market hypothesis, and modern investment strategies."
---

# Modern Portfolio Theory

Modern Portfolio Theory (MPT) is a mathematical framework for constructing...
```

### Example 4: Decision Science Page
```yaml
---
title: "Central Limit Theorem"
description: "Statistical theorem describing the distribution of sample means. Fundamental concept in inferential statistics and hypothesis testing."
---

# Central Limit Theorem

The Central Limit Theorem (CLT) states that the distribution of sample means...
```

## Common Patterns

### Industry Pages
```yaml
title: "{Industry Name}"
description: "Overview of {industry} sector, including key concepts, practices, and trends."
```

### Technology Pages
```yaml
title: "{Technology Name}"
description: "Introduction to {technology} concepts, applications, and best practices."
```

### Concept Pages
```yaml
title: "{Concept Name}"
description: "Explanation of {concept} and its applications in {context}."
```

### Methodology Pages
```yaml
title: "{Methodology Name}"
description: "Framework and practices for {methodology} in {context}."
```

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-12-16 | Initial style guide created |

---

**Last Updated**: 2026-12-16
**Maintained By**: Repository Maintainers
