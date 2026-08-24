# High-Availability Multi-AZ VPC Architecture Blueprint 🏗️

Standard enterprise 3-tier subnets architecture deployed across 2 Availability Zones (AZ) for high availability, security isolation, and disaster tolerance.

---

## 📐 Network Topology Diagram

```text
[ Internet ]
      │
┌─────▼─────────────────────────────────────────────────┐
│              AWS Internet Gateway                     │
└─────┬──────────────────────────────────┬──────────────┘
      │                                  │
┌─────▼───────────────┐          ┌───────▼──────────────┐
│ Public Subnet AZ-A  │          │ Public Subnet AZ-B   │
│ [ NAT Gateway A ]   │          │ [ NAT Gateway B ]    │
└─────┬───────────────┘          └───────┬──────────────┘
      │                                  │
┌─────▼───────────────┐          ┌───────▼──────────────┐
│ App Private AZ-A    │          │ App Private AZ-B     │
│ [ EC2 / EKS ]       │          │ [ EC2 / EKS ]        │
└─────┬───────────────┘          └───────┬──────────────┘
      │                                  │
┌─────▼───────────────┐          ┌───────▼──────────────┐
│ Data Private AZ-A   │          │ Data Private AZ-B    │
│ [ Multi-AZ Aurora ] ◄──────────► [ Multi-AZ Aurora ]  │
└─────────────────────┘          └──────────────────────┘
