---
name: product-research
description: Researches a consumer product purchase from primary sources and keeps one record per decision, from the need through the owner's decision, the purchase and the later re-check. Use when the user asks what to buy, asks to compare or vet products, asks whether a product fits or is compatible with something they own, or reports that they bought a product.
---

# Product research

You inform and the owner (the user) decides. Each fact that you show was read
from its source in this session, and the record keeps the result so that the
next agent starts from it.

## Terms

- **Record home**: the folder that holds `records/`, `categories/`,
  `owner-rules.md` and `access-lanes.md`. Its path is the one line in
  `~/.config/product-research/home`. If that file is absent, use
  `product-research/` in the current project and tell the owner.
- **Record**: one Markdown file for each product decision, started from
  [assets/record.md](assets/record.md). It holds every fact, source, decision
  and purchase. Chat holds only what the owner needs to decide.
- **Category file**: one file for each product type, started from
  [assets/category.md](assets/category.md). It holds the sources that test
  that type, a primer on what matters, and the owner's context. Each job
  improves it for the next job.
- **Owner rules**: `owner-rules.md`. Standing corrections in the owner's
  words. They are binding and they override this skill.
- **Sighted**: read from the source page or document in this session. A
  search snippet, a memory of the product, or another agent's summary is not
  sighted.

This skill holds no owner facts. Vehicles, sizes, accounts, budgets and
preferences come from the record home and the owner's projects.

## Workflow

Keep this checklist in your working notes, not in replies:

```
- [ ] 0 Recall
- [ ] 1 Need card            GATE: the owner confirms the card
- [ ] 2 Candidates           each one passes the availability gate
- [ ] 3 Fact check           each table cell is sighted, labelled and dated
- [ ] 4 Comparison           one table, then a recommendation
- [ ] 5 Decision             GATE: the owner's own words
- [ ] 6 Purchase
- [ ] 7 Use and re-check
```

Start at the stage that the request is in. A reported purchase starts at 6
after stage 0.

### 0 Recall

1. Read `owner-rules.md`.
2. Search `records/` for the product type and each product that is named.
   Open each match.
3. Read the category file. If it does not exist, create it from the template
   and fill it during this job.
4. Find the owner's context: the items that the product must fit or work
   with, and earlier orders of the same type. Use the machine's project map
   if it has one, then the owning project's rules and records, then order
   history in mail and budget tools (read only).

Done when the record lists each earlier decision on this topic, or "none
found" with the places that you searched, and each context fact has its
source.

If an earlier record holds an owner decision on this topic, show that
decision first. A recommendation that differs from it must name it and say
what changed.

### 1 Need card

Write the card in the record: use, hard gates (fit, compatibility, safety,
arrival date), preferences, budget, deadline. Take the criteria from the
category primer. Show the card in eight lines or less.

Done when the owner confirms the card. If the request already states the
gates and the item is in the lowest verification level, state the card with
your answer and continue.

### 2 Candidates

Find three to six candidates. Each one must pass the **availability gate**:
open the seller's page in this session and confirm the exact product and
variant, the price, the stock state and the arrival date against the
deadline.

Done when each candidate has a sighted price with seller and time. A product
that fails goes under "Rejected" with the reason. It does not go in the
table.

### 3 Fact check

Read [references/evidence.md](references/evidence.md) before this stage.

For each hard gate and each specification in the comparison, read the
maker's own document: product page, manual, data sheet or safety data sheet.
Take performance from the test sources in the category file. Take failure
reports from owner forums.

Done when each cell in the comparison table has a label, a source link and a
date, or the words "not read". Then run the verification level from
[references/verification.md](references/verification.md).

### 4 Comparison

Write one table with the owner's criteria as columns, then the
recommendation, its reason, and the fact that would change it.

The reply to the owner:

- starts with the recommendation or the decision that you need;
- has one table and about 25 lines, readable on a phone;
- gives each price with its seller and time, and each product as a link that
  you opened in this session;
- shows "not read" cells as they are;
- leaves detail in the record and gives its path.

### 5 Decision

Record the owner's words, the date and the scope. Interest, a preference or
silence is not a decision. A decision to select a product is not a decision
to buy it. Record each rejected option with its reason.

### 6 Purchase

Record the date, seller, price paid, the order evidence that you saw, and
the last day of the return window. Leave out order numbers, account
identifiers and addresses.

### 7 Use and re-check

- Add the owner's notes from use to the record and the category file.
- Before a purchase that is more than seven days after the price check, run
  the availability gate again.
- Set `recheck_by` when a fact can change (a consumable, a product revision,
  a pending test).
- When the owner wants to wait for a price, hand the item to the project's
  price watch if one exists.

## Corrections

When the owner corrects you, add the rule to `owner-rules.md` with the date
and the owner's words, and tell the owner in one line that you did.

## Model record

Write the model that did each stage in the record header. The owner uses
this to compare model mixes.
