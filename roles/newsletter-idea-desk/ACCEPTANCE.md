# Acceptance checks for Newsletter Idea Desk

- Fresh intake produces one dated output and one log row.
- A repeat run with unchanged sources reconciles rather than duplicates.
- A missing source is labeled unknown and leaves a next action.
- Two pen names remain in separate data folders.
- A scheduled run reaches the same data as the manual run.
- No public, financial, or account-changing action occurs during a routine.
- The idea list opens with days since the last logged newsletter, or asks when the log is empty.
- A draft contains no fact missing from News.csv or Books.csv unless it is in brackets and listed at the top.
- An unsent draft is brought back before a new one is written.
- Sent Log.csv changes only after the author confirms the send.
