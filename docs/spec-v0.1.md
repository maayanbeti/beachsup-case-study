# BeachSup spec v0.1

A short, buildable spec for the first end-to-end version. Everything in the examples is synthetic.

**Labels used below:** **[Today]** exists in a pilot. **[This week]** is planned for this build. **[Open]** is a decision still to be made.

## 1. The point: replace two tools with one system

BeachSup replaces **two** systems, not one:

| Tool | What it does today | What BeachSup does instead |
|---|---|---|
| **Freshdesk** (the ticketing queue) | Holds the tickets. The category is a weak, player-chosen form field. Tags are applied by hand. An agent opens the internal admin system for each ticket to check the claim. A person always answers. | Receives the email itself. Tags every ticket from its text, consistently. Translates it. Runs the check. Writes the recommendation. Keeps the case history. |
| **Eesel** (an AI assistant on top of the queue) | Classifies tickets, drafts replies and sends some low-risk ones directly. Never decides compensation or refunds. | Does the same jobs inside one system, and replaces its two modes (a draft that waits, a direct send for low-risk cases) with tiers that a category has to earn. |

BeachSup is not a second assistant layered on the same queue. The queue and the assistant become one system.

## 2. The main stream

```mermaid
flowchart LR
  A[Receive email] --> B[Analyze content:<br/>category, language, translation]
  B --> C[Decide what to check]
  C --> D[Check the data:<br/>warehouse, game database,<br/>admin system]
  D --> E[Decide the action:<br/>reply only, account change,<br/>or escalate]
  E --> F[Draft the reply to the customer]
  E --> G[Flag to the support team]
  F --> H[Support approves]
  G --> H
```

| Step | What happens | Status |
|---|---|---|
| 1. Receive | Take in a customer email, as one case per conversation | [Today] from a warehouse table. [Open] direct mailbox access is not available yet |
| 2. Analyze | One category from the text, the language, an English summary | [Today] |
| 3. Decide what to check | From the category's decision tree: which data confirms or refutes the claim | [Today] as text |
| 4. Check | Resolvers query the **warehouse (Redshift)**, the **game database (MySQL)** or the **internal admin system (BOS)** and return facts. The model never writes the result | [Today] one warehouse resolver. [Open] BOS resolvers (a connection exists, no resolver is built). [Open] MySQL (not wired to any resolver) |
| 5. Decide the action | `REPLY_ONLY`, `ADMIN_UPDATE` or `ESCALATE` | [Today] |
| 6. Reply and flag | A draft reply in the player's language with an English translation, plus a flag to support when a person must act | [Today] in the review artifact |
| 7. Approve | Support approves, edits or rejects, with a reason | [Today] in the artifact. [This week] stored in the build |

## 3. Target architecture

BeachSup is built from scratch as one system on a large amount of data: a long history of tickets and replies, several sources to check against, and more games to follow. The command and the artifact below were design probes. This is the system.

```mermaid
flowchart TB
  subgraph IN[Ingestion]
    M[Support mailbox]
    T[Warehouse ticket table<br/>cross-check]
  end
  subgraph CORE[BeachSup services on servers and pods]
    CS[Case store and event log<br/>one case per conversation]
    KN[Knowledge layer<br/>decision trees, rules, answer bank]
    UN[Understanding<br/>category, language, translation]
    RS[Resolvers<br/>deterministic checks]
    AC[Action and output<br/>recommendation, draft, flag]
    RV[Review interface and audit trail]
  end
  BR[Foundation models on<br/>Amazon Bedrock]
  subgraph SRC[Data sources to check]
    WH[Data warehouse]
    DB[Game database]
    BO[Internal admin system]
  end
  M --> CS
  T -.-> CS
  CS --> UN
  KN --> UN
  UN <--> BR
  UN --> RS
  RS --> WH
  RS --> DB
  RS --> BO
  RS --> AC
  AC <--> BR
  AC --> RV
  RV -->|approved outcomes| KN
```

| Layer | What it does | Status |
|---|---|---|
| Ingestion | Reads the support mailbox, with the warehouse ticket table as a cross-check | [Today] warehouse table only. [Open] mailbox |
| Case store and event log | One case per player conversation: open, merge, close, reopen. Every timestamp and measure is derived from the append-only log | [This week] |
| Knowledge layer | Category rules, decision trees, answer bank, updated only from reviewed outcomes | [Today] as files. [This week] wired into the flow |
| Understanding | One model pass per case for category, language and translation. Identifiers and amounts are parsed by code from the raw text, never from a translation | [Today] in the probes. [This week] as a service |
| Resolvers | Deterministic checks, one per category, against the warehouse, the game database or the admin system | [Today] one. [Open] others |
| Action and output | Recommendation, draft reply with translation, flag to support, routed by autonomy tier | [This week] |
| Review interface and audit trail | Reviewer actions stored with the evidence and the version of the knowledge used | [This week] |
| Infrastructure | Servers and pods for the services, foundation models through Amazon Bedrock | [This week] |

Design rules that hold across the layers: a check result is written by code and never by a model; a case is a conversation, not a message; every action is explainable afterwards from the log.

## 4. The design probes: what the existing artifact and command already do

An engineer on the team built these first, to test the idea and to learn what the real design needs. They are the main stream in miniature, and they are prototypes, not the system.

- **Hourly pull and tag.** New tickets are pulled, each tagged into one of ten categories from the message text and not the form field, with a per-case log of every tagged and skipped ticket so a silent omission would show. A missing player id does not stop tagging.
- **A learning loop.** The support knowledge is updated only when a case brings genuinely new information. A matching case updates a counter, not prose. Changes to the core decision knowledge go through a reviewed pull request.
- **A review artifact.** Each case shows its category, language, English summary, what to check, recommendation, suggested action, a draft reply with translation, and a self-reported confidence labelled as not evaluated.
- **A reviewer feedback area.** Three choices (approve, approve and I will do it myself, do not approve with a correction) plus free text, read as a signal of what to fix.
- **One resolver** for a missed-prize complaint.
- **An answer bank** seeded from the help desk's saved replies, and a gap study comparing the help desk, the warehouse table and the mailbox.

## 5. Autonomy over time

**Version 1: everything needs a support person's approval.** `autonomy_tier` is always `REVIEW`. The list of categories that may answer on their own starts empty.

**Later: categories earn autonomy.** A category may move to automatic sending only if all four hold:

1. its action is `REPLY_ONLY`;
2. it changes nothing in our systems;
3. the knowledge shows a consistent historical reply for it;
4. it has been measured in review first, with a long run of consecutive drafts approved unchanged (50 is the working figure).

This applies only to informational categories, never to anything that can end in a coin credit or a data change. Even then, a case falls back to review when confidence is low, when the player is high-tier, or when it is a reopen. A global kill switch returns every category to review in one setting, and every automatic send is logged with the evidence it rested on.

**Red lines that no tier may cross:**

- never process a real-money refund;
- never change production data without a specific, human-issued command;
- never delete an account;
- never send an automated reply on a category that is not on the list;
- never credit coins or grant compensation on its own;
- never lift a purchase lock;
- never write player personal data into the knowledge.

## 6. What it reads

**From a ticket:** ticket id; player id (may be missing); message text, in order; language; platform and player tier; time received; and the player's own subject choice, used as a tie-breaker at most.

**Support knowledge:** a category taxonomy with collision rules, the list of actions support is allowed to take, compensation guidance by player tier (a reference band, never a promise), the standard reply voice, a decision tree per category, and the answer bank. [Today]

## 7. How it decides

1. **Classify** into exactly one of ten categories (refund or purchase lock, perceived unfair play, freeze or disconnection, purchase not received, account, events and rewards, game rules, technical or ads, abuse, untagged). A message that fits nowhere is `untagged`, not forced. Non-English text is normal and is classified by meaning.
2. **Missing player id.** Classify anyway. The reply asks for the id and the case is flagged.
3. **Check.** Run the resolver if one exists. Otherwise show "not yet checked".
4. **Recommend an action:**
   - `REPLY_ONLY`: nothing in our systems needs to change;
   - `ADMIN_UPDATE`: a credit or account change may be warranted once verified;
   - `ESCALATE`: top-tier players, large amounts, or anything ambiguous.
5. **Flag to support** whenever the action is not a plain reply.
6. **Confidence:** low, medium or high, conservative for money, account actions and high-tier players.

## 8. What it produces, and what needs a person

| Output or action | Needs human approval? |
|---|---|
| Category tag (internal label) | No, but a person spot-checks early runs |
| English summary and translation | No (aids for the reviewer) |
| Draft reply | **Yes. v0.1 sends nothing** |
| Compensation or credit (`ADMIN_UPDATE`) | **Yes. A person verifies and applies it** |
| Escalation flag | **Yes. It is a handoff to a person** |
| Real-money refund, account deletion, purchase unlock | **Never done by the system** |
| Change to the decision knowledge | **Yes. A reviewed pull request** |
| Automatic sending for a category | **None exists** |

A draft never states a confirmed amount. If compensation may apply, it says the case is being reviewed.

## 9. The smallest end-to-end flow for this week

[This week] One game, one category (events and rewards, because a resolver already exists for a missed-prize complaint).

1. Ingest a ticket.
2. Classify and translate it.
3. Run the resolver and attach its output.
4. Recommend an action and draft a reply with its translation, and flag it to support.
5. Show it to a reviewer with the three actions.
6. Record the decision, the free-text feedback and the knowledge version used.

### Synthetic ticket

> **Ticket T-1042.** Player 100234, tier: mid, platform: phone, language: Romanian.
> **Form subject chosen by the player:** "Technical problem".
> **Message:** "Am cumpărat Calendarul de cadouri acum 5 zile, dar am primit doar 3 cadouri."
> **English translation:** "I bought the Gift Calendar 5 days ago, but I only received 3 gifts."

| Field | Value |
|---|---|
| Category | Events and rewards (not "technical", despite the form choice) |
| Language | Romanian |
| English summary | Player bought a gift calendar 5 days ago and has received fewer gifts than expected |
| What to check | Purchase exists and is not refunded; gifts owed so far; gifts received |
| Check result (from the resolver, synthetic) | Owed so far: 5 gifts. Received: 3. Missing: 2 |
| Recommended action | `ADMIN_UPDATE`: a grant may be warranted once a person verifies |
| Flag to support | Yes: a person must verify and apply a grant |
| Confidence | Medium |
| Draft reply (Romanian) | "Bună ziua, ne pare rău pentru neplăcere. Verificăm acum calendarul de cadouri cumpărat și revenim cu un răspuns în cel mai scurt timp." |
| Draft reply (English) | "Hello, we are sorry for the inconvenience. We are checking the gift calendar you bought now and will get back to you as soon as possible." |
| Approval needed | Yes: the reply and the grant |

### Acceptance criteria

1. T-1042 is classified as one category, with language and an English summary, and the category follows the message text, not the form subject.
2. The check result comes from code. The model's text never states what the data says.
3. The draft contains no confirmed amount and says the case is being reviewed.
4. The draft has a faithful English translation next to it.
5. The recommended action is `ADMIN_UPDATE` and is flagged to support as needing a person. Nothing is sent and nothing is changed.
6. A reviewer can approve, approve and do it myself, or reject with a reason, and the choice and any free text are stored with the ticket.
7. A ticket with no player id is still classified, the draft asks for the id, and the case is flagged.
8. Running the same ticket twice does not create a second record.

## 10. Status summary

| Piece | Status |
|---|---|
| Hourly pull and tagging, with a per-case log | [Today] pilot |
| Review artifact with draft, translation, action and reviewer choices | [Today] snapshot, not live |
| One warehouse resolver (missed-prize complaint) | [Today] |
| Answer bank imported from the help desk | [Today] |
| Classify, check, recommend, draft, flag and store reviewer actions in one flow | [This week] |
| Resolvers against the admin system (BOS) | [Open] connection exists, none built |
| Resolvers against the game database (MySQL) | [Open] not started |
| Direct mailbox read | [Open] not available yet |
| Sending a reply or changing an account | Not in v0.1 |
| Automatic sending for any category | Not in v0.1; earned later |

## 11. Decisions still open

1. **Ticket source.** Keep reading the warehouse table, or switch to the mailbox once access exists. Mailbox first is the stated intent, because BeachSup must send mail anyway and some messages never become help-desk tickets.
2. **Who sends an approved reply.** A person in the help desk, or the system after approval.
3. **Where review happens.** A static snapshot, or a live interface that stores decisions.
4. **First category and game.** This spec assumes events and rewards in one game.
5. **Which resolvers come after the first.** The admin system and the game database are the next candidates.
6. **Translation.** It is generated inside the draft step today. Decide whether it should also be a separate, tested capability.

## 12. Differences between the two sources

- **The command tags only. The artifact drafts.** The hourly command assigns a category and records it. The classification, recommendation and draft come from a separate prompt behind the artifact. This week joins them.
- **Feedback exists only in the artifact.** The command has no human decision step beyond the first-days manual check.
- **Names.** Older material calls the project by an earlier name. This spec uses BeachSup.
- **Translation.** The artifact shows English translations of messages and drafts, but a status review describes translation as not built. Read together, translation exists as part of the draft step and not as a stand-alone capability.
