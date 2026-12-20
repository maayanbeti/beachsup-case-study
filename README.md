# BeachSup: an AI-assisted support workflow with a human in the loop

**Maayan Batit** · Head of Data & AI, Beach Bum (a Voodoo mobile games studio) · 2026

This repository holds a short spec for a support system that is being built now. It summarizes the workflow in my own words and uses synthetic examples only. It contains no internal documents, ticket contents or company-specific rules.

- [Spec v0.1: the smallest buildable version](docs/spec-v0.1.md)

**Status legend.** *Exists today* means working in a pilot. *This week* means the planned build. *Open* means a decision is still to be made.

## The support problem

Players write to support in many languages, and a large share of the messages are not in English. Each message needs the same handful of steps: understand what the player wants, check the claim against our data, decide what support may do, and write a reply in the player's language. Doing that by hand has three costs:

- **Slow and uneven.** The answer depends on who picks up the ticket and how well they know the rules.
- **Hidden gaps.** Some player messages never become tickets in the help-desk tool, and nobody notices.
- **Risky shortcuts.** Anything that involves money, coins or an account needs a careful check. Speed pressure invites mistakes.

The goal is a system that does the repetitive reading, checking and drafting, and leaves the decisions that carry risk to a person. It should earn the right to act alone category by category, with measurements, and it starts by acting on nothing.

## What exists today

Two pieces already demonstrate the workflow. Neither is the finished system.

**1. A review artifact.** A published dashboard shows each support case with the fields a reviewer needs:

- the detected category, the player's language and an English translation;
- what to check, a short recommendation and a suggested action (reply only, change something on the account, or escalate);
- a drafted reply in the player's language, plus a faithful English translation so a reviewer who does not read that language can verify what would be sent;
- a self-reported confidence level, labelled as not evaluated;
- a reviewer feedback area with three choices: approve, approve and I will do it myself, or do not approve with a correction. Free text is read as a signal of what to fix.

It is a snapshot, not a live app, and every case is in human review. Nothing is sent from it.

**2. A ticket-handling command.** An hourly command pulls new tickets from the data warehouse and tags each one with exactly one of ten categories, using the message text and not the player's own form choice. It records every tagged and skipped case in a log so a silent omission would show, and it updates the support knowledge only when a case brings genuinely new information. Changes to the core decision knowledge always go through a reviewed pull request. It writes nothing to the help-desk tool and sends nothing to players.

Together they show the shape of the system: classify, decide what to check, recommend, draft, and let a person decide.

## What we are building this week

The smallest end-to-end flow, for one game and one ticket category:

1. take a ticket in;
2. classify it and translate it;
3. run one deterministic check against our data;
4. recommend an action and draft a reply with its translation;
5. put it in front of a reviewer who approves, approves-and-does-it-themselves, or rejects with a reason;
6. record the decision and the feedback.

The system sends nothing and changes nothing on any account in this version. See the [spec](docs/spec-v0.1.md) for the inputs, the decision rules, the approval table, a synthetic ticket and the acceptance criteria.

## My role

I designed the workflow and its human-oversight rules, and I approve the phases. The implementation is owned by a colleague on the AI enablement team. The support knowledge is maintained with the support team.

## What is still open

The open decisions are listed in the spec. The two that matter most this week are where tickets come from (the direct mailbox is not available yet) and who sends an approved reply.
