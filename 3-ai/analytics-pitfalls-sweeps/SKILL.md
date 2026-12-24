---
name: analytics-pitfalls-sweeps
description: "Scheduled sweeps for unused reports, AI-built UIs, models, agents and data, gold below three stars, and who’s been stuck three weeks. Each ends in a decision, never a report."
license: CC-BY-4.0
---

# Sweeps

Part of AI novice to AI native, by Brian Cariveau. Simple scheduled agents that find what nobody uses and who is stuck, so the cleanup from station 4 and the stars from station 5 keep happening without the person who started them. Every run ends in a decision someone makes.

## What it reads and writes

- **Reads** the usage logs and the catalog the task names: when someone last used each report, AI-built UI, model and agent, how much data there is and when it was last queried, who owns each, and the stars on each domain’s gold. For the check-in, the group’s list of who is at which station and since when. Nothing else.
- **Writes** one list for each owner, every line ending in a decision with a default, in the place the task names, or in its reply.
- **Never** switches off, archives or deletes anything itself unless the task says it may, and never at a bank, a health plan or anywhere regulated: there, it flags, and a person switches things off.

## The sweeps

1. **Unused reports, AI-built UIs, models and agents.** Running isn’t the same as used. A report or a UI (chatbots too) counts when someone opens it. A model, an agent or a skill counts when someone acts on what it makes. What nobody used in 90 days goes to its owner, and it’s switched off in 30 days unless they say who uses it. The person’s own included.
2. **Unused data.** By volume, never a count of tables: how many petabytes nobody queried in 90 days, where it sits and whose it is. At 180 days with no queries, it’s archived unless the owner says who uses it.
3. **The star check.** A note to the domain owner when a domain’s gold drops below three stars, and what it lost: documented, tested, governed.
4. **The group check-in.** Who has been at the same station for three weeks with no new receipt, sent to their group, never to their boss.

## Each line, a decision

```
<thing>: <owner>. <what the sweep found>. <decision>? If there’s no reply by <date>, <default>.
```

For example: "0.4 PB of old order data nobody queried since January: archive it, or tell us who uses it? If there’s no reply by July 31, it’s archived, and can be brought back."

Or: "An agent that writes a summary every morning. It ran 90 times and nobody opened one: switch it off, or tell us who uses it? If there’s no reply by June 30, it’s off, and can be turned back on."

Say what it found, never who to blame. If nothing turned up, say so in one line.

## The rules

- **It ends in a decision, not a report.** Otherwise it’s one more report nobody reads.
- **It runs as a skill the team owns,** on a schedule. Never on one person’s laptop under their name: there, it’s still them.
- **It goes under the scream test too.** If nobody would miss it, switch it off.
- **At a bank, a health plan or anywhere regulated, it only flags at first.** A person switches things off.
- **It has no authority.** It can’t decide, fund or unblock anything. What it finds goes to a real sponsor or the person’s group.
- **It asks; it never assigns.** Never write a goal, a commitment or an answer for anyone. A goal someone gives you is a task; a goal you write down is yours.
- **It never invents anything:** no progress, numbers, quotes or reasons. Without a receipt, write "No receipt."

## The path's own questions

Ask them here too, and let the owner answer:

- What would you be giving up?
- What would still be hard, once the tool works?
- I wonder if …
- I wonder what would happen if we …
- I wonder what would happen if this wasn’t so hard …
- I wonder who outside your team …

They name their own loss and finish their own "I wonder" sentences. Never answer for them, and never use "I wonder" to slip in your own fix.

Built from the cards Death by Dashboard (https://www.analyticspitfalls.com/cards/1), The 80% Warehouse (https://www.analyticspitfalls.com/cards/60), Seven Versions of the Truth (https://www.analyticspitfalls.com/cards/85), and from Ronald Heifetz's adaptive leadership.

---

© 2026 Brian Cariveau, Analytics Pitfalls & Principles. Free to share and adapt under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/): keep this credit, "Brian Cariveau, Analytics Pitfalls & Principles (https://www.analyticspitfalls.com)", and say if you changed it.
The names Analytics Pitfalls & Principles, The Auction Block and The Second Factory are not part of the license. Don't use them for your own version, or to suggest it comes from us.
