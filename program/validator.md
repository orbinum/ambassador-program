# Ambassador-Owned Validator

> **Pilot: one validator slot.**

## At a glance

- A small cohort of ambassadors operates **one** Orbinum validator node.
- After mainnet, that node's staking emissions **fund the reward pool for the whole Ambassador Program**.
- The core team keeps the stash key and **bears slashing risk** during the pilot.
- Emissions **decrease over time**: the pool is largest in the first years and levels off after year 10. [Read how](#how-emissions-work--read-this-before-you-join).
- Cohort members are scored through the [VAL task](./rules.md#val--validator-operations), like any other task.

---

### What

A single Orbinum validator node (one of up to 100 active validator seats), operated collectively by a small cohort of ambassadors. The cohort runs the node, and the node's staking emissions fund the Ambassador Reward Pool.

### Why

Three reasons, in order of importance.

1. **Rewards should come from emissions.** Ambassador programmes usually get funded out of a treasury, which means they compete with engineering for cash. This one pays for itself out of the 30% of supply already allocated to staking rewards.
2. **It decentralises the validator set as a side effect.** Orbinum's validators are elected by Nominated Proof-of-Stake, but admission is still permissioned: candidates must be on an allowlist kept by governance. Handing one slot to the community is the first real step toward a set that is not entirely core-team-operated.
3. **Ownership beats point farming.** An ambassador who co-operates a node has a reason to care about uptime, upgrades and network health. That is a different relationship than completing weekly tasks for credits.

### Scope of the pilot

**One slot. One node. One cohort.** We are deliberately not launching this at scale.

A validator that goes down earns nothing for the blocks it misses, and one that is slashed loses stake. Either damages the network and the programme at once. We would rather run one node well for two quarters and learn what breaks than run five badly. Expansion is reviewed at the end of the pilot, and only then.

---

## How it works

### Phase 1 — Before mainnet

The node does not exist yet. During this phase:

1. The cohort is selected and onboarded.
2. The cohort runs a **testnet validator** as preparation, using the same runbook that will govern the mainnet node.
3. The operating runbook, monitoring setup, on-call rota and incident procedure are written and tested by the cohort itself.
4. VAL task points are scored under the [program rules](./rules.md), same as any other task.

Phase 1 exists so that nobody touches a mainnet key without having already operated a node for a full quarter.

### Phase 2 — After mainnet

1. The core team allocates one validator slot to the cohort.
2. The node earns staking rewards like any other validator: a share of each era's reward by era points, from which it keeps its commission and pays its nominators.
3. The rewards this node earns form the **Ambassador Reward Pool**, replacing the program reserve used before TGE.
4. The pool is distributed using the existing monthly scoring — achievement percentage, surplus rules and quarterly bonus all unchanged.

---

## How emissions work — read this before you join

The **Staking & NPoS Rewards** allocation is 30% of the 1,000,000,000 ORB total supply: 300,000,000 ORB. No account holds it. The chain issues it **era by era** (one era is about one day) as it pays validators and nominators. Source: [Distribution & Vesting](https://docs.orbinum.network/economy/distribution).

| Year from mainnet | Staking issuance |
| --- | --- |
| 1 | 45,000,000 ORB |
| 5 | 30,000,000 ORB |
| 10 | 20,000,000 ORB. The allocation is fully issued and total supply reaches 1,000,000,000 ORB. |
| 11 onwards | 20,000,000 ORB a year of new issuance. Inflation starts at 2% and falls as supply grows. |

Three consequences every ambassador should understand up front.

**1. The pool is largest early and shrinks over the first ten years.** Yearly issuance falls from 45M to 20M ORB. Nobody should join expecting a flat income.

**2. One node's share falls as the validator set grows.** Each era's reward is split among the active validators by era points (20 points per block authored). Governance can raise the active set up to 100 seats, and as it grows, the share earned by any single node, including this one, decreases. A node that is offline earns no points for the slots it misses. The monthly pool figure is therefore republished each quarter rather than fixed once.

**3. After year 10, the pool levels off.** Staking rewards continue at 20,000,000 ORB a year of new issuance, so this node keeps earning, but at a lower level than in the early years. The program's funding model will be reviewed openly with the core team and the community before that point.

---

## Cohort

**Size:** 3 to 5 ambassadors. Small enough to coordinate, large enough to cover a rota across time zones.

**Selection:**
- Previously a community moderator, or at least one completed month in the Ambassador Program (the trial period counts).
- Quarterly average score ≥80%.
- Demonstrated technical capability — prior node operation, sysadmin experience, or completion of the Phase 1 testnet node setup.
- Time-zone spread is a selection factor. A cohort that is all in one region cannot hold a rota.

**Rotation:** Reviewed each quarter. An ambassador who drops below 80% average, or who misses on-call duties twice, returns to the standard programme and the seat is reopened.

---

## Keys, custody and slashing

This is the part that has to be unambiguous, so it is stated plainly.

- **Ambassadors operate the node. They do not hold the stash key.** The stash, and the validator's self-bond (indicatively 100,000 ORB on mainnet), remain with the core team. Session keys are rotated and held by the operating cohort.
- **The core team bears slashing risk during the pilot.** On Orbinum, a validator is slashed on its own bond for signing conflicting finality votes; downtime is not slashed. The cohort is not personally liable for a slash. This is deliberate: asking unpaid community members to carry financial liability for infrastructure would select for the wrong people and would be unfair.
- **A slash still has consequences.** A slashing event triggers an immediate incident review and suspends reward distribution from the node until the cause is resolved and the runbook is amended.
- **Any cohort member may escalate to the core team at any time, for any reason, without penalty.** Nobody should feel they have to solve an incident alone to protect their standing in the programme.

---

## Operating requirements

| Item | Requirement |
| --- | --- |
| Uptime target | ≥99.5% monthly |
| On-call coverage | 24/7 across the cohort rota |
| Incident acknowledgement | Within 30 minutes during your on-call window |
| Monitoring | Agreed alerting stack, alerts routed to the cohort channel and the core team |
| Upgrades | Applied within the window announced by the core team |
| Reporting | Monthly uptime and incident summary, published as an issue on this repository |
| Runbook | Maintained by the cohort, reviewed by the core team each quarter |

---

## Reward distribution

The node's emissions go to the Ambassador Reward Pool. The pool is then distributed across the **whole Ambassador Program**, not only the validator cohort.

This is intentional. The validator funds the programme; it is not a private income stream for the people who happen to hold the seat. Cohort members earn their share through the VAL optional task like any other task, at the same 25-point ceiling.

If the pool exceeds what the monthly scoring distributes, the surplus rules in the [program rules](./rules.md#scoring-and-rewards) apply unchanged: equal distribution to those who achieved ≥80%, and if nobody did, it remains in the Ecosystem & Foundation Treasury.

---

## Review

The pilot is reviewed at the end of its second full quarter of mainnet operation. The review covers:

- Uptime and incident record against target.
- Whether emissions covered the reward pool, and by what margin.
- Whether cohort rotation worked or concentrated on one or two people.
- Whether the runbook held up under real incidents.

Expansion beyond one slot is decided at that review, published on this repository, and not before.

---
Updated on the 2nd December 2026
