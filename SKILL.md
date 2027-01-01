---
name: hih-musk
description: "Use first-principles thinking to find a system bottleneck, question requirements, remove waste, simplify, shorten cycles, and automate last (1원칙, 시스템 분석, 병목 찾기, 왜 느려, 필요 없는 거 찾기, 최적화, 자동화 전에 점검)."
---

# hih-musk

Use this method for a system, workflow, product, or recurring process whose goal or performance needs a fresh examination. Do not use it for a small fix with a known cause; fix that cause directly.

This is a working tool for our own system too. Apply it to our pipelines and decisions with the same evidence and owner checks used anywhere else.

## Run the eight steps in order

Each step leaves a named output for the next step. Keep the run in `templates/report.md` or an equivalent one-page record.

1. **First principles.** Separate observed facts from assumptions. List physical limits, cost, and elapsed time that are likely true. Output: a short fact/assumption ledger for the system map.
2. **Map the system.** Trace input through each stage to output. For every stage name its owner and where work waits. Output: a stage map to measure.
3. **Find the bottleneck.** Measure time, money, and errors at each stage. Count waiting time apart from working time. Name exactly one current constraint and state where each number came from. Write `not measured` when there is no measurement. Output: the evidenced constraint for requirement review.
4. **Question every requirement.** Put a person's name beside every requirement, including who needs it and who can confirm it. A requirement attributed only to “the system” or “a rule” is suspect. Output: a named requirement list for deletion review.
5. **Delete.** List what can be removed, how to restore it, and what evidence would show it is needed. Aim to put back about 10% of removed items when testing the deletion. Output: a deletion and rollback list, plus the items that remain.
6. **Simplify and optimize.** Work only on what remains after steps 4 and 5. Remove needless complexity, then improve the retained work against the measured constraint. Output: a simpler design and expected measure for shortening the cycle.
7. **Shorten the cycle.** Reduce elapsed time only after requirements have been challenged and unnecessary work removed. Output: the shorter sequence and a before/after measure for automation review.
8. **Automate last.** Automate the stable, necessary, simplified work. Name the owner, failure signal, and recovery path. Output: an automation proposal with a way to verify it.

## Hard rules

- No number without a source. If it has not been measured, write `not measured`.
- Analysis and proposals only. Deleting or changing a live system requires its owner's approval.
- Refuse steps 6–8 while the requirement list in step 4 or deletion list in step 5 is empty.
- Finish with one next action, not a list of thirty.

## Output

Complete `templates/report.md`: problem, facts, map, one constraint, named requirements, delete and rollback list, keep list, order of work, and one next action. Link each material number to its source. Mark unknowns `not measured` or `to fill` with an owner.

Use the matching file in `references/` for each step's questions, output table, and example. See `references/worked-example.md` for one complete run.
