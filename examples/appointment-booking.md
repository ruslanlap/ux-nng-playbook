# Example: mobile clinic booking

**English** · [Українська](appointment-booking.uk.md)

Illustrative scenario, not participant research. A first-time patient needs to book a clinic visit on a phone. The only artifact is a description of a screenshot: a date picker, three unlabeled gray dots beside dates, and a Next button. The meaning of the dots and what happens after Next are unknown.

## Design

Choose a bookable date and time → enter required details → review → submit → see a confirmed booking only after the system confirms it. Show a no-slots alternative. If a slot is taken during submission, preserve the entered details and offer other times. If the result is uncertain, provide a status check rather than inviting a second booking. Label date and time choices in visible text and expose selection to assistive technology.

**Acceptance check:** With dummy details, take the selected slot out of inventory before submission. The patient sees that the slot is unavailable, can choose another without retyping, and does not receive a false confirmation.

```mermaid
flowchart TD
  accTitle: Proposed clinic booking flow
  accDescr: Choose a time, review and submit. Confirm only on success; preserve details if the slot is gone, or check status after a timeout.
  A["Choose a time"] --> B["Enter details and review"] --> C["Submit"]
  C -->|Confirmed| D["Show confirmation"]
  C -->|Slot taken| E["Keep details and offer another time"] --> A
  C -->|Timeout| F["Check booking status before retrying"]
```

## Audit

- **Medium · Observed in the supplied description · Date picker:** The dots have no visible explanation. A first-time patient may not know which dates to inspect. **Heuristic:** make relevant options recognizable. **Fix:** verify what the marks mean, then communicate it in text. **Retest:** ask someone to identify a suitable date without explaining the marks.
- **Potential high impact · Not checked · Submission:** The screenshot does not establish how the system handles a lost connection after submission. **Verify:** simulate a timeout in staging and check whether the booking status is recoverable without creating a duplicate.

**Audit TODO**

- [ ] **Medium · Fix · Date picker:** Explain what the dots mean in text. **Done when:** a first-time user can pick a suitable date without help.
- [ ] **Potential high impact · Verify · Submission:** Simulate a timeout in staging. **Done when:** booking status and any duplicate are recorded.

## Usability-test plan

**Question:** Can first-time mobile users recover when a selected time becomes unavailable and tell whether they have booked? Include people who use relevant assistive technology. Use a staging prototype and dummy details; request consent before recording.

**Participant script:** “You need a clinic visit next week. You work mornings, so find an afternoon appointment that suits you. Show what you would do until you're sure whether you have a booking.”

**Moderator only:** Make the first chosen slot unavailable at submission. Unassisted success means choosing another qualifying time and correctly stating whether the booking is confirmed. Record the outcome, any help, and the screen where confusion started. If anyone believes they are booked when they are not, fix the status and recovery copy, then repeat the same task.

- [ ] Prepare a staging prototype with dummy data and a way to trigger slot loss.
- [ ] Recruit first-time mobile users, including users of relevant assistive technology.
- [ ] Run sessions and record completion, assistance, and perceived booking status.
- [ ] Review evidence, decide what to change, and retest the same task.
