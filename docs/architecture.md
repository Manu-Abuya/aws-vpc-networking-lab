## 1. Requirements
### Business requirements
- BR1: AfyaBook must move off the default VPC to an isolated network it controls, before handling patient data.
- BR2: The lab must run at zero or near-zero cost, with alerts on any spend.

### Functional requirements
- FR1: The network must contain a subnet that can host internet-facing resources (e.g. web servers).
- FR2: The VPC must have an internet gateway, created and attached, to provide a path to and from the internet.
- FR3: Instances launched in the public subnet must receive a public IPv4 address automatically.

### Non-functional requirements
- NFR1 (Scalability): The VPC address range must allow growth to at least 4 subnets across 2 Availability Zones without re-addressing.
- NFR2 (Security): No resource is reachable from the internet unless it is deliberately placed in a public subnet.
- NFR3 (Cost): A Zero Spend budget sends an email alert on any charge.

### Constraints
- C1: Region is us-east-1 (see ADR-0001).
- C2: All work is done as an IAM user with MFA, never as root.

### Assumptions
- A1: A private subnet will be needed later for the database (NextWork Project 3).