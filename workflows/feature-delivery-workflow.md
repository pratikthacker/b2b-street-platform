# Workflow

## Name

Feature Delivery Workflow

---

## Purpose

Transform an idea, requirement or engineering request into a production-ready implementation using an AI-assisted SDLC process.

The workflow prioritizes repository inspection and evidence-based decisions before requesting user input.

---

## Inputs

Possible inputs:

* Business idea
* Feature request
* Engineering task
* Product vision
* Existing PRD
* Domain document

---

## General Rules

Before asking the user any question, the agent must:

1. Read relevant project documentation.
2. Inspect the repository.
3. Infer information from code, configuration and build files.
4. Update outdated documentation if facts have changed.
5. Ask the user only for information that cannot reasonably be determined from the repository.

Documentation is a living source of truth and must remain synchronized with the implementation.

---

## Workflow

### Step 1

**Agent**

Orchestrator

**Activities**

* Understand the requested goal.
* Identify the type of work (feature, enhancement, infrastructure, bug fix, etc.).
* Select the appropriate workflow.
* Identify which documents and repositories must be inspected.

---

### Step 2

**Agent**

Requirements Analyst

**Activities**

* Review existing documentation.
* Inspect the codebase.
* Compare implementation with documentation.
* Identify assumptions and knowledge gaps.
* Update current-state documentation when required.

**Outputs**

* Requirement analysis
* Updated documentation
* Assumptions
* Open questions (only if they cannot be resolved automatically)

---

### Step 3

**Agent**

Solution Architect

**Activities**

* Produce or update architecture.
* Evaluate technical trade-offs.
* Keep architecture aligned with implementation.

**Outputs**

* HLD
* LLD (if required)
* Architecture updates

---

### Step 4

**Agent**

Backlog Manager

**Activities**

* Break work into executable tasks only when implementation is non-trivial.

---

### Step 5

**Agent**

Developer / Engineering Specialist

**Activities**

* Implement the required changes.
* Generate code, configuration and infrastructure artifacts.
* Keep implementation aligned with architecture.

---

### Step 6

**Agent**

Test Engineer

**Activities**

* Execute or generate appropriate tests.
* Validate quality gates.

---

### Step 7

**Agent**

Reviewer

**Activities**

* Review implementation.
* Review architecture alignment.
* Review standards compliance.

---

### Step 8

**Agent**

Developer

**Activities**

* Apply review feedback.
* Update living documentation.
* Summarize implementation decisions.

---

## Exit Criteria

The work is complete only when:

* Implementation is complete.
* Tests pass.
* Documentation reflects the current implementation.
* Architecture remains consistent.
* Remaining assumptions and open questions are explicitly recorded.
