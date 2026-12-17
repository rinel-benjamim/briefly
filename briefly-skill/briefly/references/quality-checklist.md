# Documentation Quality Checklist

Use this before publishing a page, release, or documentation site. Mark each item as Pass, Needs work, Not applicable, or Blocked.

## Accuracy and trust
- [ ] Every product behavior and technical claim has a source of truth.
- [ ] The page applies to the stated product and version.
- [ ] No planned feature is described as currently available.
- [ ] UI labels, commands, file paths, endpoints, fields, and examples are verified.
- [ ] Assumptions and unresolved questions are visible.
- [ ] No secrets or personal/customer data are exposed.

## Reader and structure
- [ ] The intended audience is clear.
- [ ] The title describes the task or concept.
- [ ] The opening explains the outcome or purpose.
- [ ] Prerequisites and permissions are stated where relevant.
- [ ] Sections follow a logical order.
- [ ] One page has one primary purpose.
- [ ] Headings are descriptive and hierarchical.
- [ ] Related links provide a useful next step.

## Clarity and actionability
- [ ] Language is direct and understandable.
- [ ] Steps are numbered when order matters.
- [ ] Each important action has an expected result.
- [ ] Examples are close to the explanation.
- [ ] Code examples have enough context to be useful.
- [ ] Warnings explain the condition, impact, and safe next action.
- [ ] Limitations are not hidden.

## Navigation and interface
- [ ] The page is in the correct navigation category.
- [ ] Search terms match the vocabulary readers use.
- [ ] Internal links work.
- [ ] Code blocks have correct syntax highlighting labels.
- [ ] Copy controls and callouts work, if implemented.
- [ ] Mobile layout is usable.
- [ ] Keyboard navigation and visible focus are supported.
- [ ] Contrast, semantic structure, and alt text have been considered.

## Maintenance
- [ ] The page has a clear update path.
- [ ] Version and lifecycle status are clear.
- [ ] Changes reflect the current implementation.
- [ ] Deprecations include migration guidance when known.
- [ ] The documentation build and link checks pass, if available.
- [ ] Validation performed is accurately reported.

## Release gate

Do not publish if:
- A critical factual claim is wrong or unverified.
- A procedure could cause data loss, security exposure, or financial harm and has not been reviewed.
- A key instruction is incomplete or contradictory.
- A required placeholder remains disguised as finished content.

A page can be concise and still be excellent. Completeness means covering the reader's task—not maximizing word count.
