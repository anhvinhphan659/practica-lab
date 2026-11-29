# Use Case: Upload Source Document

## Overview

**Use Case ID:** UC-002  
**Use Case Name:** Upload Source Document  
**Primary Actor:** Learner  
**Goal:** Add a book to a domain as an indexed source document, so that rules and lessons can be based on it and cite its excerpts.  
**Trigger:** The learner wants to add a book to a domain  
**Status:** Draft  

**Requirements:** [FR-004, FR-005, NFR-004, NFR-006, NFR-007, C-007, C-010](../requirements.md)

## Preconditions

- The domain exists and is active (UC-001).

## Main Success Scenario

1. The learner selects a domain and chooses to upload a source document.
2. The learner chooses a file and enters the title of the source document.
3. The system checks the file (BR-001, BR-002, BR-003, BR-004).
4. The system stores the source document and indexes it by chapter, section, and paragraph.
5. The system shows the index with the chapters and sections it found.
6. The system adds a request to propose rules from the source document to the generation queue (BR-005).
7. The system shows the source document in the list of the domain together with its waiting request.

## Alternative Flows

### A1: Unsupported File

**Trigger:** The file is not a PDF, EPUB, or TXT file, or it is larger than 50 MB (step 3)  
**Flow:**

1. The system names the accepted formats and the size limit.
2. Use case continues at step 2.

### A2: Scanned PDF

**Trigger:** The PDF holds only scanned images without a text layer (step 3)  
**Flow:**

1. The system explains that scanned PDFs are not supported and that a PDF with a text layer, an EPUB, or a TXT file is needed.
2. Use case continues at step 2.

### A3: Document Already in Domain

**Trigger:** The domain already holds a source document with the same content (step 3)  
**Flow:**

1. The system shows the existing source document.
2. Use case ends.

### A4: No Chapter Structure

**Trigger:** The system finds no chapters or sections in the source document (step 4)  
**Flow:**

1. The system indexes the source document by paragraph only.
2. Use case continues at step 5.

### A5: Learner Cancels

**Trigger:** The learner cancels instead of choosing a file (step 2)  
**Flow:**

1. Use case ends.

## Postconditions

### Success Postconditions

- The source document is stored in the domain with its index, and every paragraph can be cited as an excerpt.
- A request to propose rules from the source document waits in the generation queue.

### Failure Postconditions

- No source document and no partial index is stored.
- No request is added to the generation queue.

## Business Rules

### BR-001: Accepted Formats

A source document is a PDF, EPUB, or TXT file.

### BR-002: Size Limit

A source document is at most 50 MB.

### BR-003: Text Layer Required

A PDF is accepted only when it has a text layer; text recognition of scanned images is not offered.

### BR-004: No Duplicate Document

A domain holds a source document with the same content at most once; the title does not count.

### BR-005: Rules Proposed After Upload

Every newly indexed source document gets one request to propose rules in the generation queue; the rules are proposed in the next generation run, not during the upload.
