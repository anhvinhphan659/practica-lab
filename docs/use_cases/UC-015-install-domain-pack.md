# Use Case: Install Domain Pack

## Overview

**Use Case ID:** UC-015  
**Use Case Name:** Install Domain Pack  
**Primary Actor:** Learner  
**Goal:** Attach a domain pack to a domain, so that the domain gains the rules the domain pack encodes and exercise generators whose exercises the rule engine grades.  
**Trigger:** The learner wants to add a domain pack to a domain  
**Status:** Draft  

**Requirements:** [FR-032, NFR-020, C-009](../requirements.md)

## Preconditions

- The domain exists and is active (UC-001).

## Main Success Scenario

1. The learner opens a domain and chooses to install a domain pack.
2. The system shows the domain packs available on the machine running the system, each with its name, version, and description.
3. The learner selects a domain pack.
4. The system checks the domain pack (BR-001, BR-002).
5. The system shows the rules and the exercise generators the domain pack brings.
6. The learner confirms the installation.
7. The system attaches the domain pack to the domain and adds its rules as accepted rules (BR-003).
8. The system adds a request to propose topics to the generation queue and shows the domain with its installed domain pack.

## Alternative Flows

### A1: No Domain Pack Available

**Trigger:** No domain pack is available on the machine running the system (step 2)  
**Flow:**

1. The system states that no domain pack is available.
2. Use case ends.

### A2: Domain Pack Not Usable

**Trigger:** The domain pack does not fit this version of the system or is incomplete (step 4)  
**Flow:**

1. The system names the reason.
2. Use case ends.

### A3: Newer Version of the Installed Domain Pack

**Trigger:** The domain already has this domain pack in an older version (step 4)  
**Flow:**

1. The system shows which rules and exercise generators the new version adds, changes, and removes.
2. Use case continues at step 6, and in step 7 the new version replaces the old one (BR-005).

### A4: Other Domain Pack Installed

**Trigger:** The domain already has a different domain pack (step 4)  
**Flow:**

1. The system states that a domain holds only one domain pack (BR-002).
2. Use case ends.

### A5: Learner Cancels

**Trigger:** The learner does not confirm the installation (step 6)  
**Flow:**

1. Use case ends.

## Postconditions

### Success Postconditions

- The domain has the domain pack, and every rule of the domain pack is an accepted rule of the domain.
- A request to propose topics waits in the generation queue.
- Every topic that holds all rules of an exercise generator offers that exercise generator.

### Failure Postconditions

- The domain keeps its previous domain pack, rules, topics, and lessons; no rule of the domain pack is added partially.

## Business Rules

### BR-001: Usable Domain Pack

A domain pack names the version of the system it works with, its rules, and its exercise generators; it is installed only when it fits the running version and names all three.

### BR-002: One Domain Pack per Domain

A domain has at most one domain pack.

### BR-003: Domain Pack Rules

The rules of a domain pack become accepted rules of the domain without review. Each carries the source the domain pack names as its citation, and none can be edited or rejected by the learner (UC-003 BR-005). They belong to no topic until topics are proposed or organized (UC-004).

### BR-004: Exercise Generator Availability

A topic offers an exercise generator when it holds every rule the exercise generator practices.

### BR-005: Domain Pack Update

When a newer version replaces a domain pack, rules it removes are set to rejected, rules it changes are updated, and the lessons of topics whose rules changed become outdated as UC-003 BR-003 defines.
