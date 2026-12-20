# BeachSup spec v0.1

A short, buildable spec for the first end-to-end version. Everything in the examples is synthetic.

**Labels used below:** **[Today]** exists in a pilot. **[This week]** is planned for this build. **[Open]** is a decision still to be made.

## 1. Scope of v0.1

- One game, one ticket category, one reviewer interface.
- The system **reads, classifies, checks, recommends and drafts**. It does **not** send a reply, change an account or grant anything.
- Every case goes to a human. No category answers on its own.

## 2. What the system reads

### From a ticket

| Field | Use |
|---|---|
| Ticket id | Join key; makes a re-run idempotent |
| Player id | Needed for any data check. May be missing; see section 3 |
| Message text (all messages in the case, in order) | The only basis for classification |
| Language | Recorded, so the reply is written in it |
| Platform and player tier | Used for escalation and compensation guidance |
| Time received | Ordering and freshness |
| The player's own subject choice from the contact form | A tie-breaker at most, never the decision |

[Today] The hourly command and the review artifact read these fields from the warehouse. [Open] Reading the support mailbox directly is not available yet.

### Support knowledge it uses

- **A category taxonomy.** Ten categories (refund or purchase lock, perceived unfair play, freeze or disconnection, purchase not received, account, events and rewards, game rules, technical or ads, abuse, untagged), with collision rules for tickets that fit two. [Today]
- **What support is allowed to do.** A defined list of permitted actions, with real-money refunds outside it. [Today]
- **Compensation guidance by player tier.** Used as a reference band, never as a promise. [Today]
- **Reply voice.** Standard wording and tone. [Today]
- **A decision tree per category.** Branches for what to check and what to do. [Today for the main categories]
- **Deterministic checks (resolvers).** Code that queries our data and returns facts. [Today for one category; the others are not built]

## 3. How it decides what to do next

1. **Classify.** Choose exactly one category from the message text. A message that fits nowhere is `untagged`, not forced into a category. Non-English text is normal and is classified by meaning. Abuse is tagged as abuse. [Today]
2. **Missing player id.** Classify anyway. The reply asks for the id, and the case is flagged "needs id" so nobody treats it as resolvable. [Today]
3. **Decide what to check.** From the category's decision tree: what data would confirm or refute the claim. [Today as text; as code for one category]
4. **Run the check, if a resolver exists.** The model may say what to check, but the result comes from code, never from the model. If no resolver exists, the case shows "not yet checked". [Today for one category]
5. **Recommend an action.** One of:
   - `REPLY_ONLY`: nothing in our systems needs to change;
   - `ADMIN_UPDATE`: a credit or account change may be warranted once verified;
   - `ESCALATE`: top-tier players, large amounts, or anything ambiguous. [Today]
6. **Self-report confidence** (low, medium or high), conservative for money, account actions and high-tier players. Labelled as not evaluated. [Today]

**When it acts and when it hands off.** In v0.1 it never acts on a player or an account. It always hands off: `REPLY_ONLY` goes to a reviewer to approve a draft, `ADMIN_UPDATE` goes to a person who verifies and makes the change, and `ESCALATE` goes to a person with the full case. When it is unsure, the confidence is low and the recommendation is escalate.

## 4. What it produces, and what needs a person

Per case: category, language, an English summary, what to check, the check result (if any), a recommendation, a recommended action, a draft reply in the player's language, a faithful English translation of that draft, and a confidence level.

| Output or action | Needs human approval? |
|---|---|
| Category tag (internal label) | No, but a person spot-checks early runs against the help-desk tool |
| English summary and translation | No (they are aids for the reviewer) |
| Draft reply | **Yes. v0.1 sends nothing; a person reviews and sends** |
| Compensation or credit (`ADMIN_UPDATE`) | **Yes. A person verifies and applies it** |
| Escalation | **Yes. It is a handoff to a person** |
| Any refund of real money | **Never done by the system** |
| Any account deletion or purchase unlock | **Never done by the system** |
| Change to the decision knowledge | **Yes. A reviewed pull request** |
| Automatic sending for a category | **None exists.** The list starts empty |

**Rule for drafts:** a draft never states a confirmed amount. If compensation may apply, it says the case is being reviewed. It may cite a tier band only as a reference.

**Reviewer actions:** approve, approve and I will do it myself, or do not approve with a correction. Free text is read as a signal of what to fix. [Today in the artifact; this week in the build]

[Open] **When may a category graduate to automatic sending?** The proposal is a run of consecutive unchanged approvals, limited to informational categories that change nothing. The threshold is not set.

## 5. The smallest end-to-end flow for this week

[This week] One game, one category (events and rewards, because a resolver already exists for a missed-prize complaint).

1. **Ingest.** Read a ticket.
2. **Classify and translate.** Category, language, English summary.
3. **Check.** Run the resolver and attach its output.
4. **Recommend and draft.** Action plus a reply in the player's language, with its English translation.
5. **Review.** Show it to a reviewer with the three actions above.
6. **Record.** Store the decision, the free-text feedback and the version of the knowledge used.

### Synthetic ticket

> **Ticket T-1042.** Player 100234, tier: mid, platform: phone, language: Romanian.
> **Form subject chosen by the player:** "Technical problem".
> **Message:** "Am cumpărat Calendarul de cadouri acum 5 zile, dar am primit doar 3 cadouri."
> **English translation:** "I bought the Gift Calendar 5 days ago, but I only received 3 gifts."

Expected record:

| Field | Value |
|---|---|
| Category | Events and rewards (not "technical", despite the form choice) |
| Language | Romanian |
| English summary | Player bought a gift calendar 5 days ago and has received fewer gifts than expected |
| What to check | Purchase exists and is not refunded; gifts owed so far; gifts received |
| Check result (from the resolver, synthetic) | Owed so far: 5 gifts. Received: 3. Missing: 2 |
| Recommended action | `ADMIN_UPDATE`: a grant may be warranted once a person verifies |
| Confidence | Medium |
| Draft reply (Romanian) | "Bună ziua, ne pare rău pentru neplăcere. Verificăm acum calendarul de cadouri cumpărat și revenim cu un răspuns în cel mai scurt timp." |
| Draft reply (English) | "Hello, we are sorry for the inconvenience. We are checking the gift calendar you bought now and will get back to you as soon as possible." |
| Approval needed | Yes: the reply and the grant |

### Acceptance criteria

1. T-1042 is classified as one category, with language and an English summary, and the category follows the message text, not the form subject.
2. The check result in the record comes from code. The model's text never states what the data says.
3. The draft contains no confirmed amount and says the case is being reviewed.
4. The draft has a faithful English translation next to it.
5. The recommended action is `ADMIN_UPDATE` and is shown as needing a person. Nothing is sent and nothing is changed.
6. A reviewer can choose approve, approve and do it myself, or reject with a reason, and the choice and any free text are stored with the ticket.
7. A ticket with no player id is still classified, the draft asks for the id, and the case is flagged.
8. Running the same ticket twice does not create a second record.

## 6. Status summary

| Piece | Status |
|---|---|
| Hourly pull and tagging into ten categories, with a per-case log | [Today] pilot |
| Review artifact with draft, translation, recommended action and three reviewer choices | [Today] snapshot, not live |
| One deterministic resolver (missed-prize complaint) | [Today] |
| Classify, check, recommend and draft in one flow, with reviewer actions stored | [This week] |
| Resolvers for other categories | [Open] some depend on an internal tool that has no API |
| Direct mailbox read | [Open] not available yet |
| Sending a reply or changing an account | Not in v0.1 |
| Automatic sending for any category | Not planned for v0.1 |

## 7. Decisions still open

1. **Ticket source.** Keep reading the warehouse table, or switch to the mailbox once access exists.
2. **Who sends an approved reply.** A person in the help-desk tool, or the system after approval.
3. **Where review happens.** A static snapshot, or a live interface that stores decisions.
4. **First category and game.** This spec assumes events and rewards in one game.
5. **Graduation rule** for automatic sending (section 4).
6. **Translation.** It is generated inside the draft step today. Decide whether it should also be a separate, tested capability.

## 8. Differences between the two sources

- **The command tags only. The artifact drafts.** The hourly command assigns a category and records it. The classification, recommendation and draft come from a separate prompt behind the artifact. The two are not yet one flow, which is what this week joins.
- **Feedback exists only in the artifact.** The reviewer choices live there. The command has no human decision step beyond the first-days manual check.
- **Names.** Older material calls the project by an earlier name. This spec uses BeachSup.
- **Translation.** The artifact shows English translations of messages and drafts, but a status review describes translation as not built. Reading the sources together, translation exists as part of the draft step and not as a stand-alone capability.
