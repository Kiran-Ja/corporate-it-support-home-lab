# Corporate IT Support Home Lab

A six-week practical home lab simulating the IT environment of a small international company. Covers Windows 10/11 administration, networking, Active Directory / Entra ID, Microsoft 365, IT service management, Intune/PowerShell, and end-user troubleshooting documentation.

> **Background & Focus:** Designed as hands-on proof of work for L1/L2 Corporate IT Support, Helpdesk, and Desktop Support roles, bridging into cloud infrastructure (AWS/hybrid networking) fundamentals.

## Lab Approach & Notes
* **Cloud & AWS Tie-In:** Networking fundamentals (DNS, DHCP, VPN, routing) in Week 1 are cross-referenced with AWS/cloud networking concepts to maintain continuity with ongoing AWS SAA studies.
* **Microsoft 365 / Entra ID / Intune Licensing:** Weeks 2, 3, and 5 are designed to run sequentially inside a single 30-day Microsoft 365 Business Premium trial window (supplemented by local PowerShell scripts and simulations).
* **ITSM / Ticketing:** Week 4 models realistic end-to-end ticket lifecycles (intake, triage, SLA tracking, escalation notes, and root-cause analysis) directly in Markdown rather than standing up a heavy self-hosted tool.

## Repository Structure

```text
corporate-it-support-home-lab/
│
├── README.md
│
├── week-01-windows-networking/
│   ├── setup.md
│   ├── windows-administration.md
│   ├── networking-fundamentals.md      # Includes corporate & cloud/AWS parallels
│   └── troubleshooting-scenarios.md
│
├── week-02-active-directory-entra-id/
│   ├── users-and-groups.md
│   ├── permissions.md
│   └── access-management.md            # MFA, Conditional Access, onboarding/offboarding
│
├── week-03-microsoft-365/
│   ├── teams.md
│   ├── exchange-outlook.md
│   └── sharepoint.md
│
├── week-04-ticketing-incident-management/
│   ├── support-tickets.md              # 5–10 end-to-end mock ticket lifecycles
│   ├── incident-management.md
│   └── sla-escalation.md
│
├── week-05-intune-powershell/
│   ├── device-management.md
│   ├── security-policies.md
│   └── scripts/                        # Automation & diagnostic PowerShell scripts
│
├── week-06-portfolio-review/
│   ├── final-review.md
│   └── interview-scenarios.md          # Technical Q&A and scenario prep
│
├── documentation/
│   ├── it-glossary.md                  # Key terminology and acronyms
│   └── troubleshooting-guides.md       # Plain-English end-user walkthroughs
│
└── screenshots/
