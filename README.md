# SanctumExempt
> Because God doesn't file the 990-T, but someone has to

SanctumExempt is the only property tax and exemption management platform built from the ground up for religious organizations. It tracks every taxable unit across your entire property portfolio — from the main sanctuary to the overflow parking lot you rent out on Saturdays — and keeps your 501(c)(3) status exactly where it belongs: intact. If you've ever watched a CFO cry at a laptop during a county assessment, you understand why this exists.

## Features
- Full property tax exemption lifecycle management across all 50 states and D.C.
- Parsonage allowance calculator supporting over 340 distinct denominational configurations
- UBIT exposure tracking with automatic flag escalation when rental income crosses IRS thresholds
- Native sync with county assessor portals in 23 states via direct API handshake
- State filing deadline engine — never miss a reinstatement window again. Ever.

## Supported Integrations
Salesforce Nonprofit, Blackbaud Raiser's Edge, ACS Technologies, MinistryPlatform, PlanetTax, Stripe, QuickBooks Online, CourtBase Assessor API, ParishSOFT, LexisNexis Property Intel, VaultBase, NeuroSync Compliance

## Architecture
SanctumExempt runs as a suite of decoupled microservices behind a single unified API gateway, with each property unit isolated as its own domain object so exemption status changes never cascade incorrectly. All transactional data — assessments, filings, amendments, appeals — is persisted in MongoDB, which handles the document complexity of multi-jurisdictional tax records far better than anything relational ever could. Deadline scheduling and session state live in Redis, giving the notification engine sub-millisecond read access across thousands of concurrent organization accounts. The whole thing deploys to a single Docker Compose file because I'm one person and I know exactly what I need.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.