# Documentation Page Templates

Use the template that matches the reader's goal. Remove sections that do not apply; never fill a section with invented information.

## 1. Guide / task

```markdown
---
title: "Task-oriented title"
description: "What the reader will accomplish."
---

# Task-oriented title

One or two sentences describing the outcome.

## Before you begin

- Verified prerequisite.
- Required role, access, version, or configuration.

## Steps

### 1. First action

Explain where to go and what to do.

[Add an authentic screenshot when useful.]

**Expected result:** Describe the visible or functional result.

### 2. Next action

Continue one action per step.

## Verify the result

Explain how the reader confirms success.

## Troubleshooting

### Problem or symptom

- **Possible cause:** Include only if verified.
- **Resolution:** Give a safe, specific action.

## Related guides

- [Related page](relative-link)
```

## 2. Concept

```markdown
---
title: "Concept name"
description: "What this concept explains."
---

# Concept name

Define the concept and why it matters.

## How it works

Explain the mechanism at the level appropriate for the audience.

## Important terminology

Define terms that may be unfamiliar.

## When to use it

Describe relevant use cases and boundaries.

## Limitations and related concepts

State verified constraints and link to related material.
```

## 3. Tutorial / learning path

```markdown
---
title: "Build or accomplish something"
description: "What the reader will learn by completing this tutorial."
---

# Build or accomplish something

Describe the final outcome.

## What you will learn

- Learning objective.
- Learning objective.

## Prerequisites

List versions, tools, access, and assumed knowledge.

## Step 1 — ...

Explain, show the code or action, and describe the expected result.

## Step 2 — ...

Continue in small, verifiable increments.

## Final result

Show how to verify the completed outcome.

## Next steps

Link to the next concept or advanced guide.
```

## 4. API endpoint reference

```markdown
# Operation name

Short description of what this operation does.

| Attribute | Value |
|---|---|
| Method | Verified HTTP method |
| Endpoint | Verified path |
| Authentication | Verified requirement |

## Permissions

Document verified authorization requirements.

## Parameters

List path, query, and header parameters with type, required status, constraints, and meaning.

## Request body

Show the verified schema and a minimal valid example.

## Responses

Show successful response schema and example.

## Errors

List verified status codes, error identifiers, and resolution guidance.

## Notes

Document pagination, idempotency, limits, or other behavior only when verified.
```

## 5. Troubleshooting

```markdown
# Resolve: specific symptom

Describe what the reader observes and where.

## Check these conditions

1. Safe diagnostic check.
2. Safe diagnostic check.

## Resolution

Give the verified resolution steps.

## If the issue continues

Explain what information to collect and how to contact support. Do not request passwords, secret keys, or unnecessary personal data.

## Related articles

- [Related guide](relative-link)
```

## 6. Release note

```markdown
# Release title

**Release date:** YYYY-MM-DD  
**Applies to:** Product/version

## Highlights

Summarize the most relevant changes.

## Added

New capabilities that are actually available.

## Changed

Behavior or interface changes.

## Fixed

Resolved issues.

## Deprecated or removed

State impact, replacement, and migration path where known.

## Required action

Clearly state whether users or developers need to do anything.
```

## 7. README / project overview

```markdown
# Project name

One-paragraph explanation of what it does and who it is for.

## Features

Only verified capabilities.

## Requirements

Supported runtime and dependencies.

## Installation

Minimal reproducible setup.

## Configuration

Document environment variable names and safe example values. Never include secrets.

## Usage

Show a minimal working example.

## Testing

Verified test commands.

## Documentation

Link to the full documentation.

## Contributing

Explain the contribution workflow if the project accepts contributions.

## License

State the actual license.
```
