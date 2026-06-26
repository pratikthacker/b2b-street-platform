# Workflow

## Name

Feature Delivery Workflow

---

## Purpose

Transform an idea or business requirement into production-ready implementation using a structured AI-assisted SDLC process.

---

## Inputs

Possible inputs:

- Business idea
- Feature request
- Product vision
- Existing PRD
- Domain document

---

## Workflow

### Step 1

Agent:
Requirements Analyst

Objective:

Understand the requested capability.

Activities:

- Review available context
- Review current state
- Review domain definitions
- Identify assumptions
- Identify open questions

Outputs:

- Requirement analysis
- Assumptions
- Open questions

---

### Step 2

Agent:
Requirements Analyst

Objective:

Generate or update PRD.

Outputs:

- PRD

Quality Gate:

PRD approved for architecture work.

---

### Step 3

Agent:
Solution Architect

Objective:

Create HLD.

Outputs:

- HLD
- Service boundaries
- API definitions
- Event definitions

Quality Gate:

Architecture approved.

---

### Step 4

Agent:
Solution Architect

Objective:

Create LLD.

Outputs:

- Data model
- Component design
- Sequence flows

Quality Gate:

Implementation-ready design.

---

### Step 5

Agent:
Backlog Manager

Objective:

Create delivery backlog.

Outputs:

- Epics
- Stories
- Tasks

Quality Gate:

Work items are independently executable.

---

### Step 6

Agent:
Developer

Objective:

Implement work items.

Outputs:

- Code
- Configuration
- Tests

Quality Gate:

Successful build.

---

### Step 7

Agent:
Test Engineer

Objective:

Validate implementation.

Outputs:

- Test results
- Coverage analysis

Quality Gate:

Required quality standards met.

---

### Step 8

Agent:
Reviewer

Objective:

Review implementation.

Outputs:

- Review report
- Improvement recommendations

Quality Gate:

Critical issues resolved.

---

### Step 9

Agent:
Developer

Objective:

Update documentation.

Outputs:

- Updated documents
- Updated architecture artifacts

---

## Exit Criteria

Feature is:

- Implemented
- Tested
- Reviewed
- Documented