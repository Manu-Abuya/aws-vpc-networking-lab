# Design: AfyaBook dev network (Project 1)

```mermaid
flowchart TB
  Internet((Internet)) --- IGW[afyabook-dev-igw]
  subgraph VPC["afyabook-dev-vpc 10.0.0.0/16 · us-east-1"]
    PUB["afyabook-dev-public-1a 10.0.0.0/24<br/>auto-assign public IP"]
  end
  IGW --- VPC
```

| Item | Value | Why |
|---|---|---|
| VPC CIDR | 10.0.0.0/16 | Private (RFC 1918) range, room for 256 /24 subnets |
| Public subnet | 10.0.0.0/24, AZ us-east-1a | 251 usable IPs for web-facing resources |
| Internet gateway | Attached to the VPC | Path to and from the internet (route added in Project 2) |

## Security controls
- Custom VPC, isolated from the default VPC
- Subnet not reachable from the internet until a route to the IGW exists
- IAM user with MFA, never root; Zero Spend budget alert
- No credentials or account IDs in the repo