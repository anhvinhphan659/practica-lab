# Use Case: Manage Domains

## Overview

**Use Case ID:** UC-001  
**Use Case Name:** Manage Domains  
**Primary Actor:** Learner  
**Goal:** Keep the list of domains up to date — create a domain, change its name and description, archive it, or restore it — so that the source documents, rules, and lessons of each domain are kept in one place.  
**Trigger:** The learner wants to start a new domain or change an existing one  
**Status:** Draft  

**Requirements:** [FR-003, C-001, C-011](../requirements.md)

## Preconditions

- _None — the use case can start on an empty system._

## Main Success Scenario

1. The learner opens the list of domains.
2. The system shows the active domains, each with its number of source documents, accepted rules, and topics.
3. The learner chooses to create a domain.
4. The learner enters the name and the description of the domain.
5. The learner saves the domain.
6. The system checks the name (BR-001, BR-002).
7. The system stores the domain as active and shows it in the list of domains.

## Alternative Flows

### A1: Edit Domain

**Trigger:** The learner selects an existing active domain to edit instead of creating one (step 3)  
**Flow:**

1. The system shows the name and the description of the domain.
2. The learner changes the name, the description, or both.
3. Use case continues at step 5.

### A2: Invalid Name

**Trigger:** The name is empty, too long, or already used by another domain (step 6)  
**Flow:**

1. The system shows which rule the name breaks.
2. Use case continues at step 4.

### A3: Archive Domain

**Trigger:** The learner selects an active domain to archive (step 3)  
**Flow:**

1. The system asks the learner to confirm, stating that all data of the domain is kept.
2. The learner confirms.
3. The system marks the domain as archived and removes it from the list of active domains (BR-003, BR-004).
4. Use case ends.

### A4: Restore Domain

**Trigger:** The learner opens the archived domains and selects one to restore (step 3)  
**Flow:**

1. The system marks the domain as active again with all its data (BR-003).
2. The system shows the domain in the list of active domains.
3. Use case ends.

### A5: Learner Cancels

**Trigger:** The learner cancels instead of saving (step 5)  
**Flow:**

1. The system discards the entered values.
2. Use case ends.

## Postconditions

### Success Postconditions

- The domain is stored with its name, its description, and its state (active or archived).
- An archived domain keeps all its source documents, rules, topics, lessons, and attempts.

### Failure Postconditions

- No domain is created and no stored domain is changed.
- No data of a domain is deleted.

## Business Rules

### BR-001: Domain Name

A domain has a name of 1 to 100 characters.

### BR-002: Unique Name

No two domains, active or archived, have the same name; names are compared without regard to letter case.

### BR-003: Archiving Keeps Data

Archiving never deletes data. An archived domain keeps its source documents, rules, topics, lessons, attempts, and domain pack, and restoring it brings all of them back unchanged.

### BR-004: Archived Domain Is Inactive

An archived domain does not appear in the learning path, the review schedule, or the mastery overview, and a generation run skips its requests in the generation queue; the requests stay queued until the domain is restored.
