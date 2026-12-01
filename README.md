# Week 8 check answers

1. Validate first so a bad sale fails before anything is written. No balance change without a matching sale and stock update.
2. The transaction stays open with partial writes pending. Stock, balance and sale can end up inconsistent, and the next BEGIN fails.
3. To stop double-taps on slow connections recording the sale twice and dropping stock twice.
4. git revert. It adds a new commit that undoes the break and keeps history intact. reset rewrites history others have pulled.
5. Time-zone bug:
   1) Reproduce: a sale at 00:30 shows in yesterday's report.
   2) Read the trace/code: find the report repository's date filter.
   3) Guess and check: a breakpoint shows toISOString() returns the UTC date.
   4) Fix the cause: store and filter dates in Africa/Douala.
   5) Add a test for a sale between 00:00 and 01:00.-