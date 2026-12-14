# Platform — grows one piece at a time

**Changed 2026-12-08 (learner's decision):** the old "Platform Stage 1" brief (a coding
agent builds Redis + Redpanda + RabbitMQ + workers in one PR) is **cancelled**.
The learner said: if everything is dumped at once, there is nothing left to learn.

## The rule now

- Every new technology enters through an **Enhancement ticket that the learner builds**,
  because a business problem needs it. Naive first version is expected.
- The same technology then returns as **incidents in the learner's own code**, harder each time:
  Enhancement → Incident → Tougher incident.
- AI builds only no-learning parts, marked `[PREREQUISITE]`, and only when the next ticket
  needs them: traffic generator, seed/fake-data scripts, boring config.
- Laptop has ~6 GB RAM: every new service goes into a docker-compose **profile**;
  the default profile stays under ~3 GB.

## Planned order of arrival (mentor reference; can change)

| Piece | Arrives through | Built by |
|---|---|---|
| docker-compose, pinned deps, `.env` | ST-001 | learner |
| Redis | ST-002 (enhancement) | learner |
| Traffic / load script | when a ticket needs load | AI `[PREREQUISITE]` |
| Kafka (Redpanda), first event | booking-events enhancement (month 2) | learner |
| RabbitMQ + email worker, Mailpit | notification enhancement | learner |
| More consumers (invoice, analytics) | Reference+Sibling tickets | AI writes one, learner writes sibling |
| PostgreSQL | ST-007/ST-008 seeds | learner |
