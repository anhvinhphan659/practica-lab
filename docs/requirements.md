# Requirements Catalog — Practica Lab

**Source:** [docs/vision.md](vision.md)  
**Scope of the first release:** one learner, a web application without login, running on the learner's own computer or on a private server reached through a VPN. Lessons and exercises are produced by the rule engine of a domain pack together with the AI assistant from the source documents the learner uploads. The AI assistant does not work in real time: all its work sits in the generation queue and is processed in a generation run the learner starts. The content of individual domain packs is specified when the domain pack is implemented and is not part of this catalog.  

## Functional Requirements (FR)

### Account (removed from scope)

| ID     | Title   | User Story                                                                                                          | Priority | Status   |
|--------|---------|---------------------------------------------------------------------------------------------------------------------|----------|----------|
| FR-001 | Log In  | As a learner, I want to log in with a username and password so that only I can see and change my learning data.    | High     | Rejected |
| FR-002 | Log Out | As a learner, I want to log out on one device so that other people using that device cannot reach my account.      | Medium   | Rejected |

### Domains, Source Documents, and Rules

| ID     | Title                    | User Story                                                                                                                                                                 | Priority | Status   |
|--------|--------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|----------|
| FR-003 | Create Domain            | As a learner, I want to create a domain with a name and a description so that the source documents, rules, and lessons of that domain are kept in one place.             | High     | Open     |
| FR-004 | Upload Source Document   | As a learner, I want to upload a source document as PDF, EPUB, or TXT into a domain so that lessons are based on the books and schools of thought I choose.               | High     | Open     |
| FR-005 | Index Source Document    | As a learner, I want the system to index a source document by chapter, section, and paragraph so that every citation points to the exact place in the book.             | High     | Open     |
| FR-006 | Propose Rules            | As a learner, I want the AI assistant to propose rules from a source document in a generation run, each rule with a citation, so that I do not retype every rule myself. | High     | Open     |
| FR-007 | Review Rules             | As a learner, I want to accept, edit, or reject each proposed rule so that only rules I have checked are used in lessons and exercises.                                   | High     | Open     |
| FR-008 | Add Rule Manually        | As a learner, I want to add a rule with a citation myself so that I can add knowledge the AI assistant did not propose.                                                  | Medium   | Open     |
| FR-009 | Propose Topics           | As a learner, I want the AI assistant to group accepted rules into topics and propose prerequisite topics in a generation run so that lessons build from basics to advanced material without me ordering them. | High     | Open     |
| FR-010 | Edit Topics              | As a learner, I want to rename, merge, and split topics and change their prerequisite topics so that the learning path matches the way I want to learn.                  | Medium   | Open     |
| FR-011 | Build Learning Path      | As a learner, I want the system to build a learning path in the order of the prerequisite topics so that I always know which lesson comes next.                          | High     | Open     |
| FR-012 | Recognize Scanned PDF    | As a learner, I want the system to recognize the text in a PDF that holds only scanned images so that I can also load books that exist only as scans.                   | Low      | Deferred |

### Lessons

| ID     | Title             | User Story                                                                                                                                                                        | Priority | Status |
|--------|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|--------|
| FR-013 | Write Lesson      | As a learner, I want the AI assistant to write the lesson of a topic in advance in a generation run, only from the accepted rules of that topic, so that I can start learning as soon as I open it. | High     | Open   |
| FR-014 | Open Citation     | As a learner, I want to open the citation of a lesson section at the exact excerpt of the source document so that I can compare the lesson with the original text.              | High     | Open   |
| FR-015 | Complete Lesson   | As a learner, I want to mark a lesson as completed so that the learning path opens the topics that have this topic as a prerequisite topic.                                      | High     | Open   |
| FR-016 | Ask About Lesson  | As a learner, I want to put a question about the lesson I am reading into the generation queue and read the answer with citations after the next generation run so that I can clear up what I did not understand. | Medium   | Open   |
| FR-017 | Rewrite Lesson    | As a learner, I want to put a lesson into the generation queue to be rewritten in the next generation run so that I get a different explanation when the first one did not work for me. | Low      | Open   |

### Exercises

| ID     | Title                                  | User Story                                                                                                                                                                                          | Priority | Status |
|--------|----------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|--------|
| FR-018 | Generate Objective Exercise            | As a learner, I want the exercise generator of a topic to create objective exercises with random data so that every practice session gives me a new exercise.                                     | High     | Open   |
| FR-019 | Grade Objective Exercise               | As a learner, I want the rule engine to grade my attempt at an objective exercise immediately so that I know exactly whether I am right according to the rules.                                    | High     | Open   |
| FR-020 | Show Solution                          | As a learner, I want to see the step-by-step solution with the rule applied in each step so that I understand why the answer is correct.                                                          | High     | Open   |
| FR-021 | Objective Exercises Written by AI      | As a learner, I want the AI assistant to write a stock of objective exercises in advance in a generation run from the accepted rules of a topic without an exercise generator so that I can also practice domains that have no domain pack. | Medium   | Open   |
| FR-022 | Review Essay Exercise                  | As a learner, I want my essay exercise to go into the generation queue and be reviewed by the AI assistant against the accepted rules of the topic in the next generation run so that I can practice interpretation. | Medium   | Open   |
| FR-023 | Adaptive Difficulty                    | As a learner, I want the difficulty of objective exercises to go up one level after 3 correct attempts in a row and down one level after 2 wrong attempts in a row so that I always practice at a level close to my current ability. | Medium   | Open   |
| FR-024 | Review Schedule                        | As a learner, I want the system to put a topic with a wrong attempt on the review schedule so that I consolidate the knowledge before I forget it.                                                | Medium   | Open   |

### Progress and Data

| ID     | Title                  | User Story                                                                                                                                       | Priority | Status |
|--------|------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|----------|--------|
| FR-025 | Show Mastery           | As a learner, I want to see the mastery of every topic of a domain so that I know which topics need more practice.                              | High     | Open   |
| FR-026 | Show Attempt History   | As a learner, I want to see my earlier attempts with my answer, the correct answer, and the solution so that I can learn from my mistakes.      | Medium   | Open   |
| FR-027 | Export Learning Data   | As a learner, I want to export all rules, topics, lessons, and attempts into one file so that I keep a copy independent of the system's storage. | Medium   | Open   |

### Generation Run

| ID     | Title                     | User Story                                                                                                                                              | Priority | Status |
|--------|---------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|----------|--------|
| FR-028 | Start Generation Run      | As a learner, I want to start a generation run that processes the generation queue with a button on the web page or with a command so that I decide when the AI assistant works. | High     | Open   |
| FR-029 | Show Generation Queue     | As a learner, I want to see the requests waiting in the generation queue so that I know what the next generation run will do.                         | Medium   | Open   |
| FR-030 | Show Generation Result    | As a learner, I want to see which requests of the last generation run succeeded and which failed with the reason so that I can rerun exactly the failed part. | Medium   | Open   |
| FR-031 | Choose AI Service         | As a learner, I want to choose Claude Code on my computer or the DeepSeek API as the AI service of the generation run so that I can use the service I already have. | High     | Open   |

### Domain Extension

| ID     | Title                | User Story                                                                                                                                                            | Priority | Status |
|--------|----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|--------|
| FR-032 | Install Domain Pack  | As a learner, I want to install a domain pack with its own rule engine and exercise generators so that I can extend the system to a new domain without changing its core. | High     | Open   |

## Non-Functional Requirements (NFR)

| ID      | Title                              | Requirement                                                                                                                                                     | Category        | Priority | Status   |
|---------|------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------|----------|----------|
| NFR-001 | Page Load Time                     | 95% of page loads complete within 2 seconds.                                                                                                                    | Performance     | High     | Open     |
| NFR-002 | Exercise Generation and Grading    | The rule engine generates or grades one objective exercise within 500 ms for 95% of requests.                                                                   | Performance     | High     | Open     |
| NFR-003 | AI Assistant Response Time         | Lessons, answers, and essay reviews start to appear within 5 seconds and are complete within 60 seconds for 95% of requests.                                     | Performance     | Medium   | Rejected |
| NFR-004 | Indexing Time                      | A source document of 500 pages is indexed within 10 minutes.                                                                                                    | Performance     | Medium   | Open     |
| NFR-005 | No AI Calls While Learning         | Reading lessons and practicing exercises make 0 calls to the AI assistant outside a generation run.                                                             | Performance     | High     | Open     |
| NFR-006 | Source Document Size               | The system accepts source documents of up to 50 MB per file.                                                                                                    | Scalability     | Medium   | Open     |
| NFR-007 | Library Size                       | The system stores at least 200 source documents while NFR-001 is still met.                                                                                     | Scalability     | Low      | Open     |
| NFR-008 | Transport Encryption               | All connections use HTTPS with TLS 1.2 or higher; HTTP requests are redirected to HTTPS.                                                                       | Security        | High     | Rejected |
| NFR-009 | Password Storage                   | Passwords are stored only as Argon2id or bcrypt hashes with a cost of at least 12.                                                                              | Security        | High     | Rejected |
| NFR-010 | Brute-Force Protection             | After 5 failed logins in a row, login is locked for 15 minutes.                                                                                                 | Security        | High     | Rejected |
| NFR-011 | Session Expiry                     | A login session expires after 30 days without activity.                                                                                                         | Security        | Medium   | Rejected |
| NFR-012 | Learning Data Protection           | 100% of requests from addresses outside localhost and the configured VPN address range are refused.                                                            | Security        | High     | Open     |
| NFR-013 | API Key Protection                 | The DeepSeek API key exists only in the configuration of the machine running the system: 0 occurrences in code, files, or responses sent to the browser.        | Security        | High     | Open     |
| NFR-014 | Availability                       | The system is available 99% of the time each month.                                                                                                             | Availability    | Medium   | Rejected |
| NFR-015 | Automatic Backup                   | The database and the source documents are backed up automatically on every day the system runs; the 30 most recent backups are kept.                            | Availability    | High     | Open     |
| NFR-016 | Restore Time                       | The system can be restored from the most recent backup within 1 hour.                                                                                           | Availability    | Medium   | Open     |
| NFR-017 | Phone Screen                       | Every page can be used at a screen width of 360 px or more without horizontal scrolling.                                                                        | Usability       | High     | Open     |
| NFR-018 | Lesson Citations                   | 100% of the sections of every lesson have at least one citation of an accepted rule or of an excerpt of a source document.                                     | Maintainability | High     | Open     |
| NFR-019 | Rule Engine Tests                  | The code of the rule engine and of the exercise generators of every domain pack has a line coverage of at least 90%.                                            | Maintainability | Medium   | Open     |
| NFR-020 | Domain Pack Isolation              | Adding a domain pack changes only files in that domain pack's folder: 0 changed lines in the core.                                                              | Maintainability | Medium   | Open     |
| NFR-021 | Failures in a Generation Run       | 100% of the requests that fail in a generation run stay in the generation queue for a rerun, and the generation run goes on with all remaining requests.       | Availability    | Medium   | Open     |

## Constraints (C)

| ID    | Title                            | Constraint                                                                                                                                          | Category    | Priority | Status   |
|-------|----------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|-------------|----------|----------|
| C-001 | Single Learner                   | The system serves exactly one learner; it has no accounts, no login, and no sign-up.                                                                | Business    | High     | Open     |
| C-002 | Self-Hosted Web Application      | The system is a web application that runs mainly on the learner's own computer and can run on a private server; the learner uses it in a browser.  | Technical   | High     | Open     |
| C-003 | Browsers                         | The interface supports Chrome, Firefox, Safari, and Edge on desktop and Safari on iOS and Chrome on Android, each in its 2 latest versions.         | Technical   | High     | Open     |
| C-004 | AI Service                       | The AI assistant runs through Claude Code on the learner's computer or through the DeepSeek API.                                                   | Technical   | High     | Open     |
| C-005 | AI Cost                          | The cost of the AI service does not exceed 10 USD per month.                                                                                        | Business    | High     | Deferred |
| C-006 | Operating Cost                   | The cost of server, database, and file storage does not exceed 10 USD per month.                                                                    | Business    | Medium   | Deferred |
| C-007 | Copyright of Source Documents    | Source documents and the content taken from them serve personal study only and are never published or shared with third parties.                  | Business    | High     | Open     |
| C-008 | Interface Language               | The interface and the content the AI assistant writes are in Vietnamese.                                                                            | Business    | High     | Open     |
| C-009 | Grading by the Rule Engine       | Objective exercises created by an exercise generator are graded only by the rule engine, never by the AI assistant.                                 | Technical   | High     | Open     |
| C-010 | PDF With Text Layer              | Only PDFs with a text layer are indexed; a PDF that holds only scanned images is refused at upload.                                                 | Technical   | Medium   | Open     |
| C-011 | Access Through a Private Network | The system is reachable only from the machine it runs on or through a VPN; it is never exposed publicly on the Internet.                            | Operational | High     | Open     |
| C-012 | Database                         | Data is stored in SQLite (a single file); no separate database server is needed.                                                                    | Technical   | Medium   | Open     |
| C-013 | No Real-Time AI                  | The AI assistant runs only in a generation run the learner starts; it never runs on a schedule or while the learner reads a lesson or practices an exercise. | Technical   | High     | Open     |
