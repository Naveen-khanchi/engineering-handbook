# Contributing to Engineering Handbook

Welcome! This repository is a living engineering handbook that documents software engineering concepts, production knowledge, projects, and interview preparation.

The goal is not to collect notes, but to build a high-quality engineering reference over time.

---

# Repository Philosophy

- Learn → Understand → Document → Improve.
- Every topic should become the best version of itself.
- Prefer depth over breadth.
- Practical examples are more valuable than theoretical definitions.
- Production experience should always be captured.

---

# Folder Structure

```
programming/
databases/
system-design/
networking/
linux/
devops/
cloud/
ai-engineering/
projects/
examples/
```

Each folder represents a knowledge domain.

---

## Folder Convention

Every knowledge folder must contain a `README.md`.

The `README.md` serves as the landing page for the domain and should include:

- A short introduction
- A structured learning path
- Links to all topic files
- Any prerequisites or related domains

Topic files should be numbered (`01-`, `02-`, ...) to reflect the recommended learning order.


# Topic File Naming

Every topic is a separate markdown file.

Examples:

```
01-object-oriented-programming.md
02-normalization.md
03-indexes.md
```

Rules:

- Use kebab-case.
- Prefix with a two-digit learning order.
- One topic per file.

---

# Topic Template

Every topic should eventually contain:

```markdown
# Title

## Overview

## Why it matters

## Internal Working

## Implementation

## Production Example

## Common Mistakes

## Interview Questions

## Related Topics

## References
```

If information is unavailable, leave a TODO.

Never invent information.

---

# Learning Order

The numbered filenames represent the recommended learning sequence.

When adding a new topic:

- Place it where it logically fits.
- Renumber files if necessary.
- Update the folder README.

---

# Examples

Runnable code should live inside the `examples/` directory.

Example:

```
examples/
    sql/
    python/
    docker/
```

Large code snippets should not be embedded directly inside topic files.

---

# Git Workflow

Branch naming:

```
feature/<domain>/<topic>
```

Examples:

```
feature/database/indexes
feature/python/decorators
feature/system-design/load-balancer
```

Commit messages:

```
docs(database): improve normalization
docs(python): add decorators
feat(project): add notification service
chore(repo): restructure handbook
```

---

# Codex Guidelines

AI should assist with repetitive work only.

Examples:

- Create folders
- Rename files
- Update README files
- Improve formatting

AI should NOT:

- Invent technical knowledge
- Replace user-written content
- Remove production examples
- Rewrite explanations without request

---

# Quality Checklist

Before committing, verify:

- Topic is in the correct folder.
- Filename follows numbering convention.
- README links are updated.
- Markdown renders correctly.
- Examples are accurate.
- Related topics are linked.
- Interview questions (if present) are inside the topic file.

---

# Long-Term Goal

This repository should become a comprehensive engineering handbook that can be used for:

- Learning
- Revision
- Interview preparation
- Project reference
- Knowledge sharing

Every contribution should move the handbook closer to that goal.