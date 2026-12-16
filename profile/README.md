# Oriancy

**Independent EU B2B Software Studio — Local-first DevSecOps, Self-Hosted n8n Production Stacks, Zero-Egress Atlassian Forge Apps, EU Compliance SaaS (Shopify & HubSpot) & Sovereign MCP Servers.**

[![Website](https://img.shields.io/badge/Website-oriancy.com-0f172a.svg)](https://oriancy.com)
[![Free Tools Hub](https://img.shields.io/badge/Free%20Tools-oriancy.com%2Ftools-1e3a5f.svg)](https://oriancy.com/tools.html)
[![StackGuard npm](https://img.shields.io/npm/v/@oriancy/stackguard?label=npm%20%40oriancy%2Fstackguard)](https://www.npmjs.com/package/@oriancy/stackguard)
[![Open VSX](https://img.shields.io/open-vsx/v/oriancy/stackguard?label=Open%20VSX)](https://open-vsx.org/extension/oriancy/stackguard)
[![GitHub Marketplace](https://img.shields.io/badge/GitHub%20Marketplace-StackGuard%20Action%20v0.3.3-2088FF?logo=githubactions&logoColor=white)](https://github.com/marketplace/actions/stackguard-security-audit-mcp-n8n-docker-proxy)
[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.oriancy-16a34a.svg)](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.oriancy)
[![DEV.to](https://img.shields.io/badge/DEV.to-%40oriancy-0A0A0A?logo=devdotto&logoColor=white)](https://dev.to/oriancy)

[Website](https://oriancy.com) · [Free Tools Hub](https://oriancy.com/tools.html) · [StackGuard](https://stackguard.oriancy.com) · [StackBlueprint](https://stackblueprint.oriancy.com) · [Apify MCP Store](https://apify.com/oriancy) · [Open VSX](https://open-vsx.org/namespace/oriancy) · [DEV.to](https://dev.to/oriancy) · [YouTube (@stackblueprint-hq)](https://www.youtube.com/@stackblueprint-hq) · `support@oriancy.com`

---

## Core Engineering & Open-Core (MIT · 0 Bytes Uploaded)

| Product | Version / Scope | Live Channels |
| :--- | :--- | :--- |
| [**StackGuard**](https://github.com/oriancy/stackguard) | `v0.3.3` — **74 local AST rules** for MCP (`mcp.json`), n8n workflows, Docker Compose, Caddyfile & Traefik, Auto-Fix Diff, SARIF 2.1.0 & SHA-256 audit reports | [Browser Checker](https://stackguard.oriancy.com/checker.html) · [Docs](https://stackguard.oriancy.com) · [Open VSX](https://open-vsx.org/extension/oriancy/stackguard) · [npm](https://www.npmjs.com/package/@oriancy/stackguard) · [Homebrew](https://github.com/oriancy/homebrew-tap) |
| [**StackBlueprint**](https://stackblueprint.oriancy.com) | Self-hosted n8n production architecture, hardened MIT starter (`n8n` + Postgres 17 + Redis 7 Queue + Caddy 2), 8 free browser-local TCO/sizing calculators & production kits | [Hub](https://stackblueprint.oriancy.com) · [MIT Starter](https://github.com/oriancy/n8n-production-starter) · [TCO Calculator](https://stackblueprint.oriancy.com/calculator.html) · [YouTube](https://www.youtube.com/@stackblueprint-hq) |
| [**Ledger & Law (`@oriancy/us-tax-2026`)**](https://github.com/oriancy/us-tax-2026) | `v1.0.2` — **Offline 2026 U.S. Tax Engine CLI, stdio MCP Server & iOS v1.2 App** (OBBBA $40.4K SALT cliff, S-Corp QBI §199A + 51 states, Form 1040-ES Safe Harbor, $72K Mega Backdoor Roth & 72.5¢/76¢ split mileage) | [97 Free Web Calculators](https://ledgerandlaw.oriancy.com/) · [iOS App v1.2](https://ledgerandlaw.oriancy.com/ios-app.html) · [npm](https://www.npmjs.com/package/@oriancy/us-tax-2026) · [2026 Tax Pack](https://ledgerandlaw.oriancy.com/tax-pack-2026.html) |
| [**Oriancy MCP Servers**](https://github.com/oriancy/oriancy-mcp-servers) | **6 Pure-HTTP MCP Actors** on Apify Store: SEC Form D funding signals, EU/FR public tenders (BOAMP/TED), EU/FR KYB/VAT, 6-list sanctions, FR RGE BTP & EU TARIC customs | [Apify Store](https://apify.com/oriancy) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.oriancy) |

```bash
# Install StackGuard locally (zero telemetry, zero uploads)
brew install oriancy/tap/stackguard
npx @oriancy/stackguard@0.3.3 scan . --free
```

---

## B2B Marketplace & EU Compliance Suite

| Ecosystem | Product | Scope & Architecture | Hub |
| :--- | :--- | :--- | :--- |
| **Atlassian Forge** *(Marketplace review)* | **DutyProof for Jira** | Read-only Segregation of Duties (SoD) & SOC 2 / DORA / ISO 27001 audit packs · `Runs on Atlassian` 0 egress | [dutyproof.oriancy.com](https://dutyproof.oriancy.com) |
| **Atlassian Forge** *(Marketplace review)* | **IncidentProof for JSM** | Native JSM SLA & postmortem compliance evidence packs (DORA, NIS2, SOC 2) · 0 egress | [incidentproof.oriancy.com](https://incidentproof.oriancy.com) |
| **Atlassian Forge** *(Marketplace review)* | **FreshGuard for Confluence** | Knowledge freshness, policy attestation & Rovo readiness governance · 0 egress | [freshguard.oriancy.com](https://freshguard.oriancy.com) |
| **Shopify EU** *(App Store review)* | **PackProof EU** | EU Packaging EPR, German ZSVR LUCID XML, PPWR Annex VIII DoC & `€5/HS` duty guard · 0 buyer PII | [ppwr.oriancy.com](https://ppwr.oriancy.com) |
| **Shopify POS** | **ConsignPOS** | Native Shopify POS consignment, Buy-Sell-Trade Store Credit, EU/UK Margin VAT & SHA-256 Livre de Police | [consign.oriancy.com](https://consign.oriancy.com) |
| **HubSpot CRM** | **CertiVat EU** | Real-time EU VAT (VIES), INSEE SIRET, BODACC insolvency, Peppol & UK Companies House guard · 0 HubSpot Credits | [certivat.oriancy.com](https://certivat.oriancy.com) |
| **Public Procurement (FR/EU)** | **Oriancy Veille Marchés** | Daily BOAMP + TED + DECP v3 tender monitoring & Go/No-Go scoring without 24-month lock-in | [marches.oriancy.com](https://marches.oriancy.com) |
| **Chrome Web Store** *(review)* | **AccessProof** | Local Chrome MV3 WCAG 2.2 AA & EU EAA scanner with white-label SHA-256 HTML/PDF client reports | [accessproof.oriancy.com](https://accessproof.oriancy.com) |
| **US Tax Engineering (Web + iOS)** | **Ledger & Law** | 100% browser-local 2026 US federal/state tax calculators, Excel Tax Pack & offline iOS app (LIVE) | [ledgerandlaw.oriancy.com](https://ledgerandlaw.oriancy.com) · [App Store](https://apps.apple.com/us/app/id6844470454) |

---

## Trust, Security & Legal

- **Zero-egress engineering**: Core scanners, calculators and Atlassian Forge apps run locally or inside vendor boundaries with zero unauthorized data transmission.
- **Verified EU Publisher**: Oriancy (Sébastien Borne, EI · SIREN `889 882 015` · France) — [Trust & Security Center](https://oriancy.com/security.html) · [Legal Notice](https://oriancy.com/legal.html) · [Support](https://oriancy.com/support.html) · `security@oriancy.com`
