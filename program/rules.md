# Program Rules

How tasks, scoring and rewards work in the Orbinum Ambassador Program. To submit your monthly report, see [How to report](../guides/reporting.md).

- [Tasks at a glance](#tasks-at-a-glance)
- [Core tasks](#core-tasks-mandatory)
- [Optional tasks](#optional-tasks-up-to-2-per-month)
- [Scoring and rewards](#scoring-and-rewards)
- [Reward pool](#reward-pool)
- [Trial period and status](#trial-period-and-status)
- [What we expect from ambassadors](#what-we-expect-from-ambassadors)

---

## Tasks at a glance

Every month you complete **both core tasks** and **up to 2 optional tasks**. Each task is worth up to **25 points**.

| ID | Task | Type | Required quantity |
| --- | --- | --- | --- |
| CM | Community Management | Core | Day to day |
| SM | Social Media Engagement | Core | 2 posts per week |
| DOC | Documentation Contribution | Optional | 1 per month |
| CC | Content Creation | Optional | 1 per month |
| EM | Event Management | Optional | 1 per month |
| BD | Business Development | Optional | 1 per month |
| VAL | Validator Operations | Optional (node operators) | Day to day |

For any other type of contribution, contact the team first.

---

## Core tasks (mandatory)

### CM — Community Management

Support your local community by answering questions and sharing accurate information. This includes **translating official announcements and articles** into your local language. If your local community is small or doesn't exist yet, support the main Discord as well.

- **Install Combot** on your Telegram group so you can share monthly statistics.
- **Evaluated on:** local and Discord support, community size and activity, proactive help, relevance, and overall impact.
- **KPI:** Interaction & Growth.

### SM — Social Media Engagement

Create short, quality content or memes about Orbinum on X or other platforms, and share it with your local community.

- **Put "Orbinum Network Ambassador" on your X profile.**
- **Threads and quote posts count here**, not under CC.
- **Evaluated on:** content quality and quantity, relevance, creativity, reach and impact.
- **KPI:** Quality & Interaction.

> Relentless promotion of a specific project built on Orbinum, by being an ambassador or team member of that project, does not count.

---

## Optional tasks (up to 2 per month)

If you report more than 2, only the best 2 are scored.

### DOC — Documentation Contribution

Improve the official documentation: translate docs pages, write builder guides and quickstarts, fix errors, or produce tutorials that fill gaps. Submit it as a pull request or as a clearly structured document handed to the core team.

- **Translating announcements is CM, not DOC.** DOC is for the documentation itself.
- **Evaluated on:** accuracy, clarity, technical depth, the gap it fills, and whether it was merged or adopted.
- **KPI:** Quality & Adoption.

> This is currently the highest-leverage task in the program. Builder documentation is thin, and that is blocking developer adoption.

### CC — Content Creation

Create **original** long-form content: an article, a written or video tutorial, or an explainer.

- **X threads are scored under SM, not here.** X Articles do count as CC.
- **Only published content is scored.** Drafts and articles still under review count in the month they're published.
- Content that accurately explains the privacy architecture, selective disclosure or the compliance angle is weighted higher than general announcements.
- **Evaluated on:** quality, originality, relevance, effort and reach.
- **KPI:** Quality & Reach.

### EM — Event Management

Organise an online or in-person meetup with your local community. Plan ahead, and contact the team if you need financial support. Record the session if possible.

- **Evaluated on:** event size and participants, planning, report quality, and community impact.
- **KPI:** Quality & Engagement.

### BD — Business Development

Reach out to projects, wallets, infrastructure providers or exchanges relevant to Orbinum. Pitch Orbinum accurately, then hand the conversation over to the core team.

- **Attending an event is not BD on its own.** Report who you contacted, what you pitched and what was handed over.
- A special bonus applies when a project commits to deploying natively on Orbinum.
- **KPI:** Quality & Success.

### VAL — Validator Operations

Run an Orbinum testnet node and keep it synced and online all month. It doesn't need to be in the active validator set: what counts is your **30-day uptime**. Each month builds your track record as a node operator, which we'll look at when choosing validators for mainnet.

| 30-day uptime | Points |
| --- | --- |
| ≥ 99% | 25 |
| ≥ 97% | 20 |
| ≥ 95% | 15 |
| ≥ 90% | 10 |
| < 90% | 0 |

- **Evidence:** telemetry link, a screenshot of your **30-day** uptime, and any incidents that month.
- Members of the [Ambassador-Owned Validator](./validator.md) pilot cohort are also evaluated on monitoring, upgrade coordination, incident response and adherence to the runbook.
- **KPI:** Reliability.

---

## Scoring and rewards

- **Your reward matches your score.** 100% earns the full reward, and 50% earns half. Not participating means no reward.
- **Surplus:** any surplus in a month is split equally among ambassadors who scored **≥80%**. If nobody reaches 80%, it stays in the [Ecosystem & Foundation Treasury](https://docs.orbinum.network/economy/distribution).
- **Quarterly bonus:** an extra **30%** goes to ambassadors who average **≥90%** over a quarter.
- **Group work:** if you work with other ambassadors (for example, co-running a local group or meetup), each of you reports it individually, says it's group work, and describes your own part. Points are given individually.
- **Who scores:** the Growth Lead, with input from the core team. When the "Lead Ambassador" role is activated, a council of Lead Ambassadors may take over assessment.
- Scores and rewards are published in [`ambassadors/scores/`](../ambassadors/scores/README.md), one file per month, along with the full calculation.

## Reward pool

- **The monthly pool is fixed in advance.** Before TGE, it is the program reserve divided by the months remaining. After mainnet, it is the emissions earned by the [Ambassador-Owned Validator](./validator.md).
- **It does not grow with headcount.** The pool is divided by the total weight of the active cohort to give the base allocation. The number of seats is capped, so the base allocation cannot fall below pool ÷ seat cap.
- **Pool and seat cap are republished every quarter.**
- **Emissions decrease over time.** Staking rewards are issued era by era: 45M ORB in year 1, falling to 20M ORB in year 10, when total supply reaches 1,000,000,000 ORB. From year 11 they continue at 20M ORB a year of new issuance. The pool is largest in the first years, and the validator's share also falls as the active set grows. Please read [How emissions work](./validator.md#how-emissions-work--read-this-before-you-join) before joining.

## Trial period and status

| Status | Meaning |
| --- | --- |
| `Trial` | Your first full month. It is scored and reviewed, but not rewarded. At the end of it, both sides decide whether to continue. |
| `Active` | Trial passed. You earn monthly rewards. |
| `Validator Cohort` | Active ambassador selected for the validator pilot. |
| `Inactive` | No longer participating. |

- **No report in your trial month:** you move to `Inactive`. You can apply again later.
- **No report as `Active`:** you score 0 and earn no reward that month. Two months in a row without a report and you move to `Inactive`.

## What we expect from ambassadors

- Grow and support a community in your region.
- Translate official announcements, articles and documentation into your language.
- Help new users through the testnet and the Season 1 quests.
- Organise local meetups, and attend events on behalf of the team when possible.
- Attend the monthly ambassador call.
- Be transparent about your contributions, and follow the [Code of Conduct](./code-of-conduct.md).

---
Updated on the 6th December 2026
