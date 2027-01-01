# Step 7: Shorten the cycle

Only shorten the cycle after requirements have been challenged and unnecessary work removed.

## Questions

- What is the measured end-to-end elapsed time before the change?
- Which retained waits or handoffs can be shortened?
- Who owns each proposed change?
- What is the expected elapsed time afterward, and how will it be measured?
- Does the change preserve every named requirement?
- What is the rollback signal?

## Output table

| Cycle segment | Owner | Before | Proposed after | Measure / rollback signal |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |
| Review queue | Lee | 3-day median, ticket log | 1-day target | Weekly median; restore routing if required checks are skipped |

## Generic example

With duplicate approvals removed, schedule the single required reviewer at a fixed daily handoff. Measure end-to-end elapsed time over comparable requests.

## Source

Lex Fridman Podcast #438, 48:01: “speed things up until it's off” https://www.youtube.com/watch?v=Kbk9BiPhm7o&t=2881s
