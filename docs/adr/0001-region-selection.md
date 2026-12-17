# ADR-0001: AWS Region selection

- Status: Accepted
- Date: 2026-12-17

## Context
We need to choose an AWS Region for two different situations:
1. **Learning lab (now):** a single learner in Nairobi building and tearing down small, mostly free resources. Cost, service availability and compatibility with tutorials matter most.
2. **AfyaBook production (future):** a health-appointment service for users in Kenya that will store patient data, which is *sensitive personal data* under Kenya's Data Protection Act 2019. Latency, data location and compliance matter most.

Measured latency from Nairobi (cloudping.info, 17 Dec 2026) is recorded below.

## Options considered
| Region | Latency from Nairobi | Pros | Cons |
|--------|---------------------|------|------|
| us-east-1 (N. Virginia) | 308 ms | Lowest prices; every AWS service; new features launch here first; most tutorials and docs assume it | Highest latency from Kenya; data leaves Africa; historically the Region with the most widespread outages |
| eu-west-1 (Ireland) | 230 ms | Near-complete service list; mature Region; data protected under EU GDPR | Data still leaves Africa; latency better than the US but still high |
| af-south-1 (Cape Town) | 113 ms | Lowest latency, about 3x faster than us-east-1; data stays on the African continent | Opt-in Region (must be enabled); higher prices; some services and instance types not available |

## Decision
**Use us-east-1 for the learning lab.** Its lower cost and complete service availability matter more for learning than latency does, and it keeps the lab consistent with the NextWork guides for all 30 projects.

## Consequences
- Lab latency is about 300 ms. That's acceptable for a single learner, but would be a poor experience for real users.
- **This decision does not carry over to production.** For AfyaBook, the recommended starting point is **af-south-1**, for its lower latency and closer data location, accepting higher cost and a smaller service catalogue.
- af-south-1 is in South Africa, so patient data would **still leave Kenya**. The Data Protection Act places extra conditions on transferring sensitive data abroad. The production Region must be confirmed with AfyaBook's Data Protection Officer and legal adviser before any patient data is stored.
- Revisit this ADR if AWS launches infrastructure in Kenya, or if a required service is unavailable in af-south-1.