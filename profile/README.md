# Oriancy

**Zero-egress DevSecOps CLIs, self-hosted n8n production stacks, Runs on Atlassian Forge apps, sovereign MCP compliance servers & client-side 2026 US tax tools.**

[![Website](https://img.shields.io/badge/Website-oriancy.com-0f172a.svg)](https://oriancy.com)
[![StackGuard npm](https://img.shields.io/npm/v/@oriancy/stackguard?label=npm%20%40oriancy%2Fstackguard)](https://www.npmjs.com/package/@oriancy/stackguard)
[![VS Code Marketplace](https://img.shields.io/visual-studio-marketplace/v/oriancy.stackguard?label=VS%20Code%20Marketplace)](https://marketplace.visualstudio.com/items?itemName=oriancy.stackguard)
[![Open VSX](https://img.shields.io/open-vsx/v/oriancy/stackguard?label=Open%20VSX)](https://open-vsx.org/extension/oriancy/stackguard)
[![GitHub Marketplace](https://img.shields.io/badge/GitHub%20Marketplace-StackGuard%20Action%20v0.3.1-2088FF?logo=githubactions&logoColor=white)](https://github.com/marketplace/actions/stackguard-security-audit-mcp-n8n-docker-proxy)
[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.oriancy-16a34a.svg)](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.oriancy)
[![DEV.to](https://img.shields.io/badge/DEV.to-7%2B%20Articles-0A0A0A?logo=devdotto&logoColor=white)](https://dev.to/oriancy)

[Website](https://oriancy.com) · [StackBlueprint](https://stackblueprint.oriancy.com) · [Ledger & Law](https://ledgerandlaw.oriancy.com) · [Apify Store](https://apify.com/oriancy) · [VS Code Marketplace](https://marketplace.visualstudio.com/publishers/oriancy) · [Open VSX](https://open-vsx.org/namespace/oriancy) · [DEV.to](https://dev.to/oriancy) · `support@oriancy.com`

---

## DevSecOps Quartet — StackGuard + DevSecOps Trio 3/3 (Local-First, Zero-Upload)

All four CLIs run 100% locally with zero telemetry, zero code uploads, deterministic SARIF 2.1.0 output, and native CI/CD exit codes.

| Tool | Version | Scope | Channels & Docs |
| :--- | :--- | :--- | :--- |
| [**StackGuard**](https://github.com/oriancy/stackguard) | `v0.3.1` | **74 AST rules** for MCP (`mcp.json`), n8n workflows, Docker Compose, Caddy & Traefik, 1-click IDE Quick Fixes & HTML/PDF reports | [Docs](https://stackguard.oriancy.com) · [VS Code](https://marketplace.visualstudio.com/items?itemName=oriancy.stackguard) · [Open VSX](https://open-vsx.org/extension/oriancy/stackguard) · [GH Marketplace](https://github.com/marketplace/actions/stackguard-security-audit-mcp-n8n-docker-proxy) · [npm](https://www.npmjs.com/package/@oriancy/stackguard) · [Homebrew](https://github.com/oriancy/homebrew-tap) |
| [**ComplyProof**](https://github.com/oriancy/complyproof) | `v1.1.0` | EU AI Act (Omnibus `2026/1744`), DORA Art. 28 ICT & CycloneDX 1.5 AI-BOM scanner (**84 AI detectors**, SHA-256 packs) | [Docs](https://complyproof.oriancy.com) · [npm](https://www.npmjs.com/package/complyproof) · [Homebrew](https://github.com/oriancy/homebrew-tap) |
| [**RunnerProof**](https://github.com/oriancy/runnerproof) | `v1.1.0` | GitHub Actions supply-chain auditor, CVE-2025-30066 IOC scanner & 40-char commit SHA auto-pinner (**32 rules**) | [Docs](https://runnerproof.oriancy.com) · [npm](https://www.npmjs.com/package/runnerproof) · [Homebrew](https://github.com/oriancy/homebrew-tap) |
| [**LeastProof**](https://github.com/oriancy/leastproof) | `v1.1.0` | AWS IAM JSON & Terraform (`*.tf`) least-privilege auditor (**36 rules**, 0 AWS keys, SOC 2 CC6.1 / CIS AWS v5) | [Docs](https://leastproof.oriancy.com) · [npm](https://www.npmjs.com/package/leastproof) · [Homebrew](https://github.com/oriancy/homebrew-tap) |

### Quick Install

```bash
# Homebrew (macOS & Linux)
brew tap oriancy/tap
brew install stackguard complyproof runnerproof leastproof

# npm / npx (zero-install)
npx @oriancy/stackguard@0.3.1 scan . --free
npx complyproof@latest .
npx runnerproof@latest .
npx leastproof@latest .
```

---

## Self-Hosted Automation (`StackBlueprint`) & 2026 US Tax Engineering (`Ledger & Law`)

| Product | Scope | Live Resources |
| :--- | :--- | :--- |
| [**StackBlueprint**](https://stackblueprint.oriancy.com) | Self-hosted n8n production architecture, **EP01** walkthrough, hardened MIT starter (`n8n` + PostgreSQL 17 + Redis 7 + Caddy, 0 exposed DB ports), 12-month ROI/VPS calculator & 3 production kits | [EP01 Video](https://youtu.be/85Q2WB0Wk1I) · [MIT Starter (`v1.0.0`)](https://github.com/oriancy/n8n-production-starter) · [ROI Calculator](https://stackblueprint.oriancy.com/calculator.html) · [Queue Mode Blueprint](https://stackblueprint.oriancy.com/blueprints/n8n-queue-mode-redis.html) |
| [**Ledger & Law**](https://ledgerandlaw.oriancy.com) | Client-side 2026 US tax & wealth-mechanics platform covering **all 51 US jurisdictions** (50 states + DC), 5 interactive calculators (S-Corp/QBI, SALT Cliff, Mega Backdoor Roth, Buy-Borrow-Die, 1099 Safe Harbor) & offline **iOS App** | [51-State Hub](https://ledgerandlaw.oriancy.com) · [Offline iOS App](https://ledgerandlaw.oriancy.com/ios-app.html) |

---

## Runs on Atlassian Suite (3/3 · Forge, Zero Egress)

All three Atlassian Cloud apps run natively inside Atlassian Forge with zero external data egress.

| App | Platform | Scope | Links |
| :--- | :--- | :--- | :--- |
| [**FreshGuard for Confluence**](https://freshguard.oriancy.com) | Confluence Cloud | Knowledge governance, page freshness auditing & Atlassian Rovo readiness | [Product & Security](https://freshguard.oriancy.com) |
| [**DutyProof for Jira**](https://dutyproof.oriancy.com) | Jira Cloud | Read-only Segregation of Duties (SoD) & changelog compliance (SOC 2 CC8.1, ISO 27001 A.8.32, DORA Art. 9) | [Product & Security](https://dutyproof.oriancy.com) |
| [**IncidentProof for JSM**](https://incidentproof.oriancy.com) | Jira Service Management | Incident governance & post-incident compliance evidence verification | [Product & Security](https://incidentproof.oriancy.com) |

---

## Official MCP Registry & 4 Apify MCP Actors

Published under [`io.github.oriancy/oriancy-mcp-servers`](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.oriancy) in the Official MCP Registry ([manifest & docs](https://github.com/oriancy/oriancy-mcp-servers)), exposing four official-API pure-HTTP MCP Actors on [Apify Store](https://apify.com/oriancy):

1. [`oriancy/sec-form-d-funding-signals-mcp`](https://apify.com/oriancy/sec-form-d-funding-signals-mcp) — Live US private startup fundraising signals from SEC EDGAR Form D & D/A XML.
2. [`oriancy/eu-fr-kyb-compliance-mcp`](https://apify.com/oriancy/eu-fr-kyb-compliance-mcp) — EU/FR KYB & VAT verification (INSEE, DILA BODACC, GLEIF LEI, EU VIES).
3. [`oriancy/eu-fr-public-tenders-mcp`](https://apify.com/oriancy/eu-fr-public-tenders-mcp) — EU & French public procurement tenders (BOAMP v2.1 & TED Europa v3).
4. [`oriancy/global-eu-sanctions-screening-mcp`](https://apify.com/oriancy/global-eu-sanctions-screening-mcp) — 6-jurisdiction sovereign sanctions screening (OFAC, EU FSF, UN, UK FCDO, FR DG Trésor, CH SECO) with SHA-256 certificates.

---

## Technical Writing & Package Distribution

- [**DEV.to (`@oriancy`) — 7+ Published Engineering Articles**](https://dev.to/oriancy): deep-dives on MCP/n8n/Docker AST security, n8n Queue Mode & Redis 7 BullMQ, zero-egress CI/CD & IAM auditing, Atlassian Forge/Rovo governance, Official MCP Registry setup, and client-side 2026 US tax modeling.
- [**`oriancy/homebrew-tap`**](https://github.com/oriancy/homebrew-tap): official Homebrew formulas for the DevSecOps Quartet (`stackguard`, `complyproof`, `runnerproof`, `leastproof`).

---

## Engineering Standards

- **Zero egress by default**: static analysis CLIs, client-side calculators, and Forge apps never phone home, never upload source files, and require no API keys or cloud accounts.
- **CI-native & auditable**: machine-readable SARIF 2.1.0 reports, deterministic exit codes, and reproducible SHA-256 verification artifacts.
- **Direct support**: security disclosures and enterprise inquiries via `support@oriancy.com` · [oriancy.com](https://oriancy.com).
