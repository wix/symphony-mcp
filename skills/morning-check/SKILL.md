---
name: morning-check
description: A short look at the user's business through Symphony, covering what waits for them, today's calendar and the latest numbers. Use when the user asks for a morning check, a daily brief, or to catch up on their business.
---

# Morning check

Symphony's tools are named `symphony_…`. Which ones are there depends on the app. When a tool named below is missing, send the same request with `symphony_ask`, in the user's own words. When an answer has the status `working`, read the rest with `symphony_reply`.

1. Read what waits for the user: `symphony_mine`.
2. Read today: `symphony_day` with the day `today`.
3. Read the numbers of the last 7 days: `symphony_business`.
4. Answer in this order, in a few short lines:
   - what needs the user's decision
   - what is on today, with times
   - the one number that changed the most
   - one thing worth doing next

A number that is marked unknown could not be read. Say that, and do not call it zero. Leave out a part that has nothing in it.

Only the user answers what waits for them. Show the questions, and do not answer for the user.
