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

## OQ-013: What is the maximum length of a domain name?

**Element:** UC-001 BR-001  
**Raised by:** /use-case-spec, 2026-11-29  
**Blocking:** No  
**Status:** Open  
**Assumed:** 1 to 100 characters.  

Any limit works; it only keeps the list of domains readable.

## OQ-014: What happens to queued requests of an archived domain?

**Element:** UC-001 BR-004  
**Raised by:** /use-case-spec, 2026-11-29  
**Blocking:** No  
**Status:** Open  
**Assumed:** A generation run skips them; they stay queued until the domain is restored.  

Readings: (a) skip and keep them; (b) remove them when the domain is archived.

## OQ-015: Are rules proposed automatically after an upload?

**Element:** UC-002 BR-005  
**Raised by:** /use-case-spec, 2026-11-29  
**Blocking:** No  
**Status:** Open  
**Assumed:** Yes; every newly indexed source document gets one request to propose rules in the generation queue.  

Reading (b): the learner asks for the proposal separately, for example to upload several books first.

## OQ-016: Does a merged or split topic keep its completion?

**Element:** UC-004 BR-005  
**Raised by:** /use-case-spec, 2026-11-29  
**Blocking:** No  
**Status:** Open  
**Assumed:** A merged topic is completed only when all merged topics were; a topic created by a split is not completed; attempts are kept.  

This decides which lessons the learning path shows as open after a reorganization.

## OQ-017: Do the rules of a domain pack come with their own topics?

**Element:** UC-015 BR-003  
**Raised by:** /use-case-spec, 2026-11-29  
**Blocking:** No  
**Status:** Open  
**Assumed:** No; they belong to no topic until topics are proposed in a generation run or organized by the learner.  

Reading (b): the domain pack also declares topics and prerequisite topics, which are created on installation.

## OQ-018: What happens to the rules a newer domain pack version removes?

**Element:** UC-015 BR-005  
**Raised by:** /use-case-spec, 2026-11-29  
**Blocking:** No  
**Status:** Open  
**Assumed:** They are set to rejected; changed rules are updated and the lessons of their topics become outdated.  

Rejected rules leave their topics (UC-003 BR-004), so topics may need reorganizing after an update.

## OQ-019: Can a source document be removed while accepted rules cite it?

**Element:** UC-002  
**Raised by:** /use-case-spec, 2026-11-29  
**Blocking:** No  
**Status:** Answered  

UC-002 covers uploading only; no use case of the diagram removes a source document.

**Answer:** Removal is refused while an accepted rule cites the source document; the system lists the citing rules so the learner can change or reject them first.  
**Answered by:** Learner, 2026-11-29  
