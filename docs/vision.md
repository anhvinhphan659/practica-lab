# Vision — Practica Lab

## Problem

Fields such as the I Ching, BaZi, and traditional Eastern medicine are hard to learn on your own. The knowledge sits in long books, written in many schools of thought, and reading them does not tell you whether you have really understood. Yet most of this knowledge is made of rules: a hexagram changes in a fixed way, a five phases relation follows a fixed cycle. Knowledge built from rules can be practiced, checked, and corrected — if someone prepares the lessons and the exercises.

## Vision

Practica Lab is a personal self-study lab. The learner brings the books of a domain; Practica Lab turns them into lessons and into exercises that can be practiced again and again until the knowledge is understood, not just read.

Learning happens through practice: read a short lesson, then work exercises whose answers are computed by rules, see the solution step by step, and come back to what was wrong.

## Target User

One learner — the owner of the system — who studies several domains for personal interest, starting with the I Ching, BaZi, and traditional Eastern medicine. There are no other users, no teachers, and no sharing.

## How It Works

1. **Sources first.** The learner uploads the books of a domain. Practica Lab indexes them, and the AI assistant proposes the rules they contain, each with a citation. The learner accepts, edits, or rejects every rule.
2. **Lessons from accepted rules.** The AI assistant groups accepted rules into topics, orders them into a learning path, and writes a lesson for each topic, every section citing its source.
3. **Exercises from rules.** For a domain with a domain pack, a rule engine generates exercises with random data and grades them exactly, with a step-by-step solution. Without a domain pack, the AI assistant writes a stock of exercises from the accepted rules. Essay exercises are reviewed by the AI assistant.
4. **Practice until mastered.** Difficulty adapts to the learner's results, mistakes go onto a review schedule, and mastery is shown per topic.
5. **AI works ahead, not live.** The AI assistant never runs while the learner studies. Its work waits in a generation queue and is done in a generation run the learner starts — through Claude Code on the learner's computer or the DeepSeek API.

## Principles

- **Grounded in the learner's sources.** Every rule and every lesson section points back to an excerpt of a book the learner chose.
- **Rules decide, AI explains.** Objective answers are computed and graded by the rule engine, never guessed by the AI assistant.
- **The learner stays in control.** Only rules the learner accepted reach lessons and exercises; the learner decides when the AI assistant runs.
- **Private by design.** The system is hosted on Cloudflare behind Cloudflare Access, so only the learner can reach it; the books are never published and leave it only as excerpts sent to the chosen AI service.
- **Open to new domains.** A new domain is added by installing a domain pack, without changing the core.

## Goals of the First Release

- Load the books of one domain and turn them into accepted rules, topics, a learning path, and lessons with citations.
- Practice objective exercises graded by a rule engine and essay exercises reviewed by the AI assistant.
- Track mastery and review mistakes on a schedule.
- Run the AI assistant in generation runs through Claude Code or DeepSeek.
- Install a domain pack as the extension point for domain-specific rules and exercises.

## Out of Scope for the First Release

- More than one user, accounts, or login.
- Real-time AI conversations.
- Public hosting or sharing of content.
- Text recognition for scanned books.
- The content of specific domain packs (for example the I Ching, BaZi, or traditional Eastern medicine); each is specified when it is implemented.

## Success

The learner can take a book of a new domain, and within one evening of setup and one generation run, study the first lesson and practice exercises on it — and after a few weeks, see the topics of that domain reach mastery.
