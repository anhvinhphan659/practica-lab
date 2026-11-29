# Use Case: Manage Rules

## Overview

**Use Case ID:** UC-003  
**Use Case Name:** Manage Rules  
**Primary Actor:** Learner  
**Goal:** Decide which rules of a domain are used for learning — accept, edit, or reject proposed rules, add rules of one's own, and correct accepted rules — so that lessons and exercises rest only on rules the learner has checked.  
**Trigger:** The learner wants to review the rules of a domain  
**Status:** Draft  

**Requirements:** [FR-007, FR-008, NFR-018](../requirements.md)

## Preconditions

- The domain exists and is active (UC-001).

## Main Success Scenario

1. The learner opens the rules of a domain.
2. The system shows the rules grouped by state, proposed rules first, each with its statement and its citations.
3. The learner selects a proposed rule.
4. The system shows the rule with the excerpts its citations point to.
5. The learner accepts the rule.
6. The system checks the rule (BR-001), sets it to accepted, and shows the next proposed rule.

## Alternative Flows

### A1: Edit Before Accepting

**Trigger:** The learner changes the statement or the citations of the rule before accepting it (step 5)  
**Flow:**

1. The learner changes the statement, adds a citation to an excerpt, or removes a citation.
2. Use case continues at step 6.

### A2: Reject Proposed Rule

**Trigger:** The learner rejects the rule instead of accepting it (step 5)  
**Flow:**

1. The system sets the rule to rejected and shows the next proposed rule.
2. Use case ends.

### A3: Incomplete Rule

**Trigger:** The rule has no statement or no citation (step 6)  
**Flow:**

1. The system shows what is missing.
2. Use case continues at step 5.

### A4: Add Rule Manually

**Trigger:** The learner chooses to add a rule of their own instead of selecting a proposed rule (step 3)  
**Flow:**

1. The learner enters the statement of the rule.
2. The learner chooses a source document of the domain and the excerpt the rule is based on.
3. Use case continues at step 6.

### A5: Correct Accepted Rule

**Trigger:** The learner selects an accepted rule to edit or reject (step 3)  
**Flow:**

1. The system shows the rule, the topic it belongs to, and whether its lesson has been written.
2. The learner changes the statement or the citations, or rejects the rule (BR-004).
3. The system checks the rule (BR-001) and stores the change.
4. The system marks the lesson of the rule's topic as outdated and adds a request to rewrite it to the generation queue (BR-003).
5. Use case ends.

### A6: Rule of a Domain Pack

**Trigger:** The selected accepted rule belongs to the domain pack of the domain (step 3)  
**Flow:**

1. The system shows the rule and its source as read-only and states that the domain pack defines it (BR-005).
2. Use case ends.

## Postconditions

### Success Postconditions

- Every rule the learner decided on is stored as accepted or rejected, and every accepted rule has a statement and at least one citation.
- The lesson of every topic whose accepted rules changed is outdated and has a request to rewrite it in the generation queue.

### Failure Postconditions

- No rule is accepted without a statement and a citation.
- No rule of a domain pack is changed.

## Business Rules

### BR-001: Complete Rule

An accepted rule has a statement and at least one citation of an excerpt of a source document of the same domain.

### BR-002: Only Accepted Rules Are Used

Proposed and rejected rules never appear in topics, lessons, or exercises.

### BR-003: Outdated Lesson

When an accepted rule is changed or rejected, the lesson of its topic becomes outdated: it stays readable and is labeled as outdated, and one request to rewrite it is added to the generation queue unless such a request is already waiting.

### BR-004: Rejected Rule Leaves Its Topic

A rejected rule is removed from its topic.

### BR-005: Domain Pack Rules Are Read-Only

Rules that a domain pack brings (UC-015) cannot be edited or rejected by the learner.
