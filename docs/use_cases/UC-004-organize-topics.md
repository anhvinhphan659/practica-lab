# Use Case: Organize Topics

## Overview

**Use Case ID:** UC-004  
**Use Case Name:** Organize Topics  
**Primary Actor:** Learner  
**Goal:** Shape the topics of a domain and their prerequisite topics — rename, merge, split, move rules — so that the learning path follows the order in which the learner wants to learn.  
**Trigger:** The learner wants to see or change the learning path of a domain  
**Status:** Draft  

**Requirements:** [FR-010, FR-011, FR-009](../requirements.md)

## Preconditions

- The domain exists and is active (UC-001).
- The domain has at least one accepted rule (UC-003).

## Main Success Scenario

1. The learner opens the topics of a domain.
2. The system shows the learning path: the topics in the order of their prerequisite topics, each with its accepted rules and its prerequisite topics, and the accepted rules that belong to no topic.
3. The learner selects a topic and changes its name, its rules, or its prerequisite topics.
4. The learner saves the change.
5. The system checks the topics (BR-001, BR-002, BR-003).
6. The system stores the topics and rebuilds the learning path.
7. The system marks the lessons of topics whose rules changed as outdated and adds requests to rewrite them to the generation queue (BR-004).
8. The system shows the updated learning path.

## Alternative Flows

### A1: No Topics Yet

**Trigger:** The domain has accepted rules but no topics (step 2)  
**Flow:**

1. The system states that no topics exist yet and offers to have them proposed.
2. The learner asks for a topic proposal.
3. The system adds a request to propose topics to the generation queue.
4. Use case ends.

### A2: Merge Topics

**Trigger:** The learner selects two or more topics to merge (step 3)  
**Flow:**

1. The learner chooses the name of the merged topic.
2. The system combines the rules and the prerequisite topics of the selected topics into one topic (BR-005).
3. Use case continues at step 4.

### A3: Split Topic

**Trigger:** The learner selects rules of a topic to move into a new topic (step 3)  
**Flow:**

1. The learner names the new topic.
2. The system moves the selected rules into the new topic and makes the original topic its prerequisite topic (BR-005).
3. Use case continues at step 4.

### A4: Prerequisite Cycle

**Trigger:** The change makes a topic a prerequisite of itself through other topics (step 5)  
**Flow:**

1. The system shows the topics that form the cycle.
2. Use case continues at step 3.

### A5: Empty Topic

**Trigger:** The change leaves a topic without any rule (step 5)  
**Flow:**

1. The system names the empty topic and asks the learner to merge it, give it a rule, or remove it.
2. Use case continues at step 3.

### A6: Learner Cancels

**Trigger:** The learner cancels instead of saving (step 4)  
**Flow:**

1. The system discards the change.
2. Use case ends.

## Postconditions

### Success Postconditions

- The topics are stored without a prerequisite cycle, every topic has at least one accepted rule, and the learning path follows the prerequisite topics.
- The lesson of every topic whose rules changed is outdated and has a request to rewrite it in the generation queue.

### Failure Postconditions

- The stored topics and the learning path stay as they were before the change.

## Business Rules

### BR-001: No Prerequisite Cycle

A topic can never be its own prerequisite topic, directly or through other topics.

### BR-002: Topic Has Rules

Every topic holds at least one accepted rule.

### BR-003: One Topic per Rule

An accepted rule belongs to at most one topic.

### BR-004: Outdated Lesson

When the rules of a topic change, its lesson becomes outdated as UC-003 BR-003 defines. Renaming a topic or changing its prerequisite topics does not make its lesson outdated.

### BR-005: Completion After Merge and Split

A merged topic counts as completed only when all merged topics were completed. A new topic created by a split is not completed. Attempts made before the change are kept.

### BR-006: Exercise Generators Follow Rules

A topic offers an exercise generator of the domain pack when it holds every rule the exercise generator practices (UC-015 BR-004).
