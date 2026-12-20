# BeachSup: one support system that replaces the help desk and its AI assistant

**Maayan Batit** · Head of Data & AI, Beach Bum (a Voodoo mobile games studio) · 2026

This repository holds a short spec for a support system that is being built now. It summarizes the workflow in my own words and uses synthetic examples only. It contains no internal documents, ticket contents or company-specific rules.

- [Spec v0.1: the smallest buildable version](docs/spec-v0.1.md)

**Status legend.** *Exists today* means working in a pilot. *This week* means the planned build. *Open* means a decision is still to be made.

## BeachSup starts by replacing two tools

Support today runs on two layers:

- **Freshdesk**, the ticketing queue. Players' emails arrive as tickets. The category is a weak, player-chosen form field, tags are applied by hand, and an agent opens the internal admin system for every ticket to check the claim. A person always answers.
- **Eesel**, an AI assistant on top of the queue. It classifies tickets, drafts replies and sends some low-risk ones directly. It never decides compensation or refunds.

BeachSup is **one system that replaces both**: the queue and the assistant. It is not a second assistant added to the same queue. It keeps the useful split Eesel introduced, a draft that waits for a person and a direct send for low-risk cases, and makes the second one something a category earns.

## The main stream

The point of BeachSup is the path from a player's email to a safe action:

1. **Receive** the email.
2. **Analyze** its content: what the player wants, in which language, which category.
3. **Work out what to check**, and where: the data warehouse (Redshift), the game database (MySQL) or the internal admin system (BOS).
4. **Understand the action needed**: reply only, change something on the account, or escalate.
5. **Decide what to reply** to the customer, in their language, and **what to flag** to the support team.

**In the first version, everything needs a support person's approval.** Nothing is sent and nothing on an account changes without one. Over time, categories that are safe and consistently approved unchanged earn some autonomy. Anything involving real money, account deletion, coins or purchase locks stays human.

## What exists today

An engineer on the team has built the first pieces, and together they already show the main stream:

- **An hourly command** that pulls new tickets, tags each into one of ten categories from the message text, keeps a per-case log so silent omissions would show, and updates the support knowledge only when a case brings genuinely new information.
- **A review artifact** that shows each case with its category, language, English translation, what to check, a recommendation, a suggested action, a drafted reply in the player's language with an English translation, and a reviewer feedback area with three choices (approve, approve and do it myself, do not approve with a correction).
- **One deterministic check** for a missed-prize complaint, which queries the warehouse and returns facts as code, not as model text.
- **A starter answer bank** imported from the help desk's saved replies, and a study that compares the help desk, the warehouse table and the mailbox.

None of them sends anything to a player.

## What we are building this week

The smallest end-to-end flow, for one game and one ticket category: take a ticket in, classify and translate it, run one check, recommend an action, draft a reply, put it in front of a reviewer, and record the decision. See the [spec](docs/spec-v0.1.md) for the inputs, decision rules, approval table, a synthetic ticket and acceptance criteria.

## My role

I am building the whole architecture of the system, end to end:

- **Infrastructure:** the servers and pods it runs on.
- **Model access:** the foundation models, through Amazon Bedrock.
- **Features:** the full set of capabilities in the main stream and in the spec.
- **Product design:** the mockups, the workflow and its human-oversight rules, and the phase approvals.

The pilot pieces that exist today, the hourly command and the review artifact, were built by a colleague on the AI enablement team. The support knowledge is maintained with the support team.

## What is still open

The open decisions are listed in the spec. The two that matter most this week are where tickets come from (the direct mailbox is not available yet) and who sends an approved reply.
