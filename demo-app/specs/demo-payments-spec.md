---
spec: demo-payments
version: 0.1
status: draft
owner: ba-1
tickets: [DEMO-150]
---

# Payments

## 1. Purpose

An applicant who finishes a gig has no way to find out what they are owed or
when it arrives. Operations key the hours into a spreadsheet, send it to
finance on a Friday, and finance pay the following week. Because nobody can
answer "when do I get paid", applicants ring the operations desk to ask, which
is the call the desk takes most often.

## 2. Scope

**In scope**

- Showing an applicant what they are owed for gigs they have finished
- Showing an applicant when each payment is expected
- Operations confirming a gig as completed, which is what makes it payable
- Holding a payment when a confirmed gig is disputed

**Out of scope**

- Releasing the money. Finance continue to do that, and nothing pays out by
  itself.
- Calculating the rate for a gig. The rate is agreed when the gig is offered.
- Invoicing, tax handling and anything in the finance system itself
- Resolving a dispute. This only holds the payment while one is open.

## 3. Users

- **Applicant** — wants to know what they are owed and when it arrives
- **Operations** — confirm that a gig was actually completed
- **Finance** — review what is payable and release it in one go

## 4. Requirements

### PAY-001 · See what is owed for completed gigs

**Requirement:** The system must show an applicant the total they are owed for
gigs that operations have confirmed as completed.

**Status:** Active

**Acceptance criteria:**

- PAY-001.1 Given an applicant has two confirmed gigs and no payments yet, when they open their payments view, then the total shown is the sum of those two gigs.
- PAY-001.2 Given an applicant has a gig that operations have not confirmed, when they open their payments view, then that gig is not counted in the total.
- PAY-001.3 Given an applicant has no confirmed gigs, when they open their payments view, then they are shown that nothing is currently owed.

### PAY-002 · See when a payment is expected

**Requirement:** The system must show an applicant the date each confirmed gig
is expected to be paid by.

**Status:** Active

**Acceptance criteria:**

- PAY-002.1 Given a gig was confirmed on a working day, when the applicant views it, then the expected date shown is the payment term after the confirmation date.
- PAY-002.2 Given a payment has already been released, when the applicant views it, then the date it was paid is shown instead of an expected date.

### PAY-003 · Operations confirm completion

**Requirement:** The system must let operations confirm that a gig was
completed, and a gig must not be payable until they have.

**Status:** Active

**Acceptance criteria:**

- PAY-003.1 Given a gig whose end time has passed, when operations confirm it, then it becomes payable and the applicant can see it.
- PAY-003.2 Given a gig nobody has confirmed, when finance look at what is payable, then that gig is not in the list.
- PAY-003.3 Given an applicant tries to confirm their own gig, when they attempt it, then they are refused: only operations confirm completion.

### PAY-004 · Finance release the money

**Requirement:** The system must never release a payment on its own. Finance
review what is payable and release it.

**Status:** Active

**Acceptance criteria:**

- PAY-004.1 Given gigs are payable, when no one from finance has released them, then no payment is sent however long they have been payable.
- PAY-004.2 Given finance release a set of payable gigs, when the release is recorded, then every gig in it is marked as paid with the date.

### PAY-005 · A disputed gig is held, not reversed

**Requirement:** The system must hold payment for a confirmed gig while a
dispute about it is open, rather than paying it and recovering the money
afterwards.

**Status:** Active

**Acceptance criteria:**

- PAY-005.1 Given a confirmed gig with an open dispute, when finance review what is payable, then that gig is excluded and shown as held.
- PAY-005.2 Given a dispute is closed in the applicant's favour, when finance next review, then the gig is payable again.
- PAY-005.3 Given a gig was already paid, when a dispute is raised, then no automatic recovery is attempted and the gig is flagged for finance.

## 5. Limits and targets

| What | Value | Unit | Requirement |
|---|---|---|---|
| Payment term | 10 | working days from confirmation | PAY-002 |

## 6. Sensitive data

**Categories touched:** personal, financial

**Why it is needed:** An applicant is shown amounts owed against their own
account, so the view is tied to who they are. No bank or card details are held
here — finance hold those in the finance system, which is out of scope.

## 7. Assumptions and dependencies

- Operations already know when a gig has ended; this adds the confirmation
  step, not the scheduling.
- The rate for a gig is already agreed and recorded when the gig is offered.
- Finance will take the payable list from this system rather than the
  spreadsheet they use today. This needs confirming with finance before design.
- How long a payment stays held while a dispute is open is not stated in the
  request. The operations lead needs to decide it before design starts.

## Change log

| Version | Ticket | Requirements |
|---|---|---|
| 0.1 | DEMO-150 | PAY-001 to PAY-005 created |
