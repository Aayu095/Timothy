# Timothy

**Leadership is a baton, not a throne.**

Timothy helps a local church raise its next leaders from within its own people — before it needs them.

> "And what you have heard from me in the presence of many witnesses entrust to faithful people, who will be able to teach others also." — 2 Timothy 2:2

## The problem

When pastors are asked what they most need to work on, the answer is not money, buildings or technology. In Lifeway Research's *Greatest Needs of Pastors* study (1,000 pastors surveyed), the single most-cited need was **developing leaders and volunteers — 77%**. Barna's research adds the other half: **79% of pastors believe churches are falling short in training the next generation of leaders**, while only 16% of senior pastors are under 40.

Most churches run on a handful of faithful people. If the pastor fell ill for a month, many churches honestly could not say who would lead. Churches rarely die for lack of members. They stall for lack of leaders — and leaders are almost never hired. They are raised, one person at a time, by someone who noticed them, asked them personally, and walked with them as they grew.

That noticing, asking and walking is what Timothy is built around.

## What Timothy does

One flow, four legs of a relay:

1. **Nominate** — The pastor names two or three people in whom they have noticed something: reliability, warmth, a gift with children, a steady presence. The noticing belongs to the pastor. Timothy never scores, ranks or judges anyone.
2. **The Pathway** — Each nominated person gets a 90-day pathway in four exchanges, mirroring the four hands of 2 Timothy 2:2:
   - **I. Watch the Carrier** — serve alongside the current leader
   - **II. Carry It Together** — share real responsibility, supported
   - **III. Carry It Watched** — lead, with the leader present
   - **IV. Carry It — and Pass It On** — lead, and begin noticing the next person
   Each exchange carries concrete weekly steps shaped to the person's ministry area (children's ministry, welcome & tech, small groups) and one mentor check-in.
3. **The Ask** — Most people never lead because nobody ever asked them personally. Timothy drafts the invitation as a letter the pastor edits and speaks themselves: the specific strength that was noticed, the invitation, the support promised, and a genuinely free "no" — *an easy no is a good no.*
4. **The Relay Board** — The pastor sees how far each baton has travelled. It tracks the pathway. It never scores the person.

## Principles

- **The pastor nominates.** No algorithm decides who has leadership in them. That discernment stays where it belongs.
- **A free no is honoured.** An invitation that cannot be declined is not an invitation.
- **Nothing is ever auto-sent.** Timothy prepares; the pastor speaks, personally.
- **Fictional people only in the demo.** The demo church (Grace Community Church) and everyone in it are invented, so anyone can explore safely.

## Where the AI helps

Timothy uses AI in two places, both inside the product:

- **Drafting the Ask** — the invitation letter is drafted by AI from the person's details (ministry area, availability, the strength the pastor noticed), always including the freedom to say no. The pastor edits every word and speaks personally; Timothy never sends anything.
- **Personalising the pathway** — the 12 steps of the 90-day pathway can be personalised by AI to the person's ministry area and availability.

If the AI is unreachable, Timothy quietly falls back to its built-in guide text — the flow never breaks. And the boundary is fixed: AI never chooses the people, never judges anyone's faith, and never speaks to anyone. The pastor does.

## Running it

Timothy is a single self-contained page — no build step, no accounts, no server.

```bash
# any static server works
python3 -m http.server 8000
# then open http://localhost:8000
```

State (steps checked, letters edited, people added) is kept in the browser's local storage.

## Sources

- Lifeway Research, *Greatest Needs of Pastors* (2022) — developing leaders and volunteers cited by 77% of pastors; fostering connections with unchurched people 76%; people's apathy or lack of commitment 75%.
- Barna Group, *The Resilient Pastor* research (2022), via Vanderbloemen's 2026 leadership-challenges summary — 79% of pastors say churches are falling short of their responsibility to train the next generation of leaders; 16% of senior pastors are 40 or younger.

## Licence

MIT
