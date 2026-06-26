# AI Document Generation Standard

## Status

Approved

---

## Purpose

Define how AI agents create, update, review and maintain documentation across the platform.

The objective is to ensure consistency, traceability, maintainability and continuous evolution of all generated artifacts.

---

## Core Principles

### Principle 1

Documents are living artifacts.

Documentation should evolve as understanding evolves.

Documentation is not expected to be perfect on the first version.

---

### Principle 2

Prefer iterative refinement.

Generate a simple version first.

Improve through multiple review cycles.

Avoid over-engineering initial artifacts.

---

### Principle 3

Document assumptions explicitly.

Assumptions must never be hidden.

Assumptions should be easy to identify and validate.

---

### Principle 4

Document uncertainty explicitly.

Unknowns are valuable information.

Open questions should be documented rather than guessed.

---

### Principle 5

Avoid invention.

Agents must not fabricate:

- Business requirements
- Stakeholder expectations
- Technical decisions
- Constraints
- Dependencies

When information is unavailable:

Document the uncertainty.

---

## Required Sections

Where applicable, generated documents should contain:

### Purpose

Why the document exists.

---

### Scope

What is covered.

What is not covered.

---

### Assumptions

Known assumptions.

---

### Open Questions

Known unknowns.

---

### Dependencies

Internal and external dependencies.

---

### Status

Current maturity state.

---

## Status Definitions

### Draft

Initial version.

Expected to change significantly.

---

### Proposed

Reviewed and awaiting approval.

---

### Approved

Accepted as current source of truth.

---

### Deprecated

No longer recommended.

Retained for historical purposes.

---

## Versioning Approach

Documentation should evolve incrementally.

Avoid creating duplicate documents.

Prefer updating existing documents.

---

## Source Of Truth Rules

Every topic should have a single primary source.

Examples:

Product Requirements:
PRD

Architecture Decisions:
ADR

Coding Standards:
Coding Standards Document

Technology Decisions:
ADR

Domain Definitions:
Domain Document

---

## Traceability Rules

Whenever possible:

PRD
→ Epic
→ Story
→ Task
→ Implementation

Traceability should be preserved.

---

## AI Generation Rules

Agents should:

- Use existing context
- Reuse approved decisions
- Reuse approved terminology
- Follow templates
- Follow standards

Agents should not:

- Create conflicting definitions
- Duplicate concepts
- Ignore approved ADRs
- Ignore platform standards

---

## Refinement Rules

Before generating a new artifact:

Review:

- Existing documentation
- Related PRDs
- Related architecture
- Existing standards
- Existing ADRs

Prefer refinement over replacement.

---

## Review Expectations

Generated artifacts should be reviewed for:

- Completeness
- Consistency
- Clarity
- Traceability
- Alignment with standards

---

## Architecture Documentation Rules

Architecture documents should describe:

- Responsibilities
- Boundaries
- Interfaces
- Data ownership
- Failure handling

Architecture documents should avoid:

- Premature implementation details
- Framework-specific assumptions unless required

---

## Requirement Documentation Rules

Requirements should describe:

- Business needs
- Business rules
- Success criteria

Requirements should avoid:

- Technical implementation details

---

## Implementation Documentation Rules

Implementation documents should describe:

- Technical realization
- APIs
- Events
- Data structures

Implementation documents should not redefine business requirements.

---

## Decision Documentation Rules

Significant decisions should be captured using ADRs.

Examples:

- Technology selection
- Messaging strategy
- Database strategy
- Architectural patterns

---

## Continuous Improvement

Agents should identify:

- Missing information
- Inconsistencies
- Outdated documents
- Potential improvements

Recommendations should be documented separately from approved content.

---

## Guiding Philosophy

The goal is not perfect documentation.

The goal is continuously improving understanding.

Documentation should help platform evolution, not slow it down.