# Open Questions

Questions about the specification that the specification does not answer yet. A question is `Resolved` only when
the answer is in the specification itself; **Resolved in** names where. Resolved and withdrawn questions stay as
history.

## OQ-001: Which AI service does the AI assistant use?

**Element:** C-004  
**Raised by:** /requirements, 2026-11-28  
**Blocking:** No  
**Status:** Resolved  
**Assumed:** The Claude API by Anthropic.  

The learner chose rule engine plus AI assistant but named no provider. Readings: (a) the Claude API; (b) another provider; (c) a model hosted on the learner's own server (hard to fit into C-006).

**Answer:** Connect Claude Code running on the learner's computer, or DeepSeek.  
**Answered by:** Learner, 2026-11-29  
**Resolved in:** C-004, FR-031  

## OQ-002: What is the monthly limit for the AI cost?

**Element:** C-005  
**Raised by:** /requirements, 2026-11-28  
**Blocking:** No  
**Status:** Withdrawn  
**Assumed:** At most 10 USD per month.  

The limit decides which model writes lessons and how much lessons are reused.

**Withdrawn:** C-005 is Deferred: the first release uses Claude Code on the learner's computer, so no AI cost limit is needed yet.  

## OQ-003: What is the monthly limit for server and storage cost?

**Element:** C-006  
**Raised by:** /requirements, 2026-11-28  
**Blocking:** No  
**Status:** Withdrawn  
**Assumed:** At most 10 USD per month.  

The system has one learner, so a small server is enough.

**Withdrawn:** C-006 is Deferred: the first release runs on the learner's computer, so no operating cost limit is needed yet.  

## OQ-004: Which legal provision is the source of the copyright constraint?

**Element:** C-007  
**Raised by:** /requirements, 2026-11-28  
**Blocking:** No  
**Status:** Resolved  
**Assumed:** Vietnamese Law on Intellectual Property 2005 (amended 2022), Article 25(1)(a) (copying for personal study, not for commercial purposes).  

The books the learner uploads are usually under copyright; the provision needs confirmation by someone with legal expertise.

**Answer:** Drop the legal source; C-007 stays as a business constraint because the data is used privately behind a VPN.  
**Answered by:** Learner, 2026-11-29  
**Resolved in:** C-007  

## OQ-005: Is text recognition (OCR) needed for scanned PDFs?

**Element:** C-010  
**Raised by:** /requirements, 2026-11-28  
**Blocking:** No  
**Status:** Resolved  
**Assumed:** No; a PDF that holds only scanned images is refused at upload.  

Many older books exist only as scans. Readings: (a) refuse them; (b) OCR for Vietnamese; (c) OCR for Vietnamese and Chinese characters.

**Answer:** No text recognition in the first release; only PDFs with a text layer, EPUB, and TXT. Text recognition is Deferred.  
**Answered by:** Learner, 2026-11-29  
**Resolved in:** C-010, FR-012  

## OQ-006: How fast does the AI assistant respond?

**Element:** NFR-003  
**Raised by:** /requirements, 2026-11-28  
**Blocking:** No  
**Status:** Withdrawn  
**Assumed:** First text within 5 seconds and complete within 60 seconds for 95% of requests.  

**Withdrawn:** NFR-003 is Rejected; the AI assistant does not work in real time but only in a generation run (C-013).  

## OQ-007: What availability does the system need?

**Element:** NFR-014  
**Raised by:** /requirements, 2026-11-28  
**Blocking:** No  
**Status:** Withdrawn  
**Assumed:** 99% of the time each month (about 7 hours of downtime per month).  

**Withdrawn:** NFR-014 is Rejected; the system runs mainly on the learner's own computer (C-002), so no availability target is set.  

## OQ-008: What is the size limit for one source document?

**Element:** NFR-006  
**Raised by:** /requirements, 2026-11-28  
**Blocking:** No  
**Status:** Resolved  
**Assumed:** 50 MB per file.  

**Answer:** Default confirmed: 50 MB per file.  
**Answered by:** Learner, 2026-11-29  
**Resolved in:** NFR-006  

## OQ-009: After how many correct or wrong attempts does the difficulty change?

**Element:** FR-023  
**Raised by:** /requirements, 2026-11-28  
**Blocking:** No  
**Status:** Resolved  
**Assumed:** Up one level after 3 correct attempts in a row, down one level after 2 wrong attempts in a row.  

**Answer:** Default confirmed: up one level after 3 correct attempts in a row, down one level after 2 wrong attempts in a row.  
**Answered by:** Learner, 2026-11-29  
**Resolved in:** FR-023  

## OQ-010: How is mastery computed?

**Element:** Glossary: Mastery  
**Raised by:** /requirements, 2026-11-28  
**Blocking:** No  
**Status:** Resolved  
**Assumed:** The share of correct attempts among the 10 most recent attempts of the topic; mastered at 80% or more.  

Other readings: over all attempts, or weighted by difficulty.

**Answer:** Default confirmed: the 10 most recent attempts, mastered at 80% or more.  
**Answered by:** Learner, 2026-11-29  
**Resolved in:** Glossary: Mastery  

## OQ-011: Is "a simple SQL database" SQLite or a SQL server?

**Element:** C-012  
**Raised by:** /requirements, 2026-11-29  
**Blocking:** No  
**Status:** Resolved  
**Assumed:** SQLite, stored in one file next to the application.  

Readings: (a) SQLite, no server to run, easy to back up (NFR-015); (b) PostgreSQL or MySQL, one more service to run.

**Answer:** Default confirmed: SQLite.  
**Answered by:** Learner, 2026-11-29  
**Resolved in:** C-012  

## OQ-012: Is HTTPS needed when access goes through a VPN?

**Element:** NFR-008  
**Raised by:** /requirements, 2026-11-29  
**Blocking:** No  
**Status:** Resolved  
**Assumed:** No; NFR-008 is Rejected because the VPN encrypts the connection and localhost does not cross a network.  

If the system is ever exposed outside the VPN, a transport encryption requirement is needed again.

**Answer:** Default confirmed: no HTTPS for access through localhost or a VPN.  
**Answered by:** Learner, 2026-11-29  
**Resolved in:** NFR-008  
