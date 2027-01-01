# Step 5: Delete

## Questions

- What can be removed from the current flow?
- Which named person owns the item or requirement?
- How can the item be restored if deletion causes harm?
- What observable signal would prove it is needed?
- What is the smallest safe trial and its rollback point?
- Did the trial put back about 10% of removed items, or is the deletion review too timid?

## Output table

| Candidate to remove | Owner | Rollback | Signal that it is needed | Trial result |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |
| Duplicate status email | Dana, workflow owner | Re-enable existing notification rule | Requesters miss a required status update | Pending measured trial |

## Generic example

Try removing a duplicate notification in a reversible test. Restore it if a named user misses a status they need; record the signal and the result instead of assuming success.

## Source

Everyday Astronaut, “Starbase Tour with Elon Musk [PART 1 // Summer 2021],” 16:51: “adding things back in 10% of the time” https://www.youtube.com/watch?v=t705r8ICkRw&t=1011s

Lex Fridman Podcast #438, 44:08: “put back at least 10%” https://www.youtube.com/watch?v=Kbk9BiPhm7o&t=2648s
